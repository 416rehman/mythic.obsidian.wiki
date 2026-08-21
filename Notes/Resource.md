#gameplay 

Many resources will be in the game to be used for crafting, upgrading, and more.

## DataAsset
The resource data asset has the following structure.
- Name
- Mesh
- OnHit
	- LootTable
	- MaxItems
- OnDestroy
	- LootTable
	- MaxItems 
- MaxHealth

## Spawning
Initially only the mesh from the DataAsset is loaded in the world, via a LootManager. When the player is within range, the mesh is swapped with the Resource BP. The Resource BP handles all interactions with the player.

## Mining

**The materials below now exist and drop.** See [[Loot]] for the live tables and exact amounts.

*Corrected 2026-08-20 — this used to end "the tool requirements are still design only, nothing gates
gathering by tool yet". **Tool gating is live**, at `MythicResourceManagerComponent.cpp:214`
(`FMythicGatherRules::CanGather(GetEquippedToolProbe(...), ResourceISM->RequiredToolTag)`, early return on
fail). What is still design is the specific tool named on each row below: `RequiredToolTag` is authored
only on `ISMC_Trees_Ancient` and `ISMC_Rocks_Rich`, and an empty tag always passes, so tier-0 nodes
deliberately gather with anything. See "Tool gating — LIVE (2026-08-17)" further down.*

The player can gather resources from many different sources, and each source will require a tool, and will yield different results.

The following are the sources and the tools required to gather resources from them:
1.  **Trees** (Axes - 3-6 hits) - Max Items: 1-3
	- **Wood (10 per hit, 100% chance) - Common**
	- Amber(3 per hit, 5% chance) - Rare

2.  **Stone Nodes** (Sickles - 4-8 hits) - Max Items: 1-3
	- **Stone (4 per hit, 100% chance) Common** 
	- Metal ore (2 per hit, 70% chance) Common
	- Obsidian ore (1 per hit, 2% chance) Rare
	- Voidstone (1 per hit, 0.1% chance) Mythic - *Said to be infused with the chaotic energy of the Void*
	- Dragonstone(1 per hit, 0.1% chance) Mythic - *A mineral said to come from trees that have been touched by the fiery breath of dragons*

*Rarity names corrected 2026-08-20: these two rows read "Exotic", which is the retired name for rarity
index 4. The ladder is Common / Rare / Epic / Legendary / Mythic — see [[Loot]], where the same stale
name was found on a curve row and cost every Mythic drop in the game.*

## Foraging

**Now actually works (2026-08-17).** See "Foraging is live" below for what is real versus what is still design.

Foraging doesn't require a tool, a button can be "held" to forage. 

Shrubs can be foraged instantly by using a sickle.
1. Mugwort
2. Foxglove
3. Dandelion
4. Heather
5. Hawthorn Berries
6. Yarrow
7. Yellowrocket 

Mushrooms (1-3) Rare - Edible

Coal: Uncommon - "Fossil fuel, essential for blacksmithing and heating."

---

## Harvest Commons & Node Tiers — IMPLEMENTED (2026-08-16)

Gathering is no longer a bottomless faucet. Two systems now run at the node-destruction chokepoint
(`UMythicResourceManagerComponent::AddToDestroyedResources`):

### Node tiers (`UMythicResourceISM::ResourceTier`)
A per-node richness index, authored on the ResourceISM.
- **Yield** scales with tier — a richer node drops proportionally more (the node's `OnKillRewards` is granted
  `TierYieldMultiplier(Tier)` times).
- **Respawn** scales with tier — a richer node regrows *slower*.
- `ResourceTier = 0` is the neutral default: yield ×1, respawn = `DefaultRespawnDelay`. Unauthored nodes behave
  exactly as before.

### Harvest pressure (tragedy of the commons) — TUNED AND ON (2026-08-17)

