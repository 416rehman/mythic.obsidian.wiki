Proficiency rewards usually include base attribute increases/decreases, passives, and crafting unlocks. If the player already has the crafting unlock, give them XP instead in the same proficiency track.

## Proficiencies are the skill system

There is no separate skill system and no skill points. **Proficiency tracks are the skill
tracks**, and their milestones are how you unlock capability. See [[Skill]].

You get better at a thing by doing it. The track then hands you something for it:

- attribute growth (each track raises themed attributes as it levels),
- capability unlocks — a [[Perk]] slot, an [[Ability]] slot, extra [[Rune]] slots, more backpack
  space, camping, fast travel,
- recipes,
- and titles.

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

Also fixed: Woodcutting and Mining both had their display `Name` set to "Combat", a
copy-paste error. Both now read correctly.

Known bug fixed at the same time: creating a proficiency asset and editing any field used to
crash the editor outright. `GetProgressionBreakdown()` indexed an empty track array from
`PostEditChangeProperty`. It now reports which field is missing instead.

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