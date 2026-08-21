# Weather and Combat

Live since 2026-08-17. Seven config rows. No assets, no code.

Weather changes how much damage each element does. That makes the sky a tactical clock:
some combos are strong in rain, others in snow.

## The rows

Matching rows multiply together.

**`AddStatusTag` does not add a status — it adds buildup.** The named status gets one extra `+25`
increment through exactly the same threshold pipeline as an intrinsic on-hit proc, so it only becomes a
real status once the bar crosses (`100 + Resistance × 2`, roughly four procs from empty). Rain's shock
row does not hand you a free Slow; it hands you a quarter of one per hit.

Both columns are written in the **readable** `GAS.Debuff.*` vocabulary (Burning, Stunned, Frozen,
Poisoned, Slowed), not the appliable `Status.Type.*` one — see
[[Reactions and Status Combos]] for why those are two different sets. Only the six buildup-backed
statuses are mappable here; `Terrified` and `Weakened` have no buildup, so a row naming either is
ignored.

| Weather | Hit type | Effect | Why |
|---|---|---|---|
| Rain | Burning | ×0.75 | rain smothers fire |
| Rain | Stunned | ×1.25 **+ Slowed** | wet ground conducts and drags |
| Rain | Frozen | ×0.90 | rain isn't cold enough |
| Snow | Frozen | ×1.15 **+ Slowed** | cold helps cold |
| Snow | Burning | ×0.85 | |
| Clear | Burning | ×1.15 | dry air feeds fire |
| Overcast | Poisoned | ×1.10 | still air holds the cloud |

## What each weather is for

Each weather favours a different combo line. It is not a flat damage dial.

- **Clear is burn weather.** Burn is up, so Rupture and Blood Boil hit hardest. Open aggressively.
- **Rain is control weather.** Burn is punished. Stun is up and every stun hit also feeds Slow
  buildup. Slow feeds Deep Freeze, which makes Frozen, which sets up Shatter. Rain hands you a
  whole control chain you don't get in clear skies — you just have to land enough hits to fill
  the second bar as well as the first.
- **Snow is freeze weather.** Frozen is up and freeze hits also feed Slow buildup, so Shatter and
  Brittle are cheap to set up.
- **Overcast** is quiet. A small poison edge, so Toxic Bloom has a home.

The player sentence we want is "wait for the storm before I open with the shatter combo".

## How it connects

- Weather comes from `AMythicEnvironmentController`, already placed in `IslandMap_WP`.
- Fire builds are genuinely weaker in rain. That is what makes a second loadout worth having.
  *(Corrected: this used to name "the `Kindling` rune". There is no Kindling rune. It belonged to
  the superseded 23-rune proposal; the only Kindling left in the project is
  `UMythicPerkEffect_Kindling`, and Perks are a retired system. In the current 210-rune set the
  runes that key on weather are **Conduit Tap** (rain) and **Cold Hearth** (snow) — see
  `Docs/Design/runes/status.json`.)*
- Enemies apply statuses too, so weather cuts both ways. A Molten elite is less dangerous in rain
  (its aura applies Burn, and rain is burn ×0.75). **The affix called Frozen applies Slow, not
  Freeze** — its chill aura resolves `Status.Type.Slow` — and there is no weather row for Slowed,
  so snow does not make it worse. Weather sharpens the Molten elite and leaves the Frozen one alone.

## Cost

Resolved once per damage application, from one subsystem getter. No tick. No polling. No
replication. Clearing the config line reverts it completely.

## Related

[[Reactions and Status Combos]] · [[Rune]] · [[Feedback and Game Feel]] · [[Regions]]
