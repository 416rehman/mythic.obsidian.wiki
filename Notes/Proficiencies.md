Proficiency rewards usually include base attribute increases/decreases, passives, and crafting unlocks. If the player already has the crafting unlock, give them XP instead in the same proficiency track.

## Proficiencies are the skill system

There is no separate skill system and no skill points. **Proficiency tracks are the skill
tracks**, and their milestones are how you unlock capability.

You get better at a thing by doing it. The track then hands you something for it:

- attribute growth (each track raises themed attributes as it levels),
- capability unlocks — a [[Rune]] slot, an [[Ability]] slot, more backpack
  space, camping, fast travel,
- recipes,
- and titles.

**Reality check, 2026-08-20.** Only the first of those four is buildable today. `FMilestone::Rewards` is a
`TArray<URewardBase*>`, and exactly seven `URewardBase` subclasses exist: `UAttributeReward`, `UAbilityReward`,
`UItemReward`, `ULootReward`, `UXPReward`, `URenownReward`, `UParagonXpReward`. **There is no reward class that
grants a slot, a recipe or a title**, so "milestone grants a rune slot / an ability slot / fast travel" is
design, not wiring. [[Unlocks]] says the same thing from the other side: milestones emit no tags, so they cannot
drive an unlock rule either. Rune slot 2-4 and the second ability slot are granted today by tag-unlock rules
(`DA_Unlock_RuneSlot2/3/4`, `DA_Unlock_SkillSlot2`), not by any milestone.

Nothing here is bought with a currency and nothing is gated on player [[Level|level]]. Level is
a derived readout of these tracks, so gating on it would be circular.

### Open question: which tracks exist

The code has **12** tracks: Combat, Mining, Woodcutting, Harvesting, Hunting, Fishing, Farming,
Cooking, Alchemy, Crafting, Construction, Trading.

The design drawings also name **Exploration**, **Craftsman**, **Travel** and **Backpack**.
Craftsman is Crafting under another name. Backpack is not an activity — it is a reward, so
backpack size should be a milestone on a carrying-related track rather than a track of its own.

**Recommendation:** add **Exploration** and **Travel** as real tracks. Both are things players
actually do for hours, and both have obvious milestone rewards (discovery radius, fast travel,
camping, mount handling). That needs two new attribute pairs in C++.

---

## Implementation status (2026-08-17)

12 proficiency attributes exist in code. Until now only 3 had definition assets, and only
Combat was attached to the player, so 11 tracks earned nothing.

Now:

- **All 12 tracks have a definition asset** in `/Game/Mythic/Proficiencies/`.
- **All 12 are attached** to the proficiency component on `BP_PCMythic`.
- `ConstructionProficiency` is bound in project settings, so homestead build and repair XP
  now goes somewhere instead of warning once and dropping.

What is **not** done: the per-level reward tables below are still design only. The nine new
assets each carry 2 placeholder attribute goals and 3 milestone names, which is the minimum
the track generator needs to build a 30-level track. The actual rewards in the tables below
have not been authored as milestone reward assets yet. Woodcutting and Mining keep their
original authored goals — those two were not overwritten.

### Which tracks can actually earn XP (audited 2026-08-18)

Ten of the twelve have a working XP source, verified link by link:

| Track | Earns from |
|---|---|
| Mining, Woodcutting, Harvesting | resource nodes — `ResourceType` tag + the config map + the node's `OnKillRewards.XPReward` |
| Combat | kills |
| Crafting | all 8 conversion recipes |
| Trading | vendor transactions |
| Farming | farm plots |
| Fishing | the fishing ability |
| Construction | homestead build and repair |
| Hunting | reading tracks, skinning |

**Cooking and Alchemy earn nothing.** No code path grants them XP, and every conversion recipe credits
`Crafting_Proficiency`. Both sit at level 1 forever while still appearing on the stat sheet. They need
cooked-food and potion items plus recipes that credit those tracks — content, not wiring.

A note on the milestones above: a milestone with no authored rewards is **not** dead. `GenerateTrack`
adds an attribute reward at every level from `AttributeGoals` regardless, so the track still progresses;
the milestone simply carries no extra payload beyond its name.

Also fixed: Woodcutting and Mining both had their display `Name` set to "Combat", a
copy-paste error. Both now read correctly.

Known bug fixed at the same time: creating a proficiency asset and editing any field used to
crash the editor outright. `GetProgressionBreakdown()` indexed an empty track array from
`PostEditChangeProperty`. It now reports which field is missing instead.

### Gathering proficiencies now actually pay off (2026-08-17)

Levelling Woodcutting or Mining used to do **nothing**. The C++ feedback loop was written and the
tuning numbers were set, but `ResourceToProficiency` — the map that says which resource feeds which
track — was **empty**, so `GetGathererProficiencyLevel` returned 0 for every node and both bonuses
multiplied by zero.

The map is authored now, on the `ResourceManagerComponent` of `BP_MythicGameState`:

| Resource tag | Track |
|---|---|
| `Destructible.Tree` | Woodcutting |
| `Destructible` (what rocks currently carry) | Mining |

Two bonuses are now live, both scaling with the matching track's level:

- **+2% gather damage per level** — you fell nodes faster.
- **+1% chance per level to double the yield** — you get more per node.

**The damage bonus is chunky, not smooth.** Damage is an integer hit count:
`Max(1, Round(Damage × (1 + 0.02 × Level)))`. With a 1-damage swing you stay at 1 until level 25,
where the multiplier crosses 1.5 and rounds to 2 — chopping speed doubles in a single step, then
holds until level 75. It works, but it lands as one big jump rather than steady progress. Worth
retuning if the jump reads badly in play.

Note this is a **separate mechanism** from the per-level reward tables below. Those tables are
still design only. This is a flat scaling curve that applies at every level regardless.

Balancing Sheet:
https://colab.research.google.com/drive/1S74LiSu0WynVFB2enNAu7hyjKpi5SY82#scrollTo=bmVIFhux0cnS&line=2&uniqifier=1

## Woodcutting (Destroying Trees)

| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased wood yield per tree                                                                                   |
| 2     | 5% faster chopping speed                                                                                           |
| 3     | 5% chance to yield an extra log per tree                                                                            |
| 4     | Unlock: Basic wooden tool upgrade blueprint                                                                         |
| 5     | 10% increased wood yield                                                                                           |
| 6     | 10% faster chopping speed                                                                                          |
| 7     | 5% chance for an extra log drop                                                                                    |
| 8     | 5% chance to harvest prime timber (+25% yield)                                                                     |
| 9     | Unlock: 5% chance to instantly fell a small tree                                                                   |
| 10    | 15% increased wood yield                                                                                           |
| 11    | 15% faster chopping speed                                                                                          |
| 12    | 5% chance for an extra log drop                                                                                    |
| 13    | Unlock: Skin a tree for bonus quality lumber                                                                       |
| 14    | 20% increased wood yield                                                                                           |
| 15    | 20% faster chopping speed                                                                                          |
| 16    | 5% chance for an extra log drop                                                                                    |
| 17    | 5% chance that damaged trees yield bonus rare wood                                                                 |
| 18    | 5% chance to occasionally gather superior timber                                                                   |
| 19    | 25% increased wood yield                                                                                           |
| 20    | 25% faster chopping speed                                                                                          |
| 21    | 5% chance for an extra log drop                                                                                    |
| 22    | Unlock: Blueprint for reinforced wood planks                                                                       |
| 23    | 30% increased wood yield                                                                                           |
| 24    | 30% faster chopping speed                                                                                          |
| 25    | 5% chance for an extra log drop                                                                                    |
| 26    | 5% chance for double prime timber yield                                                                            |
| 27    | Unlock: 10% chance to recover stamina when chopping                                                                 |
| 28    | 35% increased wood yield                                                                                           |
| 29    | 35% faster chopping speed                                                                                          |
| 30    | Master Woodcutter: 15% chance per chop to fell an entire cluster and yield double wood                               |

