#gameplay

# Build Systems — the canonical list

**This is the complete list. Do not add systems.** Every build-crafting idea must fit into one
of these **seven**. If something does not fit, it belongs inside one of them, not beside them.

| #   | System                                     | What it is                                                                                                                                                                                                                                                                                     | How you get it                                                                                                                                     |
| --- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **[[Ability\|Abilities]]** (actions)       | Q/E actives with cooldowns. Instant or over time. 2 equipped. Each one carries its own **modifiers** that change what it does — levelling that ability grants a point that unlocks one, and only one modifier is active at a time until a talent, rune or artifact widens it.                | Quests, tomes, proficiency milestones                                                                                                              |
| 2   | **[[Rune\|Runes]]**                        | **Passive abilities.** A rule the player causes, at a moment they can name: a trigger they produce on purpose, a gate they can read off their own body or off the sky, and a payload that changes *what happens* rather than *how much*. Up to 4 slots, swapped freely. **Not stat boosters.** | **Permanent unlocks, gated behind tags.** Earn one once by a named deed and it is yours forever; slots come from proficiency milestones and quests |
| 3   | **[[Talent\|Talents]]**                    | Passives innate to a high-rarity item. You do not choose them — you find the item. Rare, Epic and Legendary roll one; Mythic rolls two; Common rolls none. Weapons draw from `TalentPool_Default`; armour, jewellery and tools each draw from their own slot pool.                             | Drops                                                                                                                                              |
| 4   | **[[Affixes]]**                            | Rolled modifiers on items, with named tiers. Includes what gems grant when socketed.                                                                                                                                                                                                           | Drops and crafting                                                                                                                                 |
| 5   | **[[Proficiencies\|Proficiency unlocks]]** | Milestone rewards on the 12 proficiency tracks — the tracks *are* the skill system, there is no second one. Attribute growth is what a milestone can actually grant today; slots, recipes and titles are design and are granted in the build by tag-unlock rules instead. See [[Unlocks]].     | Doing the activity                                                                                                                                 |
| 6   | **[[Mythic Items\|Mythic items]]**         | Named top-rarity items. Each carries a guaranteed **unique talent** found on no other item.                                                                                                                                                                                                    | Rare drops                                                                                                                                         |
| 7   | **[[Incantations]]**                       | Player-authored spells. Combine an Event word + a Modifier word + an Effect word, each costing Resolve. Effect hidden until first use; some combinations are traps.                                                                                                                            | Ancient Tomes, Shrines, loot                                                                                                                       |

---

## Things that are NOT separate systems

These words get used, so here is where each one actually lives:

| Word | Where it lives |
|---|---|
| Skills | **[[Proficiencies]]**. There is no skill system and no skill points. |
| Perks | **[[Rune\|Runes]].** The system is called Runes. "Perk" is retired — the C++ still says `PerkComponent`, `UMythicPerkDefinition` and `UnlockedPoolPerks`, which is a naming debt, not a second system. |
| Stat-booster runes | **Cut, 2026-08-20, by owner direction.** All 98 of the old definitions are retired — that is 80 `DA_Rune_*` plus 18 legacy `DA_Perk_*`, not 98 runes. A rune that only moves a number is not a rune. If a rune moves a number at all, that number must be **gated** by a condition the player controls, **converted** — paid for by something else going away — or **scaled** to the blow that caused it. The replacement set is **210 runes in seven families of thirty** — see [[Rune]]. |
| Gems, sockets, runewords | **Affixes.** A gem grants an affix when socketed. |
| Skill points, skill tree | **No character-wide tree and no shared point pool.** Proficiency milestones do that job. The one thing that does exist is per-ability: levelling a single ability grants a point spendable only on that ability's own modifiers. It buys behaviour on one action, never passives across the character. |
| Player level | A derived readout of proficiency progress. **Unlocks nothing.** See [[Level]]. |
| Monster affixes | Enemy-side only, not player build-crafting. See [[Enemies]]. |

---

## Why the line is drawn here

Seven systems is already a lot to hold in your head. Each has a distinct answer to "how do I get
it?" and "how much control do I have over it?":

- **Incantations** — you author them yourself. Total control, but the result is hidden until you try it.
- **Abilities** — you choose, 2 at a time. Highest control.
- **Runes** — you earn them one at a time by doing a named thing, then choose 4 of everything you
  have earned. Highest control of all, because the unlock is permanent and the loadout is free to
  swap. Four slots stay a real decision only because runes are rules rather than numbers: two
  numbers on the same axis just add, but two rules that fire on the same moment compete for it.
- **Proficiency unlocks** — you earn by playing. Medium control, you pick what to do.
- **Affixes** — random, but you can craft and reroll. Low control, high volume.
- **Talents** — random, tied to an item you found. Low control.
- **Mythics** — random and rare, but each is a known named target you can chase. Low control,
  high intent.

That spread is the point. A player always has something they can decide right now, something
they are working toward, and something they are hoping to find.

An eighth system would not add depth. It would split attention and make every existing system
harder to read.

---

## Explicitly cut

**Gear sets are cut.** No set bonuses, no multi-piece tiers, no set items. The `SetBonusComponent`
in C++ is dead weight and should be removed. Remove set references from docs on sight.

**Character-wide skill trees and a shared skill-point pool are cut.** Proficiency milestones do that
job. Per-ability modifier points are not this and are not cut: they are earned on one ability, spent
on that ability, and buy behaviour rather than passives. See [[Ability]].

**Stat-booster runes are cut.** See the table above. Full design in
`Docs/Design/RUNES.md`, with the set itself in `Docs/Design/runes/*.json` (210 runes, seven
families of thirty). `Docs/Design/RUNE_SYSTEM_SPEC.md` is the **earlier 23-rune proposal** and is
superseded — do not cite it as the current design.

## Related

[[Ability]] · [[Rune]] · [[Talent]] · [[Affixes]] · [[Proficiencies]] · [[Incantations]] ·
[[Level]] · [[Item]] · [[Enemies]]
