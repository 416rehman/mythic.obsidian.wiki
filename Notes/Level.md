#gameplay

# Level

## There is no XP bar

The old design here — a single XP pool, quests as the main source, a Division-style curve —
is scrapped. It does not exist in the game.

**All progression is [[Proficiencies|proficiency]] progression.** You get better at things by
doing them. Chopping wood raises Woodcutting. Killing raises Combat. There is no generic
experience you can spend or grind separately from an activity.

Player level still exists, but it is **derived, not earned**. It is a readout of how far along
you are overall. You never "gain XP" toward it — it moves because a proficiency moved.

---

## How level is calculated

1. Take all 12 proficiencies.
2. Take a weighted average of them.
3. Apply a breadth multiplier.
4. Map the result onto 1–60.

Level = `floor((OverallXp / OverallXpMax) × 60)`, clamped to at least 1.

### Weights

Not all tracks count equally toward level.

| Weight | Tracks |
|---|---|
| 2.2 | Combat |
| 2.0 | Mining, Woodcutting, Hunting |
| 1.8 | Crafting, Construction |
| 1.5 | Fishing, Harvesting, Farming, Trading |
| 1.3 | Alchemy |
| 1.0 | Cooking |

### Breadth bonus

The curve deliberately rewards being well-rounded:

- 3 or more tracks above 75% → +15%
- 6 or more above 50% → +10%
- 9 or more above 25% → +5%

These stack, so a genuinely broad character gets up to +30%.

### One-trick penalty

If you have exactly one track above 75% and no more than two above 50%, you take **−20%**.

---

## Level does NOT unlock anything

**Rule: overall level never gates a core system.** It is a derived readout of proficiency
progress, not an earned currency. Tying unlocks to it would mean the game hands you power for
doing nothing in particular, which is the opposite of agency.

So level is used for:

- **Loot rarity curves.**
- **Achievements and challenges**, and the cosmetic or bonus rewards those give.
- **Paragon** overflow once you cap.
- Showing the player how far along they are.

And it is **not** used for:

- Perk slots.
- Skill unlocks or the second skill slot.
- Anything else a player would call a core system.

### What unlocks things instead

**[[Proficiencies|Proficiency]] milestones do.** You get better at a thing by doing it, and the
track hands you capability as you go. Quests and world events also grant unlocks directly.

There are no skill points and no skill tree — see [[Skill]].

| Unlock | Comes from |
|---|---|
| A [[Perk]] slot | a proficiency milestone, a quest reward, or a tag-unlock rule |
| A specific perk | the same, into your choosable pool |
| An [[Ability]] | a Warrior's quest, an ancient tome, a milestone |
| The second ability slot (E) | earned the same way |
| A second [[Rune]] slot | a proficiency milestone, e.g. "Rune-Obsessed" |
| Backpack size, fast travel, camping | proficiency milestones |

You start with **one perk slot** and a small starting ability set, so nothing is empty on a
fresh character. Everything after that is earned by playing.

Slots only ever go **up**. Grants are monotonic and clamped, so a slot can never be taken back
and granting the same quest reward twice is harmless.

---

## Why it works this way

This is the Skyrim answer, not the Diablo answer. You do not choose to level. You level because
you have been living in the world. A player who spends a week farming, cooking and trading is
progressing just as truly as one who spends it killing, and both see the same number move.

It also means the number is honest. Level is literally "how much of this game have you actually
engaged with", which is a more useful thing to show than "how much time did you spend in
combat".

Note that **the world does not scale to this number** — see [[Regions]]. Level gates your own
unlocks and nothing else.

---

## The specialist problem — solved by not gating on level

A player who maxes **only** Combat reaches about 11% of the weighted total, then takes the −20%
one-trick penalty. That is around **level 6 of 60**.

When level gated unlocks, that was a serious problem: a dedicated fighter was locked out of
fighting tools for refusing to go fishing. Now that level unlocks nothing, it stops mattering.
A specialist has a low overall level and a very high Combat track, and the things they earn come
from the fighting they actually did.

Level 6 now just means "this character has engaged with one twelfth of the game", which is true
and harmless.

## Problem: level can move down

Level is a ratio against `OverallXpMax`, and that maximum is computed from the per-track maxima.
Raise any track's max level in a data asset and **every existing character's level drops**,
because the denominator grew and their total did not.

This used to be dangerous because level gated unlocks. It no longer is — slots and skills are
granted and monotonic, so a level drop cannot take anything away. Displayed level and loot
rarity would still shift under existing saves.

So: **treat per-track max levels as frozen once players exist.** If a track's max has to change,
it needs a migration pass, not just a data edit.

## Related

[[Proficiencies]] · [[Perk]] · [[Skill]] · [[Talent]] · [[Regions]] · [[Attribute]] · [[NPC]]