## Mining (Destroying Ores)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased ore yield per deposit                                                                                 |
| 2     | 5% faster mining speed                                                                                             |
| 3     | 5% chance to get an extra ore shard                                                                                 |
| 4     | Unlock: Basic smelting technique blueprint                                                                          |
| 5     | 10% increased ore yield                                                                                            |
| 6     | 10% faster mining speed                                                                                            |
| 7     | 5% chance to yield bonus ore fragments                                                                              |
| 8     | 5% chance to mine “rich ore” (+25% value)                                                                            |
| 9     | Unlock: 5% chance to break a small vein instantly                                                                   |
| 10    | 15% increased ore yield                                                                                            |
| 11    | 15% faster mining speed                                                                                            |
| 12    | 5% chance for an extra ore shard                                                                                   |
| 13    | Unlock: Blueprint for reinforced ore processing                                                                     |
| 14    | 20% increased ore yield                                                                                            |
| 15    | 20% faster mining speed                                                                                            |
| 16    | 5% chance for bonus ore fragments                                                                                  |
| 17    | 5% chance to mine “rich ore” (+50% value)                                                                            |
| 18    | Unlock: 5% chance for mined ore to refine extra material                                                             |
| 19    | 25% increased ore yield                                                                                            |
| 20    | 25% faster mining speed                                                                                            |
| 21    | 5% chance for an extra ore shard                                                                                   |
| 22    | Unlock: Blueprint for advanced ore extraction                                                                       |
| 23    | 30% increased ore yield                                                                                            |
| 24    | 30% faster mining speed                                                                                            |
| 25    | 5% chance for bonus ore fragments                                                                                  |
| 26    | 5% chance for double “rich ore” yield                                                                                |
| 27    | Unlock: 10% chance to recover energy while mining                                                                    |
| 28    | 35% increased ore yield                                                                                            |
| 29    | 35% faster mining speed                                                                                            |
| 30    | Master Miner: 15% chance to uncover a hidden vein yielding double ore                                                |

## Construction (Base Building)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% faster structure placement                                                                                      |
| 2     | 5% reduction in material cost (basic components)                                                                   |
| 3     | Unlock: Blueprint for a simple reinforced wall                                                                      |
| 4     | Increase structure durability by 5%                                                                                 |
| 5     | 10% faster placement                                                                                               |
| 6     | 10% reduction in material cost                                                                                     |
| 7     | Unlock: Blueprint for basic roof truss design                                                                        |
| 8     | Increase structure durability by 10%                                                                               |
| 9     | Unlock: 5% chance to instantly place a foundation on flat ground                                                     |
| 10    | 15% faster placement                                                                                               |
| 11    | 15% reduction in material cost                                                                                     |
| 12    | Increase durability by 15%                                                                                           |
| 13    | Unlock: Blueprint for improved door/window design                                                                    |
| 14    | 20% faster placement                                                                                               |
| 15    | 20% reduction in material cost                                                                                     |
| 16    | Increase durability by 20%                                                                                           |
| 17    | Unlock: 5% chance to auto-align structure on uneven terrain                                                          |
| 18    | Unlock: Blueprint for advanced wall design                                                                           |
| 19    | 25% faster placement                                                                                               |
| 20    | 25% reduction in material cost                                                                                     |
| 21    | Increase durability by 25%                                                                                           |
| 22    | Unlock: Blueprint for a reinforced roof (storm resistant)                                                            |
| 23    | 30% faster placement                                                                                               |
| 24    | 30% reduction in material cost                                                                                     |
| 25    | Increase durability by 30%                                                                                           |
| 26    | Unlock: 5% chance to auto-repair minor flaws during building                                                         |
| 27    | Unlock: Blueprint for master-level architectural design                                                              |
| 28    | 35% faster placement                                                                                               |
| 29    | 35% reduction in material cost                                                                                     |
| 30    | Master Builder: Structures gain 50% extra durability and 15% faster placement speed permanently                      |

## Trading (Selling and Buying)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 2% better prices when buying                                                                                       |
| 2     | 2% better prices when selling                                                                                      |
| 3     | Unlock: See slight local price trends                                                                              |
| 4     | Increase barter bonus: +2% extra coins on sales                                                                    |
| 5     | 2% better prices when buying                                                                                       |
| 6     | 2% better prices when selling                                                                                      |
| 7     | Unlock: Gain +5% merchant trust                                                                                    |
| 8     | Increase barter bonus: +4% extra coins on sales                                                                    |
| 9     | Unlock: 2% chance to find hidden discount vendors                                                                  |
| 10    | 2% better prices when buying                                                                                       |
| 11    | 2% better prices when selling                                                                                      |
| 12    | Unlock: See moderate price trends locally                                                                          |
| 13    | Increase barter bonus: +4% extra coins on sales                                                                    |
| 14    | 2% better prices when buying                                                                                       |
| 15    | 2% better prices when selling                                                                                      |
| 16    | Unlock: Gain +10% merchant trust                                                                                   |
| 17    | Increase barter bonus: +6% extra coins on sales                                                                    |
| 18    | Unlock: 3% chance to secure exclusive deals                                                                        |
| 19    | 2% better prices when buying                                                                                       |
| 20    | 2% better prices when selling                                                                                      |
| 21    | Unlock: See detailed price trends                                                                                  |
| 22    | Increase barter bonus: +6% extra coins on sales                                                                    |
| 23    | 2% better prices when buying                                                                                       |
| 24    | 2% better prices when selling                                                                                      |
| 25    | Unlock: Gain +15% merchant trust                                                                                   |
| 26    | Increase barter bonus: +8% extra coins on sales                                                                    |
| 27    | Unlock: 5% chance to trigger a market surge for bonus coins                                                        |
| 28    | 2% better prices when buying                                                                                       |
| 29    | 2% better prices when selling                                                                                      |
| 30    | Master Trader: Always get best market price (5% discount buying, 5% premium selling)                                 |

## Hunting (Killing Animals and Skinning Them)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased meat yield per animal                                                                                 |
| 2     | 5% faster animal tracking                                                                                          |
| 3     | 5% chance to get an extra hide                                                                                     |
| 4     | Unlock: When skinning, 5% chance to preserve extra material                                                         |
| 5     | 10% increased meat yield                                                                                           |
| 6     | 10% faster tracking                                                                                                 |
| 7     | 5% chance to get an extra hide                                                                                     |
| 8     | Unlock: 5% chance for a critical hit during hunts                                                                  |
| 9     | Unlock: When skinning, 10% chance for bonus leather quality                                                         |
| 10    | 15% increased meat yield                                                                                           |
| 11    | 15% faster tracking                                                                                                 |
| 12    | 5% chance to get an extra hide                                                                                     |
| 13    | Unlock: When skinning, 10% chance for a rare pelt                                                                    |
| 14    | 10% increased meat yield                                                                                           |
| 15    | 10% faster tracking                                                                                                 |
| 16    | 5% chance to get an extra hide                                                                                     |
| 17    | Unlock: 10% chance to stun prey for easier skinning                                                                 |
| 18    | Unlock: When skinning, 15% chance for superior leather                                                              |
| 19    | 15% increased meat yield                                                                                           |
| 20    | 15% faster tracking                                                                                                 |
| 21    | 5% chance to get an extra hide                                                                                     |
| 22    | Unlock: When skinning, 20% chance for bonus exotic pelt                                                              |
| 23    | 10% increased meat yield                                                                                           |
| 24    | 10% faster tracking                                                                                                 |
| 25    | 5% chance to get an extra hide                                                                                     |
| 26    | Unlock: 10% chance to avoid injury during the kill                                                                  |
| 27    | Unlock: When skinning, 15% chance for superior hide                                                                  |
| 28    | 15% increased meat yield                                                                                           |
| 29    | 15% faster tracking                                                                                                 |
| 30    | Master Hunter: Every kill has 10% chance to yield double meat and hides plus a bonus rare pelt                        |

