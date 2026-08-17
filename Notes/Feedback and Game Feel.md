# Feedback and Game Feel

Live since 2026-08-17. Camera shake, rumble, sound and per-element VFX.

## Why this matters

If the player can't see a system running, it may as well be random. Random kills agency.
So the feedback layer isn't polish — it's how the player reads the simulation.

Every signal answers a question the player is actually asking:

| Player question | Signal |
|---|---|
| Did that land? | crit / kill-confirm punch |
| Why did nothing happen? | resisted / immune snap |
| Is this enemy set up for my combo? | per-status colour and shake |
| Did my teammate's setup pay off? | combo-assist cue on the detonator |
| Should I be here? | entering-danger rumble |
| Did my gamble pay? | one cue per corruption outcome |

## How it works

C++ fires a `GameplayCue.*` tag at the point the thing happens. A cue notify asset in
`/Game/Mythic/GAS/Cues/` decides what that feels like. They carry camera shake, rumble and
sound with no Blueprint graph.

Code and feel are separate. A designer can retune the whole game's feel without touching
C++.

## Shake signatures

14 shakes in `/Game/Mythic/VFX/Shakes/`. Each event feels different on purpose:

- Fast fine tremor = burn
- Slow heavy lurch, camera pulls in = freeze
- Slow and wide = stun
- Slow nauseous sway = poison
- Sharp sideways snap = immune or resisted. Reads as a deflection, not a hit.
- Roll plus a camera pop = kill confirm
- Biggest shake in the game = elemental reaction. That's the behaviour we want players to
  repeat, so it should be the loudest thing they ever feel.
- Low slow rumble = entering a more dangerous region
- Camera pulls out gently = discovery

Status shakes are single-instance, so five stacked statuses can't pile up and make people
sick.

## Multiplayer rules

A cue fires on an ability system component and every client hears about it. Shaking
everyone's camera because someone got burned would be wrong. So each element has its own
locality rule:

- **You did it** (crit, kill, resisted, immune, proc, combo assist) → only the player who
  did it feels it.
- **It happened to you** (status onsets, danger, all fishing beats) → only the afflicted
  player feels it.
- **It happened nearby** (elemental reaction, dungeon cleared, raise) → everyone feels it,
  falling off from 400 to 3000 cm.

Rumble follows the same rule and never plays in world space.

## Element colours

Shakes tell you what is happening to you. They don't tell you an enemy is Chilled — and
the co-op combo loop needs that.

So each status also spawns a coloured burst from `/Game/Mythic/VFX/Niagara/Status/`,
attached to the target so it follows them. The particle runs for **everyone** while the
shake stays local. Everyone sees every status. Only the afflicted player's camera moves.

Colours differ in brightness as well as hue, so they still read without colour vision.

| Element | RGB | Brightness |
|---|---|---|
| Freeze | 1.6 / 3.0 / 5.0 | brightest |
| Reaction | 5.0 / 1.2 / 4.0 | magenta, used nowhere else |
| Burn | 4.0 / 0.9 / 0.05 | |
| Stun | 3.2 / 2.4 / 0.2 | |
| Poison | 0.5 / 2.4 / 0.15 | |
| Slow | 0.25 / 1.4 / 2.2 | |
| Bleed | 2.2 / 0.02 / 0.06 | darkest |

Slow and Freeze are both cold colours, but they sit at opposite ends of the brightness
range, so they never look like the same state.

## Fishing

The fishing minigame has no HUD on purpose. Cues are the only feedback, which was the
project's biggest untested risk.

It now has ten beats: bite, hooked, surge start, surge end, reel, landed, record, line
break, escape, whiff. Each has its own shake and rumble. All local to the fisher.

Reel deliberately has no shake. It fires repeatedly and a shake per reel would be
unbearable. It uses rumble only.

With that in place, the minigame and fish stocks were turned on. Fishing is now an
ecology, not a vending machine. A spot has stock, catches drain it, and it refills while
you're away. Two players on one lake are competing over the same shrinking resource.

## Still missing

- **Status duration cues.** Code only fires the onset burst. A status is announced but has
  no lasting world tell.
- **Screen callouts** for level-up, achievements and quest complete. These currently fire
  server-side only, so clients see nothing until an OnRep or client RPC is added.

## Related

[[Reactions and Status Combos]] · [[Weather and Combat]] · [[Rune]] · [[Ability]]
