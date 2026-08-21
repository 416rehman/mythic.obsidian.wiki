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

The thing that makes it a real loop rather than a set of optional recipes is **tool gating** — see below.
It is live.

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

## The station panel — REBUILT 2026-08-18

`WBP_ConversionMenu`, opened by interacting with a station. Header, recipe list, ingredient column, Craft button,
job list and the station inventory.

### Panel layout

Header (station name + fuel gauge), a hairline rule, then three labelled columns — **RECIPES / MATERIALS /
QUEUE** — over the station inventory. Column weights are 1.75 / 1.1 / 0.95. The Craft button sits at the bottom
of the MATERIALS column.

### What the recipe row shows

`UConversionRecipeVM` computes six fields. The row used to show one. It now shows four:

| Field | Shown as |
|---|---|
| `DisplayName` | row label, left aligned |
| `ResultIcon` | 30px icon, left of the label |
| `CanCraft` | drives `bIsEnabled` on the row — uncraftable rows dim |
| `ReasonItCant` | small italic line under the label |
| `IsLockedByTag` | drives `ReasonText` visibility — collapses the line on unlocked rows |
| `TimePerBatchSeconds` | **not shown** |

Selecting a row calls the `SelectRecipe` function graph, which fills the ingredient column with that recipe's
`Ingredients` and sets the Craft button's enabled state. This is a **Blueprint function graph, not an MVVM
binding** — the panel uses both systems, so checking one and concluding is a mistake.

Confirmed on screen: clicking *Smelt Metal* fills MATERIALS with the ore icon and a `0 / 2` have/need readout.

### Selected state

The selected row gets a slightly lighter plate and a 3px brass bar on its left edge. Driven by
`BP_OnItemSelectionChanged` from `IUserListEntry` — no `CommonButtonBase` reparent needed.

Hover is a separate, subtler plate driven by `OnMouseEnter` / `OnMouseLeave`. It is a **separate widget** from the
selection plate on purpose: sharing one would make mouse-leave wipe the selected look. Measured values —
ground (34,34,33), hovered (41,40,39), selected (59,57,52), brass bar (140,127,101).

### What the station viewmodel offers and nothing displays

`UConversionStationVM` also exposes `UsesFuel`, `FuelFraction`, `IsLit`, `AutoRepeat` and `SelectedBatchCount`.
**None of these appear in the UI.** No fuel gauge, no lit indicator, no batch stepper, no auto-repeat toggle. The
C++ is finished; the widgets do not exist. This needs no engine work, only wiring.

### Station name

The header derives from the station's first gameplay tag — `Itemization.Station.CraftingBench` becomes
"Crafting Bench". That is a fallback, not authored text. A designer-set `FText` on the station component is the
right answer and needs a rebuild.

### The queue row

`WBP_JobsRow` shows icon, name, time remaining, batch count, and a stall reason (driven by
`IsStalled → Visibility`, so a job blocked on fuel says why instead of appearing to hang).

A running job shows a **progress bar**, driven by `UMythicBarWidget::BindToFloatField(vm, "Progress")` from the
row's `OnListItemObjectSet` graph. The station's **fuel gauge** in the header uses the same widget bound to
`FuelFraction`. See [[Unreal Systems]] for the bar widget itself.

`IsActive` and `CanCancel` are still unbound — **there is no way to cancel a queued job.**

### Traps found here

- Binding a texture to a `UImage`'s `Brush` overwrites `ImageSize`, so icons render at native size. Wrap in a
  `SizeBox`; `Brush.ResourceObject` looks like it binds and then fails at compile.
- Both the menu and the recipe row had an **empty `EventTick`**. An implemented tick with nothing wired still
  ticks. On a list row it costs per row.
- Deleting a widget empties the `self` pin of setter nodes that targeted it, and an empty `self` pin means the
  whole blueprint. Compiles clean, breaks at runtime.
