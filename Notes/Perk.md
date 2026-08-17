# Perk

Live since 2026-08-17. 18 perks authored and bound to the player state.

A perk is a static, always-on bonus. You slot it into one of up to **4 slots**. No tree, no
ranks, no points. Just which perk sits in which slot.

**You start with one slot and earn the other three.** Slots come from quest rewards, proficiency
milestones, or tag-unlock rules — never from hitting a level. Overall level is a derived readout
of proficiency progress, not an earned currency, so it does not gate core systems. See [[Level]].

Specific perks are earned the same way: a perk has to be unlocked into your pool before you can
slot it.

Each slotted perk applies one infinite gameplay effect and removes it cleanly when unslotted.

How it differs from its neighbours:

- [[Talent]] — passive, built into a high-rarity weapon. You get it by finding the weapon.
- [[Skill]] — an active on Q or E with a cooldown.
- **Perk** — a passive you pick, and keep until you change it.

## Rule: perks should interact, not stack

18 flavours of "+X%" is a spreadsheet, not a build. Every perk below points at another
system, so picking one changes what else is worth picking.

**The 18 below are the current set, not a final list.** Add more as systems land.

### Offense — picks which [[Reactions and Status Combos|reaction]] you can start

| Perk | Effect | Why it matters |
|---|---|---|
| Kindling | +15% Burn on hit | opens Rupture and Toxic Bloom |
| Frostbite | +12% Freeze, +10% Slow on hit | opens Shatter and Deep Freeze |
| Venomancer | +18% Poison on hit | opens Toxic Bloom |
| **Opportunist** | **+25% damage vs status-afflicted** | multiplies every perk above |
| Giant Slayer | +20% vs Superior and above | only useful because enemy tiers now exist |
| Executioner | +35% crit damage | crit build |
| Duelist | +8% crit chance | crit build |
| Warbringer | +20% skill damage | [[Skill]] build |

Opportunist is the centre of gravity on purpose. Alone it's mediocre. With any status
applier it's the best perk in the game. Players find that out by noticing, not by reading.

### Defense — answers to what the world throws at you

| Perk | Effect |
|---|---|
| Ironhide | +15 Armor, −8% incoming damage |
| Bulwark | +50 Max Shield, +2 shield regen |
| Vampiric | +3 life per hit, +25 life per kill |
| **Unbreakable** | +15% Burn/Bleed/Poison/Stun resistance |
| Evasive | +7% dodge |

Unbreakable answers Molten and Frozen elite enemies. Resistance raises the buildup
threshold, so status-heavy elites stop chain-stunning you. It's worth little until the
world starts throwing elemental elites at you, and a lot after that.

### Utility — trade power for something else

| Perk | Effect |
|---|---|
| Windrunner | +15% sprint speed, +20% stamina cost reduction |
| Quickened | +12% cooldown reduction |
| Treasure Hunter | +20% rarity find, +15% quantity find |
| Scholar | +25% [[Proficiencies|proficiency]] XP |
| Attuned | +3 Resolve, the witchcraft pool |

These are the agency picks. With only 4 slots, taking Treasure Hunter or Scholar means
choosing to be weaker in a fight to progress faster. That trade is the point.

## Implementation

- Pool: `/Game/Mythic/Progression/Perks/DA_PerkPool_Default`, bound to the perk component
  on `BP_PSMythic`.
- Each payload is an **infinite** effect with **fixed** magnitudes. No SetByCaller. The
  perk component applies and removes them whole.
- Chance attributes clamp to 0–1, so on-hit chances are written as fractions.

## Still missing

- No perk icons.
- No perk selection UI. Perks work, but you can only reach them from code right now.

## Related

[[Talent]] · [[Skill]] · [[Ability]] · [[Attribute]] · [[Reactions and Status Combos]] · [[Level]]
