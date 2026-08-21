#gameplay

# NPC

The goal is a town that stays alive whether or not you are looking at it, at GTA/Watch Dogs
crowd scale, with Witcher-grade individuals when it matters. You cannot afford a brain per
body. So the system spends detail where the player is and almost nothing everywhere else.

This note says what exists and what is still design. See [[Enemies]] for combat-side enemy
design, and the `_AI` / `_Enemies` drawings for the original sketches.

---

## 1. The four tiers

This is the whole performance answer. Every NPC sits at one of four tiers and moves between
them at runtime.

| Tier | Name | What it is | Cost |
|---|---|---|---|
| 0 | **Ambient** | Crowd. No personality, no pressure, no brain. | Almost nothing |
| 1 | **Reactive** | Has personality and pressure. Reacts to nearby events. | Small |
| 2 | **Cognitive** | A real actor with a brain. Forms beliefs, picks goals. | Real |
| 3 | **Persistent** | Cognitive plus memory and a saved record. Dies for good. | Real |

Tier 0 and 1 are MASS entities — data in arrays. No actor, no mesh, no tick. Tier 2 and 3
are spawned pawns.

**Promotion is automatic.** Each entity carries a significance score built from proximity to
players, how many events it is caught up in, and how emotionally loaded it is. Cross the
threshold and it hydrates or spawns a body. Drop below and it collapses back down.

Two rules keep it honest:

- **Hard cap of 30 cognitive actors at once.** The promoter refuses to exceed it, so the cost
  of thinking NPCs is bounded no matter what happens in the world.
- **Proximity forces a body.** A quiet villager next to you scores low on drama and would never
  promote on story alone, so being near a player forces embodiment on its own. Without this the
  streets were empty.

Promotions, rescores, pressure evaluations, witness checks and rumour spread each have a
per-frame cap. Nothing does all its work in one frame.

**Why this matters for design.** Detail is a resource the world spends on the player. An NPC you
have never met is a few bytes. Rob him and he becomes a person with opinions.

---

## 2. What an NPC is made of

At Tier 0–1 an NPC is a handful of data fragments, not an object:

- **Identity** — name generated from a seed hash, so no strings are stored for a crowd.
- **Schedule** — current phase, home cell, work cell.
- **Significance** — the tier score.
- **Personality** — how they vent pressure.
- **Psychodynamic** — accumulated pressure, current fight target, a despair flag.
- **Social** — who they know.
- **Creature** — species data, animals only.

The name is only rebuilt from the seed when someone gets promoted. Nobody in the crowd has a
name in memory until they matter.

At Tier 2–3 they get an actor, a brain, and everything below.

---

## 3. Pressure — how a mood becomes a decision

An NPC has no single "mood" slider. It accumulates **pressure** on six channels:

**Threat · Injustice · Grief · Shame · Desire · Wrath**

Pressure comes from things that actually happen near them, and it has to come out.
Personality decides *how*, by weighting eight **vent channels**:

**Fight · Flee · Enforce · Report · Exploit · Tend · Rally · Submit**

Two NPCs watch the same murder and take the same Injustice pressure. One runs for a guard.
One rallies a mob. One quietly loots the shop while everyone is distracted. That difference is
a few floats, not a script.

If pressure builds and never vents, the NPC **despairs**: drops its goals, becomes easy to
recruit, and feeds faction collapse. A visible failure state, on purpose.

This replaces the drawing's "Likeness 0–1, at 0 switch to combat". Same idea, more shape: six
sources and eight outlets instead of one number.

---

## 4. The brain (Tier 2–3)

Cognitive NPCs run a **belief–desire–intention** loop about once a second, staggered across
actors and run off the game thread.

**Beliefs — what they think is true.** Each has a confidence that decays over time and a hop
count for how far it travelled. A belief is not a fact:

- NPCs read the world's event history **with personality bias**, so two witnesses form
  different beliefs about the same event.
- Confidence drops per hop, so rumour degrades as it spreads.
- **Beliefs can be wrong.** Deliberately. A world where everyone instantly knows the truth has
  no politics in it.
- Capped at 16 each. The weakest gets evicted.

**Desires — what they want.** Every think tick scores all of these and takes the best:

Survive · Defend · Avenge · Patrol · Trade · Socialize · JoinPlayer · Flee · Rest · Exploit ·
Rally · Report · FollowSchedule

Routine desires are capped below crisis desires, so an NPC always drops its schedule when
something real happens, then goes back to it.

Two things worth calling out:

- **JoinPlayer is a desire, not a menu.** Companions come out of relationship and moral
  alignment. There is no recruit prompt.
- **Spies work structurally.** A brain can hold a true faction different from its public one.
  Nothing else in the system needs to know.

---

## 5. Relationships

This is the weakest part of the system and the drawing is well ahead of the code.

