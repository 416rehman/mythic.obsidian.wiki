#gameplay #itemization 
The player has an inventory that can be opened anytime.

The inventory has 3 sections:
- Equipment
- Backpack
- Hotbar

## Equipment Section

**Corrected 2026-08-20.** This used to read "4 slots: Head, Torso, Legs, Feet". That was only the
armour half. `DA_InvProfile_Player` carries **five** equipment slot groups:

- `Inventory.Group.Equipment.Armor`
- `Inventory.Group.Equipment.Weapon`
- `Inventory.Group.Equipment.Accessories`
- `Inventory.Group.Equipment.Tools`
- `Inventory.Group.Equipment.QuickPouch`

The armour group is the four gear slots the old text described —
`Itemization.Type.Equipment.Gear.{Head, Chest, Legs, Feet}`. Beside them the item type tree also
registers `Weapon.{Sword, Axe, Spear, Daggers, Sickle, Hammer}`, `Tool.{Pickaxe, Axe, Shovel,
Sickle}`, `Accessory.{Ring, Necklace, Amulet, Bracelet}` and `Artifact`.

Each group houses a corresponding type of [[Item]]. What you equip affects your stats, and
high-rarity gear may also carry a [[Talent]].

## The inventory panel is sized by a HUD grid cell — 2026-08-18

`BP_PCMythic::AddInventoryWidgetToHUD` creates `WBP_Inventory` and adds it as a child of
`MythicHUDLayout::GetInventorySlot`, which resolves to **`WBP_PlayerHUD:WidgetTree.GridPanel_138.GridSlot_16`**.

That grid cell decides how wide the inventory can be. The grid is **7 equal columns** (`columnFill` all 1), so at
1920 each column is ~274px.

`InventorySlot` was `column 0, columnSpan 3` = ~823px, while the content needs ~1040. It is now **`columnSpan 4`**
(~1097px). Column 3 was free — `SupplementarySlot`, which hosts station panels, starts at column 4.

**A `SizeBox` inside `WBP_Inventory` cannot fix this** — a SizeBox only sets *desired* size and a grid column never
allots more than its share. Change the span on the HUD grid instead.

Widening it revealed two things that had been clipped off-panel: the tab labelled "R" is **Resources**, and a
fourth tab, **Exploration**, was invisible entirely. The tabs observed on screen were Equipment / Consumables /
Resources / Exploration.

**Stale count, corrected 2026-08-20.** `DA_InvProfile_Player` defines **five** backpack groups, not four:
`Inventory.Group.Inv.{Equipment, Consumables, Resources, Exploration, Placables}`, backed by
`DA_InvSlot_{Equipment, Consumables, Resources, Exploration, Placable}`. **NEEDS REVIEW:** whether the
Placables tab is drawn and simply was not noticed in the 2026-08-18 pass, or is genuinely missing from
`WBP_Inventory`, has not been checked on screen.

The panel itself now has a background plate (`PanelPlate`, added 2026-08-18). Before that it had none at all, and
the green and red debug cubes in the level showed straight through the Accessories and Tools areas.
