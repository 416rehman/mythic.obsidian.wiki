#gameplay

# Rune

> ## SUPERSEDED 2026-08-20 — owner direction
>
> **Everything below the "What a rune is now" section is the retired stat-booster set.** It is kept
> only as a record of what was cut. Do not author from it, and do not cite it.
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

**NEEDS REVIEW.** `DA_Ach_Slayer` thresholds `Stat.Kill.Generic`, and `Stat.Kill.Generic` is listed
among the dead counters in `Docs/Design/VERIFIED_STATE.md`. Either slot 3 is not live either, or
that counter has since been wired. Unverified — check the ledger before relying on this row.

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
> character's own passive slots. See [[Menus and HUD]].

How it differs from its neighbours:

- [[Talent]] — a passive built into a high-rarity weapon. You do not choose it, you find the weapon.
- [[Ability]] — an active on Q or E with a cooldown.
- [[Affixes]] — rolled numbers on an item.
- **Rune** — a passive you pick, and keep until you change it.

---

## Rule: runes should interact, not stack

18 flavours of "+X%" is a spreadsheet, not a build. Every rune below points at another system, so
picking one changes what else is worth picking.

**The list below is the current set, not a final list.** It is being expanded substantially.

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
| Scholar | +25% [[Proficiencies|proficiency]] XP |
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

There is already a proc system in C++ (`FMythicTriggerSpec`) used by item proc-affixes. It has
three verbs and a gate:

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

- Pool: `/Game/Mythic/Progression/Perks/DA_PerkPool_Default`, bound to the rune component on
  `BP_PSMythic`. It references all 98 retired definitions and must be rewritten wholesale.
- The definitions themselves are in **four** folders, not one: 80 `DA_Rune_*` in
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

- **No rune icons.** The replacement set is 23 textures — full-colour carved stone with molten light
  in the cut, not white silhouette masks. One line in `RuneRow_SetMark` currently multiplies the icon
  by the kit's ink brown and has to stop.
- **The rune screen cannot describe a rune that is not a stat.** Every row is built from
  `SummariseEffectPlain(PassiveEffect)`, a function that summarises attribute modifiers and can
  therefore only ever describe attribute modifiers. Ship a behaviour-based set against that code and
  eighteen of twenty-three rows go blank.
- **The screen cannot say "not earned".** A refusal comes back as `PerkNotInPool`, so a locked rune
  and a non-existent rune look identical — and "you have not earned this yet" is the most motivating
  row on the screen.
- **No struck-through overridden stats.** Four runes switch a mechanic off entirely (crit chance,
  dodge chance, health regen, Resolve). The character page has no way to show you that your crit
  chance is now zero. That affordance is not optional; the keystone tier depends on it.


---

## Full catalogue — RETIRED

**All of the below is cut.** Kept only so the wave-4 shortlist has a source rather than a blank page.

The failure is visible in the table itself: nearly every row is a list of attribute deltas. "+60
Armor, +2.0 HealthRegenRate, OutgoingDamageMultiplier −0.20" is a spreadsheet entry, not a rule a
player tells someone about. A downside attached to a number does not make it a choice — it makes it
a number with a smaller number next to it.

The handful worth revisiting first are the ones that switch a mechanic **off** rather than trading
one number for another: Algiz (you can no longer dodge), Sowilo (you can never critically hit),
Kenaz / Laguz / Isa / Uruz (you can no longer apply one status, in exchange for another). Those are
rules. The rest are arithmetic.

