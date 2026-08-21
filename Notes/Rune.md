#gameplay

# Rune

> ## SUPERSEDED 2026-08-20 — owner direction
>
> **Everything below the "What a rune is now" section is the retired stat-booster set.** It is kept
> only as a record of what was cut. Do not author from it, and do not cite it. The two exceptions
> are **Implementation** and **Still missing** near the end — those describe the assets and the rune
> screen as they stand today, which is exactly what has to be replaced.
>
> The owner's words: *"Most if not all these runes are just stat boosters, we want runes to be
> passive abilities/effects, not just attribute boosters, so ALL of them have to be redone... Runes
> are perma unlocks... the unlocks should be gated behind tags."*
>
> **Current design: `Docs/Design/RUNES.md`**, with the set itself in `Docs/Design/runes/*.json`
> (210 runes, seven families of thirty) and the authoring rules in
> `Docs/Design/RUNE_AUTHORING_CONTRACT.md`. Canonical placement: [[Build Systems]].
>
> **`Docs/Design/RUNE_SYSTEM_SPEC.md` is not the current design.** It is an earlier, smaller
> 23-rune proposal and is itself superseded. Anything below that points at it — or that counts the
> set in 23s — is reading the wrong document.

---

## What a rune is now

A rune is a **passive ability**: a rule the player causes, at a moment they can name. A trigger they
produce on purpose, a gate they can read off their own body or off the sky, and a payload that
changes **what happens** rather than **how much**.

**If a rune moves a number at all, that number must be one of three things:**

- **gated** — behind a condition the player controls,
- **converted** — paid for by something else going away, or
- **scaled** — to the blow that caused it, so it never goes obsolete.

An unconditional, unpaid, permanent number is not a rune. The old set failed that test outright,
which is why all 98 of the old definitions are retired — 80 `DA_Rune_*` plus 18 legacy
`DA_Perk_*`. **There were never 98 runes.**

**The replacement set is 210 runes**, seven families of thirty:
`RuneFamily.{Status,Ability,Talent,Item,World,Craft,Body}`. Eight are unlocked from the start.
Rune tags themselves are **flat** — `Rune.<PascalName>` — and the families live on a separate
`RuneFamily.*` root. There is no `Rune.Family.*` namespace. See `Docs/Design/RUNES.md`.

**Two more rules.** No dice: randomness lives in the loot roller, the affix roller and the reaction
matrix, never in a rune — a rune is a choice you live with for two hundred hours, and a choice
deserves a rule rather than a lottery ticket. And it must be **perceivable**: you can tell it fired
without reading a combat log.

### Permanent, tag-gated unlocks

**You earn a rune once, by a named deed, and it is yours forever.** Kill five hundred lesser things
and you learn how a crowd moves. Die ten times and the tenth one leaves something behind. The deed
lives on the rune itself, as a tag clause plus stat thresholds, and it costs **zero extra assets**.

Unlocks are **additive and never shrink**. Losing a tag never re-locks a rune, and the earned set
persists through the save. Once earned, a rune is free to slot and unslot at any time — the
permanence is in *owning* it, not in *wearing* it.

Locked runes are **shown, not hidden**, with the deed in place of the rule. A locked rune is the
most motivating row on the screen.

### Slots

Up to **4 slots**, swapped freely. You start with one and earn the other three from
[[Proficiencies|proficiency]] milestones, quest rewards or tag-unlock rules — never from hitting a
level. Player level is a derived readout of proficiency progress, not an earned currency, so it does
not gate core systems. See [[Level]].

| Slot | Earned by | State |
|---|---|---|
| 1 | starting | live |
| 2 | `Achievement.Wanderer` — discover ten places | **unreachable** — gates on `Stat.Discovery`, which nothing records |
| 3 | `Achievement.Slayer` — prove yourself in a fight | live |
| 4 | `Achievement.Smith` — craft fifty things | **unreachable** — gates on `Stat.Item.Crafted`, which nothing records |

**A player has two slots today, not four.** The rules exist and the counters behind two of them were
never written. Two lines of code stand between this and the slot pressure the whole design assumes,
and that work goes first.

