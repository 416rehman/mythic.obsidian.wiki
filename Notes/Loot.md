#gameplay

# Loot

How an item gets from the world into your bags.

## The two layers

Every loot source rolls up to two things:

1. **Its own table** — an `FLootTableOverride` on the source. Enemies carry one on their
   `MythicLifeComponent.LootDrop`. Resource nodes carry one on their `OnKillRewards.LootReward`.
2. **The global table** — `MythicDeveloperSettings.GlobalLootTable`, currently
   `/Game/Mythic/Loot/LootTables/Global_LootTable`.

A source rolls **both** unless its override sets `bSkipGlobal`.

The global table is not a fallback for stragglers. It is the level-scaled baseline payout for
**kills, bounties, emergent quests, encounters and avenger rewards** — all of those call a bare
`ULootReward` that draws from it. Whatever is in that table is what those systems pay out.

## Drop chance

Each table has a `DropChance` (does the table fire at all) and `MaxItems` (ceiling on how many
items come out). Then each entry rolls individually:

- `OverrideDropChance > 0` → that flat number is used. Player level and rarity are ignored.
- `OverrideDropChance = 0` → the **rarity-weighted** chance is used, read from a curve at the
  player's level.

**Prefer 0.** That is what makes a Legendary feel rare at level 1 and routine at level 45, and it
is what ties loot to progression instead of to a hand-typed number.

The curves live in `Curve_XPLevels` and are wired on `BP_MythicGameState`:

| Rarity | At level 0 | At level 20 | At level 42+ |
|---|---|---|---|
| Common | 85% | 35% | 15% |
| Rare | 10% | 45% | 20% |
| Epic | 5% | 20% | 25% |
| Legendary | 0.4% | 0.4% | 39% |
| Mythic | 0.12% | 0.12% | 1% |

The shape is deliberate: commons dry up as you level, and Legendaries only really open up past 40.
Mythic stays rare forever — 1% is the ceiling.

Rarity find and enemy tier shift these weights upward before the roll, so a better-geared player
killing a tougher enemy sees a better spread. Both are inert at zero find / normal tier.

---

## Fixed 2026-08-17

Three things were wrong, and all three were the kind you only find by reading the data.

### Mythic items could never drop

`MythicLootChanceCurveRowHandle` on `BP_MythicGameState` was **unset**. An unset curve evaluates to
0, so the weight for rarity index 4 was always 0 and **no Mythic item could ever drop from the
rarity path**. The entire Mythic item system depended on a handle nobody had filled in.

The cause was a leftover name. `Curve_XPLevels` had a row called **`Exotic`** — the retired rarity
name — and no row called `Mythic`. The C++ enum has said `Mythic = 4` for a long time; only the
curve row lagged. Renamed the row to `Mythic` (its authored data was fine and was kept) and wired
the handle.

### The rarest item in the game was the most common drop

`StoneNode_LT` — the table used by **every tree, rock and shrub** — had two entries, each at 100%:
`Apple` and `JohnsWeapon`. `JohnsWeapon` is **Mythic** rarity. So every node you broke had a coin
flip to hand you a top-rarity weapon. Removed.

### 15 authored items could not drop at all

Six weapons, four armour pieces and five accessories existed as item definitions with full affix
and talent setups, and were in **no loot table anywhere**. Every affix pool and talent attached to
them was unreachable. All 15 added to the global table with `OverrideDropChance = 0` so they roll
on the rarity curves.

This also fixes the emergent reward systems, which were the real victims: bounties, emergent
quests, encounters and avenger payouts all draw from the global table, and it previously held only
an apple, an axe, a potion, some oil and two gems.

### Gathering no longer rolls combat loot

Resource nodes did not set `bSkipGlobal`, so they rolled the global table too. Once that table held
weapons and armour, chopping a tree could drop a cuirass. `LootRwd_Dummy` now sets
`bSkipGlobal = true`.

The split is now: **combat and quests pay gear, gathering pays materials.**

---

## Gathering loot — BUILT 2026-08-17

Gathering now pays materials. Before this there were **no material items at all** — no Wood, no
Stone, no ore — so every node in the world dropped an apple.