- An empty text block still reserves a full line. `ReasonText` was making every recipe row 81px tall.
- **Recompiling a list entry widget while PIE runs empties the list permanently.** Restart PIE before believing
  you broke it.
- Three separate widgets here had an `EventTick` with nothing wired to it. An implemented tick still ticks.

## Station inventory groups — FIXED 2026-08-18

The crafting bench could not craft anything. Every job stalled on **"Out of fuel"** and there was nowhere to put
fuel. The cause was one missing group in a data asset.

Station inventory slots are built by `UMythicInventoryComponent::InitializeSlots` from an `UInventoryProfile`.
`IP_Crafting` defined **only** `Inventory.Group.Station.Output`. `EnsureFuel` looks for slots tagged
`Inventory.Group.Station.Fuel`, found none, and failed forever.

`IP_Crafting` now defines both:

| group | slots | player can put | player can take | order |
|---|---|---|---|---|
| `Inventory.Group.Station.Fuel` | 2 | **yes** | yes | 0 |
| `Inventory.Group.Station.Output` | 10 | no | yes | 1 |

The station panel shows these as **Fuel** and **Output** tabs.

There is deliberately **no Input or Catalyst group**. Ingredients come from the interacting player
(`GatherProviderInstances`), not from station input slots — those tags exist for auto-stations.

**Where slot groups actually come from:** `AddSlot(SlotDefinition, Count)` does *not* set a slot's `GroupTag`. Only
`InitializeSlots` does, reading the profile. Grepping for `AddSlot` to find how a station is configured is a dead
end — read the `UInventoryProfile` asset.

## The loop, verified end to end — 2026-08-18

Played as a player would: gave Wood and MetalOre, opened the station, opened the inventory beside it, switched to
the **Resources** tab, **dragged Wood into the fuel slot**, selected Smelt Metal, pressed Craft.

The queue row filled its progress bar with "1s" remaining and no stall text. On completion, fuel went **20 → 18**
and a **Metal ingot appeared in the Output tab**.

The fuel number is the proof: 8 second recipe, Wood burns 4 seconds per unit, so exactly 2 Wood per batch. The job
consumed fuel at the authored rate rather than merely looking busy.

**The inventory and the station are meant to be open together.** Inventory holds HUD grid columns 0-3, station
panels hold 4-6 — adjacent, not overlapping, so you can drag between them.

### Fuel is per recipe

`Smelt Metal` needs **Wood**, 4 seconds of burn per unit, against an 8 second duration — two Wood per batch. Fuel
is declared on the recipe's `Process.AcceptedFuels`, not on the station, so different recipes at the same station
can burn different things.

## Known gaps

- **`Recipe_Apple`'s design is still nonsense** — two Schematic_Apple in, one Apple out, ten Oil to burn. Only its
  id and XP were corrected; the recipe itself is owner placeholder content and was left alone.
- **No station requires a tag.** `BP_CraftingStation` has an empty `tags` array and every recipe has an empty
  `stationTagQuery`, so any station can run any recipe. A forge should be needed for smelting.
- **Item world meshes still need art.** Every item now has an icon (generic per-type placeholders), but 21 items
  have no `worldMesh`. They fall back to `BP_WorldItem`'s component mesh, which is now a neutral box — see
  [[Item]] for the toy-cow story.
- Cooking has a `Itemization.Recipe.Cooking` tag and a nourish-value system, but no authored dishes.
- ~~No recipe is gated behind the known-set.~~ **Corrected 2026-08-18.** Gating is live. The station panel shows
  *Forge Obsidian Blade* dimmed with "Requires a schematic you have not learned", driven by
  `UConversionStationComponent::EvaluateEligibility` via `UConversionRecipeVM::RefreshFor`. It is sparse — one of
  eight recipes on the crafting bench — but it is not empty. See [[Unlocks]].

## Related

[[Resource]] · [[Proficiencies]] · [[Item]] · [[Loot]]
