#gameplay #single-player

# Sleep

> **NEEDS REVIEW — this note is undated design, not behaviour.** Nothing in the project accumulates
> tiredness and nothing makes a player pass out. There is no fatigue value, no exhaustion threshold
> and no forced-sleep path anywhere in `Source/Mythic`. Treat everything below the line as a
> proposal that was never built.

## What is actually live

Resting exists, but as a **positive-only buff**, not as a need you have to service:

- `UMythicGA_Rest` — channel at a camp, then grant the party `Status.Rested`.
- `UMythicGE_Rested` — the one Rested effect. Its payoff is an **XP multiplier plus a duration**,
  both resolved from the camp's comfort tier (`ResolveRestBonus`).
- The homestead **bed** (`Comfort.Bed`) reuses the same effect at a higher comfort tier. One GE, one
  XP hook, two places to sleep.
- `MythicRestedXp.h` is the read seam: the proficiency-XP mint honours Rested and defaults to a
  neutral ×1.0 when it is absent.

So sleeping pays you. Not sleeping costs you nothing. The camping code calls this out explicitly as
the "survival-lite law" — Rested is positive-only by design.

---

## Design (unbuilt)

Their is a sleeping mechanic, as time progresses, the player becomes tired and they must sleep.

Players can sleep in the beds they place on their property, or if in the wild, they can set up camp and sleep there.
If they don't sleep, they will eventually pass out

**Unverified:** whether the fatigue-and-pass-out half is still wanted at all. It cuts against the
survival-lite law the camping and [[Survival]] systems were both built to, and against the
"positive-only" rule already encoded in the Rested effect. The place-to-sleep half — property beds
and wilderness camps — *is* built, via the homestead and campsite comfort tiers.

## Related

[[Survival]] · [[Weather and Combat]] · [[Level]]