The icons already existed. `wood`, `stone`, `metal_ore`, `obsidian_ore`, `voidstone`, `dragonstone`
were all sitting in `/Game/Mythic/Textures/items/`, matching the gathering table in [[Resource]]
exactly. So did the type tags (`Itemization.Type.Mining.Ore`, `.Farming.Wood`, and so on). Someone
planned this properly and never made the item definitions.

Eight materials now exist in `/Game/Mythic/Itemization/ItemDefinitions/Materials/`:

| Item | Type | Rarity | Stack | Value |
|---|---|---|---|---|
| Wood | Farming.Wood | Common | 999 | 1 |
| Stone | Mining.Stone | Common | 999 | 1 |
| Metal Ore | Mining.Ore | Common | 500 | 5 |
| Obsidian Ore | Mining.Ore | Rare | 200 | 25 |
| Voidstone | Mining.Gem | Legendary | 50 | 500 |
| Dragonstone | Mining.Gem | Legendary | 50 | 500 |
| Metal | Mining.Ore | Common | 500 | 15 |
| Obsidian | Mining.Gem | Rare | 200 | 60 |

Metal and Obsidian are the **smelted** forms. Nothing produces them yet — they exist so smelting
recipes have a target.

Voidstone and Dragonstone are **Legendary, not Mythic**, on purpose. Mythic rarity is reserved for
named items carrying a unique talent (see [[Build Systems]]). A crafting material must not sit in
that tier, however rare it is.

### One table per node type

`StoneNode_LT` used to serve trees, rocks and shrubs alike. Now each has its own:

**Tree_LT** (max 2 items)
| Drop | Amount | Chance |
|---|---|---|
| Wood | 30–60 | 100% |
| Dragonstone | 1 | 0.1% |

**Rock_LT** (max 4 items)
| Drop | Amount | Chance |
|---|---|---|
| Stone | 15–35 | 100% |
| Metal Ore | 2–8 | 70% |
| Obsidian Ore | 1–3 | 2% |
| Voidstone | 1 | 0.1% |

**Shrub_LT** (max 1 item) — Apple, 100%. Placeholder until herbs exist.

Each table has a matching reward asset (`LootRwd_Tree`, `LootRwd_Rock`, `LootRwd_Shrub`) with
`bSkipGlobal = true`, wired onto the five resource components. Every node always pays its base
material, so gathering is never a wasted swing, and the rare tiers are the reason to keep going.

Amounts are per **node**, not per hit, because loot fires once when the node is destroyed. Node
tiers multiply this: a rich vein grants its rewards twice (see [[Resource]]).

Dragonstone is on trees rather than rocks because that is what its own description says — "from
trees touched by the fiery breath of dragons". The old table listed it under stone nodes, which
contradicted the flavour. Putting one ultra-rare on each node type also gives both gathering
activities a chase. Easy to flip if you disagree.

---

## Enemy loot — BUILT 2026-08-17

Before this, **no enemy had a loot table**. Every kill — trash, elite, boss alike — paid only the
global baseline. The four NPC tier variants existed with correct tier tags and monster affix pools,
and gave identical rewards.

### Tiers escalate by taking more draws

`FLootTableOverride.LootTables` is an array, and **each listed table gets its own separate draw**.
So instead of four near-identical tables to maintain, there is one `EnemyGear_LT` listed more times
for tougher enemies:

| Enemy | Tier tag | Gear draws |
|---|---|---|
| Pawn_Dummy | `AI.Tier.Normal` | 0 |
| Pawn_Humanoid_Superior | `AI.Tier.Superior` | 1 |
| Pawn_Humanoid_Elite | `AI.Tier.Elite` | 2 |
| Pawn_Humanoid_Champion | `AI.Tier.Champion` | 3 |
| Pawn_Humanoid_Boss | `AI.Tier.Boss` | 4 |

`EnemyGear_LT` holds all 15 weapons, armour pieces and accessories at `OverrideDropChance = 0`, so
every roll runs on the rarity curve and scales with player level. `DropChance 0.6`, `MaxItems 1` —
one draw yields at most one piece.

Normal enemies get **zero** extra draws on purpose. They still roll the global table like everything
else, so tiers are strictly additive and a trash mob is never a jackpot.

Roughly what this means in play: a boss at low level gives about a coin-flip chance at one piece,
while a boss at level 45 nearly always drops something and can drop up to four. That spread comes
from the rarity curves, not from separate tuning.

