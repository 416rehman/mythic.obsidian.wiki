#gameplay

# Game Modifiers

> **NEEDS REVIEW — undated design, not behaviour.** There is no session-modifier system in the project. Nothing
> reads a per-session gathering-rate or rare-chance knob, and no settings object exposes one. Kept as the record of
> the intent; do not read it as shipped.

The game session should have modifiers that can be changed to finetune gameplay. Some examples include:
- Stone Gathering Rate: Higher number gives more stone when gathering stone,
- Rock Rare Resource Chance Rate: Higher number result in finding rare resources in rocks more frequently
- Wood Gathering Rate
- Tree Rare Resource Chance Rate
- Day Duration
- Night Duration

## What exists instead, as of 2026-08-20

- **Yield is a gameplay outcome, not a session dial.** How much a node gives comes from its resource tier
  (`FMythicGatherRules::TierYieldMultiplier`) and from how hard the area has been farmed
  (harvest pressure, floored by `MinYieldMultiplier`). See [[Resource]].
- **Day length is a developer setting, not a session option.** `LivingWorldSettings::DayLengthSeconds` defaults to
  1200 (20 real minutes = 1 game day) and drives NPC schedules and population spawning;
  `AMythicEnvironmentController::DayLength` drives the visible sky. There is no separate night-duration value.

If session modifiers are still wanted, the open question is where they would live — a game-state object the server
owns, or developer settings — and nothing in the project answers that yet.
