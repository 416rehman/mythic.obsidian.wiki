# Reactions and Status Combos

Live since 2026-08-17. Six config rows. No assets, no code.

Hitting a target that already has one status with a second status triggers a reaction:
bonus damage, an extra status, or an area effect.

## Buildup is a resource

Statuses arrive as buildup on a 0–100 scale. The threshold is `100 + Resistance × 2`.

Buildup now decays at 6 per second, so a full bar drains in about 17 seconds.

That number matters:

- Faster, and a co-op partner can't react in time to detonate your setup.
- Slower — and the shipped default was `0.0`, never decaying — means every status
  eventually fires on its own. Then everything is always on fire and nothing is a choice.

At 6/s you either follow up or you lose the buildup. That is what makes it a decision.

## Order matters

The same two elements in the opposite order give different results. That is the point —
you can't reduce the table to one best combo.

| Reaction | Existing | Incoming | Result | Role |
|---|---|---|---|---|
| **Rupture** | Bleeding | Burning | ×1.60, both consumed | single-target burst |
| **Blood Boil** | Burning | Bleeding | ×1.35 + Bleed in 250 cm | spread |
| **Shatter** | Frozen | Stunned | ×2.00, Frozen spent, **stun still lands** | burst + lockdown |
| **Brittle** | Frozen | Bleeding | ×1.45 | second use for Frozen |
| **Toxic Bloom** | Poisoned | Burning | ×1.15 + Poison in 300 cm | crowd clear |
| **Deep Freeze** | Slowed | Frozen | Slow becomes Frozen | control, no damage bonus |

Notes on the design:

- **Rupture and Blood Boil are the teaching pair.** Bleed-then-Burn and Burn-then-Bleed are
  both good and they are not the same. Once a player notices that, they start thinking in
  sequences.
- **Brittle exists so Freeze is never a dead end.** Without it, a player with no stun
  source finds Frozen useless and stops applying it.
- **Deep Freeze pays no damage bonus on purpose.** Not every reaction should be damage.
  This keeps Slow worth applying.

## Co-op

Five of the six rows credit an assist. If the status being consumed was applied by a
different player than the one detonating it, the reaction pays extra and gives combat XP
back to whoever applied it.

So "you chill, I shatter" isn't a scripted feature. It falls out of two players using
their own kits near each other, and the game pays them for noticing. The detonator sees
the combo-assist cue fire (see [[Feedback and Game Feel]]), which is how players find it.

Shatter has the biggest assist bonus (0.40) because it is the hardest to set up. One
player has to land Freeze and another has to land Stun before the buildup decays.

## What feeds it

- **[[Ability]] choice.** Cleave, Nova and Dash Strike all carry a full status mapping, so
  whatever the on-hit roll produces actually lands.
- **[[Rune]] choice.** Kindling, Frostbite and Venomancer each raise one element's on-hit
  chance. They decide which reaction you can start. Opportunist (+25% against
  status-afflicted targets) makes all of them better.
- **Enemy elite affixes.** Molten and Frozen elites apply statuses to you, so the table
  runs both ways. Unbreakable is the rune that answers that.

## Related

[[Feedback and Game Feel]] · [[Weather and Combat]] · [[Ability]] · [[Ability]] · [[Rune]]
