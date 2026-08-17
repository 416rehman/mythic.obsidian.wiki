#gameplay

# Trading

Vendors, prices, and why your reputation shows up on the price tag.

## The vendor

`AMythicVendor` is a storage container with priced buying and selling bolted on. It was fully written and
**completely unreachable** — no Blueprint subclass existed and none was placed. Gold had nowhere to go.

`BP_VendorGeneral` now stands beside the starting crafting station, across from the chests.

## How a price is worked out

Everything starts from the item's `Value`. From there:

1. **Buy** = Value × 1.25. **Sell** = Value × 0.4.
2. Multiply by your **reputation tier** with the vendor's faction.
3. Multiply by **living-world scarcity** for that item's economy axis (off by default).
4. Apply **haggling** from your Trading proficiency level.
5. Clamp so the buy price can never fall below the sell price. No money pump, at any combination of knobs.

### Reputation moves the price both ways

| Standing | You pay | You're paid |
|---|---|---|
| Hostile | ×1.35 | ×0.7 |
| Neutral | ×1.0 | ×1.0 |
| Friendly | ×0.9 | ×1.15 |

The village trader belongs to the **same faction that owns the village chests**. So the two halves of
[[Crime and Reputation]] meet at the till: find secrets and earn achievements and the shop gets cheaper; rob the
chests and the same shop starts gouging you. Nobody wrote that as a rule — it is one faction, one standing number,
and prices that read it.

### Trading trains trading

Every transaction grants Trading proficiency XP (0.25 per coin), and each Trading level shaves 0.4% off what you
pay and adds 0.4% to what you're paid. A trader who trades becomes a better trader. The pure fold floors the
discount at 50% of base and ceilings the bonus at 150%, and the sell rate is still clamped to at most item value.

## What it sells

Tools, healing potions, food, and bulk materials — the things you would otherwise grind for. It restocks every
10 minutes, but only once it has been cleared out. Same stock system the chests use ([[Crime and Reputation]]),
because a vendor **is** a container.

## Careful: a vendor is a container, so its stock has to be locked

This is the one thing that can go badly wrong here.

`AMythicVendor` inherits from the storage container, so the generic "move an item between inventories" path treats
an open vendor like an open chest. If the vendor's slots allowed taking, a player could **drag the entire shop out
for free** — no payment, no RPC, no crime.

So the vendor stock profile sets **both** `bCanPlayerTake` and `bCanPlayerPut` to false. Buying still works,
because the buy path moves the item itself rather than going through the player-move check. Every trade goes
through the vendor's own server functions, and nothing goes through a raw drag.

**Any new vendor must use `IP_VendorStock` or copy that rule.** A vendor built on a normal storage profile is a
free shop.

## Careful: faction is a runtime index, not a number you type

`VendorFaction` is a raw byte index handed out in whatever order factions register at runtime. Typing a number into
a Blueprint would silently price against whichever faction happened to land there.

Author **`VendorFactionTag`** instead — a normal gameplay tag like `Faction.AzrianRepublic`. The vendor resolves it
to the live index on BeginPlay. Leave it unset and reputation pricing stays switched off, which is the safe
default.

## Seven items were worth nothing

Since every price comes from `Value`, an item with `Value = 0` is free to buy and worthless to sell. A sweep found
seven, including a Rare healing potion, a Legendary axe and a **Mythic** weapon.

They now sit on the same ladder as everything else: Common 1–40, Rare 25–300, Epic 300–350, Legendary 480–550,
Mythic 900.

**When adding an item, set its Value.** A zero there is not a neutral default — it is a free item and a broken
sale.

## The trade screen

Opening a vendor pushes `WBP_VendorMenu`: the trader's name and your gold across the top, a standing line under
it, the shop's stock as a list, and your own bags below. It reuses `WBP_Inventory` for the bags, the same way the
crafting station's menu does, so it should feel familiar before you have read a word of it.

Each stock row shows icon, name, quantity, price and a Buy button. A row you cannot afford still shows its price
and tells you **how much more you need** — hiding the price would hide the goal.

### Every number comes from one place

The screen never works out a price. It reads a view model, and the view model asks the vendor. That means the
number on screen and the number the server charges are produced by the same code, so the UI can never promise a
price the server would refuse. The same rule applies to your gold: one function sums your purse, and both the
display and the charge call it.

### The standing line

The header says one of:

- *Friendly — you pay less, and they pay you more*
- *Neutral — standard prices*
- *Hostile — you pay more, and they pay you less*

and shows nothing at all if this trader does not price on reputation.

That line is the most important thing on the screen. Without it, robbing the village quietly raises prices and the
player never learns why. With it, the consequence is legible and you can decide whether the theft was worth it.

### Buying

Each row's Buy button asks the server for one unit. That is all it does — it never guesses the outcome, so a
client can't show itself an item it did not get. The screen redraws from whatever actually happened.

A row you cannot afford greys its button but keeps showing the price. If the shop is empty you get a plain
"Sold out. The trader restocks in time." rather than an empty box.

## Careful: a Blueprint graph can silently call the wrong function

This one bit twice and cost real time.

When a graph is written from script, a node is matched on the **function name alone** — the class it belongs to is
ignored. Asking for `VendorStockLineVM.GetDisplayName` bound to an unrelated engine function called
`GetDisplayName`, and it **compiled cleanly**. Renaming to `GetItemName` then bound to the inventory slot's
`GetItemName` instead.

So: any property on a view model that a graph will read needs a **globally unique** getter name. Ours are
`GetStockName` and `GetStockQtyText` for exactly that reason.

**Check the graph after writing it.** A successful compile proves nothing here — the wrong function type-checks
just fine.

### Selling

Under the shop's stock is a second list: **"They will buy"** — your own goods, each priced at what this trader
pays, each with a Sell button.

It is a separate list rather than making your bag slots clickable. Clicking an item in your bags already means
something everywhere else in the game, and it should not quietly change meaning because a shop is open.

**Worn gear is never listed.** Selling the sword in your hand by mis-clicking a row is not a decision anyone means
to make. Coin is not listed either — you cannot sell gold for gold.

Items the trader will pay **nothing** for still appear, greyed out. A trader refusing your stolen goods is
information. Hiding the row would just look like the game had lost your item.

### Buying and selling whole stacks

Every row has two buttons: one for a single item, and **"All (44)"** for the whole stack. The stack button hides
itself when there is only one of something, because a button that does the same thing as the button beside it is
just noise.

Two labelled buttons rather than shift-click. Shift-click is invisible to anyone who has not been told about it,
and a label that says "All (44)" needs no confirmation step — it already says exactly what will happen.

**Buying all is safe when you are short.** The trade rules clamp a purchase to whatever you can actually afford
and report it as a partial sale, so "All" means "as many as I can" rather than an error.

## Known gaps

- The standing line has no colour yet. The words carry the meaning, so this is polish.
- Buyback, repair and contraband all work server-side but have no screen.
- Living-world scarcity pricing is authored but switched off (`Elasticity` 0). Turning it on needs the item-to-axis
  map filled in.
- No blacksmith (`bCanRepair`), so repair is unreachable.
- No black-market fence and no banned goods, so smuggling is inert.
- The vendor is a barrel. It needs to be a person.

## Related

[[Crime and Reputation]] · [[Loot]] · [[Item]] · [[Proficiencies]] · [[Crafting]]