## Fishing (Catching Fish)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased fish yield per catch                                                                                  |
| 2     | 5% faster hook setting                                                                                             |
| 3     | 5% chance to catch an extra small fish                                                                             |
| 4     | Unlock: 5% chance to snag a rare fish                                                                                |
| 5     | 10% increased fish yield                                                                                           |
| 6     | 5% faster hook setting                                                                                             |
| 7     | 5% chance to catch an extra fish                                                                                   |
| 8     | Unlock: 5% chance for a high-quality catch (+25% value)                                                            |
| 9     | Unlock: Improved bait use: 5% chance to double catch size                                                          |
| 10    | 15% increased fish yield                                                                                           |
| 11    | 5% faster hook setting                                                                                             |
| 12    | 5% chance to catch an extra fish                                                                                   |
| 13    | Unlock: 10% chance for a rare, superior quality catch                                                               |
| 14    | 10% increased fish yield                                                                                           |
| 15    | 5% faster hook setting                                                                                             |
| 16    | 5% chance to catch an extra fish                                                                                   |
| 17    | Unlock: 10% chance for a catch with bonus rare scales                                                               |
| 18    | Unlock: Improved bait mastery: occasional 25% larger catch                                                          |
| 19    | 15% increased fish yield                                                                                           |
| 20    | 5% faster hook setting                                                                                             |
| 21    | 5% chance to catch an extra fish                                                                                   |
| 22    | Unlock: 10% chance to net a cluster of fish                                                                          |
| 23    | 10% increased fish yield                                                                                           |
| 24    | 5% faster hook setting                                                                                             |
| 25    | 5% chance to catch an extra fish                                                                                   |
| 26    | Unlock: 10% chance for a higher quality extra fish                                                                  |
| 27    | Unlock: 5% chance to recover extra quality with each cast                                                           |
| 28    | 20% increased fish yield                                                                                           |
| 29    | 5% faster hook setting                                                                                             |
| 30    | Master Angler: Each cast has 10% chance to yield double catch plus a bonus rare fish                                  |

##  Farming (Planting, Watering)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% faster planting speed                                                                                           |
| 2     | 5% increased crop growth rate                                                                                      |
| 3     | Unlock: 5% chance for seeds to yield an extra sprout                                                                |
| 4     | Unlock: When watering, 5% chance to boost soil fertility (+10% growth)                                               |
| 5     | 10% faster planting speed                                                                                          |
| 6     | 10% increased crop growth rate                                                                                     |
| 7     | Unlock: 5% chance for seeds to yield an extra sprout                                                                |
| 8     | Unlock: When watering, 10% chance to boost soil fertility (+15% growth)                                              |
| 9     | Unlock: Blueprint for a basic irrigation system                                                                     |
| 10    | 15% faster planting speed                                                                                          |
| 11    | 15% increased crop growth rate                                                                                     |
| 12    | Unlock: 10% chance for seeds to yield an extra sprout                                                               |
| 13    | Unlock: When watering, 10% chance to naturally fertilize (+20% growth)                                                |
| 14    | 20% faster planting speed                                                                                          |
| 15    | 20% increased crop growth rate                                                                                     |
| 16    | Unlock: 10% chance for seeds to yield an extra sprout                                                               |
| 17    | Unlock: 10% chance that watering boosts crop quality (increased market value)                                         |
| 18    | Unlock: Blueprint for advanced irrigation system                                                                    |
| 19    | 25% faster planting speed                                                                                          |
| 20    | 25% increased crop growth rate                                                                                     |
| 21    | Unlock: 10% chance for seeds to yield an extra sprout                                                               |
| 22    | Unlock: When watering, 15% chance to dramatically boost growth for the season                                         |
| 23    | 30% faster planting speed                                                                                          |
| 24    | 30% increased crop growth rate                                                                                     |
| 25    | Unlock: 10% chance for seeds to yield an extra sprout                                                               |
| 26    | Unlock: 10% chance for a well-watered crop to yield bonus produce                                                    |
| 27    | Unlock: Blueprint for master-level farming layout                                                                   |
| 28    | 35% faster planting speed                                                                                          |
| 29    | 35% increased crop growth rate                                                                                     |
| 30    | Master Farmer: Every planting has a 15% chance to yield bonus produce and permanently boost future crop quality       |

## Harvesting (Gathering Crops, Shrubs, Plants, etc.)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased resource yield per harvest                                                                            |
| 2     | 5% faster gathering speed                                                                                           |
| 3     | 5% chance to harvest an extra unit                                                                                  |
| 4     | Unlock: 5% chance to find rare wild produce during harvest                                                          |
| 5     | 10% increased yield per harvest                                                                                    |
| 6     | 10% faster gathering speed                                                                                          |
| 7     | 5% chance to harvest an extra unit                                                                                  |
| 8     | Unlock: 5% chance to yield bonus quality produce                                                                     |
| 9     | Unlock: 5% chance to instantly gather nearby low‐value resources                                                     |
| 10    | 15% increased yield per harvest                                                                                    |
| 11    | 15% faster gathering speed                                                                                          |
| 12    | 5% chance to harvest an extra unit                                                                                  |
| 13    | Unlock: 10% chance for bonus yield from wild plants                                                                  |
| 14    | 10% increased yield per harvest                                                                                    |
| 15    | 10% faster gathering speed                                                                                          |
| 16    | 5% chance to harvest an extra unit                                                                                  |
| 17    | Unlock: 10% chance to gain extra coins from high‐quality resources                                                   |
| 18    | Unlock: 10% chance to auto‐gather clustered items                                                                    |
| 19    | 15% increased yield per harvest                                                                                    |
| 20    | 15% faster gathering speed                                                                                          |
| 21    | 5% chance to harvest an extra unit                                                                                  |
| 22    | Unlock: 10% chance for bonus yield from rare plants                                                                  |
| 23    | 20% increased yield per harvest                                                                                    |
| 24    | 20% faster gathering speed                                                                                          |
| 25    | 5% chance to harvest an extra unit                                                                                  |
| 26    | Unlock: 10% chance to trigger a chain harvest on nearby resources                                                    |
| 27    | Unlock: 10% chance to auto‐gather small nearby items                                                                 |
| 28    | 25% increased yield per harvest                                                                                    |
| 29    | 25% faster gathering speed                                                                                          |
| 30    | Master Harvester: Each harvest has a 10% chance to yield double resources plus bonus rare items                      |

## Combat (Killing Hostiles)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 2% increased damage against hostiles                                                                               |
| 2     | 2% increased attack speed                                                                                          |
| 3     | 2% chance to deflect a small portion of damage back                                                                |
| 4     | Unlock: 2% chance per hit to stun the enemy briefly                                                                |
| 5     | 4% increased damage against hostiles                                                                               |
| 6     | 2% increased attack speed                                                                                          |
| 7     | 2% chance to deflect incoming damage                                                                               |
| 8     | Unlock: 2% chance that a kill grants a brief damage boost                                                           |
| 9     | Unlock: 2% chance to auto-counterattack when hit                                                                   |
| 10    | 6% increased damage against hostiles                                                                               |
| 11    | 2% increased attack speed                                                                                          |
| 12    | 2% chance to deflect incoming damage                                                                               |
| 13    | Unlock: 3% chance per hit to inflict bleeding on the enemy                                                          |
| 14    | 4% increased damage against hostiles                                                                               |
| 15    | 2% increased attack speed                                                                                          |
| 16    | 2% chance to deflect incoming damage                                                                               |
| 17    | Unlock: 3% chance to absorb some damage and convert it to a damage boost                                             |
| 18    | Unlock: 3% chance per hit to restore a small amount of stamina                                                     |
| 19    | 6% increased damage against hostiles                                                                               |
| 20    | 2% increased attack speed                                                                                          |
| 21    | 2% chance to deflect incoming damage                                                                               |
| 22    | Unlock: 4% chance for a critical hit to chain-strike a nearby enemy                                                  |
| 23    | 4% increased damage against hostiles                                                                               |
| 24    | 2% increased attack speed                                                                                          |
| 25    | 2% chance to deflect incoming damage                                                                               |
| 26    | Unlock: 4% chance that taking a hit reflects half damage back                                                      |
| 27    | Unlock: 4% chance that a kill grants a temporary damage boost                                                       |
| 28    | 8% increased damage against hostiles                                                                               |
| 29    | 2% increased attack speed                                                                                          |
| 30    | Master Combatant: Every hit has a 5% chance to deflect damage and counterattack for equal damage; every 10th kill fully restores stamina |

