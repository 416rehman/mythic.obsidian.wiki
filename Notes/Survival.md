#gameplay

# Survival Needs

Hunger, thirst and cold. Deliberately light — this is not a survival game, it is a reason to carry
food, light a fire, and care about the weather.

## Turned on 2026-08-17

The whole system was **off**. `bSurvivalNeedsEnabled` was `false` (the C++ default), so the per-player
tick never started and Nourishment, Hydration, Warmth and Wetness sat at their defaults forever.

On top of that, all four threshold effects were unset. The header is explicit about what that meant:

> Unset = feedback-only (onset/relief callout, no numeric effect).

So even switched on, starving and freezing would have printed a message and done nothing.

Both halves are fixed. The system runs, and the four states now have real consequences.

## How it runs

Each PlayerState runs **one server-authoritative timer** at `SurvivalTickInterval` (2s). No Tick, no
per-frame work. It decays food and water, and nets warmth and wetness off the **existing** weather
and campfire/shelter tags — it does not invent its own weather.

Thresholds use a hysteresis band (`SurvivalHysteresisBand`, 0.05) so you do not flicker in and out of
a state at the boundary.

The effects are **Infinite** duration. The component holds the handle and removes it the moment you
recover, so nothing lingers.

The first time you ever hit a state, its glossary term is discovered in your codex. The game explains
"Starving" at the moment it first matters, not before.

## The four states

| State | Effect |
|---|---|
| **Starving** | Stamina regen −4 (10 → 6), outgoing damage −10% |
| **Dehydrated** | Stamina regen −5 (10 → 5), attack speed −10% |
| **Cold** | Attack speed −15%, sprint speed −15%, incoming damage +10% |
| **Well Fed** | Health regen +2, stamina regen +2 |

Each state pushes a different decision:

- **Starving** takes away your staying power and your punch. You can still fight, you just lose
  trades you used to win.
- **Dehydrated** hits endurance hardest. Water is the thing you run out of first and notice fastest.
- **Cold** makes you slow *and* brittle. That is the one that gets people killed, and it is the one
  a campfire or shelter fixes instantly.
- **Well Fed** is the carrot. It is the reason a stack of food is worth an inventory slot rather than
  something you drop for loot.

Fully stacked (starving, dehydrated and cold at once) leaves you at 1 stamina regen, −25% attack
speed, taking 10% more and dealing 10% less. Rough, but survivable, and the fix is always obvious.

Wetness raises the effective Cold threshold (`WetColdAggravation`, 0.10), so getting rained on makes
you get cold sooner. Weather already existed; this is what makes it matter.

## Why it is worth having

It links systems that already exist and were not talking to each other: weather, campfires, shelter,
cooking, farming and food items. None of those had a reason to matter before. Now a rainstorm is a
reason to go inside, a campfire is worth building, and cooked food beats raw.

It is also the cheapest possible version of that: one timer per player, no new subsystems.

## Tuning

Everything is in Project Settings → Game → Mythic Developer Settings → Survival.

- `bSurvivalNeedsEnabled` — master switch. Off returns the game to exactly its old behaviour.
- `SurvivalTickInterval` — 2s.
- `SurvivalHysteresisBand` — 0.05.
- `WetColdAggravation` — 0.10.
- The four `Survival*Effect` slots point at `/Game/Mythic/GAS/Survival/GE_Survival_*`.

Unset any effect to make that state feedback-only again.

## How you recover

Every state has a way out. That was checked before switching the system on, because a debuff you
cannot clear is just a broken game.

| Need | How you restore it |
|---|---|
| **Hydration** | Walk to water and drink. `GA_Drink` gives +25 and is granted in C++ by the field-activity component on every PlayerState — no setup needed. |
| **Nourishment** | Eat. **This one had to be built** — see below. |
| **Warmth** | Stand near a campfire (it carries a warmth aura) or get under shelter. |
| **Wetness** | Get out of the rain and dry off. |

### Eating had no effect on hunger

Food restored **Health**, not Nourishment. The Apple applied `GE_InstantHeal` and `GE_PeriodicHeal`
and nothing else, so eating did not feed you and Starving was a one-way trip.

`GE_Survival_Eat` now fixes that: Instant, `+Nourishment` via SetByCaller so each food supplies its
own value. The cooking system already computes `NourishValue x potency` per dish, so cooked meals can
feed that straight in when they are wired.

The Apple gives **+25 Nourishment** alongside its heal. Shrubs drop apples, so foraging feeds you —
gather, eat, keep moving.

## Known gaps

- Only the Apple grants Nourishment so far. Cooked dishes compute a nourish value but do not apply it
  yet.
- The numbers above are a first pass. They have not been played.
- No HUD readout for the four bars is wired here — the states announce themselves via callouts only.
- **Nothing outside this system reads the survival states.** `Status.Starving`, `Status.WellFed`,
  `Status.Dehydrated` and `Status.Cold` are granted here and consumed here. Outside
  `World/Survival/` the only other reference in the project is the codex term
  `Codex.Term.Status.Starving`. No ability, rune, affix or world gate keys off being starving or
  cold. So the layer is live but sealed: it changes your stats and nothing else in the game
  notices. Note also that `RequiredWorldTags` only resolves weather, time-of-day, season, rift
  modifiers and famine — a survival state put there would **fail closed**, so anything that wants
  to read one has to ride an event payload instead.

## Related

[[Weather and Combat]] · [[Resource]] · [[Attribute]] · [[Sleep]]
