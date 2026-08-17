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

You earn unlocks by doing specific, deliberate things:

| Unlock | Comes from |
|---|---|
| A [[Perk]] slot | quest reward, proficiency milestone, or a tag-unlock rule |
| A specific perk | the same, into your choosable pool |
| A [[Skill]] | a Warrior's quest, an ancient tome, a milestone |
| The second skill slot (E) | earned the same way |
| A second [[Rune]] slot | a proficiency milestone, e.g. "Rune-Obsessed" |

You start with **one perk slot** and a small starting skill set, so nothing is empty on a fresh
character. Everything after that is earned.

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

## Known problem: specialists are punished hard

This needs a decision.

The weights total about 20. Combat is 2.2 of that. So a player who maxes **only** Combat and
ignores everything else reaches roughly 11% of the total, then takes the −20% one-trick
penalty on top. That lands them around **level 6 of 60**.

At level 6 they have two perk slots and cannot unlock Dash Strike. A dedicated fighter is
locked out of fighting tools because they refused to go fishing.

That is probably too harsh. Three options:

1. **Accept it.** The game is explicitly about living in the world, not just fighting. Breadth
   is the point, and the penalty is doing its job.
2. **Gate combat unlocks on Combat proficiency instead of overall level.** Skills and perks
   that are combat tools key off the Combat track; general unlocks stay on overall level. This
   keeps breadth valuable without walling off a specialist.
3. **Soften the curve.** Drop the one-trick penalty and raise Combat's weight so a pure
   fighter lands around level 20 rather than 6.

Option 2 is the most in keeping with the rest of the design — it is the same "you get good at
what you do" rule, applied consistently. Worth doing.

## Second problem: level can move down

Level is a ratio against `OverallXpMax`, and that maximum is computed from the per-track maxima.
Raise any track's max level in a data asset and **every existing character's level drops**,
because the denominator grew and their total did not.

Perk slots are safe — they never un-unlock. But displayed level, loot rarity and skill
availability would all shift under existing saves.

So: **treat per-track max levels as frozen once players exist.** If a track's max has to change,
it needs a migration pass, not just a data edit.

## Related

[[Proficiencies]] · [[Perk]] · [[Skill]] · [[Talent]] · [[Regions]] · [[Attribute]] · [[NPC]]
