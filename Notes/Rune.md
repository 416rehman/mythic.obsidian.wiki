#gameplay

# Rune

Live since 2026-08-17. 18 runes authored and bound to the player state.

A rune is a static, always-on passive. You slot it into one of up to **4 slots**. No tree, no
ranks, no points. Just which rune sits in which slot.

**You start with one slot and earn the other three.** Slots come from [[Proficiencies|proficiency]]
milestones, quest rewards, or tag-unlock rules — never from hitting a level. Player level is a
derived readout of proficiency progress, not an earned currency, so it does not gate core
systems. See [[Level]].

Specific runes are earned the same way: a rune has to be unlocked into your pool before you can
slot it.

How it differs from its neighbours:

- [[Talent]] — a passive built into a high-rarity weapon. You do not choose it, you find the weapon.
- [[Ability]] — an active on Q or E with a cooldown.
- [[Affixes]] — rolled numbers on an item.
- **Rune** — a passive you pick, and keep until you change it.

---

## Rule: runes should interact, not stack

18 flavours of "+X%" is a spreadsheet, not a build. Every rune below points at another system, so
picking one changes what else is worth picking.

**The list below is the current set, not a final list.** It is being expanded substantially.

### Offense — picks which [[Reactions and Status Combos|reaction]] you can start

| Rune | Effect | Why it matters |
|---|---|---|
| Kindling | +15% Burn on hit | opens Rupture and Toxic Bloom |
| Frostbite | +12% Freeze, +10% Slow on hit | opens Shatter and Deep Freeze |
| Venomancer | +18% Poison on hit | opens Toxic Bloom |
| **Opportunist** | **+25% damage vs status-afflicted** | multiplies every rune above |
| Giant Slayer | +20% vs Superior and above | only useful because enemy tiers exist |
| Executioner | +35% crit damage | crit build |
| Duelist | +8% crit chance | crit build |
| Warbringer | +20% ability damage | [[Ability]] build |

Opportunist is the centre of gravity on purpose. Alone it is mediocre. With any status applier it
is the best rune in the game. Players find that out by noticing, not by reading.

### Defense — answers to what the world throws at you

| Rune | Effect |
|---|---|
| Ironhide | +15 Armor, −8% incoming damage |
| Bulwark | +50 Max Shield, +2 shield regen |
| Vampiric | +3 life per hit, +25 life per kill |
| **Unbreakable** | +15% Burn/Bleed/Poison/Stun resistance |
| Evasive | +7% dodge |

Unbreakable answers Molten and Frozen elite enemies. Resistance raises the buildup threshold, so
status-heavy elites stop chain-stunning you. Worth little until the world starts throwing
elemental elites at you, and a lot after that.

### Utility — trade power for something else

| Rune | Effect |
|---|---|
| Windrunner | +15% sprint speed, +20% stamina cost reduction |
| Quickened | +12% cooldown reduction |
| Treasure Hunter | +20% rarity find, +15% quantity find |
| Scholar | +25% [[Proficiencies|proficiency]] XP |
| Attuned | +3 Resolve |

These are the agency picks. With only 4 slots, taking Treasure Hunter or Scholar means choosing to
be weaker in a fight to progress faster. That trade is the point.

---

## Reactive designs, not yet built

These are stronger than flat modifiers because they pay off when something happens. Most need a
trigger or a stacking counter rather than a plain infinite effect, so they need code — worth
building, because triggered passives are where build identity comes from.

| Name | Effect |
|---|---|
| Rage | +15% damage while below 50% health |
| Regeneration | Regenerate 2% max health per second |
| Second Wind | Below 25% health: +15% move speed, +30% attack speed for 5s |
| Vampirism | 20% chance on hit to restore 2% max health |
| Stonestance | +25% armour after standing still 3s |
| Harvest | On kill, heal 15% of the target's max health over 5s |
| Reckoning | Crits stack +2% damage, up to 10 stacks |
| Empowerment | After an ability, your next basic attack deals +15% |
| Quickfoot | Dodging grants +30% move speed for 3s |
| Determination | Below 30% health, gain a shield worth 20% max health for 5s |
| Predator | On kill, +10% attack speed for 5s |
| Nimble | +10% move speed, −15% damage from area effects |
| Fortitude | Taking damage stacks +2% damage reduction, up to 10 |
| Aegis | On taking damage, gain a shield worth 10% of it for 5s |
| Retribution | After taking damage, your next ability deals +10% |
| Vigilance | After an ability, your next basic attack has a 25% crit chance |
| Endurance | +20% max health |

Cut as near-duplicates: Expertise, Resilience, Punishment, Tenacity, Concentration. Each repeated
one of the above with smaller numbers.

**Design note.** An affix raises a number. A rune should change what you do.

---

## Implementation

- Pool: `/Game/Mythic/Progression/Perks/DA_PerkPool_Default`, bound to the rune component on
  `BP_PSMythic`.
- Each payload is an **infinite** effect with **fixed** magnitudes. No SetByCaller.
- Chance attributes clamp to 0–1, so on-hit chances are written as fractions.

**Naming debt:** the C++ is still called `UMythicPerkComponent` with `Perk.*` tags, and the assets
are still under `.../Perks/`. That is one system with an old name, not two systems. Renaming the
tags needs redirects, so it is a deliberate job rather than a free change.

## Still missing

- No rune icons.
- No rune selection UI. Runes work, but you can only reach them from code right now.

## Related

[[Build Systems]] · [[Talent]] · [[Ability]] · [[Affixes]] · [[Attribute]] ·
[[Reactions and Status Combos]] · [[Proficiencies]] · [[Level]]
