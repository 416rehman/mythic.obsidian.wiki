#gameplay

# Skill

**There is no separate "skill" system.** This note exists only to point you at the right one,
because the word has been used for three different things.

| If you meant | Go to |
|---|---|
| Skill tracks you level by doing things | [[Proficiencies]] |
| Q/E actives with cooldowns (Dash, Cleave, Nova) | [[Ability]] |
| Static passives you slot | [[Perk]] |

There are **no skill points** and no skill tree. Things that used to be written as "skill
purchases" — a second ability slot, extra rune slots, bigger backpack, fast travel — are
**[[Proficiencies|proficiency]] milestone rewards**. You earn them by doing the activity, not by
spending a currency.

## Naming mismatch in the code

The C++ component that handles the Q/E actives is called `UMythicSkillLoadoutComponent`, and its
tags are `Skill.Cleave`, `Skill.Evade` and so on. Those are **Abilities**. The naming is
historical and should be renamed to Ability when someone has a safe window for it — renaming
gameplay tags needs redirects, so it is not a free change.

## Related

[[Proficiencies]] · [[Ability]] · [[Perk]] · [[Level]]