## Crafting (Crafting Items)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased crafting success rate                                                                                 |
| 2     | 5% reduced resource cost for common items                                                                          |
| 3     | Unlock: Blueprint for basic item modification                                                                       |
| 4     | Unlock: 5% chance for a crafted item to gain bonus durability                                                        |
| 5     | 10% increased crafting success rate                                                                                |
| 6     | 5% reduced resource cost for common items                                                                          |
| 7     | Unlock: Blueprint for improved modification design                                                                  |
| 8     | Unlock: 5% chance for crafted items to require 10% fewer resources                                                   |
| 9     | Unlock: 5% chance for crafted items to have bonus quality                                                            |
| 10    | 15% increased crafting success rate                                                                                |
| 11    | 5% reduced resource cost for common items                                                                          |
| 12    | Unlock: Blueprint for advanced modification design                                                                   |
| 13    | Unlock: 5% chance for crafted items to gain +10% durability                                                            |
| 14    | 10% increased crafting success rate                                                                                |
| 15    | 5% reduced resource cost for common items                                                                          |
| 16    | Unlock: Blueprint for expert modification design                                                                     |
| 17    | Unlock: 5% chance for crafted items to incorporate higher-tier materials                                             |
| 18    | Unlock: 5% chance that crafting an item provides a bonus quality upgrade                                             |
| 19    | 15% increased crafting success rate                                                                                |
| 20    | 5% reduced resource cost for common items                                                                          |
| 21    | Unlock: Blueprint for master modification design                                                                     |
| 22    | Unlock: 5% chance for crafted items to gain unique attributes                                                        |
| 23    | 10% increased crafting success rate                                                                                |
| 24    | 5% reduced resource cost for common items                                                                          |
| 25    | Unlock: Blueprint for legendary item crafting (else bonus XP)                                                         |
| 26    | Unlock: 5% chance for crafted items to randomly gain an extra affix                                                    |
| 27    | Unlock: 5% chance to salvage extra resources on disassembly                                                          |
| 28    | 15% increased crafting success rate                                                                                |
| 29    | 5% reduced resource cost for common items                                                                          |
| 30    | Master Craftsman: Crafted items have a 10% chance to exceed quality thresholds and perform superbly                   |

## Alchemy (Crafting Potions)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased potion potency                                                                                        |
| 2     | 5% reduced ingredient cost                                                                                         |
| 3     | Unlock: Formula for a basic potion enhancement                                                                      |
| 4     | Unlock: 5% chance for a brewed potion to have bonus effects                                                          |
| 5     | 10% increased potion potency                                                                                       |
| 6     | 5% reduced ingredient cost                                                                                         |
| 7     | Unlock: Formula for improved potion enhancement                                                                     |
| 8     | Unlock: 5% chance for a potion to require 10% fewer ingredients                                                       |
| 9     | Unlock: 5% chance for a potion to gain extra duration                                                                |
| 10    | 15% increased potion potency                                                                                       |
| 11    | 5% reduced ingredient cost                                                                                         |
| 12    | Unlock: Formula for advanced potion recipes                                                                          |
| 13    | Unlock: 5% chance for a potion to gain a slight healing bonus                                                         |
| 14    | 10% increased potion potency                                                                                       |
| 15    | 5% reduced ingredient cost                                                                                         |
| 16    | Unlock: Formula for expert potion recipes                                                                            |
| 17    | Unlock: 5% chance for a potion to extend its duration by 10%                                                         |
| 18    | Unlock: 5% chance that brewing a potion restores a small amount of Resolve                                              |
| 19    | 15% increased potion potency                                                                                       |
| 20    | 5% reduced ingredient cost                                                                                         |
| 21    | Unlock: Formula for master potion recipes                                                                            |
| 22    | Unlock: 5% chance for a potion to gain an extra burst effect                                                         |
| 23    | 10% increased potion potency                                                                                       |
| 24    | 5% reduced ingredient cost                                                                                         |
| 25    | Unlock: Formula for a legendary potion (else bonus XP)                                                               |
| 26    | Unlock: 5% chance for a potion to gain a critical burst effect                                                        |
| 27    | Unlock: 5% chance to recover extra Resolve when drinking a potion                                                     |
| 28    | 15% increased potion potency                                                                                       |
| 29    | 5% reduced ingredient cost                                                                                         |
| 30    | Master Alchemist: Brewed potions have a 10% chance to grant an additional temporary bonus when consumed                 |

## Cooking (Cooking Food)
| Level | Reward                                                                                                             |
|-------|--------------------------------------------------------------------------------------------------------------------|
| 1     | 5% increased food quality for basic recipes                                                                         |
| 2     | 5% reduced ingredient cost for common meals                                                                         |
| 3     | Unlock: Recipe for a basic dish variation blueprint                                                                   |
| 4     | Unlock: 5% chance for a meal to grant bonus satiation                                                                |
| 5     | 10% increased food quality                                                                                           |
| 6     | 5% reduced ingredient cost for common meals                                                                         |
| 7     | Unlock: Recipe for improved dish variations                                                                           |
| 8     | Unlock: 5% chance for a meal to provide an extra minor buff                                                          |
| 9     | Unlock: 5% chance for a meal to yield residual warmth (reduces cold)                                                   |
| 10    | 15% increased food quality                                                                                           |
| 11    | 5% reduced ingredient cost for common meals                                                                         |
| 12    | Unlock: Recipe for advanced culinary blueprint                                                                         |
| 13    | Unlock: 5% chance for a meal to grant minor health regeneration                                                       |
| 14    | 10% increased food quality                                                                                           |
| 15    | 5% reduced ingredient cost for common meals                                                                         |
| 16    | Unlock: Recipe for expert culinary blueprint                                                                           |
| 17    | Unlock: 5% chance for a meal to boost Resolve regeneration by 10%                                                      |
| 18    | Unlock: 5% chance for a meal to provide a brief stamina boost                                                          |
| 19    | 15% increased food quality                                                                                           |
| 20    | 5% reduced ingredient cost for common meals                                                                         |
| 21    | Unlock: Recipe for a master culinary blueprint                                                                         |
| 22    | Unlock: 5% chance for a meal to grant enhanced buffs lasting 20% longer                                                |
| 23    | 10% increased food quality                                                                                           |
| 24    | 5% reduced ingredient cost for common meals                                                                         |
| 25    | Unlock: Recipe for a legendary dish (else bonus XP)                                                                    |
| 26    | Unlock: 5% chance for a meal to occasionally grant bonus Resolve recovery                                              |
| 27    | Unlock: 5% chance for a meal to also serve as a minor wound restorative                                                  |
| 28    | 15% increased food quality                                                                                           |
| 29    | 5% reduced ingredient cost for common meals                                                                         |
| 30    | Master Chef: Every dish has a 10% chance to create a lingering aura that boosts Resolve regeneration and reduces hunger temporarily |

---

## Full catalogue of milestone rewards

> **Status, corrected 2026-08-20 — read this before the tables.** This catalogue was written against an older
> vocabulary and three of its terms are dead:
>
> - **There are no Perks.** The canonical build systems are Abilities, Runes, Talents, Affixes, Proficiency
>   unlocks, Mythic items and Incantations. The class is still *called* `UMythicPerkComponent` and the verb is
>   still `ServerGrantPerkSlot`, but it is the **rune** component — its own header calls its delegates
>   `OnRuneUnlocked` and the unlock enum comments `GrantPerkSlot` as "one extra RUNE SLOT, not a rune". Every
>   "perk slot" below means a rune slot. The rows are kept as written history and marked.
> - **There are no skill points.** Rows that read "1 SKILL POINT" are marked SUPERSEDED in place; the rule half
>   of each row still stands as design.
> - **There are no gear sets** as a build system. `Source/Mythic/Itemization/Sets/` exists as scaffolding with a
>   single sample, and no set definition asset is authored in `Content/`. Set references below are marked.
>
> **NEEDS REVIEW — the rune-slot arithmetic does not close.** `UMythicPerkComponent` ships `MaxPerkSlots = 4`
> and `StartingPerkSlots = 1`, so four sockets exist in total, one of them free at character creation. The L10
> rows below hand out sockets numbered **#1 to #5**, and the L20 rows hand out more again — each is worded as
> "one of three lifetime grants", yet an L20 row appears on all ten listed tracks. Which of these the design
> keeps is unverified.
>
> **Coverage gap:** the per-track tables cover **10 of the 12 tracks**. Construction and Harvesting have no
> milestone entries here at all.

**60 track milestone rows and 97 capability unlocks are listed below.** Everything here is earned by doing the
activity. There are no skill points and nothing is gated on player level.

### Per-track milestones

