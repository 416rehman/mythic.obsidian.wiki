#gameplay

How the world remembers what you did. Every entry here is **server-authoritative** and feeds the same
witness → notoriety → guard pipeline, so the systems compose instead of each inventing its own consequence.

## The pipeline

```
player act ──▶ SubmitAction ──▶ witness perception ──▶ crime queue
                                (who could actually see it?)      │
                                                                  ▼
                                              notoriety per player, per faction
                                                                  │
                                            crosses the hostile threshold
                                                                  ▼
                                                        guards dispatched
```

Witness perception is **range-scaled by stealth** — sneaking or crouching shrinks both the broad-phase query and
the narrow-phase cell gate, so an unseen act never enters the queue. A crime with no witness is not a crime.

The queue is drained by a repeating 2 s timer (never a Tick), bounded per drain, so a crime spree degrades
gracefully instead of spiking the frame.

## Criminal acts

| Act | Trigger | Moral vector |
|---|---|---|
| **Murder** | Killing a living-world NPC | Violence, keyed to the victim's faction |
| **Theft** | Taking an item **out of an owned container** (chest / stall / corpse) and into your own bags | Property |
| **Lockpicking** | Picking an owned lock | Property |
| **Trespass** | Entering a territory cell whose dominant faction you are Hostile toward | Authority −0.4 / Loyalty −0.2, non-violent |

Ownership is a stamp (`UMythicOwnershipComponent`) on the container/door actor. **Unowned world containers are not
theft** — looting a bandit camp's supplies is free, robbing a townsperson's chest is not. One code seam covers every
container move, so there is no "safe" route around it.

Master switch: `bOwnershipCrimeEnabled`. Unstamped actors ⇒ inert.

## Virtuous acts

Consequence runs both directions — the moral axes are signed, not a rap sheet.

- **Mercy** — reviving a downed ally submits a Mercy +0.8 / Violence −0.3 act through the *same* witness pipeline.
  Nearby NPCs perceive the good deed; compassionate factions approve, cruel ones scorn. This is also the only act
  that reaches the **companion loyalty-reward** branch, so reviving allies is how you build companion bonds.

## Acquaintance — NPCs remember *you*

Separate from faction standing: a per-player, per-NPC warmth ledger (`UMythicAcquaintanceComponent`, PlayerState
resident, replicated owner-only because your social memory is private).

Interactions that move warmth:
- **Met** — opening a conversation
- **Traded** — completing a real vendor buy/sell (a rejected or zero-unit trade builds nothing, so warmth cannot be
  farmed by spamming unaffordable offers)
- **Killed** — killing an NPC (also feeds mourning)

Warmth resolves to an `Npc.Warmth.*` tier tag that is injected into the tag set authored dialogue graphs evaluate,
so writers gate lines on familiarity with no dialogue-core changes. The ledger is bounded (LRU ~64) and persisted.

## Reputation reshapes the world

Party renown and active vendettas feed the ambient encounter mix — a notorious party meets different things on the
road than an unknown one. Encounter templates opt in via `RequiredReputationBand`; unauthored bands are inert.
Master switch: `bReputationEncountersEnabled`.

See also: [[NPC]], [[Governments]], [[Regions]]
