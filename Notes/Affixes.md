#gameplay

# Affixes

Affixes are the random modifiers rolled onto gear. They are what makes one axe different from
another axe.

Distinguish from the neighbours:

- **Affix** — rolled, random, on any item. This note.
- [[Talent]] — a fixed passive built into a high-rarity weapon. Not rolled per drop.
- [[Rune]] — a passive you slot on your character, not on an item.
- **Monster affix** — the elite modifiers on enemies. Same word, different system. See [[Enemies]].

---

## How a roll works

Each affix definition has:

- an **attribute** it modifies,
- a **group** — prefix or suffix,
- an optional **applicability** query, so an affix can be restricted to certain item types.
  Empty means it can appear on anything,
- and a list of **tiers**.

Each tier has a minimum item level, a weight, a min and max roll, and a **name**. The name is
the point. A tier without a label is just a number.

Rarity decides how many affixes an item gets. Item level decides which tiers are reachable.

---

## The current weapon pool

Nine definitions: five prefixes, four suffixes.

| Prefix | Modifies | Tiers |
|---|---|---|
| Power | flat damage | Crude → Honed → Masterwork |
| Burn on hit | chance to ignite | Smouldering → Blazing |
| Bleed on hit | chance to cause bleeding | Jagged → Serrated |
| Freeze on hit | chance to chill | Frostbitten → Glacial |
| Poison on hit | chance to poison | Tainted → Venomous |

| Suffix | Modifies | Tiers |
|---|---|---|
| Critical chance | | of Precision → of Deadly Aim → of Assassination |
| Critical damage | | of Wounding → of Butchery |
| Ability damage | [[Ability]] hits only | of Mastery → of Dominion |
| Damage vs afflicted | targets with a status | of Opportunity → of the Vulture |

So a drop reads like **"Masterwork Axe of Assassination"** or **"Blazing Axe of Opportunity"**,
and the name tells you what it does.

---

## Why the status prefixes matter most

The four status prefixes are the load-bearing ones. They are how a *dropped weapon* gets into
the [[Reactions and Status Combos|reaction]] system.

Without them, only abilities and runes can apply statuses, so loot is disconnected from the
deepest system in the game. With them, finding a Blazing axe changes which combos you can
start. That is loot affecting strategy, not just numbers.

There is one prefix for each of Burn, Bleed, Freeze and Poison, so every reaction line is
reachable from a drop.

## The self-synergy trick

**"of Opportunity"** boosts damage against targets that already have a status. On its own it is
mediocre. On a weapon that also rolled a status prefix, it doubles up — the weapon applies the
status and then punishes it.

So a "Blazing Axe of Opportunity" is worth more than the sum of its two affixes, and nothing
tells the player that. They work it out by reading the name and noticing the numbers. That is
the kind of discovery the whole item system should aim for.

It is also the item-level echo of the `Opportunist` [[Rune|rune]], which means a player who found
that weapon has a reason to build into that rune, and vice versa.

---

## Crafting reads the same pool

Three verbs all read the affix pool, so authoring one asset lights up all of them:

- **Add affix** — rolls a new one onto an item.
- **Upgrade tier** — bumps an existing affix up a tier. Honed becomes Masterwork.
- **Corruption** — the gamble. See [[Item]] and the corruption outcome table.

That is why tier names matter for crafting too: "Honed → Masterwork" is a readable result. "+3
Power" is not.

---

## Rules worth keeping

- **A tier with weight 0 can never be picked.** Silent dead content.
- **Do not empty both the legacy affix map and the core affixes** on an item's fragment. The
  asset check errors out. Adding the tiered pool is additive and safe.
- Chance attributes clamp to 0–1, so roll ranges are fractions.

## Still to do

- Only weapons have a pool. Armour and accessories need their own, with defensive affixes.
- `JohnsWeapon` has no affix fragment at all, so it can never roll anything.
- No affix pool covers [[Rune]]s or gear sets yet.

## Related

[[Item]] · [[Item Composition]] · [[Talent]] · [[Rune]] · [[Ability]] · [[Enemies]] ·
[[Reactions and Status Combos]]