**Alchemy**

| Level | Reward | Effect |
|---|---|---|
| Alchemy level 10. Uses one of the 4 lifetime rune slots (`MaxPerkSlots` = 4, `StartingPerkSlots` = 1). | **Alchemy L10 — Feet rune slot + Resistance Elixirs** | Grants RUNE SLOT #5 (Feet socket) and Resistance Elixir recipes: one per status (Burn/Bleed/Poison/Slow/Freeze/Stun), each +0.25 to that Resistance and +0.25 to the matching Buildup resistan |
| Alchemy level 15. | **Alchemy L15 — Distillation (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, and you may distil GEMS into elemental essence and back — converting a Ruby into essence and re-crystallising it as a Sapphire at a 3:1 loss. |
| Alchemy level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Alchemy L20 — rune slot** | Grants one more rune slot. |
| Alchemy level 25. | **Alchemy L25 — Thrown Draughts (rule)** | **SUPERSEDED — there are no skill points.** RULE: any potion can be thrown, applying its full effect to every ally in a 6m radius. |
| Alchemy level 30. One Reaction Draught per in-game day; ingredients require a Fishing L15 oil and a Farming L15 reagent. | **Alchemy L30 — Transmuter (title + Reaction Draught)** | TITLE 'Transmuter'. CAPSTONE: the REACTION DRAUGHT — for 60s every status you apply reaches 100 buildup instantly, letting you fire any reaction on demand. Recipe: 'Philosopher's Retort' (My |
| Alchemy level 5. | **Alchemy L5 — Reagent Lore** | CAPABILITY: unknown reagents are identified on pickup (element, tier, and which reaction they support), and every brew yields 2 potions instead of 1. |

**Combat**

| Level | Reward | Effect |
|---|---|---|
| Combat level 10. Uses one of the 4 lifetime rune slots (`MaxPerkSlots` = 4, `StartingPerkSlots` = 1). | **Combat L10 — Helmet rune slot + Whetstone recipe** | Grants RUNE SLOT #1 (a socket on the Helmet slot, usable by any gem) and unlocks the Whetstone recipe: a consumable granting +0.10 ApplyBleedOnHitChance for 10 minutes. |
| Combat level 15. | **Combat L15 — Field Butcher (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, and every enemy you kill now grants Hunting proficiency XP at 25% rate and drops hides/sinew. Combat begins feeding a gathering track. |
| Combat level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Combat L20 — rune slot** | Grants one more rune slot via the existing `ServerGrantPerkSlot` path (one of the three milestone-granted slots). |
| Combat level 25. 60s internal cooldown on the refund. | **Combat L25 — Second Wind (rule)** | **SUPERSEDED — there are no skill points.** RULE: the first killing blow you land after dropping below 25% Health fully refunds one skill cooldown (your longest). |
| Combat level 30. | **Combat L30 — Bladesworn (title + solo assist capstone)** | TITLE 'Bladesworn'. CAPSTONE RULE: your own reaction detonations now pay YOU the cross-player assist credit as if a partner had detonated them — solo players finally participate in the assis |
| Combat level 5. | **Combat L5 — Riposte Stance** | CAPABILITY: holding block opens a 0.3s parry window; a successful parry staggers the attacker and applies 40 Stun buildup instead of dealing damage. |

**Cooking**

| Level | Reward | Effect |
|---|---|---|
| Cooking level 10. | **Cooking L10 — The Five Dishes** | Unlocks a tiered recipe book with five lines, each mapping to one attribute family: Power, Armor, MaxStamina, ItemRarityFind, ProficiencyXPBonus. Each line has three tiers scaling with reage |
| Cooking level 15. | **Cooking L15 — Communal Table (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, and meals you cook buff EVERY party member within 25m at full magnitude rather than only the eater. |
| Cooking level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Cooking L20 — rune slot** | Grants one more rune slot. |
| Cooking level 25. | **Cooking L25 — Iron Stomach (rule)** | **SUPERSEDED — there are no skill points.** RULE: meal buffs survive death and are not stripped by the death penalty. |
| Cooking level 30. A Feast consumes rare reagents from FOUR different tracks (Fishing oil, Farming grain, Hunting meat, Harvesting spice) — no solo player can make one from their own production without four tracks at depth. | **Cooking L30 — Hearthmaster (title + Feast)** | TITLE 'Hearthmaster'. CAPSTONE: the FEAST — a placeable that grants every player within 40m +0.25 ProficiencyXPBonus to ALL twelve tracks for 30 real minutes. Recipe: 'Everwarm Pot' (Mythic  |
| Cooking level 5. | **Cooking L5 — Field Kitchen** | CAPABILITY: cook at any campfire you place, anywhere, with no station; and you may hold 2 food buffs at once instead of 1. |

**Crafting**

| Level | Reward | Effect |
|---|---|---|
| Crafting level 10. Requires Mining L10 Reinforced Ingots as the gating material. | **Crafting L10 — Set blueprints** | **SUPERSEDED — no skill points, and gear sets are not a build system (scaffolding in `Itemization/Sets/`, zero authored set assets).** The row as written granted the ability to craft the 2pc-tier pieces of any set you have personally seen drop. Blueprints are discovered by looting, not bought. |
| Crafting level 15. The source item is destroyed. | **Crafting L15 — Affix Transfer (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, plus the ability to move ONE rolled affix from a broken/salvaged item onto a target item of the same slot type. |
| Crafting level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Crafting L20 — rune slot** | Grants one more rune slot. |
| Crafting level 25. | **Crafting L25 — Socketing (rule)** | **SUPERSEDED — there are no skill points.** RULE: you may add a socket to any equippable item, up to a maximum of 3 sockets. |
| Crafting level 30 plus Mythic material from a Mining L30 core vein or a Hunting L30 apex kill — you cannot reach the capstone's inputs from Crafting alone. | **Crafting L30 — Forgemaster (title + chosen Mythic)** | TITLE 'Forgemaster'. CAPSTONE: once per real week, craft a Mythic-rarity item from a named recipe — and CHOOSE its unique talent from three rolled candidates instead of accepting one. Also u |
| Crafting level 5. | **Crafting L5 — Salvage** | CAPABILITY: break down any item for 50% of its material cost, including items you did not craft. |

**Farming**

| Level | Reward | Effect |
|---|---|---|
| Farming level 10. Uses one of the 4 lifetime rune slots (`MaxPerkSlots` = 4, `StartingPerkSlots` = 1). | **Farming L10 — Legs rune slot + Compost** | Grants RUNE SLOT #4 (Legs socket) and the Compost recipe: +1 guaranteed yield quality tier on the plot it is applied to. |
| Farming level 15. | **Farming L15 — Provender (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity; crops you grow count as one Alchemy tier higher as reagents, and can feed a Hunting L25 tamed beast (satisfying its daily upkeep). |
| Farming level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Farming L20 — rune slot** | Grants one more rune slot. |
| Farming level 25. | **Farming L25 — Unattended Growth (rule)** | **SUPERSEDED — there are no skill points.** RULE: your plots continue growing while you are away from the region or logged out. |
| Farming level 30. | **Farming L30 — Greenwarden (title + wild plots)** | TITLE 'Greenwarden'. CAPSTONE: you may plant ANYWHERE in the open world, not just on owned plots. Wild plots draw wandering NPCs, can be tended (or robbed) by other players, and register wit |
| Farming level 5. | **Farming L5 — Soil Read** | CAPABILITY: plot fertility and drainage become visible, and you sow two crops per planting action instead of one. |

**Fishing**

| Level | Reward | Effect |
|---|---|---|
| Fishing level 10. | **Fishing L10 — Chum + bait crafting** | Unlocks Chum (thrown consumable that guarantees a rare-tier spawn within 20s) and tiered bait recipes using the existing BaitFragment. |
| Fishing level 15. | **Fishing L15 — Oil Press (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, plus the Oil Press conversion recipe — fish become oils usable as BOTH Cooking fat and Alchemy solvent, at a better rate than either track's native input. |
| Fishing level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Fishing L20 — rune slot** | Grants one more rune slot. |
| Fishing level 25. | **Fishing L25 — Storm Casting (rule)** | **SUPERSEDED — there are no skill points.** RULE: fishing during Rain or Snow triples the rare-catch rate. |
| Fishing level 30. One per in-game day, non-bankable. | **Fishing L30 — Tidecaller (title + Wish Carp)** | TITLE 'Tidecaller'. CAPSTONE: once per in-game day the catch pool contains a WISH CARP; consuming it rerolls exactly one affix on one equipped item. Recipe: Mythic rod 'Deeplure'. |
| Fishing level 5. | **Fishing L5 — Read the Water** | CAPABILITY: fish shadows are visible below the surface and each displays the weather it favours (a fire-lake char wants Clear, a stormpike wants Rain). |

**Hunting**

| Level | Reward | Effect |
|---|---|---|
| Hunting level 10. Uses one of the 4 lifetime rune slots (`MaxPerkSlots` = 4, `StartingPerkSlots` = 1). | **Hunting L10 — Hands rune slot + Coatings** | Grants RUNE SLOT #3 (Hands socket) and the Coating recipes: applied to a weapon, each grants +0.10 of one Apply*OnHitChance (Burn/Bleed/Poison/Slow/Freeze) for 10 minutes. |
| Hunting level 15. | **Hunting L15 — Trophies (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity; hides you skin now grant Crafting XP, and Elite+ kills drop mountable TROPHY items. A trophy mounted in a settlement grants every player in that settlement |
| Hunting level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Hunting L20 — rune slot** | Grants one more rune slot. |
| Hunting level 25. One tamed beast at a time. | **Hunting L25 — Taming (rule)** | **SUPERSEDED — there are no skill points.** RULE: any beast below 30% Health can be tamed instead of killed. A tamed beast follows you, applies Bleed on its attacks, and persists until it dies. |
| Hunting level 30. One active hunt at a time; the next only spawns after the current one resolves. | **Hunting L30 — Beastcaller (title + apex hunts)** | TITLE 'Beastcaller'. CAPSTONE: an apex predator (Champion beast) spawns on a timer and hunts YOU across the world; killing it yields Mythic-tier material and a guaranteed trophy. Recipe: Myt |
| Hunting level 5. | **Hunting L5 — Track Sense** | CAPABILITY: footprints, blood trails and feeding sign are visible for 60s after they are made, with an indication of the creature's tier. |

**Mining**

| Level | Reward | Effect |
|---|---|---|
| Mining level 10. Uses one of the 4 lifetime rune slots (`MaxPerkSlots` = 4, `StartingPerkSlots` = 1). | **Mining L10 — Chest rune slot + Reinforced Ingot** | Grants RUNE SLOT #2 (Chest socket) and the Reinforced Ingot recipe. (It was written as the gating material for every 4pc and 6pc **set** piece — **SUPERSEDED**: gear sets are not a build system and no set asset is authored, so the ingot currently gates nothing.) |
| Mining level 15. | **Mining L15 — Deep Lungs (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, ore weight halved, and a permanent +15% MaxStamina that applies in combat as well as while gathering. |
| Mining level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Mining L20 — rune slot** | Grants one more rune slot. |
| Mining level 25. | **Mining L25 — Shared Vein (rule)** | **SUPERSEDED — there are no skill points.** RULE: every node you break is duplicated for ONE party member within 30m — they receive a full personal yield. |
| Mining level 30. Each core vein is a Champion fight. | **Mining L30 — Stonebound (title + Champion veins)** | TITLE 'Stonebound'. CAPSTONE: Champion-guarded 'core veins' become visible and workable; each yields a guaranteed gem of Perfect tier plus Mythic crafting material. Recipe: Mythic pickaxe 'C |
| Mining level 5. | **Mining L5 — Vein Sense** | CAPABILITY: for 10s, all ore veins within 30m are highlighted through terrain. 60s cooldown. |

**Trading**

| Level | Reward | Effect |
|---|---|---|
| Trading level 10. | **Trading L10 — Caravan Contracts** | **SUPERSEDED — there are no skill points.** Caravan contracts: accept a delivery order for a fixed payout and a deadline; +10% base sell price at all vendors. |
| Trading level 15. Commissions cost roughly 3x the market rate and take one in-game day. | **Trading L15 — Commissions (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, plus NPC COMMISSIONS — pay gold to have NPC gatherers deliver materials from tracks you have not levelled (ore, hides, reagents, fish, timber). |
| Trading level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Trading L20 — rune slot** | Grants one more rune slot. |
| Trading level 25. One stall at a time. | **Trading L25 — Stall (rule)** | **SUPERSEDED — there are no skill points.** RULE: place a persistent player STALL in a settlement that sells your stocked goods to NPCs and other players while you are away or logged out. |
| Trading level 30, plus built infrastructure at both endpoints (Construction/Woodcutting) and standing renown at both. | **Trading L30 — Guildmaster (title + trade routes)** | TITLE 'Guildmaster'. CAPSTONE: establish a permanent trade ROUTE between two settlements you hold renown with. The route generates passive income, raises both settlements' stock tiers for ev |
| Trading level 5. | **Trading L5 — Market Sight** | CAPABILITY: vendor buy/sell spreads and a regional price map become visible, including which settlements are currently short of which goods. |

**Woodcutting**

| Level | Reward | Effect |
|---|---|---|
| Woodcutting level 10. | **Woodcutting L10 — Ironwood Haft recipe** | **SUPERSEDED — there are no skill points.** The Ironwood Haft recipe: a crafting component that grants any crafted weapon +10% durability and +0.05 AttackSpeed. |
| Woodcutting level 15. | **Woodcutting L15 — Timber Standard (+2 Resolve)** | CROSS-PILLAR: +2 Resolve capacity, and logs you cut count as 1.5x their volume for Construction purposes — one woodcutter can supply an entire settlement build. |
| Woodcutting level 20. **SUPERSEDED — "perk slot" means a RUNE slot; see the status note at the head of this section.** | **Woodcutting L20 — rune slot** | Grants one more rune slot. |
| Woodcutting level 25. | **Woodcutting L25 — Onefall (rule)** | **SUPERSEDED — there are no skill points.** RULE: any tree falls in a single swing while your AttackSpeed exceeds 1.5. |
| Woodcutting level 30 plus the real time to plant and hold a grove. | **Woodcutting L30 — Grovebreaker (title + owned groves)** | TITLE 'Grovebreaker'. CAPSTONE: saplings you plant mature in one in-game day, and a grove of 12+ mature trees registers as OWNED TERRITORY — it generates renown with the nearest settlement a |
| Woodcutting level 5. | **Woodcutting L5 — Timberfall** | CAPABILITY: felled trees now fall in a direction you aim, dealing 200 impact damage and applying 50 Stun buildup in a line where they land. |

### Capability unlocks

These were originally sketched as a skill-point tree. There are no skill points — each is a milestone reward on
the track that matches the activity.

**Corrected 2026-08-20:** the group headings below are *themes*, not tracks. Only Craftsman (= Crafting),
Survival, Social/Trading (= Trading) and Combat utility map onto a real proficiency. **Backpack, Beastmastery,
Exploration, Homestead, Slots, Travel and Witchcraft are not tracks** — there are twelve tracks and those seven
are not among them. NEEDS REVIEW: which existing track each of those groups hangs off is unassigned.

**Backpack**

| Unlock | Effect |
|---|---|
| **Satchel** | +6 inventory slots and +15 soft carry capacity (the Heavy threshold, MythicEncumbrance::ComputeTier). |
| **Rucksack** | +6 slots, +15 soft capacity. |
| **Traveler's Pack** | +6 slots, +20 soft capacity, and hard capacity +25 (the Overloaded threshold). |
| **Mythic Haversack** | +6 slots, +25 soft/+25 hard capacity, and one 'sealed' slot whose contents are never dropped on death. |
| **Mule** | Access your mount's saddlebags from anywhere while the mount is within 60m, without summoning it. |
| **Bottomless Pouch** | Raw gathered materials (ore, wood, fibre, hide, fish) stop counting toward carry weight up to a 60-unit reservoir; crafted goods, quest cargo and trade contract cargo never qualify. |
| **Field Strip** | Salvage equipment into materials anywhere in the world, no bench required (60% material yield vs. a bench's 100%). |

**Beastmastery/Taming**

| Unlock | Effect |
|---|---|
| **Beast Whisperer** | Unlocks MythicGA_Tame and a base mount roster of 3 (currently MaxRosterSize 8 with no gate). Tame chance scales with Hunting proficiency and the target's remaining Health. |
| **Stablemaster** | Mount roster 3 → 6, and stabled mounts recover bond and stamina while you are logged out. |
| **Herdlord** | Roster 6 → 10 and you may keep a species of each biome type; whistle-summon (Saddlebound) chooses the best-suited mount for local terrain automatically. |
| **Bonded** | Bond XP per ride 500 → 900 (MaxBondXpPerRide) and unlocks bond levels 7-10, where mounts gain their active abilities (charge, carry, scent-track). |
| **Pack Leader** | One tamed beast may follow as a combat companion, occupying a party slot (PartySubsystem MaxPartySize 4). It applies its species' natural status on hit (wolves Bleed, boars Stun, spiders Poi |
| **Two of a Kind** | A second companion may follow simultaneously. |
| **Kennelmaster** | Unlocks animal pens (AMythicAnimalPen) on a homestead plot and livestock breeding via MythicLivestockGenome — offspring inherit trait rolls from both parents. |
| **Apiarist** | Unlocks beehives (AMythicBeeHive, MythicApiaryRules): honey production scales with nearby crop and flower density, and hives pollinate farm plots within 40m for +25% yield. |
| **Beast Empathy** | Wild creatures of any species with a COMPLETE bestiary entry will not initiate aggression against you unless you attack, damage a pack member, or carry fresh meat. |

**Combat utility**

| Unlock | Effect |
|---|---|
| **Status Reader** | Displays every target's status buildup bars numerically (0-100), the 6/sec decay, and which reaction the next application would trigger. |
| **Executioner's Eye** | Elite, Champion and Boss enemies show their monster affixes and tier from 40m, before engagement. |
| **Weapon Swapper** | Carry and swap between two equipped weapons mid-combo without dropping combo state; the target's accumulated status buildup is preserved across the swap. |
| **Detonator** | When your application completes a reaction, every party member who contributed buildup to that target in the last 10s receives the assist credit and 30% of the reaction's proficiency XP. |
| **Ambusher** | Your first hit from unseen converts its damage bonus into +60 status buildup of whatever status that weapon applies — an opener that guarantees a threshold hit. |
| **Battle Rites** | At a campfire, paint a war-rite choosing one status affinity (Burn/Bleed/Poison/Slow/Freeze/Stun). Until your next rest, every weapon you hold applies that status' buildup on hit at a base r |
| **Wardancer** | When a reaction fires on your target, your current attack's recovery frames are cancellable for 1.2s — dodge, swap or chain freely. |
| **Rally** | A shout that clears one active crowd-control effect (MythicCrowdControl) from every party member within 15m and grants them 2s of CC immunity. Costs 40 Resolve. |
| **Corpse-Wise** | Unlocks MythicGA_ConsumeCorpse: consume a corpse to convert it into 20 Resolve or a Nourishment restore, and reveals whether a corpse is still raisable. |

**Craftsman**

| Unlock | Effect |
|---|---|
| **Apprentice's Bench** | Unlocks a portable conversion station (UMythicConversionStation) placeable at any campsite; runs any recipe you know at 1.5x the normal duration. |
| **Salvager** | Breaking down Rare+ items at a bench yields affix shards keyed to the item's actual affixes, not generic dust. |
| **Affix Reader** | Unidentified and vendor items display their affix TIER band and roll range before purchase or identification (MythicAffixTierTypes). |
| **Gem Cutter** | Combine 3 chipped gems into 1 flawed, 3 flawed into 1 flawless. Fabricates the gems runewords need rather than waiting on drops. |
| **Runewright** | Add one socket to a weapon that has none, or a third socket to a two-socket weapon. Once per item, permanent. |
| **Corruption Handler** | Item corruption (MythicItemCorruption) rolls on a shortened, visible outcome table; a bricked item now leaves a 'Cinder' material instead of vanishing. |
| **Master Smith** | Reroll a single chosen affix on an item using shards of that affix type. Repeatable, with cost escalating 1→2→4→8 shards on the same item. |
| **Journeyman's Mark** | Every recipe you know is temporarily granted to party members standing at your camp or homestead (uses ServerLearnRecipe's tag path, flagged as loaned, revoked when they leave). |

**Exploration**

| Unlock | Effect |
|---|---|
| **Cartographer's Eye** | Standing on terrain at least 20m above the local median reveals the map within 240m: POI markers, settlement icons and unvisited fast-travel nodes appear as UNLABELED silhouettes. Visiting r |
| **Surveyor** | Grants 3 placeable survey stakes (persistent, world-saved). Each stake shows all gather nodes (Mining/Harvesting/Woodcutting) within 80m on the map, and is visible to every party member, not |
| **Secret Sense** | Entering a MythicSecretVolume plays a directional audio ping and puts a fading pulse on screen within 25m, escalating in rate as you close. Does not reveal the mechanism, only proximity. |
| **Spelunker** | Dungeon layouts generate one extra optional branch for you, and a wipe no longer clears your dungeon progress: re-entry restores cleared rooms for 15 real minutes. |
| **Trailblazer** | When you discover a fast-travel node, every party member within 200m has that node added to their unlocked set immediately. |
| **Naturalist** | Bestiary entries (MythicCodexComponent) complete at 3 observations instead of 10, and non-kill observations count: tracks, skinning a corpse, or watching a creature from stealth for 8 second |
| **Deep Diver** | Breath duration 20s → 75s, you can gather underwater resource nodes, and deep-water fishing spots (MythicWaterQuery deep band) become usable from a raft. |
| **Star-Reader** | The compass shows the next weather front and its arrival countdown up to 5 minutes ahead, plus the exact multiplier it will bring (Rain burn x0.75 / stun x1.25 +Slow, Snow freeze x1.15 +Slow |

**Homestead**

| Unlock | Effect |
|---|---|
| **Claim Stake** | Claim one homestead plot (AMythicHomesteadPlot / UMythicHomesteadSubsystem), including the claim replicator and tier-1 building shells. |
| **Master Builder** | Unlocks tier-2 and tier-3 building shells (CanUpgradeShell's Construction gate), plus rotation/snapping freedom and the ability to demolish for 100% material return. |
| **Homefire** | Your homestead bed (AMythicHomesteadBed) becomes a permanent fast-travel DESTINATION in the unlocked set, and your default respawn anchor. |
| **Stockpile** | A shared storage container (AMythicStorageContainer) at the homestead becomes readable from any of YOUR campsites: deposit remotely, withdraw only at home. |
| **Trophy Hall** | Trophy wall slots 8 → 16 (AMythicTrophyWall::MaxTrophySlots), and each mounted trophy permanently completes that species' bestiary entry. |
| **Warding Stones** | Place ward stones that lower homestead raid frequency by half and cap raid party size at 3 instead of 6. |
| **Hearthkeeper** | Rested from your homestead bed lasts 2x duration (up to 7200s) and is granted to every party member who slept in your homestead, at full strength. |
| **Open Gates** | Grant named friends build, storage and claim access to your homestead; their construction on your plot grants you 30% of the Construction proficiency XP. |
| **Granary** | Farm plots (AMythicFarmPlot) and beehives on your claim do not wither or collapse while you are offline for up to 3 real days, and crops keep growing at 50% rate. |
| **Wellspring** | A dug well on the claim provides unlimited Hydration, a permanent Warmth aura within 25m, and lets you fill waterskins that keep party members hydrated for a full expedition. |

**Slots**

| Unlock | Effect |
|---|---|
| **Juggler** | Hotbar capacity 4 → 6 consumable/utility slots. |
| **Quartermaster** | Hotbar capacity 6 → 8. |
| **Multitasker** | Grants the second active ability slot (E). Calls the existing UMythicSkillLoadoutComponent::ServerGrantSkillSlot / sets bSecondSlotGranted — a fresh character has Q only. |
| **Focused Mind** | **SUPERSEDED — duplicate of Rune-Obsessed.** There are no Perks; `UMythicPerkComponent::ServerGrantPerkSlot` grants a *rune* slot, so "perk slot 2" and "rune slot 2" were always the same grant under two names. |
| **Adaptable** | **SUPERSEDED — duplicate of Rune-Runner** (rune slot 3). |
| **Polymath** | **SUPERSEDED — duplicate of Historian** (rune slot 4, the cap). |
| **Rune-Obsessed** | Grants character rune slot 2 (runes are character-worn passive stones, distinct from weapon gem sockets). Base character has 1 rune slot (`StartingPerkSlots` = 1). |
| **Rune-Runner** | Grants character rune slot 3. |
| **Historian** | Grants character rune slot 4 — the cap (`MaxPerkSlots` = 4) — and lets you read the inscription on unidentified runes before socketing them. |
| **Jeweler's Loupe** | Unsocket gems and runes without destroying them (currently ServerUnsocketGem consumes the gem). 30s channel, must be at a bench or campfire. |
| **Aspect Bearer** | Grants a second AspectSlotFragment imprint: you may carry two Legendary Aspects simultaneously (one weapon, one armour). |

**Social/Trading**

| Unlock | Effect |
|---|---|
| **Haggler** | Unlocks the haggle interaction at NPC vendors: a short back-and-forth that shifts price up to 12% in your favour, scaled by Trading proficiency. |
| **Stallholder** | Place one player stall (AMythicPlayerStall) in a settlement; it sells your listed goods to simulated demand while you are away (MythicStallSales drain model). |
| **Second Stall** | A second stall in a DIFFERENT settlement, with independent local price bands. |
| **Contract Broker** | Active trade contract capacity 3 → 5 (UMythicTradeContractComponent::MaxActiveContracts). |
| **Caravan Master** | Capacity 5 → 8, and you may hire an NPC hauler who carries up to 3 of your contracts along a route and delivers them on a timer. |
| **Ledger Sense** | Reveals the trade ledger for visited settlements: current price band, staleness, and which of the sim's reserve axes (food/ore/luxury) is in deficit. |
| **Diplomat** | Faction standing decay halved (UMythicFactionStandingComponent), and you may enter ONE chosen hostile faction's settlement without being attacked while unarmed. |
| **Fence** | Sell ownership-flagged goods (MythicOwnership) to fences at 60% value with no witness check, and stolen tags decay in 6 hours instead of never. |
| **Storyteller** | Telling a tale at a shared campfire (requires 2+ players present, 60s) grants everyone present a 10% vendor discount and +15% Trading XP for 30 minutes, and refreshes their Rested duration. |

**Survival**

| Unlock | Effect |
|---|---|
| **Survivalist** | Unlocks campsite placement: campfire, bedroll, and up to 8 camp pieces (MaxCampPiecesPerPlayer). Sleeping grants Rested (MythicGE_Rested, XP multiplier up to 1.35 for 30 min). |
| **Camping Master** | Camp piece budget 8 → 12, campfire max fuel 3600s → 5400s, and Rested duration 1800s → 2700s. |
| **Expert Outdoorsman** | Maintain two simultaneous campsites in different regions, both persistent through logout. |
| **Forager** | Harvest herbs, mushrooms and berries without a sickle, and unknown plants display their effect band (nourishing / toxic / reagent) before you pick them. |
| **Frost-Hardened** | Warmth drain in Snow and at night is halved, and you may sleep outdoors in a blizzard (currently blocked). Wetness no longer accelerates Warmth loss. |
| **Waterborne** | Swim at full speed while Heavy encumbered, and Wetness no longer prevents lighting a campfire or benefiting from a Warmth aura (MythicWarmthAuraComponent). |
| **Butcher** | Skinning a corpse (MythicGA_SkinCorpse) yields a second hide tier and, on Superior+ creatures, a trophy item (TrophyFragment) that can mount on a Trophy Wall. |
| **Field Medic** | Revive a downed party member from 12m with a bandage instead of touching them, and stabilise yourself once per rest (self-revive at 20% Health). |

**Travel**

| Unlock | Effect |
|---|---|
| **Pathfinder** | Deep snow, mud, shallow water and scree no longer apply terrain Slow buildup to you, and sprinting over them does not double stamina drain. |
| **Camp Anchor** | Your own placed campsite becomes a valid fast-travel SOURCE (outbound only) — you may travel from camp to any unlocked settlement. Camps still never enter the unlocked destination set. |
| **Wayfarer** | Fast travel cost and cast time are cut in half, and you may travel while at the Heavy encumbrance tier without the usual 3x cast penalty. |
| **Ranger** | Fast travel takes your whole party with you: every party member within 30m is offered the jump, arriving at the same node. |
| **Saddlebound** | Whistle-summon your active mount anywhere outdoors (30s cooldown) instead of only at stables, and mount/dismount without stopping. |
| **Ferryman** | Unlocks placeable rafts and the river/coast network: rafts carry you, one party member, and up to 200 units of cargo weight along water without encumbrance speed penalties. |
| **Ley-Walker** | One instant recall per in-game day to your homestead bed or active camp, usable even in combat after 6 seconds of channel. |

**Witchcraft**

| Unlock | Effect |
|---|---|
| **Coven Initiate** | Unlocks ritual circles and turns Resolve into a spendable channel resource with a base capacity of 100 (it currently only feeds MaxStamina). Rituals are cast at a circle drawn at a campfire. |
| **Deep Well** | Resolve capacity 100 → 150. |
| **Deeper Well** | Resolve capacity 150 → 220, and reserved Resolve now counts at 80% of its face value against your pool. |
| **Hexbinder** | Bind one persistent hex to yourself. A hex is a chosen always-on rule (e.g. 'Thornhex: enemies that apply Bleed to you take that Bleed buildup back'). Reserves 25 Resolve while active. |
| **Twin Hex** | Bind a second hex simultaneously (50 Resolve reserved total). |
| **Third Eye** | Bind a third hex (75 Resolve reserved), and see hexes bound by other players and by Champion/Boss enemies. |
| **Bone Reader** | Unlocks MythicGA_RaiseDead: raise one skeletal minion from a corpse for 60s. Reserves 20 Resolve while the minion lives. |
| **Curse-Eater** | Consume one status effect currently on YOU (Burn/Bleed/Poison/Slow/Freeze/Stun) to convert its remaining buildup into Resolve at 0.4 per point, and remove it. |
| **Weatherwitch** | Perform a 20-second ritual to shift LOCAL weather one step (Clear ↔ Overcast ↔ Rain, or Clear ↔ Snow) within 300m for 10 minutes. Costs 60 Resolve plus reagents. |
| **Effigy** | Place a camp effigy that stores up to 120 Resolve donated by any player and lets any party member draw from it (10 Resolve per draw, 5s each). |
| **Blood Pact** | Instantly restore a fallen party member to 40% Health at any range within the region, bypassing revive timers entirely. No cooldown. |

## Milestones exist in data but not on screen — 2026-08-18

`UProficiencyDefinition::KeyMilestones` is an array of `FMilestone` (Icon, Name, Rewards), and every track has
milestones authored — Alchemy has Mixer / Toxicologist / Grand Alchemist, Construction has Builder / Wright /
Keepwarden, and so on.

**FIXED 2026-08-18.** The page now shows a fourth column: `Next: <name>  (Lv N)`, or "All milestones earned".

`FProficiencySummary` gained `NextMilestoneName` and `NextMilestoneLevel`, filled in
`UProficiencyComponent::GetSummary` by walking the generated `Track` forward from the current level to the first
entry that carries a name. The summary is all the page ever receives, so the data had to travel there — the page
cannot reach the definition itself.

Still missing: **what a milestone grants**. The column names the milestone but not its reward, and nine of twelve
tracks have no rewards authored anyway.

### Test data cleaned out — 2026-08-18

`Combat`, `Mining` and `Woodcutting` were identical copies of the same placeholder set: four milestones named
**"Joe Mama"**, icons pointing at `/Engine/EditorMaterials/Anchor` and an **IES light profile**, and combat
rewards (LifeOnKill, Fly) sitting on gathering tracks.

Engine *editor* assets referenced from game content do not cook, so this was a packaging failure as well as joke
text. Real progressions were authored and icons repointed at a project texture. All twelve tracks now have zero
`/Engine/` references.

**Rewards were left as authored.** Mining and Woodcutting still grant LifeOnKill and Fly, which is wrong, but only
15 reward assets exist and none suit a gathering milestone — that needs new reward assets, not a rename. Nine of
twelve tracks have milestones with no rewards at all.
