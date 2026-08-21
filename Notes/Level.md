#gameplay

# Level

## There is no XP bar

The old design here — a single XP pool, quests as the main source, a Division-style curve —
is scrapped. It does not exist in the game.

**All progression is [[Proficiencies|proficiency]] progression.** You get better at things by
doing them. Chopping wood raises Woodcutting. Killing raises Combat. There is no generic
experience you can spend or grind separately from an activity.

Player level still exists, but it is **derived, not earned**. It is a readout of how far along
you are overall. You never "gain XP" toward it — it moves because a proficiency moved.

---

## How level is calculated

1. Take all 12 proficiencies.
2. Take a weighted average of them.
3. Apply a breadth multiplier.
4. Map the result onto 1–60.

Level = `floor((OverallXp / OverallXpMax) × MaxLevel)`, clamped to at least 1. `MaxLevel` is
`UMythicDeveloperSettings::MaxLevel`, set to **60** in `Config/DefaultGame.ini` — read the ini, not the header.
An un-progressed character whose `OverallXpMax` is still 0 returns level 1 rather than dividing by zero.

### Weights

Not all tracks count equally toward level.

| Weight | Tracks |
|---|---|
| 2.2 | Combat |
| 2.0 | Mining, Woodcutting, Hunting |
| 1.8 | Crafting, Construction |
| 1.5 | Fishing, Harvesting, Farming, Trading |
| 1.3 | Alchemy |
| 1.0 | Cooking |

### Breadth bonus

The curve deliberately rewards being well-rounded:

- 3 or more tracks at 75% or above → +15%
- 6 or more in the 50-75% band → +10%
- 9 or more in the 25-50% band → +5%

**Corrected 2026-08-20: the bands are exclusive, not cumulative.** `CalculateOverallXp` sorts each track into
exactly one bucket with an `else if` chain, so a track at 80% counts toward the High tally *only* — it does not
also count toward the 50% or 25% tallies. Getting all three bonuses therefore needs at least 18 tracks in the
right spread, and there are only 12. In practice the +5% low-tier bonus is unreachable alongside the other two.

The three multipliers do add together where they are all earned, for up to +30%.

### One-trick penalty

If you have exactly one track at 75% or above and no more than two in the 50-75% band, you take **−20%**.

---

## Level does NOT unlock anything

**Rule: overall level never gates a core system.** It is a derived readout of proficiency
progress, not an earned currency. Tying unlocks to it would mean the game hands you power for
doing nothing in particular, which is the opposite of agency.

So level is used for:

- **Loot rarity curves.**
- **Achievements and challenges**, and the cosmetic or bonus rewards those give.
- **Paragon** overflow once you cap.
- Showing the player how far along they are.

And it is **not** used for:

- Rune slots.
- Ability unlocks or the second ability slot.
- Anything else a player would call a core system.

### What unlocks things instead

**[[Proficiencies|Proficiency]] milestones and the tag-unlock engine do.** You get better at a thing by doing
it, and the track hands you capability as you go. Quests and world events also grant unlocks directly.

There are no skill points and no skill tree.

| Unlock | Comes from | Built? |
|---|---|---|
| A [[Rune]] slot | a tag-unlock rule (`EMythicUnlockEffect::GrantPerkSlot`) | yes — `DA_Unlock_RuneSlot2/3/4` |
| A specific rune | a tag-unlock rule (`UnlockPerk` → `ServerUnlockPoolPerk`) | yes, but inert: slotting checks the pool asset, not the unlocked set |
| An [[Ability]] | a Warrior's quest, an ancient tome, a milestone | `UAbilityReward` exists, so a milestone can grant one |
| The second ability slot (E) | a tag-unlock rule (`GrantSkillSlot`) | yes — `DA_Unlock_SkillSlot2` |
| Backpack size, fast travel, camping | design only | **no** — see below |

**Corrected 2026-08-20 — a proficiency milestone cannot grant a slot.** `FMilestone::Rewards` holds
`URewardBase*`, and the only seven subclasses are `UAttributeReward`, `UAbilityReward`, `UItemReward`,
`ULootReward`, `UXPReward`, `URenownReward`, `UParagonXpReward`. None grants a slot, a recipe, a title or a
fast-travel node. Milestones also emit no gameplay tags, so they cannot drive an unlock rule either — see
[[Unlocks]]. "Rune-Obsessed" and the rest of that catalogue in [[Proficiencies]] are design, not wiring.

You start with **one rune slot** (`UMythicPerkComponent::StartingPerkSlots` = 1, cap `MaxPerkSlots` = 4) and a
small starting ability set, so nothing is empty on a fresh character. Everything after that is earned by playing.

**Half the earned slots are unreachable.** Every slot rule chains through an achievement, and each of those
achievements rests on a `Stat.*` counter:

