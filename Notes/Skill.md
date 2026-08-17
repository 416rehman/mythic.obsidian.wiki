and#gameplay

# Skill

Two different things have been called "skill". Keep them apart:

- **Skill points and skill lines** — a spend-points tree that buys permanent unlocks and slot
  upgrades. That is this note.
- **Q/E actives** — Dash, Cleave, Nova. Those are [[Ability|Abilities]]. The code component is
  named `SkillLoadout`, which is confusing, but they are abilities.

---

## Where skill points come from

**Not from levels.** Overall level is a derived readout of proficiency progress, not an earned
currency, so it does not hand out unlocks or points. See [[Level]].

Skill points are earned by doing specific things:

- completing quests,
- hitting [[Proficiencies|proficiency]] milestones,
- achievements and challenges,
- and other one-off world rewards.

That keeps the reward attached to an act the player chose to do.

---

## What points buy

Skills are permanent purchases in a line. Buying one is a real decision because points are
finite.

### Slots — 15 points

The most important line. It buys capacity, which changes how you can build.

| Skill | Effect | Cost |
|---|---|---|
| Juggler | Hotbar size to 6 | 1 |
| Multitasker | Adds the second [[Ability]] slot (E) | 2 |
| Rune-Obsessed | Unlocks a second [[Rune]] slot | 3 |
| Rune-Runner | Third rune slot | 4 |
| Historian | Fourth rune slot | 5 |

**Multitasker is wired.** It is the intended caller of the grant that opens the E slot. Until it
is bought, the player has Q only.

### Exploration — 6 points

| Skill | Effect | Cost |
|---|---|---|
| Survivalist | Set up a tent. Deploying one removes the previous tent. | 1 |
| Camping Master | Upgrade the tent to a campsite with a fire pit and crafting station | 2 |
| Expert Outdoorsman | Fast travel to or from your campsite, once per 30 minutes, costs gold | 3 |

### Travel — 6 points

| Skill | Effect | Cost |
|---|---|---|
| Pathfinder | Fast travel between sign posts | 1 |
| Wayfarer | Fast travel costs 15% less | 2 |
| Ranger | Fast travel costs 30% less | 3 |

### Backpack — 10 points

| Skill | Effect | Cost |
|---|---|---|
| Mini Backpack | Backpack size 15 | 1 |
| Traveller's Backpack | Backpack size 20 | 2 |
| Backpack of Champions | Backpack size 25 | 3 |
| Packrat | Backpack size 40 | 4 |

---

## Tutorial

The tutorial forces the player to unlock **Evasion** — a combat roll to get out of trouble. That
teaches the skill system and hands over a core movement move at the same time.

---

## How this connects to the code

The unlock machinery already exists as tag-unlock rules with effects like unlock-perk,
unlock-skill, unlock-recipe and grant-title. A skill purchase should fire one of those, or call
the grant directly:

| Purchase | Calls |
|---|---|
| Multitasker | grant the second ability slot |
| A perk slot reward | grant a perk slot |
| Rune slot skills | grant a rune slot *(not built yet)* |

Grants are monotonic and clamped, so buying the same thing twice is harmless and nothing can be
taken back.

## Still to do

- **No skill point currency exists in code yet.** The unlocks it would buy exist; the points and
  the tree UI do not.
- **Rune slots are not implemented**, so three of the five Slots-line entries have nothing to
  call.
- The component named `SkillLoadout` should probably be renamed to `AbilityLoadout` to end the
  confusion.

## Related

[[Ability]] · [[Perk]] · [[Rune]] · [[Level]] · [[Proficiencies]] · [[Inventory]]
