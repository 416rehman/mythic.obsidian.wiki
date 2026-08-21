#gameplay 
When the player dies, some penalty is invoked upon the player.

## What actually happens (verified 2026-08-20)

**Nothing in your inventory is dropped or lost.** The penalty is a gold stake plus a corpse run.

- A personal **gravestone** spawns at the death site (`AMythicPlayerGravestone`, spawned by
  `MythicLifeComponent`). It caches a **stake** taken from your carried gold.
- The stake is **25% of carried gold**, scaled up to ×2 by [[Regions|regional danger]], floored at 10 and
  capped at your carried total. Even a zero-stake death still drops a marker.
- The gravestone lives **20 minutes**, then goes. It can be recovered by you **or by a party ally** —
  a partner can fetch it for you.
- The gold is only deducted once the stone actually exists, so a failed spawn can never vaporise your
  wallet.
- **XP loss is currently switched off.** The mechanism is real — `ApplyDeathPenalty` takes a fraction off
  your [[Proficiencies|proficiency]] XP and floors it at the current level's XP, so you genuinely cannot
  level down — but `DeathProficiencyPenaltyFraction=0.0` in `DefaultGame.ini`. Today you lose no XP at all.
  Read the ini, not the header.

> **Superseded — the original penalty design, kept as history.**
> Backpack dropping was never built, and the recovery window was 30 minutes rather than the 20 the
> gravestone actually uses. There is no NPC who sells your items back.
>
> - The backpack, not including the hotbar, is dropped at the location of death. This backpack can be retrieved physically within 30minutes, or the items can be recovered by paying an NPC money.
> - The equipped items and hotbar items are not lost.
> - They lose XP within their level (they do not level down)
> - They lose gold

---

## Corpses Have Consequences — the E4 triangle (IMPLEMENTED 2026-08-16)

A body left on the ground is not set dressing. Corpses feed two systems at once, and the player can relieve both by
looting, burying, burning, or simply moving on and letting decay finish.

```
        corpses rot
        /          \
       ▼            ▼
  SANITATION      CARRION
  settlements     predators
  lose Food       are drawn in
```

### Settlement arm — sanitation
Each simulation commit, every settlement is drained by the corpse-sanitation penalty measured around its centre.
Leaving a massacre to rot outside the gates literally **starves the town** — its Food reserve bleeds, which the
living-world sim then feels as population and morale pressure downstream.

The drain is metered: it goes through the same coalesced, per-tick-clamped queue that player deliveries use, so a
battlefield can't dump an unbounded famine in a single tick.

### Ecology arm — carrion
A wilderness cell with corpses in it:
- **raises its creature target** (more animals show up), capped so a corpse pile can never exceed the per-cell entity
  budget, and
- **amplifies scavenger species** in the weighted spawn pick, by `(1 + carrion)`.

Species opt in via `bIsScavenger` on their row. Unmarked species ignore corpses entirely.

The emergent result: a big fight makes the area *more* dangerous afterward. Clearing a bandit camp and walking away
seeds a predator problem; a hunter who guts everything and leaves builds their own ambush.

> **Perf note:** both consumers early-out in O(1) when no corpses are registered anywhere, so a clean world pays
> nothing for either system.

See also: [[Crime and Reputation]], [[NPC]], [[Regions]]