| Name | Effect | Build | Works with | Status |
|---|---|---|---|---|
| **Aegis Vow** | +60 Armor, +2.0 HealthRegenRate, OutgoingDamageMultiplier -0.20 (1.00 -> 0.80) | Tank — main-tank commitment | With Ironhide and Bulwark this is the three-slot main-tank chassis for Champion and Boss fights; leaves slot 4 for Warband Banner so the group's DPS i | ready |
| **Algiz, the Warded Name** | You can no longer dodge. DodgeChance -1.00 (clamps to 0). Armor +0.50 (relative), DecreasedDamageFromEnemiesUnderStatusEffects +0.20, StunResistance +0.25, FreezeResistance +0.25. | Stand-and-fight tank | Turns the dodge stat line into wall-of-armor, and the status-resistance half means Molten and Frozen monster affixes stop chain-locking you. Ironhide, | ready |
| **Ansuz, the Bound Blade** | CooldownReduction -0.40 and MaxCooldownReduction -0.40. BonusSkillDamage +0.60. | Big-hit skill nuker | You get one enormous Nova or Skyfall per fight instead of many small ones - stacks multiplicatively with skill-damage suffixes and the Explode talent, | ready |
| **Arcane Cadence** | +0.25 CooldownReduction, -0.15 BonusSkillDamage | Cooldown — ability spam | More Nova/Cleave/DashStrike casts per fight means more chances to land the freeze or burn half of a reaction, so it is secretly a STATUS perk: pair it | ready |
| **Ashen Skin** | +0.45 BurnResistance, -0.40 BurnBuildup, -0.20 FreezeResistance | Tank — elemental counterpick | Hard counter to the Molten monster affix that Elite+ enemies roll, and to Clear weather where enemy burn is x1.15. Frees Unbreakable's slot for someth | ready |
| **Berserker's Bargain** | OutgoingDamageMultiplier +0.35 (1.00 -> 1.35), IncomingDamageMultiplier +0.30 (1.00 -> 1.30) | RISKY — the pool's defining trade | A clean global multiplier that compounds with EVERY reaction in the matrix (a Shatter at x2.00 becomes x2.70) and with Opportunist and Exposed Nerve.  | ready |
| **Bladesworn** | +0.30 BonusSwordDamage, +0.10 StaminaCostReduction, -0.15 BonusSkillDamage | Weapon specialist — Sword | Weapon-class bonuses are single-select in the damage execution, so committing to one class is a real identity. Sword's balance profile fits Hawkeye's  | ready |
| **Bloodfeast** | +6.0 LifePerHit, +0.10 AttackSpeed, -2.0 HealthRegenRate | Lifesteal — sustained melee | Multi-hit weapons and Cleave turn LifePerHit into an outright healing engine; the attack speed also raises every on-hit chance you own (Hemorrhage, Ki | ready |
| **Bloomtender** | +0.22 ApplyPoisonOnHitChance, +0.22 ApplyBurnOnHitChance, -0.25 CriticalHitDamage | Crowd clear — Toxic Bloom loop | Carries BOTH halves of Toxic Bloom (Poisoned + Burning -> x1.15 + Poison in 300cm) on one perk, so a single weapon self-chains through a pack: poison  | ready |
| **Bracewall** | +0.28 BonusSpearDamage, +30 Armor, -0.08 AttackSpeed | Weapon specialist — Spear / bruiser | The only weapon-class perk that pays defense, so it is the bruiser bridge between Ironhide and an offensive slot. Spear reach plus Immovable makes a g | ready |
| **Butcher's Whim** | +0.90 CriticalHitDamage, -0.10 CriticalHitChance | RISKY crit — high variance | Loads everything into the rare hit; combines multiplicatively with the Rupture x1.60 detonation and with Executioner for genuinely absurd single-targe | ready |
| **Champion's Bane** | +0.32 BonusDamageToSuperiorEnemies, OutgoingDamageMultiplier -0.12 (1.00 -> 0.88) | Anti-elite — tier specialist | Stacks additively with GiantSlayer for +50%-plus against every Superior, Elite, Champion and Boss, turning the tier system's affix budget into your fa | ready |
| **Concussor** | +0.28 ApplyStunOnHitChance, -0.15 AttackSpeed | Status applier — Stun / co-op Shatter half | The stun half of Shatter (Frozen + Stunned -> x2.00), the game's apex combo. In Rain, weather already multiplies stun-flavored hits x1.25 and adds fre | ready |
| **Coup de Grace** | +0.12 CriticalHitChance, +0.40 CriticalHitDamage, IncomingDamageMultiplier +0.20 (1.00 -> 1.20) | RISKY crit — glass cannon | The purest expression of the pool's risk axis: full crit on both axes, paid for in incoming damage. Wants Warding Sigil or Featherstep in another slot | ready |
| **Crimson Pact** | +12.0 LifePerHit, IncomingDamageMultiplier +0.20 (1.00 -> 1.20), -80 MaxHealth | RISKY — lifesteal brinkmanship | The highest sustain number in the pool, meant to be run with Pactbound Frenzy or Shadowfang so the hit-rate outruns the incoming-damage tax. Vampiric  | ready |
| **Dagaz, the Iron Fast** | StaminaCostReduction -0.50 (everything costs half again as much). OutgoingDamageMultiplier +0.25, DamagePerHit +0.20. | Heavy weapon berserker | Deliberate opposite of Second Wind - pair it with a huge Resolve/MaxStamina pool and BonusHammerDamage or BonusAxeDamage so each expensive swing is wo | ready |
| **Deepmire** | +0.35 ApplySlowOnHitChance, +0.10 ApplyFreezeOnHitChance, OutgoingDamageMultiplier -0.10 (1.00 -> 0.90) | Control / Deep Freeze enabler | Slowed + Frozen -> Deep Freeze converts your cheap Slow into a full Freeze, which a Concussor partner then Shatters for x2.00. Snow weather adds bonus | ready |
| **Dreadherald** | +0.25 ApplyTerrifyOnHitChance, +0.20 ApplyWeakenOnHitChance, OutgoingDamageMultiplier -0.12 (1.00 -> 0.88) | Co-op support — debuff broadcaster | Terrified applies a global damage bonus in the damage execution that EVERY player in the party benefits from, and Weaken cuts incoming party damage. Y | ready |
| **Earthbreaker** | +0.45 BonusHammerDamage, +0.15 ApplyStunOnHitChance, -0.20 AttackSpeed, -0.10 StaminaCostReduction | Weapon specialist — Hammer / Shatter enabler | The biggest class number AND free stun application, which makes it the natural co-op Shatter detonator (Frozen + Stunned -> x2.00) without spending a  | ready |
| **Ehwaz, the Hummingbird** | AttackSpeed +0.40, DamagePerHit -0.30, ApplyBurnOnHitChance +0.05, ApplyBleedOnHitChance +0.05, ApplyPoisonOnHitChance +0.05. | Buildup racer / status applicator | Buildup is per-hit and decays at 6/sec, so raw hit count is the real status stat - this rune is the engine every reaction build wants. Kindling, Frost | ready |
| **Eihwaz, the Rotting Gale** | You can no longer apply Bleeding. ApplyBleedOnHitChance -1.00 (clamps to 0). ApplyPoisonOnHitChance +0.45. | Plaguebearer / horde clear | Turns Bleed prefixes into Toxic Bloom fuel (Poisoned+Burning x1.15 + Poison in 300cm) - chain the 300cm pulses through a pack for the widest AoE in th | ready |
| **Exposed Nerve** | +0.30 IncreasedDamageToEnemiesUnderStatusEffects, +0.30 CriticalHitDamage, -35 MaxHealth | Crit — afflicted-target specialist | Stacks additively with Opportunist for +55% against anything burning, bleeding, poisoned, frozen, slowed or stunned — the single biggest damage number | ready |
| **Featherstep** | +0.12 DodgeChance, +0.20 BonusSprintSpeed, -30 Armor, -40 MaxHealth | Evasion — dodge tank | With Evasive it forms a real avoidance build rather than a stat sprinkle, and it is the mobility answer to the Vortex affix's pull. Sprint speed compo | ready |
| **Fehu, the Miser's Eye** | ItemQuantityFind -0.50. ItemRarityFind +0.60. | Chase-item farmer | TreasureHunter perk and Elite+ kills compound directly - the widening affix budget on Elite and Champion enemies means each rarer drop is also a bette | ready |
| **Frostward** | +0.45 FreezeResistance, +0.30 SlowResistance, -0.20 BurnResistance | Tank — elemental counterpick | Mirror of Ashen Skin. Counters the Frozen monster affix and Snow (enemy freeze x1.15 plus free Slow), and specifically denies enemies the Deep Freeze  | ready |
| **Gebo, the Glass Choir** | IncomingDamageMultiplier +0.50 (you take 50% more from everything). CriticalHitDamage +1.00, CriticalHitChance +0.10. | Crit glass cannon | The purest crit-payoff rune: multiplies every crit-damage suffix, Opportunist and Duelist. Best paired with high DodgeChance and Evasive so the incomi | ready |
| **Glass Ward** | +250 MaxShield, +4.0 ShieldRegenRate, -150 MaxHealth, -30 Armor | RISKY shield — all-in buffer | Reframes survivability entirely as a regenerating resource: with Warding Sigil you become nearly all Shield, which regenerates between fights while He | ready |
| **Grave Robber** | +0.35 ItemRarityFind, -0.20 ItemQuantityFind | Loot — quality over quantity | The rarity half of the loot axis, and rarity is what gates Talents (which only roll on high-rarity weapons) — so this is the perk that actually feeds  | ready |
| **Hagal, the Hollow Vessel** | MaxHealth x0.60. MaxShield +250 flat, ShieldRegenRate +12/sec, HealthRegenRate -1.00. | Shield tank | Shield becomes your real health bar, and Bulwark plus the Shielded monster-affix fantasy read across. Pairs with Reaper's Tithe (kills refill shield)  | ready |
| **Harvest Rite** | +0.35 BonusSickleDamage, +0.15 ItemQuantityFind, +0.15 ProficiencyXPBonus, -20 Armor | Weapon specialist — Sickle / farming | The farming weapon perk: pairs with Scavenger's Creed and Treasure Hunter for a dedicated loot route, and with Scholar for proficiency grinding. The s | ready |
| **Hawkeye** | +0.15 CriticalHitChance, -0.30 CriticalHitDamage | Crit — consistency | Low-variance crit for co-op, where reliable damage beats spiky damage when a partner is timing a Shatter window. Pairs with Shadowfang and Bloodfeast, | ready |
| **Hemorrhage** | +0.30 ApplyBleedOnHitChance, -0.08 CriticalHitChance | Status applier — Bleed engine / Rupture setup | The missing third leg next to Kindling (burn) and Frostbite (freeze). Bleed + an existing Burn fires Rupture (x1.60) or Blood Boil (x1.35 + 250cm spre | ready |
| **Hollow Vessel** | +80 Resolve, -120 MaxHealth, -1.5 HealthRegenRate | RISKY caster — Resolve extremist | The largest Resolve number available, which also converts into max stamina; with Attuned, Resolute Channel and Spellblade it builds a caster who simpl | ready |
| **Immovable** | IncomingDamageMultiplier -0.18 (1.00 -> 0.82), -1.5 StaminaRegenRate, -0.20 BonusSprintSpeed | Tank — flat mitigation | Multiplicative with Armor, so it is the correct FOURTH defensive perk once Ironhide/Bulwark/Aegis Vow have hit diminishing returns. It is the only cle | ready |
| **Ironwill** | +0.40 StunResistance, -0.35 StunBuildup, +0.20 FreezeResistance | Tank — anti-control | Direct counterplay to the Vortex monster affix and to Champion/Boss CC chains; keeps you swinging while Ironhide/Bulwark keep you alive. In Rain, enem | ready |
| **Isa, the Palsied Hand** | You can no longer apply Stunned. ApplyStunOnHitChance -1.00 (clamps to 0). ApplySlowOnHitChance +0.55. | Deep Freeze lockdown / crowd control | Slow is the cheapest status to land and Deep Freeze upgrades it to Frozen for free, so this rune manufactures Frozen targets out of nothing - then Bri | ready |
| **Jera, the Quickening Debt** | CooldownReduction +0.35, MaxCooldownReduction +0.20. DamagePerHit -0.25, MaxHealth x0.85. | Skill-cycling caster | Direct inverse of the Bound Blade and the best rune for reaction chaining: more skill casts means more chances to confirm the incoming status half of  | ready |
| **Kenaz, the Cinderblood** | You can no longer apply Frozen. ApplyFreezeOnHitChance -1.00 (clamps to 0). ApplyBurnOnHitChance +0.40, ApplyBleedOnHitChance +0.18. | Solo Rupture engine / pyromancer | Gives you BOTH halves of Rupture (Bleeding+Burning x1.60) on one weapon, so you self-detonate without a partner - the strongest solo single-target run | ready |
| **Laguz, the Drowned Flame** | You can no longer apply Burning. ApplyBurnOnHitChance -1.00 (clamps to 0). ApplyFreezeOnHitChance +0.40, ApplySlowOnHitChance +0.15. | Frost control / co-op Shatter setter | Every Burn-on-hit weapon prefix you own becomes freeze pressure, so a burn-rolled weapon can carry a frost build. Feeds Frostbite perk, Deep Freeze (S | ready |
| **Mannaz, the Scholar's Debt** | OutgoingDamageMultiplier -0.15. ProficiencyXPBonus +0.75. | Leveling / proficiency rusher | Stacks with the Scholar perk and with cross-player detonation assist XP - in co-op, every reaction your partner detonates off YOUR status pays you ass | ready |
| **Momentum** | +0.30 BonusSprintSpeed, +0.08 AttackSpeed, -30 MaxStamina | Speed — traversal / hit-and-run | Stacks with Windrunner to make the open world traversable and to reposition between Blood Boil spread pulses; the attack speed helps Shadowfang's dagg | ready |
| **Naudiz, the Tithe of Fear** | You can no longer apply Burning, Bleeding or Poisoned. ApplyBurnOnHitChance/ApplyBleedOnHitChance/ApplyPoisonOnHitChance each -1.00 (clamp to 0). ApplyWeakenOnHitChance +0.50, Appl | Debuffer / boss-fight support | Weaken cuts the target's outgoing damage and Terrify raises the damage it takes - both are read by MythicDamageApplication, so a Terrified Boss takes  | ready |
| **Odal, the Rooted Oak** | BonusSprintSpeed -0.40. Armor +0.30 (relative), MaxHealth x1.20, HealthRegenRate +4/sec, StaminaRegenRate +6/sec. | Siege tank / objective holder | Built for holding a point while a partner kites: pairs with the Warded Name for a genuinely immovable frontline, and with Beacon so your parked positi | ready |
| **Overcharged Barrier** | +220 MaxShield, -3.0 ShieldRegenRate, -25 Armor | Shield — burst buffer / risky | An enormous one-shot buffer for a planned Boss opener or a Shatter setup window where you need to eat one telegraphed hit. Pairs with Reaper's Toll an | ready |
| **Pactbound Frenzy** | +0.30 AttackSpeed, -0.25 StaminaCostReduction, -35 Armor | RISKY — attack speed extremist | The single biggest multiplier on on-hit chance in the pool: it raises Hemorrhage, Kindling, Bloomtender, Rimeshard AND Bloodfeast/Crimson Pact sustain | ready |
| **Perthro, the Magpie** | ItemRarityFind -0.40. ItemQuantityFind +0.80, ProficiencyXPBonus +0.15. | Material farmer / crafter | Volume feeds the crafting economy: gems for sockets, materials for affix crafting, and enough duplicates to actually chase a runeword. Best on low-dan | ready |
| **Plaguewarden** | +0.30 DecreasedDamageFromEnemiesUnderStatusEffects, +0.25 PoisonResistance, +0.20 BleedResistance | Co-op tank — debuff-dependent defense | The defensive twin of Opportunist: your mitigation only exists once the enemy is afflicted, so a Dreadherald / Bloomtender / Venomancer partner is lit | ready |
| **Raido, the Second Wind** | MaxStamina x0.55. StaminaRegenRate +18/sec, StaminaCostReduction +0.25, BonusSprintSpeed +0.15. | Mobility skirmisher | Trades burst stamina for a bottomless trickle - Evade and DashStrike become near-continuous, which is exactly how Evasive and Windrunner want to play. | ready |
| **Reaper's Toll** | +45 LifePerKill, +0.15 BonusDamageToSuperiorEnemies, -3.0 LifePerHit | Lifesteal — pack clearing | Bloomtender and Nova turn a pack into a chain of heals; the Superior bonus means the elite that anchors the pack dies inside the same burst window. Gr | ready |
| **Reaver** | +0.40 BonusAxeDamage, IncomingDamageMultiplier +0.12 (1.00 -> 1.12) | Weapon specialist — Axe / aggressive | The highest raw weapon-class number, tuned for Cleave and pack clearing alongside Reaper's Toll and Bloomtender. Feeds Warbringer's aggression fantasy | ready |
| **Resolute Channel** | +40 Resolve, +0.10 CooldownReduction, -50 MaxHealth | Witchcraft — Resolve pool | Extends Attuned rather than duplicating it: Resolve also raises max stamina, so it quietly pays a dodge/Block build too. With Spellblade it is the cas | ready |
| **Rimeshard** | +0.22 ApplyFreezeOnHitChance, +0.22 ApplyBleedOnHitChance, -0.25 ApplyBurnOnHitChance | Status applier — Brittle specialist | Self-contained Brittle (Frozen + Bleeding -> x1.45) with no partner required, and it is the ONE reaction that survives Rain (freeze only x0.90, bleed  | ready |
| **Scavenger's Creed** | +0.40 ItemQuantityFind, -0.15 ItemRarityFind | Loot — quantity / crafting economy | The crafting-economy counterweight to Grave Robber and Treasure Hunter; pairs with Harvest Rite and Reaper's Toll for a pack-farming route that floods | ready |
| **Shadowfang** | +0.32 BonusDaggerDamage, +0.12 AttackSpeed, -30 MaxHealth | Weapon specialist — Dagger / proc engine | The best on-hit-chance delivery vehicle in the game: raw hit volume multiplies Hemorrhage, Kindling, Bloomtender AND Bloodfeast's LifePerHit at once.  | ready |
| **Spellblade** | +0.35 BonusSkillDamage, -0.10 CooldownReduction, -0.05 AttackSpeed | Skill damage — burst caster | The counterweight to Arcane Cadence: fewer, bigger casts. Stacks with the skill-damage weapon suffix and with Attuned's Resolve pool, and it makes the | ready |
| **Stoneblood** | +180 MaxHealth, +2.5 HealthRegenRate, -0.15 BonusSprintSpeed, -0.05 DodgeChance | Tank — health pool | Raw EHP for Vampiric and Crimson Pact, whose LifePerHit sustain scales with having a big pool to refill. Makes the Berserker's Bargain and Coup de Gra | ready |
| **Thurisaz, the Hammerfall** | You can no longer apply Slowed. ApplySlowOnHitChance -1.00 (clamps to 0). ApplyStunOnHitChance +0.35. | Co-op Shatter detonator | The dedicated Shatter partner: your ally freezes, you stun, x2.00 fires and the Stun still lands afterward. Rain weather buffs stun-flavored hits x1.2 | ready |
| **Thurs, the Slow Heart** | AttackSpeed -0.30. DamagePerHit +0.65, ApplyStunOnHitChance +0.20, StunBuildup... (self) untouched. | Hammer / heavy-weapon stunner | Fewer, larger swings that each carry a real Stun chance - the natural partner rune for the Hammerfall conversion and for Shatter x2.00 in co-op. Bonus | ready |
| **Tireless** | +60 MaxStamina, +4.0 StaminaRegenRate, +0.15 StaminaCostReduction, -0.10 AttackSpeed | Stamina — endurance | Turns Evade and Block into resources you can spend freely; it is the enabling perk that makes Immovable's stamina penalty survivable and lets Feathers | ready |
| **Tithe of Blood** | +0.25 ItemRarityFind, +0.20 ItemQuantityFind, IncomingDamageMultiplier +0.18 (1.00 -> 1.18) | RISKY loot — greed tax | Both loot axes at once, paid for in fragility — the pure risk-for-reward farming perk. Wants Warding Sigil or Stoneblood alongside so the tax is absor | ready |
| **Tiwaz, the Twin Fang** | MaxHealth x0.80, Armor -0.20 (relative). BonusDaggerDamage +0.40, AttackSpeed +0.20, CriticalHitChance +0.12. | Dagger assassin | The weapon-committed rune: speed plus crit plus dagger bonus turns Opportunist and Duelist into a real burst window, and the extra hit rate races stat | ready |
| **Unbound** | +0.15 MaxCooldownReduction (0.80 -> 0.95), +0.10 CooldownReduction, -40 MaxStamina | Cooldown — cap breaker | The ONLY perk that raises the hard CDR ceiling, so it is worthless alone and mandatory once Quickened, Arcane Cadence and CDR gear have pinned you at  | ready |
| **Uruz, the Weeping Wound** | You can no longer apply Poisoned. ApplyPoisonOnHitChance -1.00 (clamps to 0). ApplyBleedOnHitChance +0.45. | Hemomancer / single-target burst | Converts a Poison-prefix weapon into the bleed half of Rupture x1.60 and Brittle x1.45, and pairs with Blood Boil to spread Bleed at 250cm. Excellent  | ready |
| **Warding Sigil** | +120 MaxShield, +6.0 ShieldRegenRate, -60 MaxHealth | Shield — regenerating buffer | Converts your effective health into a resource that refills for free between fights, which pairs perfectly with Vampiric/Bloodfeast (LifePerHit tops H | ready |
| **Wayfarer's Ledger** | +0.40 ProficiencyXPBonus, +0.10 ItemRarityFind, OutgoingDamageMultiplier -0.10 (1.00 -> 0.90) | Proficiency — progression accelerator | Stacks with Scholar for a dedicated leveling slot; the cross-player detonation assist already pays combat proficiency XP, so in co-op a Dreadherald or | ready |
| **Wunjo, the Gladiator's Vow** | MaxShield -1.00 (you can never hold shield) and ShieldRegenRate -1.00. LifePerHit +14, LifePerKill +55, Healing +0.30. | Lifesteal brawler | The exact inverse of the Hollow Vessel, and the rune that makes Vampiric a build instead of a rounding error. Sustain scales with hit count, so it is  | ready |
| **Affixbreaker** | +0.30 damage against enemies carrying any monster affix (Molten, Frozen, Shielded, Vortex), and -0.15 damage against enemies with none. On the killing blow, suppress one affix on o | Anti-elite — affix hunter | Scales with regional danger, since the affix budget widens on the frontier: this perk gets stronger exactly where the loot is best, which pairs it wit | needs code |
| **Berkano, the Frozen Bell** | Shatter no longer consumes Frozen; instead Frozen's remaining duration is halved. Shatter's multiplier drops from x2.00 to x1.55. | Co-op Shatter chain | Frozen survives its own detonation, so the target is immediately eligible for Brittle x1.45 (Frozen+Bleeding) and for a SECOND Shatter from a second p | needs code |
| **Blodh, the Blood Price** | Your skills have NO cooldown. Each cast instead costs 12% of current Health and cannot be cast below 20% Health. | Cooldown-less skill spammer | Nova, DashStrike and Cleave become spammable, which makes it the single best rune for confirming reaction halves on demand - you can force a Shatter o | needs code |
| **Bossbane** | +0.45 damage against Boss-tier enemies only, -0.10 OutgoingDamageMultiplier against every other tier. Your incoming damage from Boss-tier enemies is reduced 0.12. | Anti-elite — Boss specialist | The existing BonusDamageToSuperiorEnemies attribute fires for ALL tiers above Normal, so a true Boss-only lever needs its own gate — which makes this  | needs code |
| **Bulwark's Echo** | Grants a passive aura ability: allies within 800cm gain +50 MaxShield and +3.0 ShieldRegenRate. Your own MaxShield is reduced by 60. | Co-op support — shield commander | Hands the Warding Sigil fantasy to the whole party, and directly counters the Shielded monster affix's attrition pressure. Combines with Warband Banne | needs code |
| **Cascade** | Area reactions gain +70% radius and re-apply at 60% buildup: Blood Boil 250cm -> 425cm, Toxic Bloom 300cm -> 510cm. | Reaction detonator — crowd clear | Converts Bloomtender's Toxic Bloom loop and Hemorrhage's Blood Boil into genuine screen-clearing chains, and the wider spread feeds Opportunist and Ex | needs code |
| **Combo Conductor** | When another player detonates a status YOU applied, both of you gain +0.20 AttackSpeed and +0.15 OutgoingDamageMultiplier for 6 seconds, and the assist proficiency XP is doubled. | Co-op support — combo economy | Built directly on the existing cross-player detonation seam (bCrossActorDetonation / AssistBonus). Turns Dreadherald, Deepmire and Bloomtender applier | needs code |
| **Combustion Wake** | Any reaction you trigger also deposits 40 Burn buildup on every enemy within 400cm of the detonation point. | Reaction detonator — chain igniter | Self-feeding: the wake burns nearby enemies, and your next Hemorrhage bleed on any of them fires Rupture or Blood Boil. In Clear weather (burn x1.15)  | needs code |
| **Death's Door** | While below 25% Health: +0.50 OutgoingDamageMultiplier, +0.20 DodgeChance and +8.0 StaminaRegenRate. Above 25%: -0.08 OutgoingDamageMultiplier. | RISKY — execute-range brinkmanship | Deliberately anti-synergises with Stoneblood and pairs instead with Hollow Vessel or Glass Ward, where you live low by design. With Ruptureblood or Bl | needs code |
| **Detonator's Instinct** | Every reaction the player triggers gains +0.25 to its damage multiplier (Rupture 1.60 -> 1.85, Shatter 2.00 -> 2.25, Toxic Bloom 1.15 -> 1.40). Deep Freeze, which carries no damage | Reaction detonator — universal | The keystone perk of the entire reaction matrix and the payoff slot for Hemorrhage, Rimeshard, Bloomtender and Deepmire. In co-op it fires on cross-pl | needs code |
| **Elhaz, the Overflow** | Status buildup threshold rises from 100 to 130, but buildup ABOVE the threshold is banked instead of discarded (up to 100 carried), so the next application re-procs the status almo | Reaction engine / detonation chainer | The clean answer to reactions consuming their own fuel: after a Rupture eats both statuses, your banked overflow re-applies one of them on the very ne | needs code |
| **Eolh, the Reversed Ward** | 25% of damage taken by allies within 800cm is redirected to YOUR Shield instead. If your Shield is empty the redirect does not happen (allies take it normally). | Co-op protector | The tank rune that makes a fragile partner viable: it is what lets an ally run the Glass Choir (+50% incoming) or the Blood Price without dying. Requi | needs code |
| **Gloomcaller** | While Overcast is the active weather: +0.25 ApplyPoisonOnHitChance, +0.20 IncreasedDamageToEnemiesUnderStatusEffects, +0.15 ItemRarityFind. | Weather specialist — Overcast plaguebringer | Overcast already multiplies poison x1.10; with Venomancer and Bloomtender this makes Toxic Bloom's 300cm spread reliable, and the rarity bonus quietly | needs code |
| **Hagalaz, the Storm-Sworn** | Every weather multiplier that applies to your hits has its deviation from 1.0 DOUBLED. Rain burn x0.75 becomes x0.50; Snow freeze x1.15 becomes x1.30; Rain stun x1.25 becomes x1.50 | Weather nomad / gambler | Rewards players who read the sky and re-slot conversions to match it - Snow plus Drowned Flame plus Frostbite, or Rain plus Hammerfall plus Shatter, h | needs code |
| **Ingwaz, the Lending Hand** | Statuses you apply are ATTRIBUTED to the nearest ally within 2000cm instead of to you. Your own hits therefore count as cross-actor detonations against your own statuses. | Co-op enabler / self-comboist | The most emergent rune in the set: it lets a duo pay the cross-player detonation bonus in BOTH directions off one player's status pressure, and it fee | needs code |
| **Isaz, the Cold Mirror** | Deep Freeze (Slowed+Frozen -> Frozen) additionally applies Slowed to every enemy within 350cm. | Lockdown controller | Converts the matrix's one non-damage reaction into a self-propagating chain: each Deep Freeze slows the neighbours, who then become Deep Freeze candid | needs code |
| **Kaunan, the Quick Rot** | Burn, Poison and Bleed you apply last 2s instead of 5s and tick for x2.20 damage. Buildup decay on targets you afflicted rises from 6/sec to 9/sec. | Solo burst detonator | Front-loads everything for the player who detonates their own combos: Cinderblood gives you both Rupture halves, this rune makes the 1.60 land on a fa | needs code |
| **Ken, the Ember Chain** | Blood Boil's spread (Bleed in 250cm) now also applies 50 Burning buildup and its radius rises to 450cm. Blood Boil's multiplier drops from x1.35 to x1.20. | AoE pyromancer | The spread now carries BOTH halves of Rupture, so every enemy Blood Boil touches becomes a live Rupture x1.60 target for your next hit - the widest se | needs code |
| **Nyd, the Hollow Crown** | Reactions YOU detonate deal x1.00 (no reaction damage bonus at all). Reactions any ALLY detonates off a status YOU applied deal an extra x1.50. | Pure co-op setter / status battery | The most extreme support rune in the set: a Rupture your partner detonates off your Bleed goes 1.60 -> 2.40, and a Shatter goes 2.00 -> 3.00, the high | needs code |
| **Othala, the Shared Wound** | When you detonate a reaction off a status applied by a DIFFERENT player, the hit gains an additional x1.20 and the cross-actor AoE pulse radius doubles. AssistBonus paid to the ori | Dedicated co-op detonator | Rides the existing bCrossActorDetonation seam - it makes Rupture, Shatter and Toxic Bloom pay a premium specifically for partner setup, so a duo where | needs code |
| **Rad, the Beacon** | Allies within 1200cm gain +0.25 IncreasedDamageToEnemiesUnderStatusEffects and +0.10 CriticalHitChance. You lose 0.30 IncreasedDamageToEnemiesUnderStatusEffects. | Co-op damage support | Turns you into the party's force multiplier: your allies' damage-vs-afflicted suffixes and Opportunist/Duelist crit perks all scale off your aura, and | needs code |
| **Ruptureblood** | When Rupture (Bleeding + Burning, x1.60) fires, heal 8% of MaxHealth and gain 25 Shield, once per 3 seconds. | Reaction detonator — self-sustaining burst | Makes the Hemorrhage + Kindling pairing self-healing, which is the sustain answer for Coup de Grace or Berserker's Bargain builds that cannot afford a | needs code |
| **Second Detonation** | Triggering any reaction refunds 2.5 seconds of remaining cooldown on all skills, with a 1.5s internal cooldown. | Cooldown — reaction-driven caster | Closes the loop between the ability system and the reaction matrix: Nova applies a status, the reaction refunds Nova. With Arcane Cadence and Quickene | needs code |
| **Second Wind** | For 8 seconds after dropping below 40% Health: +6.0 StaminaRegenRate, +0.15 DodgeChance and IncomingDamageMultiplier -0.20. 45 second internal cooldown. | Defensive panic button — solo safety net | The escape valve that lets a squishy build (Featherstep, Shadowfang, Coup de Grace) actually survive an Elite ambush; the stamina burst specifically f | needs code |
| **Shatterpoint** | Shatter (Frozen + Stunned) multiplier 2.00 -> 2.45 and its radius becomes a 350cm burst instead of single-target. While no enemy within 1500cm is Frozen, IncomingDamageMultiplier i | Reaction detonator — apex co-op combo | Turns the game's best co-op combo into a build. The intended pair is Deepmire or Frostbite freezing while Earthbreaker or Concussor stuns; the incomin | needs code |
| **Shieldbreaker** | Your damage is multiplied x2.20 against enemy Shield pools specifically (normal damage against Health), and enemy ShieldRegenRate is halved for 5 seconds after you hit it. | Anti-elite — counter to the Shielded affix | A direct, targeted answer to the Shielded monster affix that Elite+ enemies roll, and it makes Affixbreaker's affix-hunting build complete. With Earth | needs code |
| **Sowilo, the Even Hand** | You can never critically hit. CriticalHitChance is forced to 0 and instead every hit is multiplied by (1 + PreRuneCritChance x PreRuneCritDamage) x 0.90 - your average crit, baked  | Steady-state DoT and status attrition | Crit does not scale damage-over-time ticks, so a Venomancer or Kindling build converts wasted crit stats into guaranteed DoT-adjacent throughput. Beca | needs code |
| **Stan, the Ninefold Edge** | The HIGHEST of your BonusSwordDamage, BonusAxeDamage, BonusDaggerDamage, BonusSickleDamage, BonusSpearDamage and BonusHammerDamage applies to whatever weapon you are holding, at 80 | Weapon-swapper / generalist | Frees you to swap weapons for their AFFIXES rather than their type - carry a Burn-prefix hammer for Kindling setup and a Freeze-prefix dagger for the  | needs code |
| **Stormbound** | While Rain is the active weather: +0.20 ApplyStunOnHitChance, +0.15 OutgoingDamageMultiplier, +0.20 SlowResistance. While Clear: -0.12 OutgoingDamageMultiplier. | Weather specialist — Rain conductor | Rain already multiplies stun-flavored hits x1.25 and adds free Slow buildup; this doubles down until a storm is your best fight. Rain-time Slow feeds  | needs code |
| **Sunfed** | While Clear is the active weather: +0.28 ApplyBurnOnHitChance and +0.18 IncreasedDamageToEnemiesUnderStatusEffects. While Rain: -0.20 ApplyBurnOnHitChance. | Weather specialist — Clear-sky pyromancer | Clear already multiplies burn x1.15; stacked with Kindling this makes Rupture and Toxic Bloom near-guaranteed under an open sky, and the afflicted bon | needs code |
| **Sunna, the Still Air** | Your hits always resolve the weather-combat table as if the weather were Environment.Weather.Clear, whatever the sky is doing. | Weather-proof pyromancer | You keep Clear's burn x1.15 permanently and become immune to Rain's burn x0.75 - a burn build's single biggest counter is deleted. Kindling, the Cinde | needs code |
| **Trophy Hunter** | +0.50 ItemRarityFind and +0.30 ItemQuantityFind on kills of Elite tier or above; 0 bonus on Normal and Superior kills. | Loot — tier-gated farming | Multiplies with the existing tier loot scaling and with Champion's Bane / Affixbreaker so the hard kill pays twice. It is the loot perk that makes the | needs code |
| **Ur, the Culling Field** | An enemy under 20% Health that is suffering ANY status effect dies instantly if it is Normal or Superior tier. Elite and Champion instead take 12% of their MaxHealth. Bosses are un | Horde executioner | Every conversion rune in this set feeds it, because they all guarantee you are applying SOME status - so it is the universal payoff rune for status bu | needs code |
| **Vital Link** | Grants an ability: 35% of your LifePerHit healing is mirrored onto the lowest-health ally within 1200cm. | Co-op support — lifesteal medic | Converts Bloodfeast, Crimson Pact and Vampiric from selfish sustain into party sustain without a healer class existing. With Pactbound Frenzy's attack | needs code |
| **Warband Banner** | Grants a passive aura ability: allies within 1000cm gain +0.12 OutgoingDamageMultiplier and +0.10 CriticalHitChance. The wearer receives half the aura (+0.06 / +0.05) and takes Inc | Co-op support — aura commander | The natural fourth slot on an Aegis Vow / Immovable main tank: you convert your own survivability into party damage. Pairs with Bulwark's Echo for a f | needs code |
| **Winterborn** | While Snow is the active weather: +0.25 ApplyFreezeOnHitChance, +0.30 FreezeResistance, +0.15 BonusSprintSpeed. While Clear: -0.15 ApplyFreezeOnHitChance. | Weather specialist — Snow / Shatter setup | Snow already gives freeze x1.15 plus bonus Slow, which chains Deep Freeze into Frozen into a partner's Shatter (x2.00) — the strongest weather-locked  | needs code |
| **Wulf, the Hunted** | Every enemy counts as Superior-or-higher for your BonusDamageToSuperiorEnemies. In exchange, Normal-tier enemies deal +30% damage to you. | Elite-hunter generalist | Unlocks a whole stat line that is normally dead on trash: GiantSlayer plus BonusDamageToSuperiorEnemies affixes become universal damage, so a boss-hun | needs code |
| **Yggr, the Long Rot** | Burn, Poison and Bleed you apply last 9s instead of 5s and tick for x0.55 damage (about 1.0x total, delivered slowly). Buildup decay on targets YOU afflicted drops from 6/sec to 3/ | Attrition / multi-target Venomancer | Halved decay is the real prize: it doubles the window in which a partner can arrive and detonate, making it the best support rune for a duo with a slo | needs code |
| **Yr, the Reaper's Tithe** | LifePerKill no longer heals. Each kill instead grants Shield equal to 2.5 x LifePerKill, up to MaxShield. LifePerHit is unaffected. | Aggressive shield tank | Turns pack clear into a rolling ward - the natural partner to 