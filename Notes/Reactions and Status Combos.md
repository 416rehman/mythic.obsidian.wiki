# Reactions and Status Combos

Live since 2026-08-17. Six config rows. No assets, no code.

Hitting a target that already has one status with a second status triggers a reaction:
bonus damage, an extra status, or an area effect.

## Two status vocabularies. Do not mix them.

This is the single easiest thing to get wrong in this document set.

| | Verb form — **appliable** | Participle form — **readable** |
|---|---|---|
| Namespace | `Status.Type.*` | `GAS.Debuff.*` |
| The set | **Exactly six:** Bleed, Burn, Freeze, Poison, Slow, Stun | **Eight:** Bleeding, Burning, Frozen, Poisoned, Slowed, Stunned, Terrified, Weakened |
| What it is | What `StatusToApply` / `ApplyStatus` can put on a target. Each has a buildup attribute and a resistance | What a tag gate reads off a body. What the reaction rows below are keyed on |

Three consequences worth stating plainly:

- **There is no `Status.Type.Terrify` and no `Status.Type.Weaken`.** Terrified and Weakened are readable
  only. They are applied by an explicit damage-container mapping (`WeakenEffect` / `TerrifyEffect`), have
  no buildup and no resistance, and appear in **no reaction row**.
- **No buff can be applied by `ApplyStatus`.** The buff tags — `GAS.Buff.{Enlighten,Fortify,Haste,Healing,
  Invincible,Rage}` plus `GAS.Buff.Gameplay.{ConduitOfLightning,Gambit}` — live in a different space
  entirely. (`GAS.Buff.Enlighten` currently has no producer anywhere: the read exists, nothing grants it.)
- The reaction rows and the weather rows are both written in the **readable** vocabulary; the
  follow-up statuses they *apply* are written in the **appliable** one. That mixture is deliberate,
  and it is why the table below says "Bleeding" but Toxic Bloom applies `Status.Type.Poison`.

## Buildup is a resource

Statuses arrive as buildup on a 0–100 scale. The threshold is `100 + Resistance × 2` — and
**Resistance is clamped to 0–1**, so the threshold is only ever between 100 and 102. A resistance value
is a fraction, not a point total; it barely moves the bar. What resistance actually buys is elsewhere in
the damage pipeline.

**Stun and Freeze do not follow that rule alone.** Hard crowd control carries a per-target rolling window:
each successive stun or freeze inside the window needs a progressively higher effective threshold, and a
target can enter an outright hard-CC immunity state where the buildup rolls over and nothing lands. The
escalation is tier-scaled, deterministic and server-authoritative. Without it, a coordinated party could
perma-lock anything, boss included.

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
  whatever the on-hit roll produces actually lands. Reactions resolve off that explicit mapping,
  not off the buildup crossing — an ability with no mapping can never start one.
- **On-hit chance.** The eight `Apply*OnHitChance` attributes decide which reaction you can start.
  Anything that raises `IncreasedDamageToEnemiesUnderStatusEffects` makes all of them better.
  **NEEDS REVIEW:** this used to name Kindling, Frostbite, Venomancer and Opportunist as the [[Rune|runes]]
  that do this. All four are retired `GE_Perk_*` stat-boosters — perks are not a system (see
  [[Build Systems]]) and none of those names exists in the current rune set. Which runes now cover
  on-hit application is not established.
- **Enemy elite affixes.** Molten and Frozen elites apply statuses to you, so the table
  runs both ways. Molten applies **Burning**; the affix called Frozen applies **Slowed**, not Frozen.
  **NEEDS REVIEW:** "Unbreakable is the rune that answers that" — Unbreakable is another retired perk,
  and no current rune is known to fill that role.

## Related

[[Feedback and Game Feel]] · [[Weather and Combat]] · [[Ability]] · [[Rune]]
