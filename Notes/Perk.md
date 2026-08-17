# Perk

> Status: **live** as of 2026-08-17 (loop iter 65). 18 perks authored, pool bound to the PlayerState.

A **Perk** is a static, always-on bonus the player slots into one of **4 character slots**,
unlocked at levels **1 / 5 / 10 / 15**. There is no tree, no ranks, no point economy — just
"which perk is in which slot". Each slotted perk applies one Infinite GameplayEffect and
cleanly reverses on unslot.

Distinguish from the neighbours:
- [[Talent]] — passive, innate to a **high-rarity weapon**; you get it by finding the weapon.
- [[Skill]] — an **active** on Q/E with a cooldown.
- **Perk** — a passive **you choose**, permanent until you re-slot it.

## Design rule: perks must interact, not stack

A perk list that is 18 flavours of "+X%" is a spreadsheet, not a build. Every perk here is
authored to point at *another system*, so choosing one changes what else is worth choosing.

### Offense — pick which [[Reactions and Status Combos|reaction]] you can start

| Perk | Effect | Why it matters |
|---|---|---|
| Kindling | +15% Burn on hit | opens Rupture / Toxic Bloom |
| Frostbite | +12% Freeze, +10% Slow on hit | opens Shatter / Deep Freeze |
| Venomancer | +18% Poison on hit | opens Toxic Bloom |
| **Opportunist** | **+25% damage vs status-afflicted** | **keystone** — multiplies every perk above |
| Giant Slayer | +20% vs Superior+ enemies | only meaningful because enemy tiers now exist |
| Executioner | +35% crit damage | crit axis |
| Duelist | +8% crit chance | crit axis |
| Warbringer | +20% skill damage | [[Skill]] axis |

`Opportunist` is the deliberate centre of gravity. On its own it is mediocre. Combined with
any status applier it is the strongest perk in the game — and the player finds that out by
noticing, not by being told.

### Defense — counterplay

| Perk | Effect |
|---|---|
| Ironhide | +15 Armor, −8% incoming damage |
| Bulwark | +50 Max Shield, +2 shield regen |
| Vampiric | +3 life per hit, +25 life per kill |
| **Unbreakable** | +15% Burn/Bleed/Poison/Stun resistance |
| Evasive | +7% dodge |

`Unbreakable` is the direct answer to Molten/Frozen elite affixes — resistance raises the
buildup threshold, so status-heavy elites stop chain-CCing you. It is a *reactive* pick:
worth little until the world starts throwing elemental elites at you.

### Utility — trade power for something else

| Perk | Effect |
|---|---|
| Windrunner | +15% sprint speed, +20% stamina cost reduction |
| Quickened | +12% cooldown reduction |
| Treasure Hunter | +20% rarity find, +15% quantity find |
| Scholar | +25% [[Proficiencies|proficiency]] XP |
| Attuned | +3 Resolve (the [[Battlecry]] / witchcraft pool) |

These are the agency picks: with only 4 slots, taking Treasure Hunter or Scholar is an
explicit decision to be **weaker in a fight** in exchange for progressing faster. That
trade is the point.

## Implementation notes

- Pool: `/Game/Mythic/Progression/Perks/DA_PerkPool_Default`, bound to the `PerkComponent`
  on `BP_PSMythic`.
- Each perk's payload is an **Infinite** GE with **fixed** magnitudes (no SetByCaller) — a
  hard requirement of the perk component, which applies and removes them wholesale.
- Chance attributes clamp to `[0,1]`, so on-hit chances are authored as fractions.

## Still open

- No perk **icons** and no perk **selection UI** — perks are live but currently only
  reachable programmatically.

## Related

[[Talent]] · [[Skill]] · [[Ability]] · [[Attribute]] · [[Reactions and Status Combos]] · [[Level]]
