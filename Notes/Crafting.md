#gameplay

# Crafting

Turning what you gather into what you use.

## How a recipe works

A `ConversionRecipe` is a data asset with five parts:

- **`recipeId`** — a unique `Itemization.Recipe.*` tag. **Two recipes must never share one.**
- **`processCategory`** — `Craft`, `Smelt`, `Refine`, `Cook`, `Brew` or `Burn`. This is what decides which station
  can run it.
- **`inputs`** — items consumed. Match by exact item or by a tag query.
- **`products`** — what comes out, with a probability and a level mode.
- **`process`** — how it runs: trigger, duration, whether it repeats, and its fuel.

Recipes that set `craftingProficiency` and `craftingXpReward` level the Crafting track when they complete.

## Smelting — ADDED 2026-08-17

Before this the project had **one** recipe, and it was a placeholder: `Recipe_Apple` consumed two *schematics* to
produce one apple, burned ten oil as fuel, and granted no proficiency XP.

Meanwhile Metal and Obsidian existed as items with nothing in the game able to produce them. Smelting closes that.

| Recipe | Takes | Gives | Time | Fuel | Crafting XP |
|---|---|---|---|---|---|
| **Smelt Metal** | 2 Metal Ore | 1 Metal | 8s | Wood | 15 |
| **Work Obsidian** | 2 Obsidian Ore | 1 Obsidian | 14s | Wood | 40 |

Both use `Itemization.Process.Smelt` and burn **Wood** at 4 seconds per unit.

That fuel choice is the point. Wood comes from trees, ore comes from rocks, so smelting needs you to have worked
*both* gathering activities. Neither is optional, and neither is a chore you can skip by grinding the other.

Obsidian is deliberately slower and worth more XP — it is the rarer ore, so it should feel like a bigger job.

## Tools — ADDED 2026-08-17

Metal and Obsidian were smelting outputs with nothing downstream, so the chain stopped one step short of anything
useful. Three basic tools now finish it.

| Recipe | Takes | Gives | Time | Crafting XP |
|---|---|---|---|---|
| **Forge Iron Axe** | 2 Metal + 5 Wood | Iron Axe | 12s | 25 |
| **Forge Iron Pickaxe** | 2 Metal + 5 Wood | Iron Pickaxe | 12s | 25 |
| **Forge Iron Sickle** | 1 Metal + 3 Wood | Iron Sickle | 8s | 15 |

All three use `Itemization.Process.Craft` and need **no fuel** — only smelting burns wood.

The tools are **Common** rarity and weak in a fight: 4000–9000 damage against the Bearded Waraxe's 24000–52000.
That is the point. A tool is for nodes, not for war, and crafting one should never compete with finding a Legendary.
It also fills a real gap — before this every authored item was Legendary or Epic, with nothing at the bottom.

Each tool carries an axe swing (`GA_MeleeBase` + `AM_AxeAttack`) and the generic tools icon. The axe gets the
Woodcutter mesh; the pickaxe and sickle have none yet.

## The loop this closes

```
chop trees ──► Wood ─────────────┬──► Smelt ──► Metal ──┐
                                 │                      ├──► Craft ──► Axe / Pickaxe / Sickle
mine rocks ──► Metal Ore ────────┘                      │
            └► Obsidian Ore ────► Smelt ──► Obsidian    Wood ┘
```

Gather with a tool, smelt what you mine, forge a better tool. Every step already existed in isolation — trees and
rocks drop materials ([[Resource]]), gathering levels Mining and Woodcutting ([[Proficiencies]]), and crafting now
levels Crafting. Nothing new had to be built for that to connect; the pieces just were not pointed at each other.

The one thing missing to make it a real loop is **tool gating** — see below.

## Bug fixed: duplicate recipe id

`Recipe_Apple` had `recipeId = Itemization.Recipe.IronIngot`, a copy-paste leftover on a recipe that makes apples.
Once a real ingot recipe existed, two recipes shared an id. Moved the apple recipe onto a new
`Itemization.Recipe.Apple` tag, and gave it a Crafting proficiency and 5 XP so it is not a dead end either.

## Tool gating — LIVE 2026-08-17

The gate now runs. `GetEquippedToolProbe(PlayerController)` unions the type-probe of everything in your
**equipped** slots and `FMythicGatherRules::CanGather` checks it against the node's `RequiredToolTag`. Wrong tool,
or none: no damage and no yield.

Backpack items do not count. You have to actually be holding the tool.

### Tools open the rich nodes — they do not block the game

The obvious authoring would be "trees need an axe, rocks need a pickaxe". **That deadlocks a new save.** You start
with no tools, so gated trees mean no Wood and gated rocks mean no Metal Ore — and without both you can never craft
either tool. Nothing grants a starting tool and no loot table drops one.

So the gate sits on the **rich variants** only:

| Node | Needs |
|---|---|
| Common pine, common rock | nothing — bare hands work |
| Ancient tree (tier 2) | Iron Axe |
| Rich vein (tier 2) | Iron Pickaxe |
| Shrubs | nothing — foraging never needs a tool |

That inverts the usual framing in a way that suits this game better. A tool is not a key that gates entry; it is an
**upgrade that opens the valuable nodes**. Hand-gather the common stuff, smelt it, forge a tool, and the tier-2
nodes with double yield become reachable. Nothing is ever hard-locked, and the payoff for crafting is immediate.

Requirements are hierarchical. `Tool.Axe` admits only an axe; requiring the parent `...Tool` would admit any tool.

## Obsidian Blade — ADDED 2026-08-17

Obsidian was a dead-end: you could smelt it and then do nothing with it. It now makes the one thing worth chasing
2%-drop ore for.

| Recipe | Takes | Gives | Time | Crafting XP |
|---|---|---|---|---|
| **Forge Obsidian Blade** | 3 Obsidian + 2 Metal + 5 Wood | Obsidian Blade | 20s | 60 |

The **Obsidian Blade** is **Rare**, 12000–24000 damage, and rolls from the standard weapon affix pool.

Its damage sits deliberately between the Common tools (4000–9000) and the Legendary drops (24000–52000). Crafting
gives you a solid, reliable weapon; it does not out-class what you find. That also fills the empty Rare tier — the
only Rare items before this were a potion and a gem.

**Why a weapon and not a better tool.** A better axe was the obvious idea, but the tool gate is binary — it checks
*whether* you hold an axe, not how good it is — and the damage number passed to gathering comes from Blueprint, not
from the weapon. So an "obsidian pickaxe" could easily be a stat that does nothing. A weapon's damage is read by the
damage execution, so it definitely matters.

## Known gaps

- **`Recipe_Apple`'s design is still nonsense** — two Schematic_Apple in, one Apple out, ten Oil to burn. Only its
  id and XP were corrected; the recipe itself is owner placeholder content and was left alone.
- **No station requires a tag.** `BP_CraftingStation` has an empty `tags` array and every recipe has an empty
  `stationTagQuery`, so any station can run any recipe. A forge should be needed for smelting.
- **Item world meshes still need art.** Every item now has an icon (generic per-type placeholders), but 21 items
  have no `worldMesh`. They fall back to `BP_WorldItem`'s component mesh, which is now a neutral box — see
  [[Item]] for the toy-cow story.
- Cooking has a `Itemization.Recipe.Cooking` tag and a nourish-value system, but no authored dishes.
- No recipe is gated behind the known-set. `instigatorTagQuery` is empty everywhere, so everything is craftable
  from the start — see [[Unlocks]] for the rule engine that would gate them.

## Related

[[Resource]] · [[Proficiencies]] · [[Item]] · [[Loot]]