Every completed harvest pushes **+1 pressure** onto its cell. Cells are **128 m** squares. Pressure decays at
**0.005/second** (0.3 per minute), so a cell's pressure is roughly "how many nodes were taken from this patch
recently".

Because the push is 1 per node and decay is slow, the numbers read directly as node counts:

| Pressure | Yield | Respawn (base 300s) | Ancient/rich node | Respawn gate |
|---|---|---|---|---|
| 0 | 100% | 300s | 600s | — |
| 5 | 90% | 405s | 810s | — |
| 10 | 80% | 510s | 1020s | — |
| 20 | 60% | 720s | 1440s | — |
| 30 | 40% | 930s | 1860s | — |
| 40 | 35% (floor) | 1140s | 2280s | — |
| 50 | 35% (floor) | 1200s (4× cap) | 2400s | **GATED** |

Recovery: a cell at pressure 20 is back to 10 in about 33 minutes and to 0 in about 67. You do not wait for full
recovery — you move one cell over.

**Why this matters in co-op.** The pressure is on the *cell*, not the player, so it is shared. Four players
grinding the same grove hit the gate four times faster than one. Spreading out is simply more profitable, and that
falls out of the maths rather than a rule telling anyone to do it.

It also compounds with node tiers: tier-2 regrow is already doubled *before* pressure multiplies it, so a stripped
ancient grove is the slowest thing in the world to come back — up to 40 minutes per tree.

Master switch: `bHarvestPressureEnabled`.

### What actually reads pressure, and what does not

The subsystem exposes four read helpers. When the weights were first tuned, only **one** of them was called by any
gameplay code — the rest were written, tested, and never hooked up. Current state:

| Helper | Effect | Wired? |
|---|---|---|
| `ScaledHarvestRespawnDelay` | over-farmed cells regrow slower | **yes** — always was |
| `IsHarvestRespawnGated` | ruined cells stop regrowing | **yes** — wired 2026-08-17 |
| `QueryHarvestYieldMultiplier` | over-farmed cells yield less | **yes** — wired 2026-08-17 |
| `DepleteHarvestQuality` | over-farmed cells yield shabbier goods | **no** — see below |

**Yield depletion only removes bonus yield.** Yield is an integer count of repeat reward grants with a floor of 1,
so a plain tier-0 node always drops its base reward no matter how hard the cell has been farmed. What depletion
removes is the *extra* grants a rich node gives. In practice: hammer a cell and its rich nodes stop paying rich.
That matches the config's own no-zero-yield law (`MinYieldMultiplier`), so it is a deliberate limit, not a bug.

**Quality depletion has no consumer.** `PressurePerQualityTierDrop` is set to **0** on purpose.
`DepleteHarvestQuality` works, but nothing can call it: the gathering reward path (`FRewardsToGive::Give`) has no
quality parameter at all. `EMythicYieldQuality` is used by farming, cooking, husbandry and skinning — never by
resource nodes. Wiring it means teaching the reward pipeline to carry a quality tier. Until then the weight stays
0 rather than pretending to do something.

### Gathering proficiency XP
Requires **no code** — it is pure data. A node earns Mining / Woodcutting / Harvesting XP when:
1. the ResourceISM carries a `ResourceType` tag (e.g. `Destructible.Ore.Iron`),
2. `FGatheringProficiencyConfig::ResourceToProficiency` maps that tag → a `UProficiencyDefinition`, and
3. the node's `OnKillRewards.XPReward` points its `ProficiencyDef` at the same track.

Proficiency level already feeds back into gathering: bonus damage per level (faster nodes) and a per-level chance
to double the yield roll.

### Tool gating — LIVE (2026-08-17)

The gate runs now. `GetEquippedToolProbe(PlayerController)` unions the type-probe of every item in your **equipped**
slots, and `FMythicGatherRules::CanGather` checks it against the node's `RequiredToolTag`. Wrong tool or no tool
means no damage and no yield.