| Rule | Chain | Reachable? |
|---|---|---|
| RuneSlot2 | Achievement.Wanderer ← `Stat.Discovery` | **no** — no `RecordStat` call site anywhere |
| RuneSlot3 | Achievement.Slayer ← `Stat.Kill.Generic` | yes — recorded at `MythicStatLedgerComponent.cpp:204` |
| RuneSlot4 | Achievement.Smith ← `Stat.Item.Crafted` | **no** — no `RecordStat` call site anywhere |
| SkillSlot2 | Achievement.BossHunter ← `Stat.Kill.Boss` | yes — recorded at `MythicStatLedgerComponent.cpp:220` |

So a player reaches **two of the four rune sockets** (slot 1 by starting, slot 3 by killing) and does get the
second ability slot. That matches `Docs/Design/VERIFIED_STATE.md`'s "only two are reachable", though not its
dead-counter list, which still names `Kill.Generic` and `Kill.Boss` as never recorded. The counter audit and
its call sites live in [[Unlocks]].

Slots only ever go **up**. Grants are monotonic and clamped, so a slot can never be taken back
and granting the same quest reward twice is harmless.

---

## Why it works this way

This is the Skyrim answer, not the Diablo answer. You do not choose to level. You level because
you have been living in the world. A player who spends a week farming, cooking and trading is
progressing just as truly as one who spends it killing, and both see the same number move.

It also means the number is honest. Level is literally "how much of this game have you actually
engaged with", which is a more useful thing to show than "how much time did you spend in
combat".

Note that **the world does not scale to this number** — see [[Regions]]. Level gates your own
unlocks and nothing else.

---

## The specialist problem — solved by not gating on level

A player who maxes **only** Combat reaches about 11% of the weighted total, then takes the −20%
one-trick penalty. That is around **level 6 of 60**.

When level gated unlocks, that was a serious problem: a dedicated fighter was locked out of
fighting tools for refusing to go fishing. Now that level unlocks nothing, it stops mattering.
A specialist has a low overall level and a very high Combat track, and the things they earn come
from the fighting they actually did.

Level 6 now just means "this character has engaged with one twelfth of the game", which is true
and harmless.

## Problem: level can move down

Level is a ratio against `OverallXpMax`, and that maximum is computed from the per-track maxima.
Raise any track's max level in a data asset and **every existing character's level drops**,
because the denominator grew and their total did not.

This used to be dangerous because level gated unlocks. It no longer is — slots and abilities are
granted and monotonic, so a level drop cannot take anything away. Displayed level and loot
rarity would still shift under existing saves.

So: **treat per-track max levels as frozen once players exist.** If a track's max has to change,
it needs a migration pass, not just a data edit.

## Related

[[Proficiencies]] · [[Rune]] · [[Ability]] · [[Talent]] · [[Regions]] · [[Attribute]] · [[NPC]]

---

## The shipping level is nearly empty (found 2026-08-17)

`GameDefaultMap` is `/Game/Mythic/Levels/IslandMap/IslandMap_WP`. Until this was checked, that level contained
**no PCG spawners, no NPCs and no crafting station**.

There are two island levels and it matters which one you are looking at:

| | `IslandMap_WP` (ships) | `IslandMap_Lab` (test) |
|---|---|---|
| Vegetation spawner | none → **1 placed** | 1 |
| Rock spawner | none → **1 placed** | 1 |
| Crafting station | none → **1 placed** | 1 |
| Settlements | 2 | 2 |

All the gameplay content had been built in the **Lab**. The map the game loads had terrain, water, sky, two
settlements and static meshes. Nothing to gather, nothing to fight, nothing to craft at.

That is worth stating plainly because it changes how you read every other doc in this wiki: a system can be
correctly wired end to end and still do nothing, because the actor that drives it is not in the shipping map.

### What is placed now

Three actors under the outliner folder `Gameplay/StarterArea`:

- `VegetationSpawner_Main` — carries the tree and shrub PCG graphs
- `RockSpawner_Main` — carries the rock PCG graph
- `CraftingStation_Start` — near the PlayerStart

**The crafting station works.** All eight conversion recipes now have somewhere to run (the count moved from seven when `Recipe_ObsidianBlade` was added for the ObsidianSmithing unlock — see [[Unlocks]]).

### PCG still produces nothing

The spawners are placed, their graphs are assigned, generation completes — and they output zero points. No
instances appear.

Both spawner Blueprints use a **Box root component that ships at 32 half-extent**, i.e. a 64-unit cube. PCG only
generates inside that box, so the boxes were raised to a 128 m footprint. That was necessary but not sufficient.

Ruled out: graph assignment, missing landscape, missing layer definitions, and zeroed density knobs — the spawners
carry sensible densities and the landscape defines `mud`, `grass`, `beach`, `dirt`, `rockysand`.

One real misconfiguration was found and fixed: the PCG components were **not partitioned**
(`bIsComponentPartitioned = false`) in a World Partition map. Turning that on created a
`PCGPartitionGridActor`, which is the correct structure. It still produced no instances.

