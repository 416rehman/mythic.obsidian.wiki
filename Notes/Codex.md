#gameplay

# Codex

The in-game glossary and bestiary. It is how the game explains itself without a tutorial.

## Why it matters

A lot of Mythic's systems are invisible while you play. Armour reduces damage on a curve. Over-farming a patch
makes it yield less. Node tiers change how much a tree gives. Survival states quietly change your numbers.

None of that announces itself. The codex is the channel that does.

## Two halves

**Glossary** — terms. Each entry has a `termKey` tag, a name, and a definition. The code calls
`ServerDiscoverTerm` the first time a term becomes relevant to you, which unlocks the page and shows a toast.
Discovery is idempotent, so repeat encounters are free.

The important part is *when*: you learn what "Starving" means the first time you are starving, not in a tutorial
an hour earlier.

**Bestiary** — creatures, keyed by archetype rather than by individual enemy. It reveals in stages as you kill
more of a thing:

| Tier | Needs | Shows |
|---|---|---|
| Sighted | encountered — seen or fought, no kill required | silhouette + name |
| Basic | `KillThresholdBasic` kills, default **1** | portrait, lore, drop hint |
| Full | `KillThresholdFull` kills, default **10** | resistances and weaknesses |

**Corrected 2026-08-20.** This table used to read "Sighted / first kill", "Basic / 5 kills", "Full / 25 kills".
All three were wrong. Sighted is an *encounter*, not a kill — `FMythicBestiaryRules::TierForKills` takes a
`bEncountered` flag, so watching a creature is enough for the silhouette page. The two kill thresholds are
per-entry fields on `UMythicBestiaryEntry` (`KillThresholdBasic` = 1, `KillThresholdFull` = 10 by default), so
they are content knobs, not fixed numbers — a specific archetype can raise them.

That is knowledge as a reward for engagement. You learn what a thing is weak to by fighting it repeatedly, not by
reading a wiki.

## Authored 2026-08-17

The codex system was complete in C++ and had **zero content**. `DefaultCodexLibrary` was unset, so every lookup
resolved to an empty "???" page.

`DA_CodexLibrary_Default` now holds:

**Glossary (5)** — Starving, Dehydrated, Cold, Well Fed, Fishing.

These match the exact tags the code already discovers. The four survival terms are wired to
`UMythicSurvivalComponent`, so they unlock on first onset. Each definition explains the real effect and how to
clear it — see [[Survival]].

**Bestiary (3)** — Humanfolk (`Codex.Bestiary.Humanoid.Generic`), Bandit, Wild Beast.

`Humanoid.Generic` is the key all four NPC tier variants stamp, so Superior through Boss kills all feed the same
archetype page.

Resistances and weaknesses are **deliberately left blank**. That field is meant to hold the designed identity of an
archetype, and monster affixes are rolled fresh per spawn, so there is nothing fixed to publish. A blank is honest;
invented combat intel would not be.

### Bug fixed at the same time

`Pawn_Dummy` had no `codexBestiaryKey`, so Normal-tier kills recorded nothing at all. It now stamps
`Codex.Bestiary.Humanoid.Generic` like the other four.

## Adding an entry

1. Make a `MythicGlossaryEntry` or `MythicBestiaryEntry` data asset.
2. Set its `termKey` / `codexKey` to a **registered** tag that something actually stamps. An entry keyed to a tag
   nothing emits will never be seen.
3. Add it to `DA_CodexLibrary_Default`.

For bestiary keys, check what the pawn's `codexBestiaryKey` is set to, or what
`FMythicBestiaryRules::MakeBestiaryKeyFromOwnedTags` derives. They must match.

## Known gaps

- **No art.** Every silhouette, portrait and icon is unset, so pages are text only.
- Only three bestiary archetypes exist, and only one of them (Humanfolk) is stamped by anything in the world.
- Nothing explains armour, harvest pressure or node tiers yet. Those have no `Codex.Term.*` tags, so they would
  need tags registering before entries could be written.

## Related

[[Survival]] · [[Enemies]] · [[Loot]] · [[Attribute]]
