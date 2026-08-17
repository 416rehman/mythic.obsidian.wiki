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

---

## Ownership stamps — wired 2026-08-17

Stealing is now possible, because something in the world is finally owned.

`bOwnershipCrimeEnabled` was always `true` and the whole pipeline — witness, moral judgement, notoriety, guard
response — existed in C++. It fired nothing, because **no actor carried an ownership stamp**. A crime system with
nothing owned has no crimes.

`BP_CraftingStation` now carries a `UMythicOwnershipComponent` stamped `Faction.AzrianRepublic`, with `OwnerNpcKey`
left empty so it belongs to the faction rather than a named person. Looting it while an NPC can see you submits a
theft crime, which runs through the ideology thresholds already authored on all three factions.

### The axis this completes

| Direction | How |
|---|---|
| Renown **up** | Find secrets, complete achievements ([[Unlocks]]) |
| Renown **down**, notoriety up | Steal from owned property |

The same faction can end up as your patron or your problem, entirely from accumulated choices. Neither direction is
scripted — both fall out of what you do.

### Careful: Blueprint defaults do not reach placed instances

Adding a component to a Blueprint **does** push the component onto instances already in the level. Setting that
component's default value afterwards does **not**.

The placed crafting station had the component and read `ownerFactionTag = None` — the one station actually in the
world was unowned, and the crime would never have fired on it. It had to be stamped on the instance directly.

**Check a placed instance after any Blueprint default change.** The class default agreeing with you proves nothing
about the level.

## Chests — something worth stealing (2026-08-17)

One owned crafting station proved the chain fires. It did not make theft a thing you would ever do. Three owned
chests near the starting station do.

`BP_StorageChest` is a subclass of `AMythicStorageContainer` carrying a `UMythicOwnershipComponent` stamped
`Faction.AzrianRepublic`. Taking anything out of one and into your own bags submits a theft crime, exactly like
looting the station.

### The blocker was that containers could not contain anything

The container class was complete — replicated inventory, range gate, save/load, and the theft hook. But nothing in
the project ever put an item into one. A placed chest spawned empty and stayed empty.

The loot-reward path cannot fill one. `ULootReward::Give` hard-asserts a PlayerController and scales every rarity
weight off that player's level. A chest in a village has no player, so calling it would crash the server.

So containers stock themselves now. A chest holds a list of loot tables and rolls them on the server when play
begins, using a flat designer chance in place of the player-derived rarity weights it cannot read. A container with
no tables starts empty and behaves exactly as before.

### What is in them, and why so little

| Item | Chance |
|---|---|
| Gold, 15–60 | always |
| Wood / Stone, 5–20 | 60% |
| Metal Ore, 2–8 | 45% |
| Apple | 50% |
| Healing potion | 20% |
| Chipped ruby | 15% |
| Iron axe **or** pickaxe | 8% each |

Up to 5 of those, always at least one.

No Legendary appears in that list on purpose. **Theft must not out-earn combat.** If a chest could drop what a boss
drops, stealing would stop being a choice with consequences and start being the optimal farm.

The tool entries are the interesting ones. Tools open the tier-2 gather nodes ([[Crafting]]), so robbing a village
is a genuine shortcut past the smelting chain — without replacing it, because 8% is not a plan.

### Restocking is what makes it a system

Each chest refills after 15 minutes, but **only once it has been emptied**. So the village is a renewable target,
not a one-time payout, and the notoriety you accrue robbing it repeatedly is the actual cost. Steal once and the
guards shrug; strip the village every quarter hour and you have made an enemy of the faction that runs it.

### Gold exists now

There was no currency item anywhere in the project, though the tag and icon were both ready. That was not cosmetic:
`AMythicVendor::PlanSell` takes "is there a currency item" as an input and rejects every sale when there is not.

`Gold` is Common, stacks to 999999, weighs nothing, and is worth 1. Money should never be encumbrance.

It also gives theft its point. Materials you can gather for free. Coin you cannot.

### Every chest is guaranteed a coin purse

The first live run found a hole. Gold was set to always *qualify*, but the roll then picks a random subset of the
things that qualified — so one chest in three came out with no coin at all. Coin is the whole reason to accept the
notoriety, so a coinless chest turns theft into a lottery.

Gold now lives in its own one-entry table that always fires, and the goods roll separately. A chest carries both
lists, so it always has money and 2-3 other things. Nothing in code changed — a container reads a list of tables,
so this was an authoring fix.

That "purse plus goods" split works for any container that has to guarantee one thing.

### Where the gold goes

A trader stands beside the starting crafting station. See [[Trading]]. The important part for crime is that the
trader belongs to **the same faction that owns the chests**.

So robbing the village makes the village's trader charge you more and pay you less. Steal enough and the shop you
were going to spend the money at becomes the worst place to spend it. Nothing scripts that — it falls out of one
faction, one standing value, and prices that read it.

## Related

[[Unlocks]] · [[Loot]] · [[NPC]] · [[Governments]] · [[Crafting]] · [[Item]]
