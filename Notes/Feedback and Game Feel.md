# Feedback and Game Feel

> Status: **cue layer live** — shake + rumble + sound + per-element VFX.
> Implemented 2026-08-17 (loop iter 64), the first iteration with Unreal MCP reachable.

## The design rule

Emergent systems are only emergent **if the player can read them**. A simulation the
player cannot perceive is indistinguishable from randomness — and randomness kills
agency, because you cannot make an informed choice about a system you cannot see.

So the feedback layer is not "juice". It is the **readout of the simulation**. Every
signal below is chosen to answer one question the player is actually asking:

| Player question | Signal that answers it |
|---|---|
| Did that land? | [[Combat]] crit / kill-confirm punch |
| Why did nothing happen? | Resisted / Immune "clang" |
| Is this enemy set up for my combo? | per-status onset signature |
| Did my teammate's setup pay off? | Combo-Assist cue on the detonator |
| Should I be here? | Entering-Danger dread rumble |
| Did my gamble pay? | per-corruption-outcome cue |

## Channels

Cues are `GameplayCueNotify_Burst` assets in `/Game/Mythic/GAS/Cues/`. They carry
**camera shake + force feedback + sound** — no Blueprint graph, fully data-driven, so
they cost nothing when unauthored and are trivially re-tunable.

The C++ side fires `GameplayCue.*` tags at the systemic seam; the notify asset decides
what that *feels* like. Code and feel are fully decoupled — a designer retunes the
whole game's feel without touching a line of C++.

## Shake signatures — feel encodes meaning

14 `LegacyCameraShake` assets in `/Game/Mythic/VFX/Shakes/`. The signature is the
message, so two different systemic events never feel the same:

- **Fast + fine tremor** = fire/burn (55 Hz Perlin)
- **Slow + heavy lurch + FOV pull-in** = freeze (8 Hz, negative FOV)
- **Slow + wide + disorienting** = stun
- **Slow nauseous sway** (3 Hz Perlin, +FOV) = poison
- **Sharp lateral snap** (60 Hz, yaw-dominant) = immune/resisted — reads as a *deflection*
- **Roll + FOV pop** = kill confirm
- **Biggest of all** = elemental reaction — the combo payoff must be the loudest thing
  in the game, because that is the behaviour we want players to *discover and repeat*
- **Low 4 Hz Perlin dread** = entering a more dangerous region
- **Gentle FOV pull-out** = discovery/reveal (awe, not impact)

Status shakes set `bSingleInstance` so five stacked statuses cannot compound into
motion sickness.

## Multiplayer locality — the part that is easy to get wrong

A cue fires on an ASC; every client can hear about it. Shaking every player's camera
because *someone* got burned would be both wrong and nauseating. So each cue element
carries its own locality condition:

- **Your own agency** (crit, kill, resisted, immune, proc, combo-assist) →
  `InstigatorActor` + `LocalOnly`. Only the player who *did* it feels it.
- **Something happening to you** (status onsets, danger, all fishing beats) →
  `TargetActor` + `LocalOnly`. Only the afflicted player feels it.
- **A world event nearby** (elemental reaction, dungeon cleared, raise) →
  `Always` + `bPlayInWorld`, attenuated over 400→3000 cm. You feel it if you are
  close enough to care, and not otherwise.

Rumble follows the same rule and never plays in world space.

## Fishing is the stress case

The fishing minigame is deliberately **cue-only** — there is no minigame HUD. That was
logged as the project's biggest playtest unknown (risk R5). It now has ten distinct
beats: bite / hooked / surge-start / surge-end / reel / landed / record / line-break /
escape / whiff, each with its own shake+rumble signature, all `TargetActor` `LocalOnly`.
Reel deliberately has **no shake** (it repeat-fires — a shake per reel would be
unbearable) and uses rumble alone.

With that feedback in place, `bFishingMinigameEnabled` and `bFishStocksEnabled` were
turned on. Fishing is now an **ecology**, not a vending machine: a spot has stock,
catches deplete it, exhaustion drops you to the trash table, and the spot regenerates
while you are away. Two players fishing the same lake are in genuine competition over a
shared, depleting commons — the same tragedy-of-the-commons pattern as
[[Resource]] harvest pressure.

## Element colours — see everyone's state, feel only your own

The shakes tell *you* what is happening to *you*. But the co-op combo loop needs you to
read an **enemy's** state: an enemy that is Chilled must not look like one that is not,
or "you oil, I ignite" is undiscoverable.

So each status onset also spawns a coloured Niagara burst
(`/Game/Mythic/VFX/Niagara/Status/`), attached to the target so it follows a moving
actor. Crucially the **particle element runs on the default `Always` condition while the
shake stays `LocalOnly`** — so every player sees every status, and only the afflicted
player's camera moves.

Colours are HDR (values >1 bloom) and deliberately spread across **luminance as well as
hue**, so they remain separable without colour vision:

| Element | RGB | Relative brightness |
|---|---|---|
| Freeze | 1.6 / 3.0 / 5.0 | brightest |
| Reaction | 5.0 / 1.2 / 4.0 | magenta — a hue used nowhere else, so a reaction is unmistakable |
| Burn | 4.0 / 0.9 / 0.05 | |
| Stun | 3.2 / 2.4 / 0.2 | |
| Poison | 0.5 / 2.4 / 0.15 | |
| Slow | 0.25 / 1.4 / 2.2 | |
| Bleed | 2.2 / 0.02 / 0.06 | darkest |

Slow and Freeze are both cold hues but sit at opposite ends of the brightness range, so
the two never read as the same state.

## Still open

- Status **duration** cues (the code fires `.Onset` bursts only; a looping cue would
  need the status apply/remove seam to add/remove a duration cue). Today a status is
  announced at onset but has no persistent world tell.
- Screen-space callouts for level-up / achievement / quest complete — these currently
  broadcast server-only and need an OnRep or client RPC before a client sees anything.

## Related

[[Ability]] · [[Attribute]] · [[Crime and Reputation]] · [[Death]] · [[Resource]] · [[Skill]]
