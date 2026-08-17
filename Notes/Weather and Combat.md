# Weather and Combat

> Status: **live** as of 2026-08-17 (loop iter 66). Seven authored rows, zero assets, zero code.

Weather used to be wallpaper. It is now a **tactical clock**: the sky decides which
[[Reactions and Status Combos|combo line]] is currently strongest, so a player either
adapts their loadout or waits for the right weather.

## The rows

Matching rows multiply together. `AddStatusTag` adds buildup of a second status on top.

| Weather | Hit type | Effect | Reading |
|---|---|---|---|
| Rain | Burning | ×0.75 | fire is smothered |
| Rain | Stunned | ×1.25 **+ Slowed** | wet ground conducts and drags |
| Rain | Frozen | ×0.90 | rain is not cold enough to bite |
| Snow | Frozen | ×1.15 **+ Slowed** | cold amplifies cold |
| Snow | Burning | ×0.85 | |
| Clear | Burning | ×1.15 | dry air feeds flame |
| Overcast | Poisoned | ×1.10 | still, humid air holds the cloud |

## Why these rows and not others

The rows are chosen so each weather **favours a different combo line**, not so that
weather is a flat damage dial:

- **Clear = burn weather.** Burn is up, so `Rupture` (Bleed→Burn) and `Blood Boil`
  (Burn→Bleed) are the strong plays. This is "open aggressively" weather.
- **Rain = control weather.** Burn is punished, but Stun is up *and* now also applies
  Slow — and Slow is the input to `Deep Freeze`, which hardens into Frozen, which is the
  setup for `Shatter`. So rain quietly hands you a whole control chain that does not exist
  in clear skies.
- **Snow = freeze weather.** Frozen is up and also applies Slow, so `Shatter` and
  `Brittle` are cheap to set up.
- **Overcast** is the quiet one — a small poison edge, so `Toxic Bloom` has a home.

The intended player sentence is *"wait for the storm before I open with the shatter
combo"*. That is the whole design goal: a systemic clock the player learns to read and
exploit, with no quest, no tutorial and no scripting.

## Interaction with the rest of the sim

- Weather is driven by `AMythicEnvironmentController`, already placed in `IslandMap_WP`.
- Fire-heavy [[Perk]] builds (`Kindling`) are genuinely weaker in rain — which is what
  makes `Unbreakable`-style adaptive picks and a second loadout worth having.
- Monster elite affixes apply statuses too, so weather cuts **both ways**: a Molten elite
  is less dangerous in rain, a Frozen one worse in snow.

## Cost

Resolved once per damage application from a single subsystem getter. No tick, no polling,
no replication. Empty `Mods` is byte-identical to the old pipeline, so this is fully
revertible by clearing one config line.

## Related

[[Reactions and Status Combos]] · [[Perk]] · [[Feedback and Game Feel]] · [[Regions]]