The remaining answer is inside the graph. Something between `GetLandscapeData` and the mesh spawner culls every
point. Finding it needs the PCG graph editor with a debug object selected: open `PCG_RockSpawner`, set
`RockSpawner_Main` as the debug object, and watch the point count after `SurfaceSampler_1` and after each of the
three `DensityFilter` nodes. Whichever one drops it to zero is the cause — most likely a landscape layer weight
that was never painted.

### A trap worth knowing

`find_actors` only sees actors in **loaded** World Partition cells. Loading `IslandMap_Lab` showed no spawners at
all, even though they exist there, purely because their cells were not streamed in. To ask "does this level contain
X", grep `Content/__ExternalActors__/<level>/` on disk instead — that is authoritative.

### NPCs are fine — correcting an earlier claim

This page previously said no NPCs are placed in `IslandMap_WP`, so enemy content was unreachable. **That was
wrong.**

NPCs are not placed actors. The MASS population system spawns them **at runtime** from the settlement registry and
territory grid. Looking for placed enemy actors tells you nothing, because that system does not use them.

The configuration is in `/Game/Mythic/LivingWorld/DA_LivingWorldSettings`, and it is wired:

- `embodiedNPCClass` → `Pawn_Dummy_C`, the mesh-bearing base (SKM_Manny + ABP_Manny)
- `factionSettings` → 3 initial factions
- `settlementSettings` → max population density 20
- `territorySettings` → 128×128 grid, 5000 cell size

The two settlements in `IslandMap_WP` supply the spawn cells. So enemy tiers, their loot tables and co-op personal
loot all work — you just cannot see them in an editor viewport, because nothing spawns until you press play.

**The general trap:** a `UDataAsset`'s class default tells you nothing about the configured instance. Always follow
the `TSoftObjectPtr` from developer settings to the asset the game actually loads before concluding something is
unset.

## Related

[[Resource]] · [[Crafting]] · [[Loot]] · [[Regions]]

---

## Secrets — placed 2026-08-17

Five `AMythicSecretVolume` now sit in `IslandMap_WP` under the outliner folder `Gameplay/Secrets`. Standing in one
fires a discovery sting, a camera shake and controller rumble, and pays out — with no quest marker anywhere.

| Secret | Needs first |
|---|---|
| Sunken Idol | — |
| Hollow Stump | — |
| Cliff Cache | — |
| Drowned Shrine | Sunken Idol |
| Keeper's Lantern | Drowned Shrine |

The last two are **chained**. That is the whole point of having more than one: the third find teaches you that
secrets lead to secrets, which is a lesson you cannot deliver with a single hidden chest.

Each grants a level-scaled loot roll from the global table plus +250 renown, so exploring feeds the reputation
ladder and the vendor discount.

### Two things worth not breaking

**`bGlobalOneShot` must stay `false`.** It is the class default and every one of the five was verified false after
placing. `true` means only the first player on the server *ever* finds that secret, and every other player is
permanently locked out — which breaks the co-op promise outright.

**Leave `RevealCueTag` unset.** It falls back to `GameplayCue.World.SecretRevealed`, whose notify already exists
and is fully populated. Setting it points at nothing.

### Why five, and why these

Finding all five satisfies the Delver achievement (`Stat.Secrets.Found` ≥ 5), which was unreachable before this —
nothing in the world granted secrets at all. Verified in code that a reveal records that counter before placing
anything.

They were placed by coordinate onto traced ground, not chosen by eye. They are on valid terrain, but nobody has
confirmed they sit anywhere *interesting* — behind a waterfall, under an overhang, inside a tree cluster. That
wants a pass in the viewport.

---

## PCG — the island had no trees (fixed 2026-08-17)

For a long stretch the tree and rock PCG generated **nothing** in the shipping level. Everything built on top of
gathering — materials, crafting, tools, the whole trade economy — had no source of raw material in the world it
actually ships in.

### What was wrong

Both the tree and rock graphs take the **min and max height** of the surface they sample, so they can normalise
height into 0–1 before comparing it against the height cutoff. Both pairs of nodes had **no output name set**, so
they worked out the answer and then had nowhere to put it.

Everything downstream read an attribute that was never created, got nothing, and the density filter threw away
every point.

The log said it plainly — *"could not create attribute 'None'"* — which is worth remembering: when a PCG node
complains about an attribute called **None**, it means a name field is blank, not that a value is missing.

Naming the four nodes `MinZ` / `MaxZ` fixed it. Nothing else in either graph needed touching, because the
downstream nodes all read "whatever the last node made".

**Result: 0 points → 493 instances in a single partition cell.** Around 70 pines, 23 rocks and a few hundred
foliage variants. All 34 resource components came up correctly configured, so the gather tiers and tool gates
authored earlier are live.

### The landscape cache would not have shipped

The PCG world actor's landscape cache was set to **never serialize**. That is fine in the editor, where the cache
is rebuilt as you work — and useless in a packaged build, which gets an empty cache and silently samples nothing.

It is now set to serialize at cook. Worth knowing because the failure only appears in a packaged build: the world
looks correct in the editor right up until you ship it.

## Related

[[Resource]] · [[Crafting]] · [[Trading]]
