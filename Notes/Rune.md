#gameplay

# Rune

**Runes and [[Perk|Perks]] are the same system.** Two names for one thing: a static, always-on
passive you slot into a limited number of slots. See [[Build Systems]] for the canonical list.

Use whichever name reads better in-world. The mechanics are identical, the slots are shared, and
there is only one pool.

## Corrections to the old design

Two things in the original write-up no longer hold:

- **"Unlocks at level 15"** and **"every time you level up, the next rune unlocks"** — no.
  Player level unlocks nothing. Slots and specific perks come from proficiency milestones and
  quests. See [[Level]].
- **"Up to 5 equipped"** — the shared perk/rune slot count is **4**, and you start with 1.

The archaeologist quest hook is still good — that is a fine way to hand the player their first
extra slot.

---

## Designs originally written as runes

These are all valid [[Perk]] designs. Most need a trigger or a stacking counter rather than a
flat attribute modifier, so they need code beyond a plain infinite effect — worth building,
because triggered passives are where build identity comes from.

| Name | Effect |
|---|---|
| Rage | +15% damage while below 50% health |
| Regeneration | Regenerate 2% max health per second |
| Second Wind | Below 25% health: +15% move speed, +30% attack speed for 5s |
| Vampirism | 20% chance on hit to restore 2% max health |
| Bulwark | +25% armour after standing still 3s |
| Harvest | On kill, heal 15% of the target's max health over 5s |
| Reckoning | Crits stack +2% damage, up to 10 stacks |
| Empowerment | After an ability, your next basic attack deals +15% |
| Evasive | Dodging grants +30% move speed for 3s |
| Determination | Below 30% health, gain a shield worth 20% max health for 5s |
| Predator | On kill, +10% attack speed for 5s |
| Nimble | +10% move speed, −15% damage taken from area effects |
| Fortitude | Taking damage stacks +2% damage reduction, up to 10 |
| Aegis | On taking damage, gain a shield worth 10% of it for 5s |
| Retribution | After taking damage, your next ability deals +10% |
| Vigilance | After an ability, your next basic attack has a 25% crit chance |
| Endurance | +20% max health |

Trimmed from the original list: Expertise, Resilience, Punishment, Tenacity and Concentration
were weaker duplicates of Empowerment, Fortitude, Retribution, Aegis and Vigilance. Keep one of
each pair.

**Design note.** Most of these are reactive — they pay off when something happens to you or
because of you. That is the right instinct for this system, and it is what separates a perk from
an affix. An affix raises a number. A perk should change what you do.

## Related

[[Perk]] · [[Build Systems]] · [[Ability]] · [[Level]] · [[Proficiencies]]