*Resolved 2026-08-20 (final sweep). `DA_Ach_Slayer` thresholds `Stat.Kill.Generic`, which
`Docs/Design/VERIFIED_STATE.md` lists among the dead counters — but that list is stale. The counter is
recorded at `MythicStatLedgerComponent.cpp:204` from a `GAS.Event.Kill` handler, and the event is really
raised on a lethal blow (`MythicAttributeSet_Life.cpp:209`). Slot 3 is live. See the call-site table in
[[Unlocks]].*

Explore, fight, build. Do only one of the three and you stop short, so the rune loadout pulls you
across systems instead of down one.

### Why four slots stays a decision

Ninety-eight additive stat runes collapse into one correct loadout, because numbers on the same axis
just add — the audit measured critical damage stacking to +4.15 across seven sources. Rules cannot
collapse that way, because **two rules that fire on the same moment compete for that moment**. You
cannot wear two answers to "the opening blow" and feel both. Some pairs are built to make each other
*worse*, on purpose: drag a pack toward you and they end up facing you, so the rune that only pays
from behind stops paying.

---

## RETIRED BELOW — the stat-booster set, kept as a record

*Nothing past this line is current. See the banner at the top.*

### The old framing

A rune is a static, always-on passive. You slot it into one of up to **4 slots**. No tree, no
ranks, no points. Just which rune sits in which slot.

Specific runes are earned the same way: a rune has to be unlocked into your pool before you can
slot it.

You slot runes on the **Runes** tab of the game menu: your slots on the left, the runes you may wear on
the right. Pick a slot, then a rune. Clicking a filled slot empties it.

Locked slots are **shown, not hidden** — "Slot 3 — not yet earned". Knowing a fourth slot exists is what
makes earning it a goal. A rune already worn elsewhere is marked with its slot rather than removed from
the list, so you can see where it went.

> **Naming, so nobody confuses the two.** The tab showing socketed gear, gems and runewords is
> **Sockets** — that is the gem/[[Affixes|runeword]] system, on an item. **Runes** is this screen, the
> character's own passive slots.
>
> *`[[Menus and HUD]]` used to be linked here. **NEEDS REVIEW** — no such note exists in this vault
> and no replacement was found, so the pointer has been dropped rather than guessed at.*

How it differs from its neighbours:

- [[Talent]] — a passive built into a high-rarity item (Rare and better). You do not choose it, you
  find the item.
- [[Ability]] — an active on Q or E with a cooldown.
- [[Affixes]] — rolled numbers on an item.
- **Rune** — a passive you pick, and keep until you change it.

---

## Rule: runes should interact, not stack

18 flavours of "+X%" is a spreadsheet, not a build. Every rune below points at another system, so
picking one changes what else is worth picking.

**Superseded.** This line used to read "the list below is the current set, not a final list — it is
being expanded substantially". It is not the current set. It was retired wholesale on 2026-08-20 and
replaced by the 210-rune set in `Docs/Design/RUNES.md`.

### Offense — picks which [[Reactions and Status Combos|reaction]] you can start

| Rune | Effect | Why it matters |
|---|---|---|
| Kindling | +15% Burn on hit | opens Rupture and Toxic Bloom |
| Frostbite | +12% Freeze, +10% Slow on hit | opens Shatter and Deep Freeze |
| Venomancer | +18% Poison on hit | opens Toxic Bloom |
| **Opportunist** | **+25% damage vs status-afflicted** | multiplies every rune above |
| Giant Slayer | +20% vs Superior and above | only useful because enemy tiers exist |
| Executioner | +35% crit damage | crit build |
| Duelist | +8% crit chance | crit build |
| Warbringer | +20% ability damage | [[Ability]] build |

Opportunist is the centre of gravity on purpose. Alone it is mediocre. With any status applier it
is the best rune in the game. Players find that out by noticing, not by reading.

### Defense — answers to what the world throws at you

| Rune | Effect |
|---|---|
| Ironhide | +15 Armor, −8% incoming damage |
| Bulwark | +50 Max Shield, +2 shield regen |
| Vampiric | +3 life per hit, +25 life per kill |
| **Unbreakable** | +15% Burn/Bleed/Poison/Stun resistance |
| Evasive | +7% dodge |

Unbreakable answers Molten and Frozen elite enemies. Resistance raises the buildup threshold, so
status-heavy elites stop chain-stunning you. Worth little until the world starts throwing
elemental elites at you, and a lot after that.