Add a new item to `EnemyGear_LT` and every tier picks it up. There is one table to maintain.

### Co-op personal loot is on

`SharedKillCreditRange` was **0** on every NPC, which meant only the player landing the last blow
got anything.

It is now **3000** (30 m) on all of them. That one knob turns on three things at once:

- **Shared XP** for nearby players.
- **Shared objective credit.**
- **Personal loot** — every eligible player, including the killer, gets their own independent roll,
  private to them. Diablo III/IV model.

So nobody can ninja-loot, and a partner who fought the whole fight is not denied a drop because they
did not land the killing hit. The work is event-driven on death and bounded by player count, so it
costs nothing per frame.

At 0 the whole branch is skipped, so this was genuinely off before rather than merely untuned.

---

## Known gaps

- **No plant or herb items.** Shrubs drop an apple. The foraging list in [[Resource]] (mugwort,
  foxglove, yarrow and the rest) has no items and no icons.
- **Nothing smelts.** Metal and Obsidian exist but no recipe produces them.
- **Amber** is in the design table but has no icon, so it was skipped.
- **The rarity spread on authored gear is lopsided** — 11 of the 15 are Legendary, 4 Epic, none
  Common or Rare. Everything meaningful sits in one band.
- `StoneNode_LT` is now unused by the resource components but still referenced by `LootRwd_Dummy`.
  Left in place rather than deleted, in case something else points at it.
- **Only humanoid NPCs have tier variants.** Any other creature kind added later needs its own
  `LootDrop` set, or it will pay the global baseline only — the same hole this section just closed.
- `EnemyGear_LT` is shared by every tier, so all enemies drop from the same 15 items. Distinct
  tables per creature kind or region would make kills feel less samey.

(`ArmorMitigationCurveRowHandle` was in this list and is now fixed — see [[Attribute]].)

## The world-item class — a null that would never have been noticed (2026-08-17)

Every dropped item spawns as some `AMythicWorldItem` subclass, and the loot manager holds which one. If that class
is null, `CreateAndGive` and `Spawn` return early with a Warning and **no item**. Nothing crashes. Nothing looks
broken. Loot just quietly does not happen.

The only thing setting it was `BP_MythicGameMode`, on its own BeginPlay. That works — but it means any world not
running that game mode (a test map, a dedicated-server boot) got a null class and silently ate every drop.

The class is now also a project setting: **Mythic → Loot → Default World Item Class**, pointed at `BP_WorldItem`.
The subsystem seeds itself from it on `Initialize`, and the game mode still wins if it assigns something different,
because BeginPlay runs after subsystem init. The setting is a floor, not a replacement.

### Careful: "no C++ caller" is not "no caller"

That property looked completely unwired — no assignment anywhere in `Source/`, and its setter is plain C++ with
zero callers and no `UFUNCTION`. The conclusion "this is always null" was wrong, and acting on it broke the game
mode's compile.

A `BlueprintReadWrite` UPROPERTY can be written from any Blueprint, and no amount of grepping source will show it.
**Search the content directory too** before calling a field dead.

## Container stock

Chests fill themselves rather than going through this path at all — see [[Crime and Reputation]]. `ULootReward`
cannot serve a container because it hard-asserts a PlayerController, so containers use their own roll with a flat
designer chance instead of level-scaled rarity weights.

## Item Value — seven items were worth nothing

A vendor prices everything from `UItemDefinition::Value`, so a zero there means free to buy and worthless to sell.
Seven of 37 items had it, including a Rare potion, a Legendary axe and a Mythic weapon. Fixed against the ladder —
see [[Trading]]. **Always set Value on a new item.**

## Gold

`Itemization.Type.Currency` had a native tag, an icon, gold-drop multipliers in the loot roll, and vendor logic
reading it — but **no currency item existed**. `Gold` now does: Common, stacks to 999999, weight 0, value 1.

A loot entry's stack range is clamped to 100 in the editor, so one currency line pays at most 100 before the
world-tier gold multiplier. Raise the count with more entries, not a bigger range.

## Related

[[Item]] · [[Affixes]] · [[Mythic Items]] · [[Resource]] · [[Enemies]] · [[Crime and Reputation]] · [[Trading]]
