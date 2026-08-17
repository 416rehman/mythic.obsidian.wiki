#gameplay

# Build Systems — the canonical list

**This is the complete list. Do not add systems.** Every build-crafting idea must fit into one
of these six. If something does not fit, it belongs inside one of them, not beside them.

| # | System | What it is | How you get it |
|---|---|---|---|
| 1 | **[[Ability|Abilities]]** (actions) | Q/E actives with cooldowns. Instant or over time. 2 equipped. | Quests, tomes, proficiency milestones |
| 2 | **[[Rune|Runes]]** | Static always-on passives you slot. Up to 4 slots. | Earned; slots from proficiency milestones and quests |
| 3 | **[[Talent|Talents]]** | Passives innate to high-rarity weapons. You do not choose them — you find the weapon. | Drops |
| 4 | **[[Affixes]]** | Rolled modifiers on items, with named tiers. Includes what gems grant when socketed. | Drops and crafting |
| 5 | **[[Proficiencies\|Proficiency unlocks]]** | Milestone rewards on the 12 skill tracks. Slots, capabilities, recipes, attribute growth. | Doing the activity |
| 6 | **Mythic items** | Named top-rarity items. Each carries a guaranteed **unique talent** found on no other item. | Rare drops |
| 7 | **[[Incantations]]** | Player-authored spells. Combine an Event word + a Modifier word + an Effect word, each costing Resolve. Effect hidden until first use; some combinations are traps. | Ancient Tomes, Shrines, loot |

---

## Things that are NOT separate systems

These words get used, so here is where each one actually lives:

| Word | Where it lives |
|---|---|
| Skills | **[[Proficiencies]]**. There is no skill system and no skill points. |
| Perks | **[[Rune|Runes]].** The system is called Runes. "Perk" is retired — the C++ still says `PerkComponent`, which is a naming debt, not a second system. |
| Gems, sockets, runewords | **Affixes.** A gem grants an affix when socketed. |
| Skill points, skill tree | Does not exist. Proficiency milestones do this job. |
| Player level | A derived readout of proficiency progress. **Unlocks nothing.** See [[Level]]. |
| Monster affixes | Enemy-side only, not player build-crafting. See [[Enemies]]. |

---

## Why the line is drawn here

Six systems is already a lot to hold in your head. Each one has a distinct answer to "how do I
get it?" and "how much control do I have over it?":

- **Abilities** — you choose, 2 at a time. Highest control.
- **Perks/Runes** — you choose, 4 at a time. High control.
- **Proficiency unlocks** — you earn by playing. Medium control, you pick what to do.
- **Affixes** — random, but you can craft and reroll. Low control, high volume.
- **Talents** — random, tied to a weapon you found. Low control.
- **Mythics** — random and rare, but each one is a known named target you can chase. Low control,
  high intent.

That spread is the point. A player always has something they can decide right now, something
they are working toward, and something they are hoping to find.

Adding a seventh system does not add depth. It splits attention and makes every existing system
harder to read.

---

## On hold — needs a ruling

**Witchcraft / incantations.** Player-authored spells combining an Event word + a Modifier word
+ an Effect word, each costing Resolve, with the effect hidden until first use and some
combinations deliberately harmful. It was named in the original project brief but is **not** in
the canonical six above.

It is genuinely the most emergent idea in the design, but it is also a seventh system. Status:
**not cancelled, not confirmed.** Do not build it until it is either folded into one of the six
or explicitly added as a seventh.

The `Resolve` attribute already exists and the `Attuned` rune grants it, so nothing is wasted
if it comes back.

**Gear sets** are in the same position — code exists (`SetBonusComponent`), design does not.
Sets would sit inside Affixes if they return.

## Related

[[Ability]] · [[Rune]] · [[Talent]] · [[Affixes]] · [[Proficiencies]] · [[Level]] · [[Item]] ·
[[Enemies]]