### Utility — trade power for something else

| Rune | Effect |
|---|---|
| Windrunner | +15% sprint speed, +20% stamina cost reduction |
| Quickened | +12% cooldown reduction |
| Treasure Hunter | +20% rarity find, +15% quantity find |
| Scholar | +25% [[Proficiencies\|proficiency]] XP |
| Attuned | +3 Resolve |

These are the agency picks. With only 4 slots, taking Treasure Hunter or Scholar means choosing to
be weaker in a fight to progress faster. That trade is the point.

---

## Reactive designs — the "needs code" table is obsolete

**The trigger system has landed.** `FMythicTriggerSpec` + `UGA_TriggeredAffix` ship thirteen verbs
and a full gate set, and `UMythicPerkComponent::ApplyPerkPayload` already grants one triggered
ability per authored spec with its own trigger event. Everything below that was blocked on "needs
code" is now one row of data — and most of it is retired anyway for failing the no-flat-number rule.

Kept as a record of the shape:

| Name | Effect |
|---|---|
| Rage | +15% damage while below 50% health |
| Regeneration | Regenerate 2% max health per second |
| Second Wind | Below 25% health: +15% move speed, +30% attack speed for 5s |
| Vampirism | 20% chance on hit to restore 2% max health |
| Stonestance | +25% armour after standing still 3s |
| Harvest | On kill, heal 15% of the target's max health over 5s |
| Reckoning | Crits stack +2% damage, up to 10 stacks |
| Empowerment | After an ability, your next basic attack deals +15% |
| Quickfoot | Dodging grants +30% move speed for 3s |
| Determination | Below 30% health, gain a shield worth 20% max health for 5s |
| Predator | On kill, +10% attack speed for 5s |
| Nimble | +10% move speed, −15% damage from area effects |
| Fortitude | Taking damage stacks +2% damage reduction, up to 10 |
| Aegis | On taking damage, gain a shield worth 10% of it for 5s |
| Retribution | After taking damage, your next ability deals +10% |
| Vigilance | After an ability, your next basic attack has a 25% crit chance |
| Endurance | +20% max health |

Cut as near-duplicates: Expertise, Resilience, Punishment, Tenacity, Concentration. Each repeated
one of the above with smaller numbers.

**Design note.** An affix raises a number. A rune should change what you do.

---

---

## Trigger runes — reactive passives

Most runes are a flat modifier. **Trigger runes fire on an event instead**, which is where build
identity really comes from.

There is already a proc system in C++ (`FMythicTriggerSpec`) used by item proc-affixes. **When this
section was written it had three verbs and a gate.** It now ships thirteen verbs and a full gate
set — see the section above, and `EMythicProcVerb` in
`Source/Mythic/GAS/Abilities/Affix/MythicTriggerGate.h`. The three below are the original ones:

- **ApplyStatus** — put status buildup on the enemy you hit.
- **BonusDamage** — extra damage to that enemy.
- **AoEPulse** — a burst around the event, applying status to everything close.

Gate options: proc chance, "only on crit", an internal cooldown, and target/world tag filters.

Until now that system was locked to items. One property change opened it to runes, so these are
authorable with no further code.

### The 14 built so far

| Rune | Fires on | Does |
|---|---|---|
| Emberburst | kill | 30% — Burn everything within 4m |
| Frostwake | kill | 25% — Freeze everything within 4m |
| Contagion | kill | 30% — Poison within 4.5m |
| Bloodspray | kill | 30% — Bleed within 3.5m |
| Killing Frost | kill | 35% — Slow within 5m |
| Deathrattle | **your** death | Stun everything within 6m |
| Reprisal | taking damage | 20% — Bleed within 3m |
| Punish | taking damage | 30% — Slow the attacker |
| Riposte | taking damage | 25% — hit back |
| Executioner's Mark | crit | 35% — Bleed |
| Shatterpoint | crit | 15% — Stun |
| Coldsnap | crit | 20% — Freeze |
| Venomstrike | any hit | 12% — Poison |
| Wildfire | any hit | 12% — Burn |

### Why these specific ones

They plug holes in the [[Reactions and Status Combos|reaction]] web:

- **Kills chain.** Emberburst and Frostwake mean killing one enemy sets up the next. Frostwake
  plus any stun source is a self-feeding Shatter loop (×2.00).
- **Crit builds get combo access.** A crit build had no way into the reaction matrix. Shatterpoint,
  Coldsnap and Executioner's Mark give crit players a status to detonate.
- **Getting hit becomes an input.** Reprisal, Punish and Riposte pay you for taking damage, which
  is what a tank build needs to feel active rather than passive.
- **Deathrattle** turns your own death into a rescue for your team.

### Performance rules

AoE pulses only sit on **kill** and **taking damage**, which are infrequent. Every hit-bound proc
uses `ApplyStatus`, which does no overlap query. Radii stay at or under 500 cm and every proc has
an internal cooldown. Binding an uncooldowned AoE pulse to "on every hit" is the fastest way to
tank server frame time in this codebase — do not do it.

---

## Implementation

*This section and "Still missing" below are **current**, not retired — they describe the assets and
the screen as they stand today, which is what has to be replaced.*

- Pool: `/Game/Mythic/Progression/Perks/DA_PerkPool_Default`, bound to the rune component on
  `BP_PSMythic`. It references all 98 retired definitions (80 runes + 18 perks) and must be
  rewritten wholesale.
- The definitions themselves are in **five** folders, not one: 80 `DA_Rune_*` in
  `Content/Mythic/Progression/Runes/`, 66 `GE_Rune_*` in `Content/Mythic/GAS/Runes/`, 14 `GA_Rune_*`
  in `Content/Mythic/GAS/Runes/Procs/`, 18 `DA_Perk_*` in `Content/Mythic/Progression/Perks/` and 18
  `GE_Perk_*` in `Content/Mythic/GAS/Perks/`.
- A passive payload is an **infinite** effect with **fixed** magnitudes. No SetByCaller.
- Chance attributes clamp to 0–1, so on-hit chances are written as fractions.
- **Retiring a rune keeps its tag.** All 80 `Rune.*` tags stay registered in
  `DefaultGameplayTags.ini` — an unregistered tag in a `SaveGame` array deserialises as `None`, and a
  `None` slot entry is a row the UI has to special-case. Cheaper to keep the string.
- **Do not map old runes to new ones.** There is no correct mapping from "+15% Burn Chance" to "kill
  something burning and the fire spreads". Prune the orphaned slot and let the player choose again.

**Naming debt:** the C++ is still called `UMythicPerkComponent` with `Perk.*` tags, and the assets
are still under `.../Perks/`. That is one system with an old name, not two systems. Renaming the
tags needs redirects, so it is a deliberate job rather than a free change.

## Still missing

- **No rune icons.** All 80 existing `DA_Rune_*` definitions have no icon, and the replacement set
  is 210 runes across seven families — so the icon job is sized by family, not by a per-rune count.
  Full-colour carved stone with molten light in the cut, not white silhouette masks. One line in
  `RuneRow_SetMark` currently multiplies the icon by the kit's ink brown and has to stop.
  *(This bullet used to say "23 textures", a leftover from the superseded 23-rune proposal.)*
- **The rune screen cannot describe a rune that is not a stat.** Every row is built from
  `SummariseEffectPlain(PassiveEffect)`, a function that summarises attribute modifiers and can
  therefore only ever describe attribute modifiers. A rune's behaviour now lives in
  `TArray<FMythicTriggerSpec> ProcSpecs`, which that function cannot see at all — so ship the new
  set against this code and effectively every row goes blank.
- **The screen cannot say "not earned".** A refusal comes back as `PerkNotInPool`, so a locked rune
  and a non-existent rune look identical — and "you have not earned this yet" is the most motivating
  row on the screen.
- **No struck-through overridden stats.** Four runes in the retired set switched a mechanic off
  entirely (crit chance, dodge chance, health regen, Resolve). The character page has no way to show
  you that your crit chance is now zero. That affordance is not optional; the keystone tier depends
  on it, and the 210-rune set keeps the switch-a-mechanic-off shape.

## Related

[[Build Systems]] · [[Talent]] · [[Ability]] · [[Affixes]] · [[Attribute]] ·
[[Reactions and Status Combos]] · [[Proficiencies]] · [[Level]]