Backpack items are ignored on purpose. You have to actually be holding it.

**Only the rich nodes are gated:**

| Node | Needs |
|---|---|
| Common pine / common rock | nothing |
| Ancient tree (tier 2) | Iron Axe |
| Rich vein (tier 2) | Iron Pickaxe |
| Shrubs | nothing |

Gating the common nodes too would deadlock a new save — you would need Wood and Metal Ore to craft the very tools
required to get Wood and Metal Ore. So a tool is an **upgrade that opens the valuable nodes**, not a key that
blocks the game. Hand-gather the common stuff, smelt it, forge a tool, then the double-yield nodes open up.

Shrubs stay free because foraging is meant to need no tool. A sickle should only make it faster.

The old table above ("trees need axes, stone nodes need sickles") is still design, not behaviour — the common nodes
it describes are ungated.

---

## Actual state of the resource nodes (updated 2026-08-17)

Every resource node type, and what it feeds:

| Component | Tag | Tier | Hits | XP track |
|---|---|---|---|---|
| `ISMC_Trees` | `Destructible.Tree` | 0 | 2–9 | Woodcutting |
| `ISMC_Trees_Ancient` | `Destructible.Tree` | 2 | 4–16 | Woodcutting |
| `ISMC_Rocks` | `Destructible.Rock` | 0 | 3–14 | Mining |
| `ISMC_Rocks_Rich` | `Destructible.Rock` | 2 | 5–22 | Mining |
| `ISMC_Shrubs` | `Destructible.Shrub` | 0 | 1–3 | Harvesting |

The rock tag is fixed. `Destructible.Rock`, `Destructible.Ore` and `Destructible.Shrub` are registered now, rocks
carry `Destructible.Rock`, and `ResourceToProficiency` was rebuilt in the same pass. That map is an **exact** match,
not hierarchical, so a retag without a matching map edit silently switches gathering bonuses off. Keep them together.

~~Still open: `RequiredToolTag` is `None` everywhere and the gate is not wired in C++, so anything still gathers
anything.~~ **Corrected — this was already false when it was written.** The gate *is* wired:
`UMythicResourceManagerComponent::AddToDestroyedResources` calls
`FMythicGatherRules::CanGather(GetEquippedToolProbe(PlayerController), ResourceISM->RequiredToolTag)` and returns
early on a fail. And `RequiredToolTag` is not `None` everywhere — it is authored on `ISMC_Trees_Ancient` and
`ISMC_Rocks_Rich`. It is `None` on the tier-0 nodes **on purpose**, because an empty tag always passes; see "Tool
gating — LIVE" above for why the common nodes are deliberately ungated.

---

## Node health now tracks node size — FIXED (2026-08-17)

`CalculateHealthFromTransform` computes `clamp(round(ZScale × HealthPerZUnit), MinHealth, MaxHealth)`. **ZValue is
the transform's Z scale, not the mesh height.**

The old config was `HealthPerZUnit 6, MaxHealth 6`. Trees spawned at scale 0.5–1.0, so health ran 3–6 and the cap sat
exactly on the top of the range. It looked fine only because the two numbers happened to line up. Any widening of the
spawn scale would have flattened everything above scale 1.0 to the same 6 hits.

Caps now sit at `max spawn scale × HealthPerZUnit`, so size means something across the whole range:

| Node | Spawn scale | Hits to fell |
|---|---|---|
| Pine | 0.35 → 1.55 | 2 → 9 |
| Rock | 0.55 → 2.40 | 3 → 14 |
| Ancient tree | 0.35 → 1.55 | 4 → 16 |
| Rich vein | 0.55 → 2.40 | 5 → 22 |

**If you change a spawner's scale range, change the matching `MaxHealth` too.** They are coupled, and nothing in
code warns you when they drift apart.

---

## Rich nodes — IMPLEMENTED (2026-08-17)