**What works.** Attitude is computed, not authored. An NPC decides how it feels about you from
its faction's relationship with yours, then your standing with that faction, then the faction's
default stance. Traits are tags on the definition. NPCs belong to a family. Social verbs give
real reactions — Warm, Neutral, Cold, Intimidated, Angered, CallGuards — picked by the same
vent weights that drive everything else.

**Also works now — NPCs do remember you.** ~~Relationships are faction-level only. No NPC remembers
*you* specifically.~~ **Superseded 2026-08-20.** `UMythicAcquaintanceComponent` lives on the
PlayerState (replicated owner-only, because your social memory is private) and keeps a per-player,
per-NPC warmth ledger. Meeting, trading with and killing an NPC all move it; a kill also writes a
grudge record. It is persisted through `CharacterData`, so a reload does not wipe it, and it is
bounded (LRU ~64). Warmth resolves to an `Npc.Warmth.*` tier tag injected into the tag set that
authored dialogue graphs evaluate, so a stranger reads as `Npc.Warmth.Stranger` and writers gate
lines on familiarity with no dialogue-core changes. Full detail in [[Crime and Reputation]].

**What does not work, and should be fixed:**

- **Acquaintance does not reach attitude.** The ledger above is real, but nothing under `AI/` reads
  it — no acquaintance or warmth reference exists in the AI module at all. So an NPC *greets* you
  differently based on your history and then *decides how it feels about you* purely from faction
  standing. The blacksmith you saved and the blacksmith you robbed still fight you identically. The
  ledger exists; the last hop into the attitude check does not.
- **`FlightOrFightOverrides` is dead data.** The drawing's friend-or-foe matrix is authorable on
  the definition and gets copied onto the runtime NPC — and then nothing ever reads it. Either
  wire it into the attitude check or delete the field, because right now it silently does nothing.
- **No Aggression or Friendliness on humanoids.** Creatures have a `BaseAggression`. People do
  not. So the drawing's "standing drops by an amount scaled by Friendliness, then Aggression
  biases fight-versus-flight" cannot be expressed.
- **No authored diplomacy matrix.** There is no designer-facing place to say how factions start
  out toward each other. It has to be set up in code.

The drawing's warning still holds and matters more now: **add a faction and every NPC needs an
entry for it.** Missing entries should default to hostile and flee, so an unconfigured faction
is treated with suspicion rather than silently befriended.

**Next job on this system:** the scattered parts now exist separately — acquaintance warmth from
trade and talk, crime notoriety, faction reputation, social verb outcomes. What is still missing is
folding them into **one per-player standing value the attitude check reads**, so an individual NPC
can hold an opinion about an individual player rather than only greeting them like one.

---

### Perception is sight-only

Worth knowing before designing anything stealth-shaped. NPCs have one sense: sight, at 1500
units, losing you at 2000, across a 90° cone. Those three numbers are authorable per NPC.

There is **no hearing**, and sight is configured to detect enemies only — so a neutral NPC is
not perceived at all. That means:

- You cannot be heard. Running, fighting and breaking things are silent to AI.
- An NPC cannot notice a neutral third party, which limits crowd reactions and witness logic.

Adding hearing and neutral detection is the cheapest large upgrade available to NPC believability.

---

## 6. Routines and activities

Schedules are a data fragment with a phase, a home cell and a work cell. Cheap enough to run
for a whole town.

Activities are data. Each declares which roles can run it, what time of day, which schedule
phase, what target it needs, and a weight.

The drawing's split is right and should stay:

- **Meaningless activities** — play an animation, change nothing. Reading, leaning, idle talk.
  Cheap, and most of a crowd should be doing these.
- **Meaningful activities** — actually change the NPC or the world. Cooking eats ingredients and
  makes food. Fishing depletes a spot. Sleeping restores.

Meaningful ones need real props, so they are gated on place: fish near water, cook at a stove,
sleep in a bed. That gating is what makes a town read as a town instead of a set of loops.

---

## 7. Creatures

Animals use the same tiers with a different fragment. Species data drives pack behaviour,
territorial defence and herd flee-contagion.

The food chain from the drawing is the design: carnivores eat omnivores and herbivores,
herbivores graze, predators prefer other species. Related systems already run — corpses draw
scavengers, over-hunting raises regional pressure, spoor lets you track a wounded animal.

Species are tagged `AI.Affiliation.Animal.Carnivore.Wolf`, `AI.Affiliation.Animal.Herbivore.Deer`
and so on, under the same `AI.Affiliation.*` root as people (`AI.Affiliation.Human.Bandit`,
`AI.Affiliation.Monster.Undead.Skeleton`). The intent is that "wolves hunt deer" is the same rule as
"bandits raid villagers", not a special case.

