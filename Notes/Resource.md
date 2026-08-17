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
Initially only the mesh from the DataAsset is loaded in the world, via a LootManager. When the player is within range, the mesh is swapped with the [Resource](Notes/Resource.md) BP. The Resource BP handles all interactions with the player.

## Mining
The player can gather resources from many different sources, and each source will require a tool, and will yield different results.

The following are the sources and the tools required to gather resources from them:
1.  **Trees** (Axes - 3-6 hits) - Max Items: 1-3
	- **Wood (10 per hit, 100% chance) - Common**
	- Amber(3 per hit, 5% chance) - Rare

2.  **Stone Nodes** (Sickles - 4-8 hits) - Max Items: 1-3
	- **Stone (4 per hit, 100% chance) Common** 
	- Metal ore (2 per hit, 70% chance) Common
	- Obsidian ore (1 per hit, 2% chance) Rare
	- Voidstone (1 per hit, 0.1% chance) Exotic - *Said to be infused with the chaotic energy of the Void*
	- Dragonstone(1 per hit, 0.1% chance) Exotic - *A mineral said to come from trees that have been touched by the fiery breath of dragons*

## Foraging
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

### Harvest pressure (tragedy of the commons)
Every harvest registers with `UMythicRegionalPressureSubsystem`. Hammering one grove or vein repeatedly:
- **drops its yield** for everyone in that cell,
- **lengthens its regrowth**, and
- can **gate respawn entirely** while the cell is exhausted.

Fallow cells recover over time. This is a co-op tension by design — a party that strip-mines one spot makes it
worse for the whole party, so spreading out is the profitable play. Inert until depletion weights are configured
(master switch: `bHarvestPressureEnabled`).

### Gathering proficiency XP
Requires **no code** — it is pure data. A node earns Mining / Woodcutting / Harvesting XP when:
1. the ResourceISM carries a `ResourceType` tag (e.g. `Destructible.Ore.Iron`),
2. `FGatheringProficiencyConfig::ResourceToProficiency` maps that tag → a `UProficiencyDefinition`, and
3. the node's `OnKillRewards.XPReward` points its `ProficiencyDef` at the same track.

Proficiency level already feeds back into gathering: bonus damage per level (faster nodes) and a per-level chance
to double the yield roll.

### Tool gating
`UMythicResourceISM::RequiredToolTag` exists and is honored by `FMythicGatherRules::CanGather`. An empty tag means
"anything gathers it" (today's behaviour). See [[Proficiencies]].