`ResourceTier` was dead data on every node. It is now live, and richness is **something you can see**.

Rather than hiding tier behind an invisible flag, the *rarer mesh is the richer node*. You spot a different-looking
tree across the valley and decide whether the detour is worth it. That decision is the point.

| Variant | Mesh | Share of spawns | Tier | Yield | Regrow |
|---|---|---|---|---|---|
| `ISMC_Trees` | `SM_Pine` | 85.7% | 0 | ×1 | ×1 |
| `ISMC_Trees_Ancient` | `SMMYTH_tree2` | 14.3% | 2 | ×2 | ×2 |
| `ISMC_Rocks` | `MYTH_rock1`–`rock5` | 96.2% | 0 | ×1 | ×1 |
| `ISMC_Rocks_Rich` | `MYTH_rock6` | 3.8% | 2 | ×2 | ×2 |

Rich nodes are also **tougher** (higher `HealthPerZUnit`), so double yield costs real time at the node instead of
being free value. A big ancient tree is a 16-hit commitment.

This composes with harvest pressure: a party that strips every ancient tree in one valley makes that valley's rich
nodes both scarcer and slower to return, because tier-2 regrow is already doubled before pressure multiplies it.
Spreading out stays the profitable play.

**Caveat:** the variants are read purely by mesh. Confirm in-engine that `SMMYTH_tree2` and `MYTH_rock6` are
distinguishable at gameplay distance — if they are not, the whole "see it and choose" idea collapses and the rich
variants need a tint or a distinct mesh.

**PCG must be regenerated** for any of this to appear in an existing level.

---

## Foraging is live — IMPLEMENTED (2026-08-17)

Before this, **nothing in the world was foragable**. The Harvesting proficiency existed as a track but had no way
to earn a single point of XP, because no resource node granted it and no XP reward asset pointed at it.

The plants were already there and already set up as destructibles — every foliage spawner in
`PCG_RedShrubSpawner` carried `collisionEnabled: QueryAndPhysics`, the `Destructible` collision profile and the
`ECC_Destructible` object type, exactly like trees. Whoever placed them meant them to be harvestable. The only
missing piece was the component class: the spawners used a plain `InstancedStaticMeshComponent`, so the engine's
`Cast<UMythicResourceISM>` failed and every hit did nothing.

**That means this cost no extra performance.** The collision was already being paid for. Pointing the spawners at
a resource component made the existing collision do something instead of nothing.

What was added:

- The `Destructible.Shrub`, `Destructible.Rock` and `Destructible.Ore` tags.
- `XPRwd_Harvesting`, so the Harvesting track finally has an XP source.
- `ISMC_Shrubs` — 1–3 hits, tier 0, grants Harvesting XP. Foraging is meant to be quick.
- All **29** plant meshes across **5 species** repointed to it.

The five species, all foragable:

| Species | Variants |
|---|---|
| Red shrub | 1 |
| Bigleaf Hydrangea | 8 |
| Periwinkle | 5 |
| Lilyturf | 7 |
| Field Poppy | 8 |

These are real plants with real herbal uses, which is a good base for Alchemy later. The named herbs in the
foraging list above (mugwort, foxglove, yarrow, and so on) are **still design** — they have no meshes and no item
definitions. What exists now is the mechanism plus five species, not the final plant list.

### The dialog that could lock the editor — FIXED

`UMythicResourceISM::BeginPlay` opened a **blocking modal dialog** when `ResourceType` was unset. That is a modal
raised from gameplay code, once per component, with no rate limit. PCG creates one resource component per mesh
entry per partition cell, so a single misconfigured component class would have thrown a storm of dialogs on PIE and
frozen the editor — and it would look exactly like a crash or a hang, with no useful log.

Replaced with the error log that was already sitting right above it. Nothing is lost; the message still shows in
the Output Log and Message Log.

## Related

[[Proficiencies]] · [[Regions]] · [[Item]]
