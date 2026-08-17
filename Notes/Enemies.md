#gameplay

# Enemies

How enemies get harder, and why none of it keys off your level. See the `_Enemies` drawing for
the original sketch, and [[Regions]] for the world-side rules.

---

## Tiers

Five tiers, set per enemy Blueprint. The drawing had four (Normal, Rare, Elite, Boss); the code
has five.

| Tier | Affix budget | Role |
|---|---|---|
| Normal | 0 | trash, never affixed |
| Superior | 0 | tougher trash |
| Elite | 2 | one real modifier |
| Champion | 4 | two modifiers, can roll the expensive ones |
| Boss | 6 | set-piece |

Tier drives more than stats. It keys loot drop count and rarity, boss loot floors, how fast a
corpse decays, and boss crowd-control immunity.

---

## Affixes change how a fight is fought

An elite is not "the same wolf with more health". It has modifiers that change what you have to
do. The shipped defaults:

- **Molten** — burns you for standing close.
- **Frozen** — chills your approach.
- **Shielded** — you have to break through first.
- **Vortex** — pulls you into its pack. Champion only.

The drawing's examples work the same way and are worth adding: **Poisoner** (stacking poison),
**Summoner** (calls friends), **Fast** (moves and attacks much quicker), **Insidious** (hits
harder the lower your health).

### The budget makes a monster a package

Affixes are bought from a budget rather than rolled independently, so an elite is a coherent
thing instead of a pile of modifiers. Rules:

- Each affix has a cost, a minimum tier and a minimum regional danger.
- Incompatible pairs never appear together, in either direction.
- No affix repeats.
- The total never exceeds the budget.

**Regional danger adds +1 budget per tier step.** The same Champion is meaningfully worse on the
frontier than beside a capital. The danger map and the monsters are the same system — see
[[Regions]].

The roll is deterministic per spawn, seeded from identity, location, tier and danger. So a nasty
roll is reproducible and debuggable, but a recycled enemy still rolls differently next time and
you are not fighting the same Molten wolf all session.

Affixes that apply status also feed [[Reactions and Status Combos]] — a Molten elite is a free
Burn applicator you can Bleed into a Rupture. That cuts both ways, which is what makes the
`Unbreakable` [[Perk]] worth a slot.

---

## Scaling

One multiplicative effect applied once per life, combining three things:

**party size × world tier × enemy tier**

Solo, world tier 0, against a Normal enemy is exactly ×1. The baseline is untouched.

- **Party size** — each extra co-op member adds a health and damage fraction, so four people do
  not trivialise a fight built for one.
- **World tier** — the opt-in global difficulty knob, with matching drop-rate multipliers. The
  host chooses it.
- **Enemy tier** — intrinsic to the enemy.

The drawing's older model was additive: base damage per rarity plus level × a per-level bonus.
That has been replaced. Multiplicative composes properly with world tier and party size, and it
does not need an enemy "level" at all.

### Nothing scales to player progression

No enemy anywhere reads your level or your proficiencies. This is deliberate and it is what
makes co-op work — there is no "whose level do we use?" question, because the answer is nobody's.
A new player can join a veteran without the world shifting under either of them. Full reasoning
in [[Regions]].

---

## Identity

Three tags per enemy Blueprint, published onto its ability system at combat start as loose tags,
so they cost nothing to replicate:

- **Kind** — Humanoid or Creature. Creature corpses can be skinned and feed pelt quality and hunt
  pressure.
- **Tier** — the five above.
- **Bestiary key** — which codex entry a kill fills in. Optional; derived from the NPC type if
  left empty.

Codex credit goes to whoever lands the killing blow, unlike XP and objective credit which are
shared by proximity. Studying a creature is earned.

---

## Performance note

Two affixes cost real frame time and should stay rare:

- **Status auras** pulse every 1.5s in a 350cm radius.
- **Vortex** pulses every 2s in a 700cm radius and applies movement impulses, which replicate to
  every pulled client.

Keep Elite and above to a minority of spawns, and keep Champion genuinely rare. The default pool
already gates Vortex to Champion and to Moderate danger or worse. Do not relax either gate.

---

## Still to do

- Only one enemy pawn exists in the project. Tier variants exist now, but the bestiary needs
  actual different creatures.
- Poisoner, Summoner, Fast and Insidious from the drawing are not implemented.
- No boss encounters authored.

## Related

[[NPC]] · [[Regions]] · [[Reactions and Status Combos]] · [[Perk]] · [[Death]] · [[Level]]
