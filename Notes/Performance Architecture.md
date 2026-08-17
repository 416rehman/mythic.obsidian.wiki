#engineering

# Performance architecture

What is an actor in Mythic, what is not, and what should change. Written because "why is everything an actor?" is the
right question and the answer is not obvious from the class list.

**Do not judge this by counting placed actors in the level.** The world is not finished, so instance counts measure the
level's current state, not the architecture. The right question is the per-entity *cost model*: for each kind of thing,
what does one more of it cost?

---

## Already right

**Trees, rocks, ore.** These are `UMythicResourceISM`, an instanced static mesh component — not actors. One draw call
family for thousands of instances. When a player actually hits one, `AMythicResource::TakePlaceOfISM` spawns a real
actor, removes that single ISM instance and takes its place. You pay actor cost only for the one tree being chopped.
This is the correct pattern and it already exists in the codebase.

**NPCs.** MASS entities with significance tiers, not one actor per creature.

**Ticking.** Only three things tick in C++ at all: the game state, the placement-mode component, and a debug actor.
Everything else is event- or timer-driven. This is unusually disciplined and worth protecting — a `bCanEverTick = true`
in a class that scales is a bug, not a convenience.

**Gameplay cues.** 46 of 48 are `GameplayCueNotify_Burst`, which is static and spawns no actor. Only one
(`GC_Ability_Heal_Received`) is `GameplayCueNotify_Actor`, which spawns an actor per cue target — that one should be
converted.

---

## The real costs

### One Niagara system per effect

Every `GameplayCueNotify_Burst` spawns its own Niagara **system instance**. `GC_Hit` fires on every landed hit. Each
status onset fires per afflicted enemy. Fighting a pack therefore costs one system instance per hit per frame, each
with its own tick, render proxy and allocation, all doing identical work.

`BP_WorldItem` is the same shape in a different place: every dropped item on the ground carries its own
`UNiagaraComponent` for its rarity glow, and a Niagara component keeps simulating whether or not anyone is looking at
it.

**The fix is not "fewer effects", it is "one system, many particles".** Effects that are a puff at a location do not
need to be separate systems — they need to be separate particles in one system. `UMythicFXChannelSubsystem` collects
every effect request for a frame, culls the ones no local viewer could see, and writes them to a Niagara Data Channel
in a single batched write. One persistent global system reads that channel and emits one particle per entry.
N system instances become 1.

The subsystem does not tick. The first push of a frame schedules a next-tick flush; with no combat happening it costs
exactly zero.

*Status: the C++ layer is built and inert by default. It needs two Niagara assets authored in the editor — a Data
Channel with `Position` / `Direction` / `Color` / `Scale` / `Kind`, and a global system that reads it — then the channel
set on `WorldFXDataChannel` in developer settings. Those two assets cannot be created over MCP.*

Meanwhile the dropped-item glows are handled: `UMythicLootManagerSubsystem` runs **one shared timer** across every drop
and leaves the glow active only on the few near a player. Meshes are left alone — the renderer already culls those. It
is the particle simulation that does not cull itself.

### Dropped loot was unbounded

Every drop is a replicated actor and nothing removed them, so a long session grew the actor count forever. There is now
a cap (`MaxLiveWorldItems`, default 400) that despawns the oldest surviving drop, plus an optional lifetime.

### Interactables will not scale as actors

Chests, secrets, vendors, stalls, graves and POIs are each a full actor with a mesh, an interaction component and
replication. In a finished world there will be hundreds or thousands, nearly all of them far from any player and doing
nothing.

They should use the pattern `AMythicResource` already proves:

- The **record** is the truth — id, type, transform, state flags, contents seed — held in a registry subsystem.
- **Rendering** is a shared ISM per mesh.
- An **actor is spawned only when a player is close enough to interact**, and destroyed when they leave.
- **State lives in the record**, not the actor, so it persists cheaply and replicates as a compact delta rather than as
  actor state.

This generalises to every placed interactable, so it is one system rather than per-class work. Not built yet.

---

## Rules

- Judge a system by what one more entity costs, not by how many exist today.
- An actor is the right unit only for things that are few, or that a player is directly interacting with right now.
- Anything numerous and mostly idle wants: a record, shared instanced rendering, and promotion to an actor on demand.
- Effects that are "a puff at a point" belong in one batched system, never one system each.
- A component that simulates (Niagara, movement) does not cull itself the way a mesh does. Gate it explicitly.
- Adding `bCanEverTick = true` to anything that scales needs a reason written down.

## Related

[[Unreal Systems]] · [[Loot]] · [[Feedback and Game Feel]] · [[Resource]]
