The main things in the game are: 

## Items 
Items can be anything in the game such as a sword, pants, schematics, resources, teleport scrolls, and more. The entire inventory system is based around the concept of items. Items can be bought, looted, rewarded, and or crafted. 

## Gear 
Equipment items the player can equip that have affixes. The armour slots are **Head, Chest, Legs and Feet**
(`Itemization.Type.Equipment.Gear.*` — the old note said "Torso"; the tag is `Chest`). Alongside them sit the
accessory slots (Ring, Necklace, Amulet, Bracelet), an Artifact slot, a Weapon slot and a Tool slot. Items equipped
in the four armour slots stay on the character even if they die, they don't lose it. Weapons such as Corsair's
Dagger, a rusty sword, etc, they all have affixes, and depending on rarity may also carry Talent(s) — see below. 

## Affix
Part of a gear item such as helmet, swords, boots, etc. Affixes are basic stat boosts, that come into effect when it's owning item is equipped by the player. An example would be a set of boots called "Shadow's Boots" with an affix "+25% Movement Speed". 

## Talents
Passive abilities innate to a **high-rarity item**. An example would be an axe called "Thor's Hammer", and this
hammer has a talent called "Lightning Fury: When you hit an enemy with a critical hit, a lightning hits the enemy
and chains upto 5 enemies within 4 meters".

**Corrected 2026-08-20.** The count is driven by rarity: `UMythicLootSettings::TalentCountByRarity = {0, 1, 1, 1, 2}`
— Common rolls none, Rare/Epic/Legendary roll one, Mythic rolls two. Weapons are the headline case but not the only
one: armour, jewellery and tools carry talents too, drawing from their own per-slot pools (`TalentPool_Head`,
`TalentPool_Chest`, `TalentPool_Legs`, `TalentPool_Feet`, `TalentPool_Ring`, `TalentPool_Necklace`,
`TalentPool_Amulet`, `TalentPool_Bracelet`, `TalentPool_Tool`) rather than from `TalentPool_Default`. See
[[Talent]]. 

## Containers
Items that hold other items, once placed, they cannot be picked up back to the inventory (they can be moved). for example the players backpack is a container (if the player dies, they lose their backpack and everything in it), and storage boxes in the world can be containers too. 

**NOTE:** Containers have owners to track who owns the items in the containers.

## Resources
Items that are mainly mined by the player such as wood, stone, etc. If the player puts items in a container that they own, they can use/access these resources from anywhere in the game, for example if a player chops down 25 wood, they put it in their backpack, and now they bring it to their house, and transfer all of the wood from their backpack to a storage box in their house, now if the player goes to the town and tries to sell wood to an NPC, they can sell the wood in the storage box that is in their house, without having that wood in their backpack. 

**NOTE:** Proposed approach is to aggregate number of "resource" items in player-owned containers in a global array/pool/subsystem that can be accessed easily.

## Hotbar
Player can equip items to the hotbar in order to use them in-game, such as the player adding a sword to the hotbar to attack the enemies with, and a potion that they can drink to heal. Part of the inventory, if the player dies, they lose these. 

## Schematics
Schematics can be learned by a player to unlock a new crafting item. For example: In the crafting menu, there might be a Gold Pickaxe that the player cannot craft because it is locked. So if the player gets a "Gold Pickaxe Schematic", they can learn it, once learnt, they can now craft this item in their crafting menu, considering they have all the required resources/items. Schematics can also be called "Recipes" when they teach the player something they can COOK instead of CRAFTING.

**NOTE:** Learned schematics are tracked by adding `Gameplay Tags` to player's ASC, i.e. IronAxeSchematic's `OnUse` adds `Schematic.IronAxe` to player's ASC.

## GameChanger Quest
Quests that introduce a brand new gameplay feature to the player. The quest for them is usually given by a specific
type of NPC.

**Corrected 2026-08-20 — this used to name "the Battlecry, Abilities, and Perks systems".** Abilities are real.
The other two are not: there is no Perk system (the surviving `UMythicPerkComponent` is the rune component under a
legacy name), and "Battlecry" appears nowhere in `Source/Mythic`. The features a GameChanger quest could introduce
are the canonical seven listed below.

## Build systems
Exactly seven, and nothing else is one: [[Ability|Abilities]], [[Rune|Runes]], [[Talent|Talents]],
[[Affixes]], **Proficiency unlocks**, [[Mythic Items]] and [[Incantations]].

There are **no Perks**, no gear sets, and no character "skills" as a system separate from proficiencies. Those
three names survive in a few class and asset names — `UMythicPerkComponent` is the *rune* component,
`Source/Mythic/Itemization/Sets/` is unused scaffolding — but none of them is a system a player meets.

## Proficiencies
There are 12 Proficiencies: Woodcutting, Mining, Construction, Trading, Hunting, Fishing, Farming, Harvesting,
Combat, Crafting, Alchemy, and Cooking. Each proficiency has 30 levels (`UProficiencyDefinition::MaxLevel = 30`),
with level-based and milestone-based rewards. Proficiencies are a core part of progression and specialization, and
they are the skill system — there is no separate skill tree and no skill points. See [[Proficiencies]].

**Corrected 2026-08-20 — this used to open "There is no leveling in the game for the player".** A player level
does exist; it is **derived, not earned**. It is a weighted readout of the twelve tracks mapped onto 1-`MaxLevel`
(60 in `DefaultGame.ini`), and it gates nothing a player would call a core system. See [[Level]].

**NEEDS REVIEW — "rewards that unlock new tools, recipes, talents, zones, or systems".** Only attribute growth,
abilities, items, loot, XP, renown and paragon XP have a reward class (`URewardBase` has exactly seven
subclasses). No reward class grants a recipe, a slot, a title or a zone, and milestones emit no gameplay tags, so
they cannot drive an unlock rule either. That half of the sentence is design, not wiring — see [[Unlocks]].

## Contract System
Contracts are missions players can accept to complete tasks like gathering, hunting, crafting, bounty, or delivering items. They may have time limits and offer rewards such as gold, items, experience, or reputation. Contracts can be completed solo or with friends, and rewards are shared fairly based on contribution. New contracts appear regularly and offer different challenges.