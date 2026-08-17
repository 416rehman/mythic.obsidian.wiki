# Reactions and Status Combos

> Status: **live** as of 2026-08-17 (loop iter 65). Six authored rows, zero code changes.

The status/reaction matrix is the densest source of emergence in the game. It is pure
config — no assets — and it turns six debuff types into a combinatorial space the player
explores rather than memorises.

## Buildup is a resource, not a counter

Every status arrives as **buildup** on a 0–100 scale (threshold = `100 + Resistance × 2`).
Buildup now **decays at 6/second**, so a full bar sheds in ~16.7 s.

That number is a design decision, not a default:

- Too fast, and no co-op partner can ever coordinate a detonation.
- Too slow (and `0.0` — never decaying — was the shipped default) and every status
  eventually procs on its own. The matrix degenerates into "everything is always on
  fire", which is noise, not decision-making.

At 6/s, partially building a status is a **commitment**. You either follow up or you
lose it. That is what makes the reaction a choice.

## Sequence order matters

This is the core trick. The same two elements in opposite order give **different**
payoffs, so the matrix cannot be reduced to a lookup table — it has to be explored.

| Reaction | Existing | Incoming | Payoff | Role |
|---|---|---|---|---|
| **Rupture** | Bleeding | Burning | ×1.60, both consumed | single-target burst |
| **Blood Boil** | Burning | Bleeding | ×1.35 + Bleed in 250 cm | crowd spread |
| **Shatter** | Frozen | Stunned | ×2.00, Frozen spent, **stun still lands** | apex burst + lockdown |
| **Brittle** | Frozen | Bleeding | ×1.45 | second outlet for Frozen |
| **Toxic Bloom** | Poisoned | Burning | ×1.15 + Poison in 300 cm | crowd clear |
| **Deep Freeze** | Slowed | Frozen | Slow → hard Freeze | control upgrade, not damage |

Design notes:

- **Rupture vs Blood Boil** is the teaching pair. Bleed-then-Burn and Burn-then-Bleed
  are both good and *not the same*. A player who notices this starts thinking in
  sequences.
- **Brittle** exists so Freeze is never a dead end. Without it, a player with no stun
  source finds Frozen useless and stops applying it — a dead branch in the matrix.
- **Deep Freeze** deliberately pays **no** damage bonus. Not every reaction should be
  damage; some should be control. This keeps Slow relevant.

## The co-op loop

Five of six rows set `bCrossActorDetonation` with an `AssistBonus`. When the status being
consumed was applied by a **different player** than the one detonating it, the reaction
pays extra and credits combat XP back to the **original applier**.

So "you chill, I shatter" is not a scripted co-op mechanic — it falls out of two players
using their own kits near each other, and the game pays them for noticing. The detonator
sees `GameplayCue.Reaction.Combo.Assist` fire (see [[Feedback and Game Feel]]), which is
how the loop becomes discoverable at all.

`Shatter` carries the largest assist bonus (0.40) because it is the hardest to set up:
someone must land Freeze, and someone else must land Stun, inside the decay window.

## What feeds the matrix

- **[[Skill]] choice.** The three weapon skills (Cleave / Nova / Dash Strike) all carry a
  full status mapping, so whatever the on-hit roll produces actually lands.
- **Perks.** `Kindling`, `Frostbite` and `Venomancer` raise the on-hit chance for a
  specific element — they are effectively "which reaction do I want to be able to start".
  `Opportunist` (+25% vs status-afflicted) is the keystone that makes all of them scale.
- **Monster elite affixes.** Molten / Frozen elites apply statuses *to the player*, so the
  matrix runs in both directions. `Unbreakable` is the counterplay perk.

## Related

[[Feedback and Game Feel]] · [[Ability]] · [[Attribute]] · [[Skill]] · [[Talent]]