*Corrected 2026-08-20: the tags were written here without their `AI.Affiliation.` root, and there is
no `Animal.Herbivore.Sheep` — the authored herbivores are Deer and Rabbit.*

**But the tags are inert.** All 19 `AI.Affiliation.*` tags are registered and sit on enemy ASCs, and
**nothing reads them.** The only reference outside the tag definitions is a combat-scaling unit test
using one as an arbitrary non-tier tag; no content asset references the root at all. So there is no
affiliation-driven friend-or-foe map today — predator/prey and bandit/villager hostility both have
to come from somewhere else, or be built. This is the same hole as `FlightOrFightOverrides` above:
authorable, copied around, never consulted.

---

## 8. Enemies

Full detail in [[Enemies]]. What is live:

- **Five tiers** — Normal, Superior, Elite, Champion, Boss — set per Blueprint.
- **Scaling is multiplicative**: party size × world tier × enemy tier, applied once per life.
  Solo, world tier 0, Normal enemy is exactly ×1.
- **Elite affixes** above Normal, bought from a budget that widens with regional danger. The
  same Champion is nastier on the frontier than beside a capital.
- **Kind and bestiary tags** decide whether a corpse can be skinned and which codex entry fills in.

Nothing scales to player progression. See [[Regions]] for why.

---

## 9. Death

- **Anyone can be killed.**
- **Tier 0–1 deaths are not tracked.** Population drops, the spawner refills. These are crowd;
  remembering them would cost memory for nothing.
- **Tier 2–3 deaths are permanent.** No respawn. Saved so a reload cannot undo it. Their social
  links are cut, which pushes Grief onto everyone connected, which can become Wrath, which can
  become someone hunting you.

**Important NPCs** — quest givers, shopkeepers — get a grave instead of vanishing. If a quest
later needs them you have to raise them yourself with black magic at the gravesite. Killing
someone important is allowed and costs you something. That is the point.

---

## 10. Game changer quests

Some quests hand the player a whole system instead of a reward, so a new player is not shown
everything at once.

| Who | Unlocks |
|---|---|
| Warriors | [[Ability]] — Q/E actives |
| Wizards | [[Incantations]] — witchcraft and incantations |

Each gives a beginner version. More come from levelling or from other NPCs of the same type.

*Corrected 2026-08-20.* This table used to carry a third row, **Archaeologists → [[Rune]]**, directly
above a note saying that row was wrong — the correction had been written but the row never removed.
The row is gone now.

Rune slots do **not** come from a quest, and they do not come from player level either. They are
`FMythicAchievementCondition` unlocks: `DA_Unlock_RuneSlot2` gates on the `Stat.Discovery` counter
and `DA_Unlock_RuneSlot4` on `Stat.Item.Crafted`. **Neither counter has a `RecordStat` call site**,
so of the four designed sockets only two are reachable in the build — slot 1 by starting and slot 3
via Achievement.Slayer, whose `Stat.Kill.Generic` counter *is* recorded. If runes are meant to be a
quest reward from anyone, that is a design decision nobody has made — do not read it into this
table. See [[Rune]] and [[Unlocks]].

---

## 11. What is missing

- **Per-player standing in the attitude check**, with the Friendliness and Aggression inputs from
  the drawing. The per-NPC ledger now exists (acquaintance warmth, §5) and reaches dialogue, but
  attitude still resolves from faction standing alone.
- **`FlightOrFightOverrides` is never read.** Wire it or remove it.
- **`AI.Affiliation.*` is never read.** 19 registered tags, zero consumers. Same call: wire it or
  remove it.
- **Meaningful activities are thin.** The framework and gating exist; the library of actual
  activities is small, and that library is most of what sells a living town.
- **Crowd density.** The tier system supports far more ambient bodies than are currently placed.
- **Barks** tied to social verbs and vent channels, so venting is audible.
- **No behaviour trees or StateTrees anywhere.** The `_AI` drawing shows routines as a StateTree,
  but there is no StateTree, Behaviour Tree or Blackboard in the project at all. Movement and
  combat behaviour is driven directly from the controller, and a proper combat tree is noted in
  code as deferred. Either commit to StateTree for the high-level objectives in the drawing
  (MoveToActor, MeleeAttackActor, GatherResource, and the primitives under them) or drop it from
  the design and keep everything in the brain plus activities.

### Bug worth fixing

The social graph never prunes. Its cleanup functions — removing stale edges and clearing a dead
NPC's edges — are only ever called from tests. In a long session, edges accumulate and dead
Tier 2–3 NPCs keep their social links, which also means Grief propagation can fire through
people who no longer exist.

## Related

[[Enemies]] · [[Regions]] · [[Level]] · [[Ability]] · [[Incantations]] · [[Rune]] ·
[[Crime and Reputation]] · [[Governments]]
