#gameplay

# Talent

A talent is a passive innate to a high-rarity weapon. You do not choose it — you find the weapon. That is why a talent
can be stranger and more build-defining than anything the player picks: it is the reason a weapon is worth keeping.

Talents roll on **Legendary** and **Mythic** items. Mythic talents are unique to their item and cannot be extracted or
swapped; Legendary talents can be extracted and moved onto another Legendary. Each item type draws from its own pool.

The quality bar is Diablo 3's unique legendary affixes — *"Every third attack deals triple damage"*, *"Enemies killed
explode"*, *"Teleport no longer has a cooldown but costs resource"*. Not *"+15% damage"*.

![](Drawings/_GearItem.svg)
<center>The item talent, highlighted red in this prototype image.</center>

## The one rule

**A talent bends a rule. It does not add a number.**

If it can be written as "+X% damage", it is an [[Affixes|affix]] wearing a costume. A talent must change a decision the
player makes: when to swing, when to run, what to build around, where to stand, what to carry.

Four rules follow from that one:

- **One idea per talent.** If two talents differ only by which status or weather tag they use, they are the same talent
  with a parameter. Nine weather-plus-status talents is one talent, not nine.
- **Synergy is required.** Every talent names what it pairs with. Appliers feed hunters; risk needs insurance; rhythm
  raises the value of everything on-hit. A talent that only works alone is a weak talent.
- **Never co-op-only.** A talent may involve allies, but a solo player must never be worse off than if it did not
  exist. Ally count must not feed raw stats. Co-op-flavoured effects still do their full job solo, on you.
  See [[Build Systems]].
- **Rarity is a promise.** Rare smooths play. Epic shapes it. Legendary changes it. Mythic is why you keep the weapon.

## Related

[[Item]] · [[Affixes]] · [[Loot]] · [[Rune]] · [[Build Systems]] · [[Reactions and Status Combos]]

---
# Implementation status

*Reconciled against the project by scanning every `TalentDefinition` asset **by class**, not by name. 38 exist, all
present in `TalentPool_Default` with no nulls.*

## What changed: talents are data now

A talent used to need its own `UGameplayAbility` subclass (`TGA_*`). That was the real ceiling on the catalogue — you
cannot reach "hundreds of talents" by writing a class each.

`UTalentDefinition` now carries an optional `ProcRule` (an `FMythicTriggerSpec`). Fill it and leave `AbilityDef.Ability`
empty, and the talent is granted through the same proc engine item affixes and witchcraft already run on. **Adding a
talent is a row of data.** A def needs one of the two; setting both grants both.

The old ability-based talents are untouched and still work.

## The verb vocabulary

The vocabulary was the real limit, not the list. It knew three verbs, so everything authored on it was a number.

| Verb | Does | Unlocks |
|---|---|---|
| `ApplyStatus` | Burn/bleed/freeze/poison/slow/stun the target | Elemental on-hit |
| `BonusDamage` | Extra damage through the normal pipeline | Burst, execute |
| `AoEPulse` | Status to every hostile in a radius | Corpse burst, retaliation |
| `ChainDamage` | Damage jumping to N nearest foes | Chain lightning, ricochet |
| `SelfAttributeBuff` | Change **any** attribute on yourself, instant or timed and stacking | Ramps, shields, mobility, magic-find |
| `LifeSteal` | Heal through the real heal pipeline | Sustain |
| `RefundCooldown` | Knock seconds off everything cooling down | Uptime / rotation |
| `CastAbility` | Cast one of your own abilities as the payload | Anything in the ability library |

**Cheat-death needs no verb.** `GAS.Event.Death.Pre` was declared but never emitted. It now fires on authority *before*
the death latch commits, then health is re-read. A rule bound to it whose payload heals therefore genuinely prevents the
death rather than reacting after it. Re-entrancy is guarded, because that heal runs straight back through the same
function.

**Non-combat work is now a trigger.** Every productive action in the game — fishing, crafting, farming, husbandry,
beekeeping, hunting, skinning, taming, trading, building, reviving — already funnels through
`UProficiencyComponent::GrantProficiencyXP`. That one function now emits `GAS.Event.Proficiency.Gained`, carrying the
track's own tag. Combined with the `RequiredEventTags` gate, "when you fell a tree" and "when you land a fish" are
authorable data. Before this, every gameplay event was a combat event, so a weapon could only ever matter in a fight.

Five other non-combat events already existed and are emitted: item acquired, item used, item equipped, reached a
location, talked to an NPC.

Still missing, and worth building: `SummonMinion`, and a conditional damage multiplier inside the damage
execution (`DamageAmp`).

Gates: `ProcChance`, `bRequiresCrit`, `EveryNthTrigger`, `TargetHealthBelowPct`, `TargetHealthAbovePct`,
`SelfHealthBelowPct`, `RequiredWorldTags`, `TargetTagQuery`, `RequiredEventTags`, `InternalCooldownSeconds`.

`RequiredEventTags` gates on what the event was *about*, as opposed to `TargetTagQuery` which gates on the other party.
It is what turns one broad event into many specific ones.

## Live — data-authored (30)

**Combat (18)** and **non-combat (12)**. All are in `TalentPool_Default` (50 entries, no nulls).

### Non-combat — proof the new hook works

Each fires on `GAS.Event.Proficiency.Gained` and gates on one track's tag. The theme is deliberate: honest work makes
you better at fighting, so a weapon is worth carrying while you gather.

| Talent | Rarity | Rule |
|---|---|---|
| Toll of the Woods | Rare | woodcutting → +15 Power, 30s |
| Miner's Ear | Rare | mining → +20 Armor, 30s |
| Angler's Calm | Rare | fishing → +6 health regen, 45s |
| Forge-Warmed | Epic | crafting → +0.2 attack speed, 60s |
| Harvest Blood | Epic | harvesting → +6 rarity find, 60s |
| Trader's Eye | Rare | trading → +5 quantity find, 60s |
| Hunter's Reward | Epic | hunting → +8% crit chance, 45s |
| Kiln Heart | Epic | cooking → +25% freeze resistance, 90s |
| Still Hand | Epic | alchemy → +20% crit damage, 60s |
| Raised Beam | Rare | construction → +30% stun resistance, 60s |
| Furrow-Fed | Rare | farming → +25 max stamina, 120s |
| Scholar's Edge | Rare | *any* productive work → +15% proficiency XP, 90s |

### Combat

| Talent | Rarity | Rule |
|---|---|---|
| Envious Edge | Epic | on hit, target ≥99% hp → +60 damage |
| Executioner | Legendary | on hit, target ≤15% hp → +200 damage |
| Coup de Grâce | Legendary | on hit, target ≤20% hp → freeze |
| Thirdstrike | Epic | every 3rd hit → +80 damage |
| Cornered Beast | Epic | on hit, self ≤50% hp → +55 damage |
| Last Stand | Legendary | on wounded, self ≤35%, 12s cd → stun 4.5m |
| Ironhide | Rare | on wounded, 3s cd → +25 Armor 5s |
| Bulwark | Epic | on hit, 50% → +6 Shield 6s |
| Leech Fang | Rare | on hit, 30% → heal 8 |
| Gravewalker's Vigour | Rare | on kill → heal 25 |
| Blood Rhythm | Epic | on kill → +2 Power 8s, stacking |
| Reaper's Momentum | Legendary | on kill → −2s all cooldowns |
| Quickstep | Rare | on kill → +80 sprint 5s |
| Stormtongue | Legendary | on hit, 20% → 30 dmg to 3 foes, 7m |
| Widowmaker | Epic | on kill → poison 5m |
| Nightmantle | Epic | on hit at night → burn |
| Retort | Rare | on wounded → burn attacker |
| Gravetithe | Legendary | on kill → +5 Rarity Find 20s |

## Ability-based (20) — assessed

Judged on one question: does it do something the vocabulary cannot express, and does it change how you play?

**Keep (4).** Total Eclipse, Skyfall, Flicker, Wyrdward.
Three are Common rarity, which contradicts talents being innate to high-rarity weapons — promote them. Wyrdward is the
only Mythic talent and its text describes a mood, not a mechanic; it needs a spec.

**Rework to data (7).** Emberwake, Explode, Hoarfrost Edge, Opening Wound, Thornmail Oath, Dawnbreaker,
Stormcaller's Toll. All are "condition → apply status", which no longer needs a class.

**Cut (9).** Sunwrought, Gloomtithe, Snowbound Executioner, Harvest Reaper, Winter's Due, Winterkiller, Nightfeeder,
Bloodwake Reaper, Skullcracker. Nine of these are the same rule wearing different weather — Bloodwake Reaper *is*
Emberwake, Winterkiller *is* Winter's Due, Nightfeeder is Emberwake plus a night gate. Skullcracker has no rule behind
it at all.

Nothing has been deleted. These are proposals.

## Rules for authoring one

- **Bend a rule.** If it could be written as "+X% damage", it is not a talent.
- **One idea per talent.** If two differ only by a tag, they are the same talent with a parameter.
- **Never co-op-only.** A talent may involve allies but must not leave a solo player worse off. See [[Build Systems]].
- **Rarity is a promise.** Rare smooths play, Legendary changes it, Mythic is why you keep the weapon.
- **Data, not code.** If a new talent needs a new ability class, the vocabulary is missing something — widen it.
- **Inert by default.** An unset rule grants nothing, so a half-authored row cannot break an item.

---


## Talents were switched off by a potion (fixed 2026-08-17)

Every session logged "Failed to load talent pool", and talents never rolled.

The pool was fine. `TalentPool_Default` holds about twenty talents, and all eight weapons that can roll one point
at it correctly.

The problem was the **healing potion**. It carried four fragments — affixes, talent, attack and consumable — when
only the consumable one belongs on a potion. The other three were copied from whatever weapon it was duplicated
from, and its talent fragment had **no pool set**. Loading a null pool is what produced the error.

The potion now carries only its consumable behaviour. Talents load cleanly.

### Worth remembering

One mis-authored item broke a system that was otherwise entirely correct. The error named the *system* ("failed to
load talent pool") and gave no hint that the cause was a potion — checking every asset that carries the fragment,
not just the ones the system is "about", is what found it.

## Related

[[Item]] · [[Affixes]] · [[Loot]]

---


---

# The catalogue

**Reading a row.** *Effect* is the mechanic — concrete, with numbers. *Synergy* names what it wants to be paired with
and why.

A Synergy cell beginning **`NEEDS:`** marks a talent the current proc vocabulary cannot express yet, and names the
missing mechanic. Those are design, not deliverables — they tell us which engine hook unlocks the most content. The
ones without that marker are authorable today as a row of data.

The catalogue is grouped into seven domains. Within a domain, sections are clusters of related ideas meant to be read
together, because half the value is in the pairings.

| Domain | What it covers |
|---|---|
| I — Core combat loops | The foundational archetypes: execute, rhythm, risk, sustain, ramps, uptime, chains, retaliation |
| II — Elements, chains and reactions | Fire, frost, lightning, poison, bleed, and what happens when two meet |
| III — Weapons, tempo and stance | Weapon family identity, rhythm, crit architecture, positioning, attack economy, duelling |
| IV — Defence, survival and risk | Shields, mitigation, thorns, brinkmanship, recovery, control, fighting alone |
| V — Movement, the world and the hunt | Mobility, ambush, weather, seasons, terrain, travel, tracking |
| VI — Greed, professions and survival | Loot, gathering, crafting, trade, expeditions, farming, proficiency |
| VII — Spectacle, curses and capstones | Summons, hexes, transformations, fate, death, and the rule-breakers |


# Domain I - Core combat loops

## 1. Execute and opening

The target's health bar is the gate. Rewards choosing *when* to swing.

| Talent             | Rarity    | Effect                                                       | Synergy                                                 |
| ------------------ | --------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| Envious Edge       | Epic      | First blow on an unwounded foe deals +60.                    | Ambush and burst; pairs with anything that opens fights |
| Executioner        | Legendary | Foes under 15% health take +200.                             | Any pack clear; brutal with Thirdstrike                 |
| Coup de Grace      | Legendary | Foes under 20% health freeze where they stand.               | Shatter reactions; hands frozen targets to Shatterpoint |
| Widow's Mercy      | Epic      | Foes under 25% health take double status buildup.            | Status appliers; guarantees a reaction on the finisher  |
| Last Word          | Rare      | Killing blows refund 20 stamina.                             | Sustained melee; funds Wellspring rotations             |
| Opening Gambit     | Epic      | Your first strike each combat is a guaranteed critical.      | Crit architecture; opens with Deathmark                 |
| Unbloodied         | Rare      | +35% damage to foes at full health.                          | Burst openers; anti-elite                               |
| Vulture's Patience | Epic      | +100% damage below 10% health, âˆ’15% above 50%.             | Pure finisher builds; wants a partner who softens       |
| Threshold          | Legendary | Reducing a foe below half health staggers them.              | Control chains; sets up Shatterpoint                    |
| Red Harvest        | Epic      | Each kill under 20% health grants +3 Power for 10s.          | Ramping stacks; snowballs a pack                        |
| Mercy Killing      | Rare      | Heal 40 on killing something below 15% health.               | Sustain; rewards clean finishes                         |
| First Blood        | Epic      | The first foe you kill each combat drops an extra loot roll. | Greed; stacks with Gravetithe                           |
| Deathmark          | Legendary | Critical hits mark a foe: all damage to them +20% for 5s.    | Co-op focus fire; the best partner talent in the set    |
| Cull               | Mythic    | Foes below 8% health die instantly. 3s cooldown.             | The capstone finisher; makes Vulture's Patience absurd  |

## 2. Rhythm and counting

The Nth strike is the gate. Rewards playing to a beat instead of mashing.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Thirdstrike | Epic | Every third strike deals +80. | Attack speed; the baseline rhythm talent |
| Fivefold Toll | Epic | Every fifth strike staggers everything around you. | Crowd control; opens for AoE |
| Tally of the Dead | Legendary | Every tenth kill looses a poison nova. | Pack clearing; Toxic Bloom setups |
| Patient Hand | Epic | After four non-critical hits the next is guaranteed critical. | Crit architecture; pairs with Deathmark |
| Metronome | Rare | Every second strike applies a status buildup. | Combo openers; cheap and reliable |
| Seventh Seal | Legendary | Every seventh strike casts your Q ability free. | Ability builds; huge with long cooldowns |
| Drumbeat | Epic | Consecutive hits on one target add +8% each; resets on switching. | Duelling; a real anti-swarm tradeoff |
| Cadence | Rare | Every fourth strike restores 15 stamina. | Stamina economy; enables heavy weapons |
| Ninth Wave | Legendary | Every ninth strike releases a 150-damage shockwave in 6m. | Pack clearing; the payoff for slow weapons |
| Second Wind | Rare | Every fourth wound you take is ignored entirely. | Tanking; brinkmanship insurance |
| Counting Crows | Epic | Every third kill summons a raven that harries a foe for 8s. | Summons; free chip damage |
| Triplet | Epic | Every third strike hits three times for a third each. | Status appliers — three buildup applications, not one |
| Long Count | Mythic | Every twentieth strike deals 1000% damage. | The lottery talent; pairs with attack speed |
| Offbeat | Legendary | Odd strikes gain crit chance, even strikes gain crit damage. | Crit architecture; rewards uninterrupted chains |

## 3. Brinkmanship

Your own health bar is the gate. Risk as a build.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Cornered Beast | Epic | Below half health every blow deals +55. | The baseline low-health talent |
| Red Mist | Legendary | Below a quarter health every blow is critical. | Crit damage stacking; suicidal and glorious |
| Deathwish | Mythic | The closer to death, the faster you swing, to +50% attack speed. | Status appliers; hit rate is the real status stat |
| Last Stand | Legendary | Cornered below 35% you stun everything near. 12s cooldown. | Escape and reset; buys the heal |
| Bloodprice | Legendary | Strike far harder, paying 3% of your own health per hit. | Lifesteal builds; suicide without them |
| Iron Will | Epic | Below 40% health you cannot be stunned, feared or frozen. | Anti-control; makes brinkmanship survivable |
| Death's Door | Mythic | The blow that would kill you leaves you at 1 health. Once per 90s. | The insurance every glass cannon needs |
| Spite | Rare | Below half health, foes that strike you take 50 back. | Retaliation tanking |
| Desperate Measures | Epic | Below 30% health your cooldowns tick twice as fast. | Ability builds; panic-button uptime |
| Wounded Animal | Rare | Below half health gain +25% movement speed. | Kiting; escape and re-engage |
| Grim Resolve | Epic | Every 10% health missing grants +5% damage reduction. | Tanking; rewards staying hurt |
| Blood Debt | Legendary | Damage you take arrives over 4s instead of instantly. | Burst survival; lifesteal can outheal it |
| Martyr's Crown | Mythic | At 1 health you deal triple damage. You do not regenerate. | The purest expression of the archetype |
| Second Heart | Epic | Dropping below 25% heals you 30%, once per combat. | Sustain; a soft cheat-death |

## 4. Sustain and lifesteal

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Leech Fang | Rare | 30% of strikes heal you 8. | The baseline sustain talent |
| Gravewalker's Vigour | Rare | Each kill restores 25 health. | Pack clearing; scales with kill rate |
| Bloodlust | Epic | Heal 10% of all damage dealt. | Big-hit builds; scales with Power |
| Sanguine Rite | Legendary | Critical hits heal 25% of the damage dealt. | Crit architecture; the crit sustain payoff |
| Carrion Feast | Epic | Standing near a corpse regenerates 15 health per second. | Pack clearing; rewards holding ground |
| Vampiric Chill | Epic | Healing yourself also chills nearby foes. | Combo openers; sustain that is also control |
| Transfusion | Legendary | Healing yourself heals the nearest ally the same. | Co-op support — and it still works solo, on you |
| Bitter Draught | Rare | Potions heal 50% more but blur your sight briefly. | Survival; a real tradeoff |
| Life Tithe | Epic | Each status you apply heals you 12. | Status appliers; sustain from utility |
| Iron Stomach | Rare | Food and drink restore 60% more. | Survival and exploration |
| Undying Rot | Legendary | Poison you apply heals you a third of its damage. | Toxic builds; turns a DoT into sustain |
| Blood Moon | Mythic | At night all healing you receive doubles. | Weather nomad; pairs with Nightmantle |

## 5. Ramping stacks

Reward staying in the fight. Each is a decision about whether to keep going.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Blood Rhythm | Epic | Each kill grants +2 Power for 8s, stacking. | The baseline ramp |
| Momentum | Epic | Each strike grants +2% attack speed for 4s, to 10 stacks. | Status appliers; hit rate compounds |
| Warlord's Tally | Legendary | Each kill grants +1% damage permanently until you die. | Deep dungeon runs; high risk |
| Frenzy | Rare | Each strike grants +1% crit chance; resets on a critical. | Crit architecture; self-balancing |
| Gathering Storm | Legendary | Every 10s in combat, +5% damage. Resets out of combat. | Boss fights; rewards long engagements |
| Bloodscent | Epic | Each wounded foe within 15m grants +3% damage. | Pack fighting; AoE builds |
| Cairn | Epic | Each kill grants +8 Armor for 12s, to 8 stacks. | Tanking; survivability from aggression |
| Hoarder's Grip | Rare | Each item picked up grants +2% loot find for 60s. | Greed; farming loops |
| Runner's High | Rare | Each second sprinting grants +2% speed, to +30%. | Traversal and exploration |
| Executioner's Ledger | Legendary | Each kill under 20% health adds +1 Power for the session. | Finisher builds; the long game |
| Ascendant | Mythic | Every fifth stack of anything doubles that stack's value. | The capstone for every ramp build |
| Steady Hand | Epic | Each second untouched grants +4% crit damage, to +40%. | Ranged and careful play |
| Vengeance Ledger | Epic | Each wound taken grants +4% damage for 6s, to 6 stacks. | Tanking; damage from being hit |
| Deep Roots | Legendary | Standing still grants +10% damage per second, to +50%. Lost on moving. | Heavy weapons; a true positional tradeoff |


## 6. Cooldown and uptime

Turn kills and hits into ability uptime. These reshape a rotation rather than padding a stat.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Reaper's Momentum | Legendary | Each kill takes 2s off every cooldown. | Ability builds; the baseline uptime talent |
| Unbroken Chain | Legendary | Killing an elite wipes 8s off every cooldown. | Boss and elite hunting |
| Second Nature | Epic | Critical hits shave 1s off your cooldowns. | Crit architecture; converts crit into uptime |
| Wellspring | Rare | Each kill restores 20 stamina. | Heavy weapons; funds the next swing |
| Deep Breath | Epic | Five seconds untouched makes your next ability free. | Careful play; hit-and-run |
| Overclock | Legendary | Using an ability grants +20% attack speed for 4s. | Weaving abilities into melee |
| Ritualist | Epic | Abilities cost 30% less stamina but have 15% longer cooldowns. | Stamina-starved builds; a real trade |
| Echo | Mythic | Your Q ability has a 20% chance to cast twice. | The ability-build capstone |
| Cold Start | Rare | Your first ability each combat has no cooldown. | Opener builds |
| Attunement | Epic | Each 10% Resolve you have unspent grants +2% ability damage. | Witchcraft crossover; rewards restraint |
| Relentless | Legendary | Landing three strikes in 2s refunds 1s of cooldown. | Fast weapons; sustained pressure |
| Long Rest | Rare | Out of combat, cooldowns tick three times as fast. | Exploration; fewer forced waits |

## 7. Chain, ricochet and spread

Damage that does not stop at the first target.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Stormtongue | Legendary | 20% of strikes leap to three nearby foes for 30. | The baseline chain talent |
| Widowmaker | Epic | The slain burst, poisoning everything around them. | Pack clearing; Toxic Bloom |
| Emberwake | Epic | The dead burn, and the burning spreads. | Fire builds; Blood Boil setups |
| Arc | Epic | Every fifth strike arcs to two foes for half damage. | Rhythm crossover |
| Contagion | Legendary | Statuses on a dying foe jump to the nearest living one. | Status builds; the pack never gets clean |
| Cleave Wide | Rare | Strikes hit a second foe within 2m for 40%. | Melee crowd control |
| Splinter | Epic | Critical hits scatter three shards for 25 each. | Crit architecture |
| Corpse Bloom | Epic | Corpses detonate after 3s for 120 in 4m. | Pack clearing; delayed AoE |
| Wildfire | Epic | Burning foes spread their fire to those near them. | Fire builds; chain reaction |
| Rolling Thunder | Legendary | Each foe a chain passes through adds +15% to the next jump. | Dense packs; scaling AoE |
| Shared Fate | Legendary | 20% of damage dealt to a marked foe is dealt to all marked foes. | Deathmark; co-op focus fire |
| Whirl | Rare | Every fourth strike hits everything within 3m. | Melee AoE baseline |
| Ricochet | Epic | Thrown and ranged strikes bounce once to a nearby foe. | Ranged builds |
| Reaping Arc | Mythic | Killing blows sweep 8m and deal your weapon damage to everything caught. | The pack-clear capstone |

## 8. Retaliation and thorns

Being hit is a resource.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Retort | Rare | Those who wound you are scalded. | The baseline retaliation talent |
| Ironhide | Rare | Being wounded grants +25 Armor for 5s. | Tanking; stacks under pressure |
| Briar Coat | Legendary | Wound the wearer and the thorns bleed them. | Bleed builds; Rupture setups |
| Thundergird | Epic | Every blow you take earths itself in whoever is nearest. | Pack tanking |
| Spiteful Ward | Rare | Being struck raises a shield against the next blow. | Mitigation stacking |
| Mirror Skin | Legendary | 15% of damage you take is dealt back exactly. | Tanking; scales with enemy damage |
| Bulwark | Epic | Every second blow you land raises a small shield. | Sustained melee tanking |
| Riposte | Epic | Blocking a blow makes your next strike critical. | Block builds; active defence |
| Hoarfrost Mantle | Epic | Taking damage chills the attacker. | Frost builds; Deep Freeze setups |
| Grudge | Epic | Each time a foe wounds you, you deal +10% to that foe, stacking. | Duelling; boss fights |
| Pincushion | Rare | Ranged attacks against you deal 30% less. | Anti-archer; positional |
| Avalanche | Mythic | Every tenth wound you take collapses the ground for 400 in 8m. | Tank capstone; the payoff for eating hits |

## 9. Mobility and repositioning

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Quickstep | Rare | Each kill quickens your step for 5s. | Pack clearing; keeps momentum |
| Flicker | Rare | A chance to blink to a random foe on kill. | Aggressive repositioning |
| Bolthole | Legendary | Dropping below 30% health makes you vanish, whether you meant it or not. | Brinkmanship insurance |
| Windfoot | Rare | Ending a life leaves you fleet. | Traversal between fights |
| Shadowstep | Epic | Your dash passes through foes and strikes them for 60. | Dash builds; damage from movement |
| Warding Reflex | Epic | A heavy blow throws your guard up on its own. 20s cooldown. | Tanking; automatic defence |
| Skyfall | Epic | You are torn from the earth and fall back shattered by divine wrath. | Spectacle; entry burst |
| Ghostwalk | Legendary | For 2s after dashing you pass through foes and take 50% less. | Escape; repositioning through packs |
| Fleetfoot | Rare | You move unhindered through difficult ground and shallow water. | Exploration and traversal |
| Chase | Epic | Foes below half health pull you 3m toward them when you strike. | Finisher builds; closes gaps |
| Vault | Epic | Your dash has two charges but a longer shared cooldown. | Mobility builds; a real trade |
| Wind at Your Back | Legendary | Sprinting for 3s grants a shield worth 15% of your health. | Traversal into combat |

## 10. Status hunters

Conditional on what is already on the target. These are what make status application worth building around.

| Talent             | Rarity    | Effect                                                                  | Synergy                                     |
| ------------------ | --------- | ----------------------------------------------------------------------- | ------------------------------------------- |
| Shatterpoint       | Legendary | Strike something frozen and it comes apart: +150.                       | Freeze appliers; the Shatter payoff         |
| Bloodhound         | Epic      | A bleeding foe cannot get away from you.                                | Bleed appliers; control                     |
| Cull the Sick      | Rare      | The poisoned take +30% from you.                                        | Poison appliers                             |
| Kindled            | Epic      | Burning foes take +40% from your critical hits.                         | Fire and crit crossover                     |
| Brittle            | Legendary | Frozen foes take double critical damage.                                | Freeze plus crit architecture               |
| Rupture            | Legendary | Striking a bleeding foe with a heavy blow bursts it for 200.            | Bleed builds; the burst payoff              |
| Slowfall           | Rare      | Slowed foes take +25% and cannot dodge.                                 | Slow appliers; reliability                  |
| Stunbreaker        | Epic      | Stunned foes take +50% and the stun lasts 1s longer.                    | Control builds                              |
| Toxic Bloom        | Legendary | A poisoned foe that dies leaves a lingering cloud.                      | Poison builds; pack clearing                |
| Compounding        | Mythic    | Each different status on a foe grants +20% damage to it.                | Multi-status builds; the crossover capstone |
| Frostbite          | Epic      | Chilled foes accumulate freeze twice as fast.                           | Freeze builds; faster to the payoff         |
| Wildfire Hunter    | Epic      | Burning foes near other burning foes take +30%.                         | Fire spread builds                          |
| Weakened Prey      | Rare      | Foes under any status take +15%.                                        | The generalist status talent                |
| Blood in the Water | Epic      | +5% damage per bleeding foe on the field.                               | Bleed AoE builds                            |
| Purge              | Legendary | Striking a foe consumes one status for a burst of that status's damage. | Detonator builds; a real decision           |
| Grave Warden       | Epic      | The restless dead fear this weapon above all.                           | Undead regions; anti-family                 |


## 11. Status appliers and combo openers

The other half of the loop. These exist to feed section 10.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Nightmantle | Epic | Under a night sky your strikes catch fire. | Kindled, Wildfire |
| Hoarfrost Edge | Epic | The edge is always colder than the air. | Shatterpoint, Brittle |
| Opening Wound | Rare | Your critical strikes never close cleanly. | Rupture, Blood in the Water |
| Serpent's Kiss | Epic | Every third strike poisons deeply. | Toxic Bloom, Cull the Sick |
| Concussive | Epic | Heavy attacks stun on a 25% chance. | Stunbreaker, control chains |
| Tanglefoot | Rare | Your strikes slow on a 40% chance. | Slowfall, kiting |
| Plaguebearer | Legendary | Poison you apply spreads to one nearby foe every 2s. | Toxic builds; self-propagating |
| Ashmaker | Legendary | Burn you apply cannot be cleansed and burns 50% hotter. | Fire builds; reliability |
| Deepfreeze | Legendary | Freeze buildup you apply does not decay. | Freeze builds; solves the decay problem |
| Ragged Edge | Epic | Bleeding you apply stacks twice as high. | Bleed builds; Rupture fuel |
| Sixfold Curse | Mythic | Your strikes cycle through all six statuses in order. | Compounding; the multi-status enabler |
| Wildlash | Epic | Critical hits apply a random status at full buildup. | Crit plus status crossover |
| Contaminant | Rare | Statuses you apply last 40% longer. | Every status build; the quiet generalist |
| Firstfrost | Epic | The first strike on each foe applies freeze. | Opening builds; pack setup |

## 12. Weather, time and season

The world is the gate. Rewards playing with the sky instead of ignoring it.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Sunwrought | Epic | Under clear sky your strikes set the air alight. | Fire builds; clear-weather nomad |
| Stormcaller's Toll | Epic | While it rains your hits threaten to stun. | Control builds; rain chasing |
| Snowbound | Epic | In falling snow your hits bite to the bone. | Freeze builds |
| Gloomtithe | Legendary | Under grey skies rot takes hold at once. | Poison builds |
| Nightfeeder | Legendary | After dark a kill opens every wound nearby. | Bleed builds; night runs |
| Dawnbreaker | Epic | At first light your critical strikes carry the sun. | Crit plus fire |
| Harvest Reaper | Epic | In autumn what you fell feeds the soil around it. | Seasonal farming crossover |
| Winter's Due | Legendary | In winter, foes you kill freeze those beside them. | Freeze chain builds |
| Stormchaser | Epic | Lightning weather grants +25% attack speed. | Rain builds; the aggressive half |
| Sunless | Legendary | You take 25% less damage at night and 15% more by day. | Nocturnal builds; a real schedule |
| Petrichor | Rare | Rain restores 8 health per second out of combat. | Exploration sustain |
| Long Winter | Legendary | Your freezes last through summer as if it were winter. | Removes a seasonal weakness |
| Thawblade | Epic | In spring your strikes cleanse one status from you. | Self-cleanse; seasonal utility |
| Solstice | Mythic | On the longest and shortest days of the year, all your talents trigger twice. | The calendar capstone |

## 13. Crit architecture

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Duellist's Eye | Rare | +15% crit chance against foes fighting only you. | Single-target; isolation |
| Ruin | Epic | +40% crit damage, âˆ’10% crit chance. | Crit damage stacking |
| Sharpen | Rare | +12% crit chance on your first strike each combat. | Openers |
| Executioner's Focus | Legendary | Critical hits on foes below half health deal triple. | Finisher plus crit |
| Bloodsurge | Epic | Critical hits grant +20% attack speed for 5s. | Ramping; crit into tempo |
| Perfect Strike | Mythic | Every critical hit is treated as a critical of a critical. | The crit capstone |
| Lucky Streak | Epic | Three criticals in a row grants a free ability cast. | Ability crossover |
| Unlucky | Legendary | âˆ’50% crit chance, but criticals deal quadruple. | Gambling builds; huge variance |
| Precision | Rare | Crit chance cannot be reduced below 20% by any source. | Reliability floor |
| Killing Eye | Epic | Critical hits reveal a foe's weak point: next hit +50%. | Follow-up rewards |
| Butcher's Rhythm | Epic | Each non-critical strike adds +3% crit chance until one lands. | Self-correcting; pairs with Frenzy |
| Headtaker | Legendary | Critical hits that kill grant +5 Power for 15s, stacking. | Crit plus ramp |

## 14. Weapon family identity

Each pushes one weapon family somewhere the others cannot go.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Woodsman's Grudge | Epic | Axes bleed deeply and reliably. | Bleed builds; Rupture |
| Anvilfall | Epic | Hammers stun often but swing slower. | Control builds; Stunbreaker |
| Spearpoint Doctrine | Epic | Spears crit more and reach further. | Skirmisher; kiting |
| Tempo Sigil | Epic | Daggers swing far faster for less crit damage. | Status appliers; hit rate |
| Sickleblade | Epic | Sickles poison, and poisoned foes yield more harvest. | Toxic plus greed crossover |
| Swordmaster | Rare | Swords have no weakness: +10% to everything they do. | The generalist choice |
| Greatweapon Doctrine | Legendary | Two-handed weapons cleave a 4m arc every swing. | Melee AoE |
| Duel Wielder | Legendary | One-handed weapons strike twice for 60% each. | Status appliers; doubled applications |
| Hafted Reach | Epic | Polearms hit from 2m further and knock back on heavy swings. | Positional control |
| Throwing Arm | Epic | Thrown weapons return to your hand and can be thrown again at once. | Ranged melee hybrid |
| Bowyer's Patience | Epic | Fully drawn shots pierce two extra foes. | Ranged lines; pack shots |
| Shieldbearer | Legendary | Blocking with a shield reflects 40% and refunds stamina. | Tanking; active defence |
| Bare-Knuckle | Legendary | Unarmed strikes are three times faster and apply every status you have. | The joke build that actually works |
| Weaponmaster | Mythic | Your weapon counts as every family at once for talents and bonuses. | The capstone that unlocks every family talent |

## 15. Defence, shields and mitigation

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Bulwark's Grudge | Epic | Far more armour and shield, far less speed. | Immovable tank chassis |
| Stoneskin | Rare | The first blow of each combat deals 70% less. | Opener protection |
| Aegis | Epic | Shields you gain last twice as long. | Shield stacking builds |
| Coldblooded | Epic | Strong resistance to freeze, stun and slow. | Anti-control anchor |
| Plaguewarden | Epic | You can stand in your own poison unharmed and hit harder for it. | Toxic builds; field control |
| Turtle | Legendary | Standing still for 2s grants 50% damage reduction. | Positional tanking; anti-Deep Roots |
| Absorbent | Epic | 20% of damage taken becomes shield instead. | Sustained tanking |
| Ward of Thorns | Epic | Your shield damages whoever breaks it. | Retaliation crossover |
| Unbreakable | Legendary | You cannot be reduced below 1 health by a single blow. | Anti-burst; brinkmanship enabler |
| Last Bastion | Legendary | Below 20% health you gain a shield worth 40% of your health. 60s cooldown. | Emergency defence |
| Guarded Advance | Rare | Blocking while moving costs no stamina. | Active defence; mobility |
| Warded Flesh | Epic | Damage over time against you is halved. | Anti-status; counters DoT packs |
| Deflection | Epic | Every fourth blow against you is fully blocked. | Rhythm crossover on defence |
| Adamant | Mythic | Damage you take is capped at 8% of your maximum health per blow. | The tank capstone |


## 16. Anti-elite and boss

Narrow by design. These are the talents you swap in for a fight, not the ones you run always.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Giantslayer | Epic | +40% damage to foes larger than you. | Boss hunting |
| Kingsbane | Legendary | +60% damage to Champions and Bosses, âˆ’20% to everything else. | Dedicated boss loadout |
| Affix Breaker | Legendary | Elite affixes on your target are suppressed for 5s after a critical. | Counters Champion affixes |
| Crownfall | Epic | Killing an elite grants every ally within 20m +10% damage for 15s. | Co-op; still fine solo, just on you |
| Pack Leader | Rare | +20% damage while outnumbered three to one. | Solo play; explicitly rewards it |
| Lone Wolf | Epic | +25% damage and +15% damage reduction while no ally is within 20m. | Solo identity; the counterpart to co-op talents |
| Trophy Hunter | Epic | Elites drop an extra loot roll. | Greed; boss farming |
| Bane of the Superior | Rare | Superior and better foes take +20% from your first strike. | Openers on elites |
| Siegebreaker | Legendary | Your damage ignores 30% of armour. | Anti-tank; heavily armoured foes |
| Titanfall | Mythic | Killing a Boss permanently grants +2 Power for the session. | The long-run capstone |

## 17. Greed, loot and magic find

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Gravetithe | Legendary | Killing sharpens your eye for treasure for 20s. | Farming loops |
| Prospector's Instinct | Epic | Each kill grants quantity find for 30s. | Volume farming |
| Hollow Crown | Legendary | Far more rarity and quantity find, far less health. | Glass-cannon treasure hunting |
| Coinsight | Rare | Foes drop 25% more coin. | Trading and economy builds |
| Tomb Robber | Epic | Chests you open have a chance to contain a second item. | Exploration; secret hunting |
| Scavenger | Rare | Corpses can be searched a second time. | Slow, thorough play |
| Alchemist's Eye | Epic | Reagents and ingredients drop at twice the rate. | Crafting and alchemy |
| Beastbane Trophy | Epic | Creature kills yield an extra hide or trophy. | Hunting and husbandry |
| Cursed Fortune | Legendary | Doubled loot find, but foes are 20% stronger. | Risk-for-reward farming |
| Gleaner | Rare | Automatically pick up coin and reagents within 5m. | Quality of life with a build cost |
| Prospector's Curse | Mythic | Every item you find is one rarity higher. Your maximum health is halved. | The greed capstone |
| Magpie | Epic | Picking up an item grants +4% movement speed for 10s, stacking. | Farming momentum |

## 18. Proficiency and the world

Talents for players who are not primarily here to fight. A weapon should be able to make you better at everything else.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Scholar's Edge | Rare | Even killing teaches you something: proficiency XP for 60s. | Levelling any track |
| Toll of the Woods | Rare | Felling a tree steadies your hand for the next. | Woodcutting loops |
| Miner's Ear | Rare | Ore veins yield an extra swing's worth. | Mining loops |
| Green Thumb | Epic | Crops you plant mature one stage faster. | Farming |
| Angler's Patience | Rare | Fish bite 30% faster and fight 20% less. | Fishing |
| Cook's Instinct | Epic | Food you cook grants its buff for twice as long. | Survival; buff uptime |
| Trailwise | Epic | Tracks and spoor stay visible three times longer. | Hunting |
| Cartographer | Legendary | Discovering a place reveals every place within 200m. | Exploration; map filling |
| Packmule | Rare | Carry 40% more before becoming encumbered. | Hoarding; long expeditions |
| Tinker's Hand | Epic | Crafting has a 15% chance to cost no materials. | Crafting economy |
| Nightworker | Epic | All proficiency gains are doubled at night. | Nocturnal play |
| Master of Trades | Mythic | Your lowest proficiency always levels at the rate of your highest. | The alt-play capstone |

## 19. Summons and spectacle

The ones players talk about.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Hollow King | Mythic | The things you kill get back up, briefly, on your side. | Pack clearing; the necromancer fantasy |
| Counting Crows | Epic | Every third kill summons a raven to harry a foe. | Chip damage; rhythm crossover |
| Wolfcall | Legendary | Dropping below half health calls a wolf to fight for 20s. | Brinkmanship; emergency help |
| Emberling | Epic | Burning foes that die leave a fire wisp for 10s. | Fire builds |
| The Gallows Wind | Mythic | Enough kills in quick succession and a storm follows you. | The kill-streak capstone |
| Effigy | Legendary | Taking fatal damage leaves a decoy that explodes. | Escape plus damage |
| Standard Bearer | Epic | Planting your weapon grants everyone near it +15% damage for 10s. | Hold-the-line fights |
| Swarm | Legendary | Every fifth kill releases insects that seek out three foes. | Pack clearing |
| Bound Spirit | Epic | The first foe you kill each combat fights beside you until it dies. | Attrition; free body |
| Skyfall | Epic | You are torn from the earth and fall back shattered by divine wrath. | Entry burst |
| Total Eclipse | Legendary | Five kills in ten seconds by day brings on an eclipse. | Kill-rate builds; a real state change |
| Wyrdward | Mythic | When its bearer falls, the world stops to notice. | Needs a spec; currently mood, not mechanic |

## 20. Curses and amplification

Make a target worse rather than your hit bigger. These are the co-op and setup talents — and every one still functions solo.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Deathmark | Legendary | Critical hits mark a foe: all damage to them +20%. | The premier setup talent |
| Enfeeble | Epic | Struck foes deal 20% less damage for 6s. | Tanking; incoming reduction |
| Sunder | Epic | Struck foes lose 25% armour for 8s, stacking twice. | Any damage build; multiplies everything |
| Hex of Frailty | Legendary | Cursed foes take +15% from every source. | Co-op focus fire; works solo too |
| Sap | Rare | Struck foes move 20% slower for 4s. | Kiting; control |
| Doomtouch | Legendary | The foe you have hit most in a fight takes +30% from you. | Duelling; boss fights |
| Blind | Epic | Critical hits blind a foe for 3s, causing them to miss. | Defensive utility |
| Terror | Epic | Foes below 20% health flee from you. | Crowd control; a mixed blessing |
| Mark of the Quarry | Epic | One foe at a time is your quarry: +25% damage and they cannot lose you. | Hunting; single target |
| Shatter Armour | Legendary | Heavy blows permanently remove 10% armour, stacking three times. | Long fights; boss killing |
| Curse of Echoes | Mythic | Damage to a cursed foe is echoed at 30% to every other cursed foe. | Multi-mark builds; the amplification capstone |
| Weakening Presence | Rare | Foes within 8m of you deal 8% less damage. | Passive tanking aura |

## 21. Mythic capstones

Rule-breakers. One per weapon at most, and each should reshape a whole build.

| Talent             | Rarity | Effect                                                               | Synergy                     |
| ------------------ | ------ | -------------------------------------------------------------------- | --------------------------- |
| Ascendant          | Mythic | Every fifth stack of anything doubles that stack's value.            | Every ramp build            |
| Compounding        | Mythic | Each different status on a foe grants +20% damage to it.             | Every multi-status build    |
| Perfect Strike     | Mythic | Every critical hit is a critical of a critical.                      | Every crit build            |
| Adamant            | Mythic | No single blow can take more than 8% of your health.                 | Every tank build            |
| Weaponmaster       | Mythic | Your weapon counts as every family at once.                          | Unlocks every family talent |
| Master of Trades   | Mythic | Your lowest proficiency levels at the rate of your highest.          | Every non-combat build      |
| Prospector's Curse | Mythic | Everything you find is one rarity higher. Half health.               | Every greed build           |
| Cull               | Mythic | Foes below 8% health die instantly.                                  | Every finisher build        |
| Sixfold Curse      | Mythic | Your strikes cycle every status in order.                            | Enables Compounding         |
| Echo               | Mythic | Your Q ability has a 20% chance to cast twice.                       | Every ability build         |
| Solstice           | Mythic | On the year's longest and shortest days every talent triggers twice. | The calendar event          |
| Martyr's Crown     | Mythic | At 1 health you deal triple damage and never regenerate.             | The brinkmanship endpoint   |

---


---

# Domain II - Elements, chains and reactions

## 1. Lightning and chaining

Lightning is fast and impatient. Every talent here changes the SHAPE of a chain — where it starts, where it goes, what it leaves behind — rather than how many foes it hits.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Forked Tongue | Epic | Your chains split instead of running in a line: the first jump becomes two arcs for 50% each, and each of those forks once more for 25%. | NEEDS: branching chain topology — ChainDamage runs a single sequential line. Stormtongue supplies the base chain; Rolling Thunder grows every branch at once, so the fork multiplies its own scaling. |
| Returning Bolt | Epic | When a chain reaches its last target the arc runs back down the path it came, dealing 25% of the original hit to every foe it already touched. | NEEDS: chain path memory and a return pass. Best in dense packs where the chain is long; with Rolling Thunder the return trip is the bigger half of the damage. |
| Lodestone Brand | Legendary | The first foe each chain touches becomes a lodestone for 8s, and every chain you fire while it lives starts from that foe instead of from you. | NEEDS: chain origin retargeting. Lets you chain into a pack you are not standing in — the only way a ranged or kiting build gets full chain coverage. Pairs with Palsy Storm. |
| Arc Scar | Epic | Every chain jump burns a 2m scar into the ground for 6s that applies 20 Stun buildup per second to anything standing in it. | NEEDS: persistent ground volumes. Feeds Stunbreaker and the Shatter reaction without you swinging; rain (stun x1.25) makes every scar land its threshold. |
| Earthing Iron | Legendary | Chains refuse to jump to a foe who is not Slowed or Stunned, and deal +60% when they do. | NEEDS: chain target filtering by status. Dead without a control partner — Tanglefoot, Sap, rain and snow all apply Slow for free, which is what keeps the chain alive. |
| Rainmetal | Epic | While it rains your chains gain two extra jumps and may strike the same foe twice in one chain. | Rain multiplies Stun x1.25 and applies Slow, so it feeds Earthing Iron and Stormcaller's Toll in the same weather; the double-hit turns a lone target into a valid chain. |
| Waning Bolt | Epic | Each jump deals half the damage of the last, but every jump applies the same 45 Stun buildup, and the chain jumps six times. | Damage-poor on purpose — the widest status spreader in the set. Hand the stunned pack to Shatterpoint, Fivefold Toll or an ally running Shatterpoint Oath. |
| Thunderhead | Legendary | Every foe in a chain takes only 20% of the hit except the last one, which takes the sum of everything the chain dealt before it. | NEEDS: chain damage accumulation. Wants a wide pack to walk through before the payload lands; Deathmark or Executioner on the final target turns the sum into a kill. |
| Stormglass | Epic | A foe killed by a chain jump leaves a glass spike for 20s, and any chain passing within 5m of a spike gains one free extra jump. | NEEDS: kill-placed world markers. Every cleared pack improves the next chain, so it compounds across a farm run; Culling Tide's fast trash kills plant the field. |
| Thread of Storms | Legendary | On kill, an arc runs between every foe carrying a status YOU applied, dealing 35% of your last hit and 60 Stun buildup to each. | NEEDS: chain targeting filtered by status authorship. The payoff half of every applier — Metronome, Contaminant and Sixfold Curse all widen the thread before it fires. |
| Ore-Blooded | Epic | Chains deal +50% to any foe with more Armor than you, and leave that foe at full chain strength instead of falling off. | Inverts the usual armour problem: heavy elites become the best conductors in the pack. Siegebreaker and Sunder stack on the same target, Corrode strips it afterwards. |
| Palsy Storm | Legendary | Your chains deal no damage at all and instead apply 80 Stun buildup per jump with no falloff. | Pure control conversion. It exists to feed Shatter (Frozen+Stunned, x2.00) and Stunbreaker, and it is worthless without a freeze or damage partner on the other weapon. |
| Parting Spark | Rare | When a chain jump kills its target, the chain continues from the corpse at full strength instead of falling off. | Rewards chaining into softened packs — Executioner and Culling Tide turn every jump into a reset, so a chain can cross a whole camp without losing a point. |
| Twice-Struck | Legendary | A foe hit by a chain is marked for 5s: your next chain deals +100% to marked foes and refuses to jump to anyone unmarked. | NEEDS: per-target chain mark. Deliberate lock-in — the anti-Stormglass. Pairs with Drumbeat and Doomtouch, which reward the same tunnel vision. |
| Quicksilver Path | Epic | Each chain jump that lands takes 0.3s off all your cooldowns, to 3s per strike. | Converts crowds into ability uptime rather than damage; Ceaseless Rotation, Echo and Seventh Seal are what the seconds actually buy. |
| The Long Arc | Mythic | Your chains have no jump limit and no falloff, but each jump costs you 2% of your current health. | The pack-deletion capstone, and a genuine way to kill yourself. Unplayable without Death's Door, Unbreakable or Adamant capping the bleed-out. |

## 2. Fire and spread

Fire grows. Every talent here is about a fire that gets bigger, moves, or feeds on something — never one that simply deals more damage.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Unquenched | Legendary | Burn grows 10% hotter every second it goes untouched, to five times its damage, and resets the instant you strike that foe again. | NEEDS: burn intensity keyed to time since last refresh. It teaches you to walk away from the burning target — so it wants chains or Whirl to keep you busy elsewhere, and Ashmaker so nothing cleanses it. |
| Cinderfield | Epic | Every fourth strike drops burning ground in 4m for 8s that applies 30 Burn buildup per second. | NEEDS: persistent ground volumes. The applier half for Kindled, Wildfire Hunter and Toxic Bloom; Thirdstrike and Metronome share its beat, so one rhythm build feeds three payoffs. |
| Hungry Fire | Legendary | Burning ground you create crawls 1m per second toward the nearest living foe instead of staying where it fell. | NEEDS: moving ground volumes. Inert on its own — it needs Cinderfield, Funeral Pyre or Scorched Path to make the ground fire it then drives. Together they cover a whole camp. |
| Funeral Pyre | Epic | A foe that dies Burning leaves a 3m fire for 6s applying 40 Burn buildup per second. | NEEDS: ground volumes spawned from corpses. Every kill pre-lights the next foe for Blood Boil, and it is the cheapest fuel source for Hungry Fire and Bonefuel. |
| Bonefuel | Legendary | Every corpse within 6m of a Burning foe adds +25% to that foe's burn damage, and is consumed after 10s. | NEEDS: corpses tracked as fuel. Wants a pack clearer beside it — Reaping Arc, Whirl or Culling Tide leave the bodies this talent spends. |
| Forge Heat | Epic | Every Burn you apply grants +4% burn chance for 60s, stacking to 25; at full stacks your burns cross the threshold in a single hit. | Slow to start and unstoppable by the end of a long fight. Tempo Sigil's hit rate reaches 25 stacks twice as fast; Gathering Storm and Warlord's Tally share the shape. |
| Gutterflame | Epic | A Burn that runs out without killing its host explodes for 120 in 3m and applies 50 Burn buildup to everything caught. | NEEDS: a status-expiry event. The exact opposite instruction to Unquenched, which wants the burn to keep growing. Running both is a contradiction — pick a side. |
| Firebridge | Legendary | Any two Burning foes within 8m are joined by a line of fire dealing 25 damage per second to whatever stands between them. | NEEDS: pairwise link volumes. Worth more the wider your burn spreads, so Wildfire, Farkindle and Cinderfield all thicken the web before it pays. |
| Stokefire | Epic | Striking a Burning foe adds a second, independent Burn instead of refreshing the first, to four at once. | NEEDS: multi-instance status stacking. The direct answer to Unquenched's "stop hitting" — Tempo Sigil and Duel Wielder reach four stacks fastest. |
| Farkindle | Epic | Every third Burn you apply also lands on the FURTHEST foe within 15m rather than the nearest. | Seeds fire at the back of a pack so the spread runs inward to meet you. Wildfire and Firebridge close the gap; on a lone target it does nothing at all. |
| Smoulder | Rare | Your Burn deals 40% less damage per second and lasts three times as long. | The cheapest way to keep a foe permanently Burning, which is what Kindled, Cull the Sick and Toxic Bloom actually want. Ruins Gutterflame's detonation. |
| Runaway Blaze | Legendary | Each time one of your Burns spreads to a new foe, every Burn you have on the field gains +15% damage, to +150% for the combat. | NEEDS: a spread event feeding a global burn amplifier. Wildfire and Farkindle are the engine; the denser the region, the faster it runs away from you. |
| Scorched Path | Epic | Sprinting leaves burning footprints for 5s that deal 30 damage per second. | NEEDS: ground volume trails. Turns kiting into damage — Runner's Debt, Runner's High and Wounded Animal make you faster and therefore hotter, and Hungry Fire drives the trail into the pack. |
| Coalskin | Legendary | You are permanently Burning for 8 damage per second, and every foe within 5m gains 25 Burn buildup per second. | The most reliable burn applier in the game and a constant drain. Needs Hearthfire, Bloodlust or Leech Fang to fund it; Plaguewarden-grade resistance blunts your own half. |
| Hearthfire | Rare | While any foe within 8m is Burning you regenerate 10 health per second. | The sustain that makes Coalskin and Cinderlung playable. It rewards standing in the fire instead of kiting, which is the whole fire fantasy. |
| Undying Ember | Mythic | Burn you apply never expires. It ends only when the foe dies, or when you put a different status on them. | The fire capstone, and a hard conflict with Sixfold Curse, Wildlash and every random applier — one stray status wipes the burn. Smoulder makes the opening application almost free. |

## 3. Frost and shatter

Frost locks a fight down and then ends it all at once. Freeze is a bank; shatter is the withdrawal.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Shatterfall | Legendary | Shattering a Frozen foe throws three shards that each seek a separate foe for 80 damage and 40 Freeze buildup. | Self-feeding: every shatter re-freezes the pack for the next one. Shatterpoint and Brittle supply the shatters, Chainshatter turns the refreeze into a collapse. |
| Chainshatter | Epic | When you shatter a Frozen foe, every other Frozen foe within 10m shatters for 40% of the same damage. | NEEDS: shatter propagation between targets. Wants mass freeze first — Glaciate, Creeping Winter and Firstfrost set the field so one hit brings the whole pack down. |
| Frost Reliquary | Legendary | A Frozen foe stores every point of damage you deal within 4m of them and releases all of it when they shatter. | NEEDS: a damage accumulator attached to a status. Turns a frozen foe into a bomb you fill by fighting normally; Deepfreeze keeps them frozen long enough to load it. |
| Glaciate | Legendary | Freezing a foe spreads a 5m sheet of ice for 6s; foes on it are Slowed and gain 25 Freeze buildup per second. | NEEDS: ground volumes. The pack-freeze engine — it feeds Chainshatter, Blizzardheart and the Deep Freeze conversion off a single application. |
| The Fourth Crack | Epic | Each strike on a Frozen foe leaves a crack; the fourth shatters them for 300 in 5m and ends the freeze. | NEEDS: a per-target crack counter. Rewards fast weapons against a frozen target, which is normally the wrong choice — Tempo Sigil and Duel Wielder reach four before the freeze lapses. |
| Numbing Cold | Epic | For 6s after your Freeze or Slow ends, that foe attacks 40% slower and deals 25% less damage. | Makes freeze a defensive layer as well as a setup, so a tank chassis like Bulwark's Grudge gets full value from a control weapon it cannot otherwise use. |
| Creeping Winter | Epic | A Slowed foe gains 30 Freeze buildup every 3s with no action from you. | NEEDS: a periodic tick driven by an existing status. Tanglefoot, Sap, snow and rain all apply Slow, so this freezes packs you have not even turned to face. |
| Anchor Ice | Epic | A Slowed foe gains 20 Freeze buildup for every metre they move. | NEEDS: target movement tracking. Punishes exactly the foes that try to close or flee. It is the mirror of Running Wound and they fight each other on purpose. |
| Silent Frost | Rare | A Frozen foe loses all Burn, Bleed and Poison buildup and cannot gain any until the freeze ends. | A deliberate anti-synergy: it rules out Brittle, Blood Boil and Toxic Bloom entirely. Only a pure Shatter or lockdown build wants it, and for those it is the cleanest option in the pool. |
| Ice Cairn | Epic | A foe that dies Frozen leaves a block of ice for 15s; striking that block shatters it for 200 in 5m. | NEEDS: a destructible object left by a corpse. A bomb you choose the moment for — leave it standing until the next patrol walks past it. |
| Deepcold Verdict | Legendary | A foe frozen three separate times in one fight takes +100% from you for the rest of that fight. | NEEDS: a per-target freeze counter. A boss talent. The Long Winter's surviving Slow brings the third freeze around fast, and Frostbitten Oath pierces the resistance that would otherwise stall it. |
| Thaw Tax | Legendary | When a Freeze ends on its own rather than being shattered, the foe is Slowed for 8s and every one of your cooldowns drops by 3s. | The deliberate opposite of Chainshatter — it pays you for patience instead of detonation, and the Slow it leaves feeds Creeping Winter straight back into the next freeze. |
| Blizzardheart | Legendary | While three or more foes within 10m are Frozen you take no damage from any of them and swing 30% faster. | The reward for mass freeze rather than single-target lockdown. Glaciate and Winter's Due are how you reach three; the attack speed then reaches the fourth. |
| The Still Season | Mythic | Frozen foes stay frozen until you strike them or 20s pass, but only critical hits can damage a Frozen foe. | Total lockdown at the price of your entire damage pattern. It demands Brittle, Perfect Strike or Eclipse Tithe, and it makes every non-crit weapon in your bag useless. |

## 4. Poison, rot and plague

Poison is patient. Nothing here is fast, and nothing here can be stopped once it has started.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Virulence | Legendary | Every foe your Poison kills raises the damage of all your Poison by 10% for the rest of the combat, with no cap. | Wasting and Slow Venom land the early kills, then it compounds. It dies with the fight, so it wants long engagements and a region dense enough to keep the chain of deaths going. |
| Rot's Claim | Legendary | The last foe you Poisoned cannot be killed by anything but that poison — every other source leaves them at 1 health. | NEEDS: a damage floor conditional on a status. It stops your own burst dead, which is the point: pair it with Wasting or Fester and let the rot finish while you walk to the next foe. |
| Miasma | Epic | Every eighth strike leaves a 5m poison cloud for 10s applying 30 Poison buildup per second; overlapping clouds merge and add their radii. | NEEDS: ground volumes that merge. Fight in one place and the ground becomes uninhabitable. Plaguewarden is what lets you stand inside your own work. |
| Slow Venom | Legendary | Your Poison deals nothing at all for its first 5s, then deals 400% of what it would have. | Worthless against trash and devastating against a boss. Contaminant and Confluence guarantee it lives to the payoff; Culling Tide on a second weapon covers the trash it ignores. |
| Fester | Epic | Poisoned foes cannot heal or regenerate, and healing aimed at them damages them for half instead. | The answer to self-healing elites and Champion affixes. It is a support poisoner's best contribution to a group fight and does exactly the same job solo. |
| Tenfold Rot | Epic | Poison stacks to ten on one foe instead of refreshing, each stack adding 8 damage per second, and stacks do not decay while that foe is in combat. | NEEDS: multi-stack damage over time. Tempo Sigil and Serpent's Kiss reach ten fastest; Cull the Sick and Weakened Prey pay out on every one of them. |
| The Spreading | Legendary | Each foe your Poison spreads to widens your spread radius by 2m for the rest of the combat, to 20m. | NEEDS: spread events that grow a radius. Plaguebearer is the engine this accelerates. In a dense camp it ends with everything infected and you standing still. |
| Rotwood Pact | Legendary | You are permanently Poisoned for 6 damage per second and cannot be cured, and your Poison ignores all Poison resistance. | The only real answer to a Boss's Poison resistance, which is where poison usually falls apart. Plaguewarden or Warded Flesh reduce the self-poison to a rounding error. |
| Wasting | Epic | Your Poison deals 1% of the target's maximum health per second instead of a flat amount, to 60 per second. | Scales into every elite and boss and does almost nothing to trash — the exact inverse of Culling Tide. Carrying both weapons and swapping is the intended play. |
| Touch of the Sick | Epic | A Poisoned foe infects anything that touches it or attacks it with 40 Poison buildup. | NEEDS: enemy-to-enemy contact events. It spreads by crowding rather than on a timer, so it rewards pulling a pack together — a Vortex monster affix becomes a gift. |
| Corrode | Rare | Each second a foe is Poisoned strips 4 Armor, to 40, and none of it returns until the poison ends. | The quiet multiplier under everything else in your set. It stacks with Sunder, Siegebreaker and Ore-Blooded on the same target, and poison uptime is easy to keep. |
| Mortify | Legendary | A foe Poisoned without a break for 10s is Mortified: it takes +50% from every source, and its death spreads Poison at full threshold to everything within 12m. | NEEDS: continuous-duration tracking per target. The reward for patience, and a pack-wide chain — one Mortified death starts the ten-second clock on everything around it. |
| Firstborn Plague | Mythic | Only one foe at a time may carry your Poison, but it deals ten times normal damage and leaps to a new foe the instant its host dies. | NEEDS: an exclusive single-instance status with a death hand-off. It converts a crowd element into an execution order — you choose who dies next. Ruinous with Wasting on a boss. |

## 5. Bleed and blood

Bleed punishes movement and rewards holding ground. It is the only element that gets worse for the foe the harder they try to escape.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Running Wound | Legendary | Your Bleed deals double damage while its host is moving and none at all while they stand still. | NEEDS: a target velocity gate. It wants foes that chase you — Runner's Debt, Wounded Animal and Terror all keep them moving — and it does nothing against a rooted boss. |
| Torn Sinew | Rare | A Bleeding foe takes 40 damage every time it dodges, dashes or leaps. | NEEDS: enemy action events. Punishes the evasive elites that every other bleed talent struggles to keep a stack on. |
| Coward's Wound | Rare | A foe below 30% health that moves away from you gains 50 Bleed buildup per second. | Terror makes foes flee and this makes fleeing fatal. Together they are a complete finisher that needs no execute threshold at all. |
| Bloodmire | Epic | A Bleeding foe drops a pool of blood every 2s; pools Slow foes crossing them and heal you 15 when you walk through one. | NEEDS: trail volumes dropped by a status. Turns bleeding into terrain — the Slow feeds Deep Freeze and Creeping Winter, the heal funds Bloodprice. |
| The Red Field | Legendary | Blood pools within 4m of each other merge, and a merged pool of five or more deals 60 damage per second to anything standing in it. | NEEDS: volume merging. Dead without Bloodmire. With it, a long fight held in one spot builds a killing floor that fights for you. |
| Passing Cut | Epic | Sprinting within 2m of a Bleeding foe tears the wound for 80 and refreshes the Bleed. | Rewards weaving through a pack rather than standing in it. Runner's High, Quickstep and Ghostwalk make the running free, and Scorched Path turns the same route into fire. |
| Sympathetic Wound | Legendary | Every time a Bleed ticks, the nearest other foe within 6m takes 25% of that tick and gains 10 Bleed buildup. | NEEDS: a per-tick relay to a second target. Self-propagating across a pack, so Woodsman's Grudge or Opening Wound only ever need to start one wound. |
| Opened Throat | Epic | A foe that dies Bleeding sprays a 6m cone in the direction it was facing for 150 damage and 60 Bleed buildup. | NEEDS: a directional cone spawned from a corpse. Positional instead of radial: kill the foe facing the pack, not the one facing you. That decision is the whole talent. |
| Measured Cut | Epic | Your Bleeds have no duration. They end after dealing 500 total damage. | Immune to every cleanse, resistance and kite in the game. Ragged Edge and Contaminant do nothing for it, but Sympathetic Wound relays a full 500 to each new foe. |
| Bled White | Epic | Every 10% of a foe's health lost to Bleed slows them 8% and cuts their damage 8%, stacking five times. | Bleed as control rather than damage. The Slow it stacks feeds Deep Freeze, Slowfall and Earthing Iron without you applying a single Slow yourself. |
| Old Wounds | Epic | Any foe you have made Bleed this combat starts Bleeding again for free the moment you strike them, with no buildup needed. | NEEDS: per-target combat memory. Solves bleed's decay problem on re-engagement, which makes it the natural partner for hit-and-run and every kiting chassis. |
| Blood Cask | Legendary | Every 100 damage your Bleeds deal banks 1 Blood, to 20; a heavy strike spends all banked Blood for 40 damage per Blood in 6m. | NEEDS: a talent-owned resource and a spend input. Rewards a long ramp before one burst — Stillblade Covenant is the strike you should be spending it on. |
| The Held Wound | Mythic | Your Bleeds never tick. They store every point of damage they would have dealt and release all of it the instant that foe takes a critical hit. | NEEDS: a store-and-release damage over time. Converts every bleed talent in this section into burst, and demands Perfect Strike, Opening Gambit or Patient Hand to guarantee the trigger. |

## 6. Cross-element reactions and fusion

Two statuses on one target. These are the talents that make carrying a mismatched pair of weapons the correct decision.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Scalding Thaw | Legendary | A foe carrying both Burn and Freeze loses both and takes 300 damage in a 6m cloud that Slows everything caught for 5s. | NEEDS: a new Burn+Freeze reaction pair. The Slow it leaves is Deep Freeze fuel, so each burst arms the next freeze. Hoarfrost Edge and Sunwrought supply the two halves off one loadout. |
| Rimeblight | Legendary | A foe carrying both Freeze and Poison has its poison frozen: it stops ticking, banks every point it would have dealt, and delivers all of it on the shatter. | NEEDS: a new Freeze+Poison pair with damage banking. Poison's patience with frost's detonation. Serpent's Kiss and Firstfrost cover both halves; Frost Reliquary doubles the bank. |
| Shockfire | Epic | A foe carrying both Stun and Burn has the Burn converted into a chain: it jumps to three foes carrying 40 Burn buildup each, and the Stun is consumed. | NEEDS: converting a status into a chain payload. The bridge between the fire and lightning sets — Rainmetal's stuns and Cinderfield's burns feed it without any extra input. |
| Transmuter's Edge | Legendary | Striking a foe converts their weakest status buildup entirely into their strongest, at 1.5 times the value. | NEEDS: status conversion. It is what makes random appliers reliable: Sixfold Curse and Wildlash scatter six shallow statuses, this collects them into one at threshold. |
| Twinned Affliction | Epic | While a foe carries exactly two statuses, both tick twice as fast and expire twice as soon. | The fast option against Contaminant's slow one. It needs a burst finisher to cash the target out before the statuses run dry — Rupture and Shatterpoint both qualify. |
| Purist's Bargain | Epic | A foe may carry at most two of your statuses; applying a third deals 200 damage instead and refreshes the other two. | The direct enemy of Compounding and Widowmaker's Ledger, and the direct friend of Sixfold Curse, whose wasted cycle becomes flat damage instead. |
| Reckoning | Legendary | A critical hit strips every status from the target and deals 120 damage per status stripped in a 5m radius. | The multi-status detonator that Purge is only half of. Metronome, Wildlash and Sixfold Curse all exist to load a five-status Reckoning before the crit lands. |
| Slow Fuse | Epic | Applying a second status to a foe lights a 4s fuse; if both statuses survive to the end of it, the reaction fires at double strength. | NEEDS: a per-target fuse timer. It tells you to stop hitting one foe and go work on another, which is the opposite instruction to Twinned Affliction. They cancel out. |
| Confluence | Legendary | Every status on a foe past the first extends the duration of all the others by 40%, so four statuses last roughly twice as long. | The quiet engine under every multi-status build. It is what makes Compounding's cap reachable and what gives Slow Fuse and Slow Venom the time they need. |
| Catalyst | Legendary | The first foe to suffer a reaction each combat becomes the Catalyst; every later reaction you trigger anywhere also fires on the Catalyst at full strength. | NEEDS: reaction relay to a marked target. Converts pack clearing into single-target damage: mark the elite with the first reaction, then farm the trash around it. |
| Elemental Oath | Legendary | The first two statuses you apply each combat are the only two you may apply for the rest of it; both deal double and their reaction resolves at +50%. | Commitment as a build. It makes a focused two-status weapon better than a six-status one, and it is the cleanest partner Rupturewake and Hoarfrost Verdict have. |
| Reading the Sky | Legendary | The weather chooses which reaction doubles: rain doubles Shatter, clear doubles Rupture, snow doubles Brittle, overcast doubles Toxic Bloom. | One talent that makes all four skies matter instead of four talents that each matter once. Stormcaller's Toll, Sunwrought, Snowbound and Gloomtithe each supply the status the matching sky wants. |
| Communion of Ash | Epic | Every reaction you trigger heals you 8% of your maximum health. | The sustain seat for a reaction build, and the reason a status player can drop lifesteal entirely. Cascade turns it into a full heal per pack. |
| Cascade | Mythic | Any reaction you trigger applies both of its source statuses to every foe within 8m, which can set the same reaction off on them in turn. | NEEDS: reaction re-entry with a guard against infinite loops. The capstone of the whole status system — one Rupture in the middle of a camp ends the camp. |
| Mirror Affliction | Mythic | Every status you apply also lands on you at half strength; every reaction you trigger clears all of them and heals you 25% of your maximum health. | NEEDS: a talent applying statuses to its own bearer. It punishes applying without detonating, which is the one bad habit every status player has. Warded Flesh and Coldblooded make the debt survivable while you learn the rhythm. |

---

# Domain III - Weapons, tempo and stance

## Weapon family identity

Each talent pushes one family somewhere no other family can follow. A sword talent should make you want a sword.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Bind and Beat | Epic | Sword only: an enemy blow landing within 0.6s of your own swing connecting is turned aside for no damage and refunds 30 Stamina. 4s internal cooldown. | NEEDS: incoming-attack timing window. Makes a sword a stamina engine for Overloaded Grip and Iron Lungs; wants Between the Beats so constant swinging is also constant defence. |
| Feint | Legendary | Sword only: cancelling a wind-up before it lands makes your next strike within 2s a guaranteed critical that cannot be blocked. 5s internal cooldown. | NEEDS: attack-cancel event. The cheapest repeatable guaranteed crit in the set, so it is the best host for Sever, Blood on the Stone and every on-crit proc; pairs with Read the Shoulder for a full feint-and-punish duel. |
| Tree-Feller's Habit | Epic | Axe only: every 5 levels of Woodcutting grants +3% axe damage, and felling a tree grants +20% axe damage for 90s. | The only talent that turns chopping wood into a combat buff; stacks with Woodsman's Grudge's bleed and Toll of the Woods, and gives a gathering build a reason to fight with the axe it already carries. |
| Hooked Beard | Epic | Axe only: heavy strikes drag the target 2m toward you and stop it blocking for 3s. | NEEDS: pull and guard-strip. The collector — it packs a loose group into one spot, which is exactly what Encircled, Sheaf Binding and Whirl are waiting for. |
| Bell-Ringer | Legendary | Hammer only: striking a Stunned foe refreshes the Stun to full duration and deals +120, but that foe cannot be Stunned by you again for 10s. | Anvilfall, Concussive and Iron Boss supply the stun; the lockout means you must spend the refreshed window on a Shatter or Stunbreaker payoff instead of chain-stunning forever. |
| Guardbreaker's Toll | Legendary | Hammer only: a blocking or shielded foe takes 200% from you and loses its guard for 5s; a foe with no guard takes 20% less. | NEEDS: enemy guard state. The dedicated answer to shield-carrying foes and the Shielded elite affix; wants Sunder or Aim for the Gap to cover the unguarded half of the fight. |
| Kidney and Lung | Epic | Dagger only: strikes from behind apply 60 Bleed buildup and refund 8 Stamina; strikes from the front apply none. | NEEDS: facing check. The best Bleed applier in the game if you can get round the back, which makes Rupture and Blood in the Water reliable; Wheel and Turn is how you get there. |
| Thousand Cuts | Legendary | Dagger only: your hits deal 35% less damage but every hit applies 25 Bleed buildup, ignoring Bleed resistance. | Buildup decays at 6/sec, so guaranteed application beats raw damage on any Rupture, Ragged Edge or Blood in the Water build; Featherweight Ledger buys the lost damage back through speed. |
| Sheaf Binding | Legendary | Sickle only: every foe you hit inside a 3s window is bound into one sheaf, and when any bound foe dies the rest take 40% of the killing blow. | The sickle's pack-clear identity: tag five, kill one, and Cull or Executioner turns a finisher into a wipe; Widowmaker and Toxic Bloom stack a second layer on the same corpses. |
| Point of Measure | Legendary | Spear only: +5% damage per metre of distance to your target beyond 2m, to +40%; foes within 1.5m take 30% less. | NEEDS: distance-to-target scaling. Makes spacing the entire build — Fighting Withdrawal, Charge Home's knockback and Sap all exist to keep the gap open. |
| Brace | Epic | Spear only: after 1s without moving, the next foe to close within 3m takes 250 and is stopped where it stands. 4s internal cooldown. | NEEDS: enemy-approach trigger and stationary check. The counter-charge half of Point of Measure — you hold the range and anything that closes it pays; Deep Roots and Held Ground reward the same stillness. |
| Long Loose | Epic | Bow only: holding a full draw adds +25% damage per second to +100% at four seconds, and you take 30% more damage while drawn. | NEEDS: draw-hold timer. The clean held charge — The Held Note and Gathering Weight run the same wait-for-it rhythm, and Rested Edge likes that drawing costs no stamina. |
| Sling the Blade | Epic | Thrown only: throwing your melee weapon leaves you empty-handed for 3s; during it your unarmed strikes deal 200% and the thrown weapon deals 60% of its melee damage. | Welds the thrown and unarmed families into one loop — Grappler's Grip and Bare Inheritance turn the empty-handed window into the strong half rather than the punishment. |
| Weight of Oak | Epic | Shield only: your block never breaks from a single blow, but each blocked blow drains 15 Stamina and reaching 0 Stamina stuns you for 2s. | NEEDS: block stamina hook. Turns blocking into a resource fight instead of a stat check; Behind the Shield and Bellows are the two opposite answers to the stun risk. |
| Iron Boss | Epic | Shield only: a shield bash within 0.5s of a block applies 70 Stun buildup and refunds the stamina the block cost. | NEEDS: bash and block timing. The stun supply line for Bell-Ringer, Stunbreaker and Shatter; an active blocking build stops waiting for openings and starts making them. |
| Grappler's Grip | Legendary | Unarmed only: every fourth unarmed strike seizes the foe for 1.5s — it cannot move or attack and takes +60% from you; Elite and above are Slowed 50% instead. | The only hard lockdown that is not a status, so it lands on stun-immune and status-resistant targets; Ghost Beat and Thin Steel bring the fourth strike round faster. |
| Bare Inheritance | Mythic | Unarmed only: while you carry no weapon at all, your fists deal the damage of the best weapon in your pack and count as that weapon's family for every talent. | NEEDS: inventory best-weapon lookup. The unarmed capstone — carry a legendary axe you never draw and punch with Woodsman's Grudge; Sling the Blade and Grappler's Grip are the rest of the build. |

## Tempo and rhythm

The gate is when you swing, not what you swing. Several of these raise the value of every counting talent in the catalogue.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| The Long Beat | Legendary | Leave at least 1.2s between strikes and each one deals +45%; strike sooner and you deal 15% less. | Makes a slow weapon correct and a fast one wrong — the natural chassis for The Slow Certainty and Gathering Weight, and every-Nth talent is worth more when each strike is worth more. |
| Syncopation | Epic | Alternating light and heavy strikes grants +15% damage and 10 Stamina per alternation; two of the same type in a row clears both. | NEEDS: light/heavy attack distinction. The stamina refund is what funds heavy swings, so it pairs with Swing Through and Thin Steel; Offbeat counts the same alternation for crit. |
| Gathering Weight | Legendary | Holding a heavy attack adds +15% damage per 0.5s to +90%, and at full charge the swing cannot be interrupted. | NEEDS: charge hold. The melee twin of Long Loose; Stillblade Covenant and Deep Roots want the same standing wind-up, and the uninterruptible frame is what makes it usable inside a pack. |
| Ghost Beat | Mythic | Swings that hit nothing still advance every counting talent you have. Each such swing costs 12 Stamina. | The rhythm capstone — Thirdstrike, Fivefold Toll, Seventh Seal, Ninth Wave and Long Count all become things you dial up on demand by swinging at air; wants Tireless or Rot's Wages to pay for it. |
| The Held Note | Epic | If you do not attack for 3s, your next strike applies double status buildup. | The applier's charged hit — one pause puts Bleed or Freeze over threshold for Rupture, Shatterpoint or Brittle; pairs with The Long Beat, which already wants you waiting. |
| Overture | Epic | Your first three strikes of each fight land 40% faster; afterwards your attack speed is 10% lower until you leave combat. | Front-loads a fight, so it wants openers — Opening Gambit, Envious Edge and Sharpen all fire inside the fast window. Actively bad with Long Acquaintance, which wants fights to run long. |
| Coda | Legendary | If you stop attacking for 2s, the last foe you struck takes an extra 150% of your final blow. | The only talent that pays you for disengaging, which makes it the partner to In and Out, Fighting Withdrawal and Deep Breath — all three want you to walk away mid-fight. |
| Tally Unbroken | Legendary | Your counting talents no longer reset when you switch targets or leave combat. | The quiet enabler for the whole every-Nth family — it is what turns Long Count and Ninth Wave from theory into a rotation, and it is the direct counter to Drumbeat's reset rule. |
| Crescendo | Epic | Each strike in an unbroken chain adds +6 damage to the next with no cap; taking any damage at all ends the chain. | Uncapped, so it rewards never being touched — Between the Beats, Learned Guard and Ghostwalk are the insurance, and that is why a damage weapon ends up running a defensive talent. |
| Wandering Hand | Epic | Each consecutive strike on the same foe deals 10% less, to 40% less, but applies 20 buildup of a random status. | The anti-Drumbeat — it makes target switching correct and turns a pack into a status field for Compounding and Widowmaker's Ledger. |
| Double Time | Mythic | Every talent of yours that counts strikes counts twice as fast, and each one costs 5% of your maximum health when it fires. | Turns the whole rhythm section into a sprint — Ninth Wave every five swings, Long Count every ten — and demands sustain beside it: Bloodlust, Leech Fang or Death's Door. |
| Stutter Step | Rare | Sprinting for 1s makes your next strike land 30% faster and cost no Stamina. | Cheap glue between movement and tempo; makes Charge Home and Never Set Foot one loop and keeps a heavy weapon from feeling stuck. |
| Rest Note | Rare | Not attacking for 1.5s restores 25 Stamina at once. | The smoothing talent that makes every wait-for-it rule affordable — The Long Beat, The Held Note and Gathering Weight all pause anyway, so this is free stamina for what you were already doing. |
| Between the Beats | Epic | For 0.5s after each strike you land, you take 25% less damage. | Makes constant pressure a defence, which is exactly what Crescendo and Featherweight Ledger need. Directly opposed to The Long Beat — choosing between them is the build. |

## Critical hit architecture

Crit chance, crit damage, and crits that do something other than hit harder.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| The Long Odds | Legendary | Your critical chance is fixed at 25% and cannot be raised by anything. Your critical damage is doubled. | The mirror of Precision's floor — it frees every affix slot from crit chance, so Ruin, Unlucky and crit-damage suffixes all pile onto the one stat left. |
| Sever | Legendary | Your critical hits deal no extra damage. Instead each one drives every status already on the target straight to full buildup. | The bridge between the crit tree and the status tree — one crit turns partial Bleed and Burn into an instant Rupture, or partial Freeze and Stun into Shatter. Worthless with no applier, terrifying with three. |
| Fortune's Ladder | Epic | Each critical hit in a row adds +25% critical damage to the next. The first non-critical strike takes all of it back. | Wants guaranteed crits to stay on the ladder — Feint, Slipped Guard, Eclipse Tithe and Weakness Made Plain are the four ways to keep a streak alive. |
| Slipped Guard | Legendary | Your first strike after a successful dodge is always a critical hit. 3s internal cooldown. | NEEDS: dodge-success event. The evasion twin of Riposte, so a dodge build finally gets the guaranteed crit a block build already had; hosts Sever and Blood on the Stone. |
| Second Fortune | Epic | When a strike fails to critically hit, it rolls again at half your critical chance. | The self-correcting floor — it smooths the variance that makes Fortune's Ladder and Lucky Streak feel like gambling, and it multiplies rather than adds, so it scales with every crit-chance source. |
| Rested Edge | Epic | Your critical chance rises 1% for every 4% of Stamina you currently hold, to +25%. | Makes Stamina a damage stat, so Rest Note, Rot's Wages and Behind the Shield become crit talents. The exact opposite of Spent Strength — you must pick one. |
| Beyond Certainty | Legendary | Every 1% of critical chance above 50% converts into +3% critical damage instead of being wasted. | Solves overcapping, which is what makes stacking crit chance past the cap correct at all; it quietly turns Precision, Frenzy and Butcher's Rhythm into crit-damage talents. |
| The Blunt Oath | Epic | You can no longer land a critical hit. Every strike instead deals +35% and always applies its status. | The mirror of Unbroken Vow — it throws away the entire crit tree for reliability, which is what a pure applier build actually wants; excellent with Thousand Cuts and Contaminant. |
| Aim for the Gap | Epic | Critical hits against armoured foes ignore all Armor; critical hits against unarmoured foes deal 20% less. | NEEDS: armour-value gate. Inverts the usual difficulty curve — Champions and Bosses become the soft targets and trash becomes the hard one, so it wants Kingsbane or Culling Tide alongside. |
| Clean Work | Rare | Critical hits refund 12 Stamina. | The cheap link between the crit and economy trees: it funds Overloaded Grip and The Slow Certainty, and it makes Rested Edge self-sustaining. |
| Follow the Cut | Epic | After a critical hit your next two strikes cannot critically hit, but each deals +50%. | Forces a three-beat pattern onto a crit build, which is exactly what Offbeat, Syncopation and Patient Hand already count. Deliberately opposed to Fortune's Ladder. |
| Blood on the Stone | Epic | Critical hits leave a 3m pool for 8s — foes inside take +25% from you and you regain 5 health per second while standing in it. | The only crit talent that makes ground matter; Held Ground, Deep Roots and Turtle all want you standing in the circle you just drew. |
| Bloodright | Legendary | Critical hits grant no bonus damage. Instead they heal you four times the lifesteal that hit would normally give. | The crit sustain seat — Bloodlust, Leech Fang and Life Tithe all quadruple on crit, which is what makes Bloodprice, Painbearer and Martyr's Crown survivable. |
| Weakness Made Plain | Mythic | Any strike against a foe suffering any status is a critical hit. | The crit capstone for the applier loop — Sixfold Curse, Contaminant or Thousand Cuts makes every hit critical, and then Sever, Splinter, Deathmark and Second Nature fire on every hit too. |

## Stance and positioning

Where you stand is the gate. Half of these have an opposite in the same table, and that is the point.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| The Higher Path | Epic | While your feet are above your target's head your strikes deal +45% and cannot be blocked; while below, 15% less. | NEEDS: height comparison. Rewards fighting from rocks, stairs and rooftops; Killing Drop is the entrance and Sure Footing is what keeps you standing on the ledge. |
| Back to the Wall | Legendary | With a wall within 1m behind you, damage from behind is reduced 40% and your strikes cost no Stamina. | NEEDS: wall detection. Turns a corner into a build — Encircled and Eye of the Storm want the pack funnelled in front of you, and the free stamina funds Overloaded Grip. |
| Wheel and Turn | Epic | Circling a foe builds +5% damage per second of continuous sideways movement, to +40%; stopping or moving straight clears it. | NEEDS: lateral movement tracking. The direct opposite of Deep Roots, and the partner to Kidney and Lung and The Unseen Blow, which both pay for getting round the back. |
| The Unseen Blow | Legendary | A foe that has not yet seen you takes triple damage. The instant you strike, every foe within 10m turns to face you. | NEEDS: awareness state. The solo opener — one enormous hit and then the whole room is on you, so it needs Eye of the Storm, Bolthole or Ghostwalk as the exit. |
| Never Set Foot | Epic | You deal +30% while moving and 20% less while standing still; sprinting adds a further +15%. | The mirror of Deep Roots and Turtle — it makes kiting a damage build rather than a survival one, and stacks with Stutter Step, Charge Home and Runner's High. |
| Encircled | Legendary | Each foe within 3m beyond the first grants +8% damage and 6% damage reduction, to five foes. With one or no foes near, you take 15% more damage. | Wants the pack pulled in tight — Hooked Beard, Whirl and the Vortex monster affix all serve it, and Eye of the Storm is what keeps you alive at five stacks. |
| Sure Footing | Rare | On slopes and broken ground your attacks cost 25% less Stamina and you cannot be knocked down. | NEEDS: slope detection. Quietly makes The Higher Path playable, because high ground is nearly always uneven ground; also the cheapest knockdown insurance for a heavy weapon. |
| The Turning Guard | Legendary | You hold either a high guard (+30% damage, 30% less Armor) or a low guard (+30% Armor, 30% less damage). Every kill switches it. | NEEDS: stance state. A stance you do not choose — pack fights flip it constantly and boss fights lock it, so it plays completely differently against trash and elites; Cairn and Vengeance Ledger smooth the low half. |
| Held Ground | Epic | Each second spent within 3m of where you first drew blood this fight grants +3% damage, to +45%; leaving the circle clears it over 2s. | An anchor rather than a freeze, so unlike Deep Roots you may still dodge and step; Blood on the Stone draws the same circle for you and heals you inside it. |
| Fighting Withdrawal | Epic | While moving backwards your Armor is doubled and your strikes apply Slow for 3s. | Retreat becomes the attack — it feeds Slowfall, Sap and Coda, and it is how a Point of Measure spear build keeps the range it is paid for. |
| Eye of the Storm | Legendary | While at least three foes are within 3m you take no damage over time and cannot be Slowed, Frozen or Stunned. | The insurance policy for Encircled, Back to the Wall and The Unseen Blow, and it lets you stand inside your own poison cloud or fire field without paying for it. |
| Killing Drop | Epic | A strike landed within 1s of a fall of 4m or more deals +250% and knocks down everything within 4m. | NEEDS: fall-height tracking. The entrance for a Higher Path build; the knockdown hands the whole pack to Bell-Ringer, Gathering Weight or any slow heavy follow-up. |
| Heel and Toe | Rare | Every change of direction in combat restores 8 Stamina, at most once per second. | Cheap footwork relief that makes Wheel and Turn, Never Set Foot and In and Out affordable at the same time instead of one at a time. |
| Ground Sworn | Mythic | Stand still for 2s to swear a spot. While within 8m of it you deal and take double damage. Leaving ends it and it cannot be sworn again for 30s. | NEEDS: player-placed anchor. The arena capstone — it turns a boss fight into a battlefield you chose, and the other half of the bargain demands Adamant, Grim Resolve or Death's Door. |

## Attack economy

Stamina, swing speed and weight. These decide whether a slow weapon is playable and whether a fast one hurts.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Iron Lungs | Epic | You may attack at 0 Stamina. Each such swing costs 4% of your current health instead. | Removes the hard stop that heavy weapons actually suffer from; wants Bloodlust or Leech Fang to pay the toll and Unbreakable so it can never finish you. |
| The Slow Certainty | Legendary | Your attack speed is fixed at half and cannot be raised. Each hit deals 2.5x and cannot be interrupted. | The heaviest chassis in the set — The Long Beat, Gathering Weight and Executioner's Weight all multiply the same enormous single hit, and uninterruptible is what lets you commit inside a pack. |
| Featherweight Ledger | Legendary | Every 0.1 of attack speed above 1.0 grants +8% damage per hit. | The answer to light weapons hitting soft — Tempo Sigil, Momentum, Bloodsurge and Overture all become damage talents; the direct competitor to The Slow Certainty and you cannot run both. |
| Swing Through | Epic | Each consecutive swing costs 20% less Stamina than the last, to 60% less; a 2s pause resets it. | Punishes exactly the pauses The Long Beat and The Held Note demand, so it belongs on the opposite build — pair with Crescendo, Between the Beats and Featherweight Ledger. |
| Spent Strength | Epic | Your hits deal +1% damage for every 2% of Stamina you are missing. | The exact inverse of Rested Edge — it wants you at empty, which makes Iron Lungs and Bellows into damage talents and turns Rest Note into a mistake. |
| At the Brim | Rare | At full Stamina your next strike deals +80% and drains 25 Stamina. | The simplest opener in the tree and the honest partner to Rested Edge; Rest Note and Wellspring reload it between engagements. |
| Behind the Shield | Rare | Blocking restores 12 Stamina per second instead of draining it, but you cannot attack for 0.5s after lowering your guard. | NEEDS: block stamina hook. It is what makes Weight of Oak survivable, and it turns a shield into the stamina battery that Overloaded Grip and Iron Lungs run on. |
| Charge Home | Epic | A strike landed within 0.5s of sprinting costs no Stamina and knocks the target back 3m. | The knockback is the point for a spear — it restores the range Point of Measure pays you for; Stutter Step and Never Set Foot keep the sprint constant. |
| Thin Steel | Epic | Your attacks cost 50% less Stamina and deal 20% less damage, and your every-Nth talents advance at half the count. | The cheapest route to a big counting payoff — Ninth Wave, Long Count and Seventh Seal all arrive twice as often, which repays the lost 20% several times over. |
| Bellows | Legendary | Reaching 0 Stamina grants +60% attack speed and 50% less damage for 5s. It cannot happen again for 20s. | Turns the fail state into a window — Thousand Cuts, Contaminant and every Apply-on-hit prefix want hit rate rather than damage, so the trade is a straight gain for a status build. |
| Rot's Wages | Rare | Each status you apply refunds 6 Stamina. | The applier's stamina engine — with Sixfold Curse or Metronome running you effectively stop paying for attacks, which is what lets Iron Lungs sit unused as pure insurance. |
| Long Stride | Epic | Two-handed weapons no longer slow your movement, and every metre you travel in combat adds +2% to your next hit, to +40%. | The mobility fix heavy weapons never get — it makes Never Set Foot, Wheel and Turn and Charge Home compatible with a greatweapon for the first time. |
| Overloaded Grip | Legendary | Your weapon counts as one weight class heavier: +50% damage, 30% less attack speed, and dodging costs double Stamina. | NEEDS: weapon weight class. The dodge cost is the real trade — it pulls you toward Back to the Wall, Behind the Shield and Bind and Beat instead of evasion. |
| Tireless | Mythic | You have no Stamina bar. Every attack, dodge and block costs 1.5% of your maximum health, and your health regeneration is tripled. | The economy capstone — it deletes a whole resource, which frees Ghost Beat, Double Time and Iron Lungs from their only limit and makes MaxHealth your attack budget. |

## Duelling and single target

Long fights against one strong enemy. Familiarity, reading, and punishing what the enemy repeats.

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Cold Read | Legendary | Each time a foe repeats an attack you have already seen this fight, that attack deals 25% less to you and the foe takes +20% from you for 5s. | NEEDS: enemy attack identity. It gets stronger the shorter a boss's move list is, which means it peaks exactly where other talents stall; stacks naturally with Long Acquaintance. |
| Learned Guard | Epic | The third time one foe hits you with the same attack, that attack is blocked outright from then on. | NEEDS: enemy attack identity. The defensive half of Cold Read — against a boss with four moves it eventually removes all four, which is how Crescendo's untouched chain survives a long fight. |
| Long Acquaintance | Legendary | Every 10s spent fighting the same foe grants +10% damage against it, uncapped, lost the moment it dies. | The boss ramp with no ceiling, so it wants survival rather than damage beside it — Grim Resolve, Adamant and Blood Debt are the real partners; Overture actively fights it. |
| Counterweight | Epic | A foe that attacks you twice within 2s takes 200 on the second attack and is Slowed 40% for 3s. | Punishes the fast combo attackers Learned Guard is slow to learn; the Slow feeds Slowfall and Fighting Withdrawal, and the pair covers both halves of an enemy's rhythm. |
| Sounding Blow | Rare | Your first hit on a foe deals 30% less and reads its resistances. Every later hit on that foe ignores 20% of its highest resistance. | NEEDS: resistance readout. The opener a status build needs against a resistant boss — it is what lets Thousand Cuts or Deepfreeze cross a Champion's threshold at all. |
| One Fight at a Time | Legendary | You deal +50% to the last foe you struck and 35% less to every other foe. Switching targets takes 1.5s to settle. | Hard commitment for the strongest single-target multiplier available; the exact opposite of Wandering Hand and Sheaf Binding, and it makes an add-heavy fight genuinely dangerous. |
| Even Match | Epic | The closer your health percentage is to your target's, the more you deal, to +40% at exactly equal. | Rewards trading blows rather than avoiding them, so it is the one duelling talent that likes Bloodprice and Painbearer; it fades as you win, which means it wants Cull or Executioner to finish. |
| Break the Deadlock | Epic | If a fight against a single foe passes 20s, your damage and the damage you take both double until it ends. | The stalemate breaker — it forces a long boss fight to resolve one way or the other, and it is unplayable without Death's Door, Unbreakable or Second Heart. |
| Salt the Wound | Epic | A foe that heals or is healed takes +60% from you for 6s and cannot be healed again for 4s. | The answer to regenerating bosses and healing Champions; pairs with Executioner and Cull, which both need the health bar to stay where you put it. |
| Read the Shoulder | Legendary | Striking a foe during its attack wind-up deals +120% and interrupts it. Striking after the wind-up deals 20% less. | NEEDS: enemy wind-up window. The purest duelling talent here — it turns a boss's telegraph into your damage rotation, and Feint, Slipped Guard and Counterweight all reward the same reading. |
| Wear Them Down | Epic | Each hit on the same foe removes 3% of its attack speed for 8s, stacking eight times. | Attrition instead of burst — a boss 24% slower is what makes Learned Guard and Read the Shoulder reliable rather than lucky. |
| In and Out | Epic | Each time you leave and re-enter 3m of the same foe, your next strike on it deals +40%, stacking three times. | The hit-and-run duel — Coda, Fighting Withdrawal and Stutter Step all pay you for the same retreat, which no other single-target build does. |
| Mimic's Lesson | Legendary | When a foe hits you with an ability, your next strike on it repeats that ability's damage in addition to your own. | NEEDS: enemy ability damage capture. It scales with how dangerous the enemy is, so it is best where everything else is worst; Learned Guard covers the hits you would rather not take twice. |
| Single Combat | Mythic | While exactly one foe lives within 30m, neither of you can be healed, both of you deal double damage, and surviving it grants a permanent +3 Power for the session. | NEEDS: no-heal state and session-persistent stacks. The duelling capstone — it switches off Bloodlust, Bloodright and potions for both sides, so only Death's Door and reading the fight keep you standing. |

---

# Domain IV - Defence, survival and risk

## Shields and absorption

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Slow Tide | Epic | Every 3s without taking damage grants +30 MaxShield and refills it, stacking to +300; one hit drops the whole stack to zero. | NEEDS: time-since-last-hit gate. Wants the fight fought at reach — Turtle, Deep Roots and Ghostwalk buy the quiet seconds, Aegis holds each layer longer. |
| Gravemail | Epic | Each kill grants Shield equal to 25% of the killing blow's damage, up to 500 held. | Executioner and Cull make the killing blow enormous, so the shield is too; it is the reload for Powderward and Spendthrift Ward, which both want a full bar. |
| Powderward | Legendary | Gaining Shield lights a 6s fuse; if the Shield survives it, it detonates for 250% of its remaining value in 8m and is spent. | NEEDS: damage scaled from a shield value. The only AoE a pure shield build has — Bulwark and Gravemail reload it, and it competes with Ironhusk Reprisal for the same bar, so never both. |
| Sleeping Aegis | Epic | Out of combat you carry a 450 Shield; the first blow of a fight shatters it and applies 90 Stun buildup within 6m. | NEEDS: out-of-combat state gate. The opener tank talent — hands a stunned pack to Shatterpoint or Stunbreaker, and Opening Gambit spends the free second. |
| Spendthrift Ward | Legendary | While your Shield is above half, every hit spends 25 Shield to deal +70 damage. | NEEDS: Shield as a spendable cost. Turns Absorbent and Gravemail into a damage stat; the direct rival of Powderward, which needs the bar left alone. |
| Overflow | Epic | Your Shield can be filled to 200% of MaxShield, and everything above 100% drains 4% per second. | NEEDS: shield overcap. Bulwark and Absorbent overfill constantly, and the drain is what makes dumping the excess into Spendthrift Ward or Powderward the right play. |
| Sealed Vessel | Legendary | While your Shield is above zero you gain no status buildup at all — each point of buildup drains 6 Shield instead. | NEEDS: status buildup routed through Shield. The real counter to a Frozen or Molten affix pack; Absorbent and Bulwark keep the bar topped so the immunity holds. |
| Windward Ward | Rare | Your Shield regenerates only while you are moving, and it regenerates four times as fast. | Kiting chassis — Wounded Animal, Quickstep and Runner's High keep it ticking; it is the exact opposite of Turtle, so those two cancel each other out. |
| Untouched Edge | Epic | While your Shield is full you attack 30% faster; the moment it takes any damage you attack 15% slower until it is full again. | NEEDS: shield-full state gate. Rides the same bar as Eclipse Tithe, so full shield buys crits and speed at once; hit rate is the real status stat, so Metronome and Contaminant gain most. |
| Plaguewall | Epic | While three or more enemies within 12m are under any status, your Shield refills completely. 8s internal cooldown. | Every applier feeds it — Sixfold Curse, Plaguebearer and Wildfire keep the field dirty, so the dangerous fight is the one where you are safest. |
| Spillover Oath | Epic | Shield gained past full goes to the nearest ally within 20m; with no ally in range it permanently raises your own MaxShield by 5, to +250. | NEEDS: ally proximity check. Solo it is a slow permanent upgrade that never idles; in a group it is a second health bar for a partner running Red Mist or Martyr's Crown. |
| Foreknowing | Legendary | Each enemy that begins an attack against you grants 70 Shield, once per enemy every 5s. | NEEDS: enemy attack-telegraph event. Being surrounded becomes the safest place to stand, which is exactly what Ring of Steel and Backed to the Cliff are already asking for. |
| Hollow Armour | Mythic | Your maximum health is halved and the missing half returns as MaxShield, regenerating 50 per second after 4s without being hit. | NEEDS: time-since-last-hit gate. Lifesteal stops saving you — drop Bloodlust and Leech Fang, build Absorbent, Aegis and Windward Ward instead, and let Sealed Vessel turn the bar into status immunity. |

## Mitigation and armour

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Scaleshed | Epic | You start each combat with +300 Armour; every blow strips 30 of it for the rest of that fight, and every kill restores 60. | Killing is now defence — Culling Tide and Reaping Arc keep the plate on. A long boss fight is a losing race, so bring Giantslayer and make it short. |
| Scarwise | Legendary | Whichever status last landed on you grants +60% resistance to that status for 12s, replacing the previous one. | NEEDS: incoming status-type memory. It always covers the last threat, not the next, so it wants Warded Flesh or Cauterised as the floor underneath; devastating against a pack that all uses one element. |
| Tallyskin | Epic | 25% of every blow is withheld rather than dealt and written to a tally; when the tally reaches 400 it lands as a single hit. | NEEDS: deferred damage ledger. Where Blood Debt smooths damage out, this saves it up — the lump is what kills you, so Death's Door, Heartwood or a heal between lumps is the whole build. |
| Scapegoat | Legendary | Your first hit each combat marks a foe; 35% of all damage you take is suffered by them instead, and the mark jumps to the nearest foe on their death. | NEEDS: damage redirection to another actor. Deathmark and Doomtouch pile onto the same body, so your scapegoat dies fast and choosing the next one is the real decision. |
| Even Keel | Legendary | Every blow you take deals exactly the average of the last five blows you have taken. | NEEDS: rolling damage history. Trash chip becomes lethal and a boss slam becomes survivable — the anti-burst counterpart to Adamant's anti-spike, and it ruins Bracing outright. |
| Anvil Doctrine | Epic | Each blow you take strips 25 of your Armour and grants +5 Power for the rest of the combat. | The tank that becomes the carry — Vengeance Ledger and Grudge ride the same curve, and you need Absorbent or Second Heart to survive the half of the fight where the plate is gone. |
| Stubborn Blood | Legendary | You cannot be healed above 60% of maximum health, and all damage you take is reduced by 30%. | Keeps every low-health talent permanently switched on — Cornered Beast, Grim Resolve and Deathwish never turn off. Bloodlust becomes dead weight; Coagulate is what rescues the wasted healing. |
| Cauterised | Epic | Statuses on you tick three times as fast and expire three times sooner. | NEEDS: status tick-rate scalar on self. Same total damage in a third of the time — it is how you refuse to be held in a reaction chain, and Scarwise gets to re-aim three times as often. |
| Bracing | Rare | Blows that would deal less than 5% of your maximum health deal nothing at all. | NEEDS: pre-mitigation damage threshold. Immunity to trash chip and DoT ticks, and it scales off MaxHealth — so Hollow Crown and Prospector's Curse are the two talents that switch it off. |
| Regrowth Plate | Epic | Armour removed from you by any enemy effect regrows in full after 6s, and you deal +15% damage while any is missing. | The answer to armour-stripping elite affixes, and it turns being sundered into an offensive window — Cairn and Scaleshed stack the armour high enough to be worth stripping. |
| Facing the Storm | Epic | +250 Armour against attacks landing on your front, −120 against attacks from behind. | NEEDS: hit direction on incoming damage. Rewards holding a corridor or a doorway, which is what Deep Roots and Turtle already want; suicidal in the open unless Encircled Oath covers your back. |
| Ashen Ledger | Legendary | The first enemy to wound you each combat deals +25% damage to you for the rest of it; every other enemy deals 40% less. | Target priority becomes your whole defence — Mark of the Quarry and Chase get you onto the one that matters, and Scapegoat can put its mark on the very foe you must kill anyway. |

## Retaliation and thorns

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Answering Steel | Epic | Every fifth blow against you is dealt back to the attacker in full and applies 60 Stun buildup. | Rhythm played on the defensive side — Deflection counts the same blows for the other half, and the stun hands a target straight to Shatterpoint or Stunbreaker. |
| Blood Owed | Legendary | All damage you take is remembered for 6s; your next critical hit deals 60% of that total as bonus damage. | NEEDS: incoming damage accumulator. The tank's burst button — Patient Hand or Opening Gambit guarantees the crit lands while the ledger is fat, and Adamant keeps the ledger from becoming an obituary. |
| Hammered Awake | Epic | Taking damage takes 1.5s off every cooldown. 2s internal cooldown. | Turns a beating into ability uptime — Desperate Measures doubles the rate below 30% health, and Seventh Seal or Echo convert it into free casts. |
| Payback in Kind | Epic | Any status an enemy applies to you is applied straight back to them at 70 buildup. | NEEDS: status-applied-to-self event. An elemental pack arms you for free, and Compounding or Widowmaker's Ledger cash in the statuses they gave you. |
| Whipcrack | Epic | Every fourth blow you take charges your next attack to chain to 3 foes for 80% of that blow's damage. | Scales with how hard they hit rather than how hard you do, so it is the thorn that works against elites; Stormtongue and Rolling Thunder extend the same jumps. |
| Grave Insult | Epic | An enemy that has wounded you within the last 4s explodes for 220 in 6m when it dies. | Wants to be hit by many and then kill fast — Whirl, Cleave Wide and Reaping Arc detonate the whole pack, and Corpse Bloom chains off the bodies. |
| Returned Volley | Legendary | Ranged attacks against you deal 200% of their damage back to the shooter. | NEEDS: attack-type tag on incoming damage. The counter Pincushion only survives — run both and an archer line becomes your damage source rather than the reason you retreat. |
| Shieldsplitter | Epic | Your first hit against a guarding enemy breaks the guard and stuns for 2s. | NEEDS: enemy guard state. Opens exactly the window Stunbreaker and Shatterpoint want, and Anvilfall's slow heavy swings are the natural body for it. |
| Provocateur | Legendary | Enemies within 10m attack you 50% more often, and each blow you take grants +4% damage for 8s, stacking to ten. | NEEDS: threat control. Eating hits on purpose only works with Adamant or Even Keel underneath; in co-op it is the seat that lets a Red Mist partner exist at all. |
| Bloodied Bell | Epic | A critical hit against you makes your next three attacks critical. | Punishes elite burst — Emberchain, Sanguine Rite and Second Nature all fire three times off the single worst moment of the fight. |
| Backhand | Epic | Being staggered or knocked back casts your Q ability free. 12s internal cooldown. | NEEDS: stagger event on self. Converts the moment you lose control into your opener; Ceaseless Rotation and Cold Start turn that free cast into a full rotation. |
| Toll of the Bell | Rare | Every 120 damage you take releases a 6m pulse dealing 70. | The threshold thorn: it fires faster the harder you are hit, so Provocateur, Ring of Steel and the Vortex affix are what make it an AoE engine rather than a trickle. |
| Vow of the Battered | Mythic | Your attacks deal no damage; instead every blow you take deals 150% of its value to everything within 10m. | The pairing is the build — Adamant caps the incoming, Absorbent recycles it, Provocateur gathers the crowd and Settling of Accounts pays the health back. You have no answer to a target that will not close, so bring a pull. |

## Brinkmanship and the wound

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Feverblood | Epic | In combat your health drains 3% per second down to 40% and cannot rise above it; at or below 40% you deal +35% damage. | Parks you permanently inside Cornered Beast, Grim Resolve and Deathwish. It needs Death's Door or Heartwood underneath, and Stubborn Blood makes the ceiling free. |
| Hourglass | Mythic | Your outgoing damage scales with health missing — x0.5 at full, x2.5 at 1 health. | The cleanest risk curve in the set. Feverblood and Whittled Down are how you get down there on purpose; Second Sunrise, Death's Door and Borrowed Minute are the half that keeps you there. |
| Open Wound Doctrine | Legendary | Healing you receive is held for 5s before it lands, and you deal +50% damage while any heal is pending. | NEEDS: delayed healing queue. Lifesteal becomes a damage buff — Bloodlust and Sanguine Rite keep a heal permanently queued, and the 5s of exposure is precisely what Death's Door covers. |
| Second Sunrise | Legendary | For 8s after dropping below 20% health, all damage you deal heals you in full. | The comeback half of the archetype — Red Mist and Hourglass peak in the same window, and Whirl or Reaping Arc turn a surrounded moment into a full bar. |
| Borrowed Minute | Legendary | The blow that would kill you leaves you at 1 health, untouchable and unable to attack for 3s; when it ends you die anyway unless you are above 25% health. | NEEDS: CheatDeath. Only works with a heal you control — Second Heart, a potion, or a partner's Transfusion. It is the cheat-death that asks you to earn it. |
| Ashen Return | Mythic | The blow that would kill you instead kills every enemy within 8m below 35% health and leaves you at 20%. 180s cooldown. | NEEDS: CheatDeath. Softeners make dying a pack wipe — Executioner, Cull and Vulture's Patience keep the field under the threshold, so the fatal blow is your best AoE. |
| The Long Fall | Epic | The blow that would kill you is survived at 1 health if any status is on you; that status is consumed. 60s cooldown. | NEEDS: CheatDeath. Crimson Discipline keeps you permanently Bleeding, so the net is always loaded — and Cauterised is the one talent that burns your own insurance off. |
| Deathward Vow | Epic | When an ally within 20m would die they are left at 1 health and you lose 30% of yours; with no ally in range it does the same for you. 120s cooldown. | NEEDS: CheatDeath and ally proximity. Solo it is a second Death's Door with a price attached; in a group it is what makes a partner's Martyr's Crown a build rather than a joke. |
| Blood Ink | Legendary | Your abilities cost no stamina, cost 12% of current health, and deal +100% damage. | It takes a share of current health, so it can never kill you — but Reaper's Momentum and Echo turn it into a health-burning rotation that only Bloodlust or Second Sunrise can fund. |
| Tithe of the Vein | Epic | Every 5s in combat you lose 3% of maximum health and gain +6% attack speed, stacking to five; any heal you receive clears every stack. | The one talent that makes healing a mistake — pair it with Stubborn Blood or Feverblood, which keep you out of heal range anyway, and with Metronome, which only wants hit rate. |
| Coagulate | Epic | Half of all healing you receive arrives as Shield instead of health. | NEEDS: heal-to-shield conversion. The repair for every heal-capped build — Stubborn Blood, Feverblood and Tithe of the Vein stop wasting overheal, and Powderward finally has a bar to detonate. |
| Crimson Discipline | Legendary | You are permanently Bleeding and cannot be cleansed; your own Bleed effects deal +100% and every Rupture you cause heals you 20%. | Carrying your own status arms The Long Fall and Purge at all times, and Woodsman's Grudge plus Ragged Edge make the doubled bleed your main damage source. |
| Whittled Down | Epic | The first time each combat you fall below 50% health your maximum health drops 10% for the rest of the fight and your damage rises 20%; up to four times. | A spiral you choose to keep riding — Hourglass and Cornered Beast pay more at every step, and Heartwood or Death's Door decides whether step four is a kill or a funeral. |

## Sustain and recovery

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Overkill Feast | Epic | Damage dealt beyond what was needed to kill heals you for all of it. | Rewards the oversized hit — Executioner, Long Count and Stillblade Covenant throw away enormous damage on finishing blows, and this collects every wasted point. |
| Thirst | Epic | Your lifesteal is doubled against enemies above 80% health and does nothing below 30%. | Front-loads sustain: you heal on the opener and must have an exit for the finish. Pairs with Envious Edge and Unbloodied, and fights Executioner over the same target. |
| Held Breath | Epic | Lifesteal is banked instead of applied and lands all at once after 2s without attacking. | NEEDS: deferred lifesteal pool. Punishes mashing and rewards stepping out — Deep Breath and Steady Hand want the same pause, and the burst heal covers Blood Debt's delayed damage almost exactly. |
| Heartwood | Legendary | 25% of all healing wasted above full health is stored, to 600, and spent instantly the moment you fall below 30%. | NEEDS: overheal capture. The insurance every brinkmanship talent needs — Bloodlust and Sanguine Rite fill it while you are healthy, Hourglass and Feverblood empty it. |
| Settling of Accounts | Legendary | When a combat ends you heal 30% of all the damage you took during it. | Makes taking hits retroactively free — Vow of the Battered, Provocateur and Anvil Doctrine all eat enormous damage on purpose, and this is why you can walk to the next fight. |
| Bloodsong | Legendary | Every heal you receive also deals 200% of its amount split among enemies within 8m. | Healing becomes an attack — Leech Fang, Life Tithe and Carrion Feast turn into AoE, and a partner's Transfusion doubles how often it fires. |
| Bloom of Iron | Epic | Every heal you receive grants Armour equal to half its amount for 6s. | Sustain that compounds into mitigation, so the more healing you stack the less there is to heal; Cairn and Regrowth Plate push the same number. |
| Salt in the Wound | Epic | Healing yourself removes one status from you and applies it to the nearest enemy at 60 buildup. | Cleanse that is also an applier — it feeds Shatterpoint, Rupture and Cull the Sick off the damage you were already taking, and Payback in Kind doubles the transfer. |
| Forager's Blood | Epic | Gathering any resource node heals 12% of maximum health and grants 200 Shield for 20s. | NEEDS: gathering event as a talent trigger. The world becomes your medkit — Harvesting, Mining and Woodcutting turn into combat prep, and Verdant Reap levels while you do it. |
| Grave Robber's Draught | Rare | Picking up any item heals 8% of maximum health. | Greed as sustain — Gleaner and Magpie make the pickups automatic, and a Prospector's Instinct farming loop keeps you topped without ever drinking. |
| Still Waters | Epic | You regenerate 5% of maximum health per second while you have not attacked for 3s. | NEEDS: time-since-last-attack gate. The hit-and-run engine — Ghostwalk and Wounded Animal buy the pause, and Stillblade Covenant is already charging during it. |
| Camp Discipline | Rare | Out of combat you heal 10% per second; entering combat costs you 15% of your current health. | NEEDS: out-of-combat state gate. Downtime disappears and every fight starts hurt, which is exactly what Cornered Beast and Grim Resolve want — and exactly what Stoneskin protects. |
| Communion | Mythic | Nothing can heal you except your own lifesteal, which is tripled. | NEEDS: heal-source filter. Potions, allies and regeneration all stop working — Bloodlust, Sanguine Rite and Leech Fang become the entire build, and Overkill Feast triples alongside them. |

## Control and defiance

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Cold Iron Nerve | Rare | Each control effect that lands on you grants +20% resistance to that same status for 60s, stacking to five. | NEEDS: status-applied-to-self event. The slow answer to a lockdown pack — the first fight is ugly and the fifth is not; Coldblooded gives it a floor to build from. |
| Unhobbled | Epic | You cannot be Slowed; each Slow that fails grants +15 Stamina and +3% attack speed for 6s, stacking to five. | NEEDS: status immunity on self. Snow and rain hand out free Slow, so storm weather feeds you — and it makes an enemy Long Winter's surviving Slow worthless. |
| Statue | Epic | While Frozen you take no damage and your Shield regenerates 120 per second. | NEEDS: self-status gate with invulnerability. Being frozen becomes a rest stop — the one build that wants a Frozen affix nearby, and it refills the bar for Powderward and Spendthrift Ward. |
| Hedge of Nails | Epic | While you are Stunned, Frozen or Slowed, everything within 7m takes 70 damage per second. | Control becomes your damage window — Statue makes it a safe one, and Provocateur makes sure the pack is standing inside it. |
| Break the Chain | Legendary | The first control effect on you each combat is cancelled and applied to its caster at double duration. | NEEDS: status-applied-to-self event with source. The opener answer to a Champion's lockdown, and the reflected stun is a Shatter setup handed to you for nothing. |
| Captor's Debt | Epic | Any enemy that controls you is Slowed at 100 buildup and takes +30% from you for 8s. | NEEDS: status-applied-to-self event with source. It marks the right target for you — Slowfall and Weakened Prey cash the Slow, Doomtouch piles onto the same body. |
| Roar of Refusal | Legendary | When a control effect on you ends, everything within 10m takes 90 Stun buildup and you cannot be controlled for 3s. | NEEDS: status-expiry event on self. An escape valve that is also an opener — hand the stunned pack to Shatterpoint, and let Iron Will cover the gap between roars. |
| Dead Weight | Epic | While below 50% Stamina you cannot be Stunned. | NEEDS: stamina gate with stun immunity. Inverts the stamina economy — Executioner's Weight and heavy swings are safest exactly when they are most exhausted, and Ritualist keeps you low on purpose. |
| Anchor | Legendary | You cannot be pulled, knocked back or displaced, and every attempt deals 200 to whatever tried it. | NEEDS: displacement events. The direct counter to the Vortex affix — being dragged into a pack becomes free damage, which is what Toll of the Bell and Hedge of Nails are waiting for. |
| Whiplash | Epic | A dodge that passes through an attack grants 2s of immunity to control and refunds the dodge. | NEEDS: perfect-dodge window. Active defence for skirmishers — Vault and Ghostwalk keep charges in hand, and the immunity window is when you commit to Stillblade Covenant. |
| Crowd Sense | Epic | +8% resistance to every control status for each enemy within 6m; at five you cannot be Stunned at all. | NEEDS: nearby enemy count gate. The more they swarm, the less they can hold you — the natural partner to Ring of Steel and Backed to the Cliff. |
| Ward of the Unbowed | Epic | Control effects on allies within 15m last half as long; with no ally in range they last half as long on you instead. | NEEDS: ally proximity check. Does its full job solo, so it never idles — the anti-control floor under Iron Will and the reason a partner's Deep Roots build stays standing. |
| Rooted Oath | Mythic | You cannot be stunned, frozen, slowed, interrupted or moved by anything; you also cannot dash or sprint, and your movement speed is halved. | NEEDS: control immunity. You have given up escape, so the build must win where it stands — Deep Roots, Turtle and Facing the Storm all pay for holding ground, and Powderward answers what you cannot reach. |

## Alone and outnumbered

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Ring of Steel | Epic | You take 7% less damage for each enemy within 8m, to −42%. | NEEDS: nearby enemy count gate. Rewrites which fight is dangerous — pull with Provocateur, hold with Facing the Storm, clear with Whirl. Duelling a single elite is now your weak spot. |
| Backed to the Cliff | Legendary | While three or more enemies are within 5m, every attack you make hits all of them for 60%. | NEEDS: nearby enemy count gate. Free cleave the moment you stop kiting — Greatweapon Doctrine and Triplet multiply the same swing, and every applier gets three applications a hit. |
| Widening Circle | Epic | Every 4s, enemies within 3m are shoved 3m back and take 90 damage. | Buys the breathing room Still Waters and Held Breath both need, and keeps foes at the range Hafted Reach and Spearpoint Doctrine want to fight from. |
| Herd Instinct | Rare | Each enemy that dies within 8m grants 70 Shield for 10s, stacking. | Pack clearing as defence — Reaping Arc and Grave Insult kill in bunches, and the stacked bar is what Powderward and Spendthrift Ward exist to spend. |
| Own Company | Epic | While no ally is within 30m you gain a 250 Shield every 8s. | NEEDS: ally proximity check. The solo player's Beacon of the Vanguard — it makes Hollow Armour and Absorbent viable with no healer anywhere, and a grouped player simply plays a different talent. |
| Last of the Line | Legendary | While no ally is within 30m your cooldowns tick 40% faster and every kill takes another 1s off them. | NEEDS: ally proximity check. Solo ability builds finally keep pace with a party — Echo, Seventh Seal and Ceaseless Rotation become rotations instead of openers. |
| Shared Burden | Epic | 20% of damage you take is split among allies within 15m; with no ally in range it is delayed 3s instead and cancelled outright if you kill something first. | NEEDS: damage redirection and ally proximity. Solo it is a kill-to-survive loop that Culling Tide and Cull make trivial; in a group it is the tank's actual job. |
| Standard of One | Epic | Allies within 20m gain +100 Armour; with no ally in range you instead gain +200 Armour and +20% resistance to every control status. | NEEDS: ally proximity check. A support talent that doubles down on you when nobody is there, so a solo run never carries a dead passive; Cairn and Bloom of Iron stack the same armour. |
| Two Shadows | Legendary | While no ally is within 30m, a spirit copy follows you and repeats 30% of the damage you deal. | NEEDS: summon system and ally proximity. The solo answer to Chorus of Nine — it scales off your own damage, so Painbearer and Unbroken Vow feed it directly. |
| Encircled Oath | Rare | Attacks from behind deal their normal damage instead of a flanking bonus, and each grants +10 Armour for 8s, stacking to ten. | NEEDS: flanking rules. What makes fighting in the open survivable, and it covers exactly the weakness Facing the Storm creates. |
| The Only Witness | Mythic | While no ally is within 30m, every internal cooldown on every talent you carry is halved. | NEEDS: ally proximity check. The solo capstone — it doubles the rate of Powderward, Roar of Refusal, Ashen Return and every other gated talent, so the more talents you stack the more it is worth. |
| Twicefold Wager | Mythic | While no ally is within 30m, enemies have 50% more health and every kill rolls loot twice. | NEEDS: encounter scaling and loot roll hooks. Solo farming out-earns group farming if you can survive it — Hollow Crown, Cursed Fortune and Prospector's Curse compound the same bet, and Settling of Accounts pays the health back between fights. |

---

# Domain V - Movement, the world and the hunt

## Movement and momentum

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Quicksilver Oath | Legendary | Your damage tracks your speed: -35% standing still, +35% at full sprint, sliding between the two. | NEEDS: continuous speed-to-damage scaling. The exact inverse of Deep Roots and Turtle, so never both. Runner's Debt and Wind at Your Back keep you at the top of the curve. |
| Charging Weight | Epic | A strike after sprinting 3s or longer deals +15% per second sprinted, to +90%, and knocks the target back 6m. The sprint is spent. | NEEDS: sprint-duration counter. The running answer to Stillblade Covenant's standing charge. The knockback throws targets off ledges and into Highmark range. |
| Gale Passage | Epic | Sprinting within 2m of an enemy applies 40 Bleed buildup with no attack made. 1s cooldown per target. | Seeds a whole pack by running through it. Rupture, Blood in the Water and Ragged Edge all detonate what the run applied, so movement becomes the setup phase. |
| Wake of Cinders | Legendary | While sprinting you leave a 2m-wide burning trail for 6s that applies 30 Burn buildup per second. Sprinting costs 60% more stamina while it burns. | NEEDS: movement-spawned ground volume. Kindled, Wildfire and Cinderlung all want a pack standing in fire. Runner's Debt pays the stamina bill. |
| Rimewalk | Epic | Water and snow you cross freezes for 8s. Enemies on that ice gain 20 Freeze buildup per second and cannot dodge. | NEEDS: movement-spawned ground volume, terrain type read. The cheapest Frozen supply for Shatterpoint and Brittle, but only where the ground allows. A map-reading talent. |
| Thunderstride | Legendary | Every 12m you travel, your next strike adds a 6m shockwave for 120 damage and 50 Stun buildup. | NEEDS: distance-travelled odometer. Traversal becomes ammunition. Stunbreaker and Shatterpoint spend the charges. Worthless on a stationary build, which is the point. |
| Stooping Hawk | Legendary | You take no fall damage below 15m. Landing within 4m of an enemy from at least 8m up deals 250 plus 40 per further metre in 6m and stuns for 2s. | NEEDS: fall-height read. The reason to climb. Highmark rewards the same ground, and the stun hands Shatter its second half on arrival. |
| Cliffborne Debt | Epic | Fall damage is never applied to you. It is stored and added in full to your next strike, up to 400. | NEEDS: fall-damage interception. The patient version of Stooping Hawk: jump off something, walk to the boss, spend it. Stacks on top of Stillblade Covenant's charged hit. |
| Threadwalk | Legendary | Dashing leaves a shade where you started. Dash again within 3s to return to it, and that return strike is a guaranteed critical. | NEEDS: dash anchor marker. Puts a crit on a 3s clock instead of a dice roll, so Emberchain, Second Nature and Killing Eye fire on schedule. |
| Featherstep | Epic | A kill within 2s of dashing refunds the dash entirely. | Turns a pack into continuous motion. Feeds Quicksilver Oath, Wake of Cinders and Thunderstride, all of which die the moment you stop. |
| Second Lung | Epic | When your stamina hits zero you sprint free of cost for 3s and deal +30%. Stamina then does not regenerate for 8s. | Deliberately hostile to stamina talents. Cadence and Wellspring keep refilling the pool you need empty. Runner's Debt's larger pool only delays the payoff. |
| Deadstop | Epic | Stopping dead from a full sprint releases a 5m pulse that knocks down and applies 60 Stun buildup. 8s cooldown. | NEEDS: sprint-stop detection. The brake to Charging Weight's accelerator. Anvilfall and Stunbreaker builds get a stun that costs no swing. |
| Ironshod Oath | Rare | While you are moving you cannot be Slowed, Frozen or rooted. While standing still you take +15%. | The control floor every mobility build needs, and a hard counter to the Frozen monster affix, as long as your feet keep going. |
| Perpetual | Mythic | Your cooldowns do not tick while you stand still. While you are moving they tick three times as fast. | NEEDS: cooldown tick gating. The mobility capstone and the direct opposite of Turtle. Echo, Ceaseless Rotation and Seventh Seal become a rotation you run rather than wait out. |

## Ambush, cover and the opener

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Unseen Hand | Legendary | A strike on a foe that has not noticed you deals x3.0 and cannot be dodged or blocked. | NEEDS: enemy awareness state. The reason to approach slowly. Everything else in this section exists to buy you a second unseen strike. |
| Stillwater | Epic | Standing still and out of combat for 3s removes you from every enemy's awareness. Your next strike from that state refunds all cooldowns. | NEEDS: enemy awareness state. Converts a botched approach into a reset. Cold Start and Seventh Seal get handed back the ability you just spent. |
| Sever the Thread | Legendary | Breaking line of sight for 2s in combat makes every foe lose you. The fight counts as fresh and all opener talents re-arm. | NEEDS: enemy awareness state. The engine that makes Opening Gambit, Envious Edge, Sharpen and Unbloodied repeatable instead of once per fight. |
| Backbiter's Due | Epic | Strikes landed from behind apply double status buildup and never miss. | Sixfold Curse, Metronome and Wildlash reach threshold in half the hits. Wants Threadwalk or Phase Debt to put you behind on demand. |
| Spider's Vigil | Epic | Each second within 10m of a foe that has not noticed you adds +20% to your first strike on it, to +200%. Lost the moment it sees you. | NEEDS: enemy awareness state. Waiting is the build. Unseen Hand multiplies the same strike, and Stillblade Covenant charges in parallel while you crouch. |
| Longsight | Legendary | Ranged strikes deal +8% per 5m of distance with no cap, and -30% inside 10m. | Bowyer's Patience and Ricochet handle the shot. Coursing and The Long Chase punish anything that survives and closes. |
| Muffled Tread | Rare | Sprinting draws no attention and makes no sound. You deal -20% while sprinting. | The approach tax, and it pays for itself the moment Unseen Hand or Spider's Vigil sits in the other slot. Actively bad with Quicksilver Oath. |
| Unwitnessed | Legendary | A kill that no other enemy saw refunds every cooldown and does not put you in combat. | NEEDS: witness check. Chain assassination: kill, stay hidden, spend the refunded ability on the next one. Slip the Noose keeps the chain alive. |
| Slip the Noose | Epic | Killing an unaware foe hides you again for 4s. | NEEDS: enemy awareness state. The other half of Unwitnessed, and it restarts Spider's Vigil's charge immediately instead of after the fight. |
| Blind Side | Rare | Foes struck from outside their facing take +30% and do not turn toward you for 1s. | NEEDS: target facing check. The always-on version of this section. No stealth required, only footwork, and it stacks with Backbiter's Due. |
| Thicketborn | Epic | In tall grass, deep shadow or fog you regain 15 health per second. Your first strike out of cover deals +120%. | NEEDS: cover query. The only sustain an ambush build gets, and it turns fog and night into terrain rather than weather. Wants Greyveil. |
| The First Cut | Mythic | Your opener bonuses do not end after the first strike. They persist until something damages you. | NEEDS: opener-state flag. The ambush capstone. Opening Gambit, Envious Edge, Unbloodied and Unseen Hand all stay lit for an entire untouched fight, so Adamant or Ghostwalk is mandatory. |

## Sky and storm

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Riverline | Legendary | While it rains, your chain effects jump to 3 extra targets and ignore the usual range limit between them. | Stormtongue, Emberchain and Rolling Thunder go from a nice proc to pack deletion the moment the sky opens. The rain is the range, so it is worth waiting for. |
| Rainshadow | Epic | While it rains you apply triple status buildup, but every status on every combatant, yours included, is washed off every 5s. | A flat rejection of Contaminant and Deepfreeze. It wants detonators instead: Purge, Rupture and Shatterpoint spend the status before the rinse takes it. |
| Stormdrawn | Legendary | During a storm a bolt strikes your current target every 8s for 300 in 4m. You take 15% of it. | NEEDS: weather-driven periodic strike. The only damage in the set that lands while you are not attacking, which funds Turtle, Deep Roots and block-heavy play. |
| Riven Sky | Legendary | During a storm your abilities have no cooldown. Each cast costs 8% of your maximum health. | Bloodlust and Sanguine Rite turn the health cost into a loop, and without them you kill yourself in a minute. Ceaseless Rotation and Echo go absurd for as long as the storm holds. |
| Greyveil | Legendary | In fog, foes lose track of you 3s after your last attack. | NEEDS: enemy awareness state. The repeatable opener without a stealth build. Unseen Hand, Spider's Vigil and Sever the Thread get a brand new fight every few seconds. |
| By Touch Alone | Epic | In fog your strikes and abilities no longer need line of sight and pass through cover, but their range is capped at 6m. | NEEDS: line-of-sight bypass. Fights through walls, corners and ruins. Useless with Longsight, superb in caves, ravines and settlement streets. |
| Drifted Ground | Epic | Snow does not slow you. Each Slowed enemy within 12m grants +4% damage, to +40%. | NEEDS: nearby-status counter. Snow slows everything else for free, so this is the rare weather talent that pays before you swing. Tanglefoot and Sap top it up when the snow stops. |
| Tracks in Snow | Epic | In snow every enemy you have struck leaves a visible trail, and Bleed on them lasts three times as long. | NEEDS: spoor system. The bridge from weather to the hunt. Blood on the Leaves and The Long Chase both need a trail, and snow hands them one. |
| Flat Light | Rare | Under overcast skies nothing can critically hit, yours or theirs. Instead all your damage is +25%. | The weather talent for a build with no crit at all. Unbroken Vow, Executioner's Weight and Painbearer want a floor, not a spike, and this removes the variance entirely. |
| Clear Sight | Epic | Under a clear sky your ranged strikes and abilities reach twice as far, and anything they hit takes +15% from all sources for 6s. | Longsight's damage curve plus this range is the whole sniping build. The +15% is a Deathmark applied from 40m, so it sets up a partner and still works solo. |
| Weatherglass | Legendary | Each time the weather changes you gain +30% damage for 30s. | NEEDS: weather-change event. Rewards camping an unstable region instead of chasing one sky. The only talent in the game that is glad when your Sunwrought switches off. |
| Ill-Weather Oath | Legendary | In any weather other than clear you deal +25% and take -20%. In clear weather you deal -15%. | For the player who refuses to build around one condition. Directly opposed to Sunwrought, and it is the natural chassis under Gloomtithe, Stormcaller's Toll and Snowbound at once. |
| Tinder and Flood | Mythic | While it rains, Burn you apply is stored rather than applied. The moment the rain stops all of it lands at once at triple value. | NEEDS: deferred status pool. The best reason in the game to fight through weather you cannot use. Ashmaker and Kindling grow the pile; Wildfire spreads it the second the sun returns. |
| The Sky Answers | Mythic | Killing a Champion or Boss turns the weather to whichever condition your equipped talents name, for 5 minutes. | NEEDS: weather control. The capstone that ends weather roulette. Every weather-gated talent you own becomes reliable, provided you can find something big enough to kill. |

## The turning year

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Gloaming Debt | Epic | Statuses you apply in the last hour of daylight do not decay until dawn. | NEEDS: dusk as a distinct time tag. One dusk pass over a pack holds Compounding and Widowmaker's Ledger at full stacks all night. It makes Contaminant redundant rather than additive. |
| Cockcrow | Epic | At dawn every cooldown resets and your next three ability casts are free. Once per day. | NEEDS: dawn event. Makes an expensive rotation worth saving for a moment. Ritualist and Attunement builds plan the day's first fight around it. |
| Curfew | Legendary | Between dusk and dawn enemies do not call for help and packs do not reinforce. Every night fight stays the size you found it. | NEEDS: reinforcement suppression. The careful player's night talent. Duellist's Verdict, Lone Wolf and every isolation build finally become reliable after dark. |
| Zenith | Epic | In the hours around noon your abilities cost no stamina but their cooldowns are doubled. | Wants few, heavy abilities rather than a fast rotation, so it is the opposite of Ceaseless Rotation. Heavy builds starved by Executioner's Weight get a working midday window. |
| The Longest Night | Legendary | Each night you pass without resting grants +20% damage and costs 10% of your maximum health. Resets when you sleep. | NEEDS: rest tracking. A wager on how long you can stay out. Death's Door and Unbreakable buy you the fourth night; Martyr's Crown is where it ends. |
| Sap Rising | Epic | In spring everything ticks 50% faster: your cooldowns, your statuses, and theirs. | NEEDS: global duration time-scale. Ability builds love it and damage-over-time builds hate it. A spring weapon and an autumn weapon should not be the same weapon. |
| Dog Days | Epic | In summer your stamina regenerates at half rate, but Burn you apply never expires until the target is healed or the season turns. | NEEDS: status duration override. Permanent Burn holds the Blood Boil and Rupture precondition open for three months. Cadence and Wellspring cover the stamina loss. |
| The Gleaning | Legendary | In autumn every kill drops a reagent. Each reagent in your bags grants +2% damage, to +40%, and you drop them all on death. | NEEDS: carried-reagent counter. A season-long ramp you can lose in one mistake. Weight of Plunder wants the same full bags; Hollow Crown makes carrying them lethal. |
| The Lean Months | Legendary | In winter you do not regenerate health at all. Each kill restores 12% of your maximum health instead. | Grave Tithe's bargain, seasonal and harsher. Winter becomes a pack-clearing season and a boss fight becomes a genuine problem you must solve with potions. |
| Turn of the Year | Legendary | The first fight after a season changes, you deal triple damage. Once per season. | NEEDS: season-change event. Four enormous windows a year. The only talent that rewards reading the calendar rather than the sky, and it is worth holding a boss for. |
| Between Seasons | Epic | Your season-gated talents also fire in the season either side of the one they name. | Winter's Due and Harvest Reaper stop being dead half the year. This is what makes a season-locked weapon worth carrying at all instead of shelving it. |
| Evergreen Oath | Mythic | Your weapon behaves as though it were always the season in which it was found. | NEEDS: per-item origin season. The season capstone and the opposite of Between Seasons: instead of widening the window it removes the calendar. A winter blade stays a winter blade. |

## Ground and region

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Undertow | Epic | Standing in water, your Slow and Freeze land at full threshold in a single hit. You cannot apply Burn at all. | Rimewalk freezes the same water you are standing in. Shatterpoint and Brittle get the Frozen half free, while Sunwrought and Ashmaker are off the table entirely. |
| Riverborn | Epic | You swim at sprint speed and can attack while swimming. Each second submerged grants 5 Shield, to 150. | NEEDS: swimming combat. Water stops being an obstacle and becomes cover plus a shield battery. Ironhusk Reprisal and Absorbent spend the charge the moment you surface. |
| Highmark | Legendary | Every metre you stand above your target adds +4% damage, to +80%. | NEEDS: relative-height read. The purest reason to take the ridge. Longsight rewards the same position, and Stooping Hawk is how you cash it in and reset. |
| The Ridge Hold | Epic | While no enemy is above you, you cannot be staggered or knocked back and take 25% less ranged damage. | NEEDS: relative-height read. What lets Deep Roots and Turtle work outdoors. Choose the ground before the fight and half the fight is already decided. |
| Beneath the Boughs | Epic | Under tree cover your cooldowns tick 60% faster. In the open they tick 25% slower. | NEEDS: canopy query. A forest ability build. Pairs with Perpetual and Ceaseless Rotation, and it quietly makes woodland the best place to farm elites. |
| Splinterwood | Legendary | In forest, each strike also bites the nearest tree within 3m, throwing splinters for 60 in a 5m cone and applying 30 Bleed. | NEEDS: destructible environment hook. Free area damage that costs nothing but standing in the trees. Blood in the Water and Ragged Edge turn the splinters into a pack-wide bleed. |
| Deepdark Tithe | Legendary | Underground, with no sky above you, you deal +50% and regenerate no health by any means. | NEEDS: enclosed-space query. A cave-diving commitment. Leech Fang, Bloodlust and Gravewalker's Vigour are the only sustain left, so it forces a lifesteal chassis. |
| The Long Echo | Epic | Indoors and underground your AoE pulses have double radius and repeat once at half value 1s later. | NEEDS: enclosed-space query. Thornbound Ward, Wyrdward, Avalanche and every corpse burst double in a corridor. The reason to fight in the tunnel instead of the doorway. |
| King's Peace | Epic | Within 200m of a settlement you deal no damage. Each second spent there grants +1 Power for the next 5 minutes, to +60. | NEEDS: settlement proximity. Charge in town, spend it in the field. Shopping and crafting become part of the combat loop instead of an interruption to it. |
| Hearthwarden | Rare | Each kill within sight of a settlement grants +2% rarity find until you leave the region, to +40%. | NEEDS: settlement proximity. Rewards clearing the bandits at the gate rather than riding past them. Feeds straight into Hollow Crown and Gravetithe farming runs. |
| Untamed Ground | Legendary | Each in-game hour spent without entering a settlement grants +2% damage, to +60%. Lost the instant you enter one. | NEEDS: settlement proximity, elapsed timer. The direct enemy of King's Peace: one wants you in town, one wants you never to go back. Needs Iron Stomach and field sustain to hold. |
| Trackless | Epic | More than 500m from any road you take 25% less damage from beasts and 25% more from people. | NEEDS: road proximity. A wilderness chassis. Everything in the hunt section wants you out here, and every anti-bandit talent wants you back on the road. |
| Homesoil | Mythic | Your weapon remembers where it was found. In that region every talent on it triggers at double effect. | NEEDS: per-item origin region. The region capstone. Where a weapon dropped becomes part of what the weapon is, and it gives a player a reason to farm one place forever. |

## The long road

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Toll of Miles | Legendary | Every 1000m travelled on foot grants +1 Power for the session, to +50. Fast travelling sets it to zero. | NEEDS: distance odometer, fast-travel event. The reason to ride instead of teleport. Reliquary Edge and Warlord's Tally share the same long-session promise. |
| Wayfarer's Due | Epic | Arriving somewhere you have never been restores health, stamina and cooldowns in full, and your next strike there deals x2.5. | NEEDS: discovery event. Exploration as a potion. A scouting run becomes a chain of free openers, and Sever the Thread keeps the opener alive past the first swing. |
| Homecoming | Epic | Returning to a place you have not visited in an hour grants +30% damage and +30 Armor for 3 minutes. | NEEDS: per-location visit timestamps. Rewards a circuit of camps rather than one farming spot, which makes it the natural partner to Untamed Ground's long loop. |
| Torn Passage | Legendary | Fast travel costs 25% of your maximum health. For 60s after arriving you deal +60%. | NEEDS: fast-travel event. Fast travel becomes an opening move: land on the boss and spend the window. Death's Door and Second Heart cover the health you arrive without. |
| The Long Way Round | Epic | You cannot fast travel at all. In exchange sprinting costs no stamina and mounts carry you 40% faster. | The traveller's bargain, and the sharpest anti-synergy here: it switches Torn Passage and The Wanderer's Wage off completely. Every sprint talent runs free under it. |
| Stirrup Oath | Epic | Strikes made from a mount deal +80% and knock down. Dismounting locks your abilities for 10s. | NEEDS: mounted combat. Charging Weight and Highmark both read a mount as speed and height. The lockout means you commit to fighting mounted or not mounting at all. |
| Bonded Beast | Legendary | While you are in combat, your mount within 20m charges your last struck target every 8s for 200 and knocks it down. | NEEDS: mount combat AI. Free pressure that needs no attention, and the knockdown is a stun window for Shatterpoint or Stunbreaker. The mount is not an ally, so it works solo. |
| Weight of Plunder | Legendary | Every 10% encumbered grants +6% damage and costs 3% movement speed. Fully encumbered you cannot sprint. | NEEDS: encumbrance exposed. Hoarding made into a stat. Hollow Crown, Scavenger and The Gleaning fill the same bags, and Deep Roots or Turtle no longer mind the lost speed. |
| Travelling Light | Epic | Below 25% encumbrance your dodge chance doubles and dashes cost no stamina. Above 75% you cannot dodge at all. | The counterweight to Weight of Plunder. Feeds Featherstep, Threadwalk and Ghostwalk, and it makes deciding when to sell your loot a combat decision. |
| Farwanderer | Legendary | Rarity find grows +1% for every 100m between you and your last rest point, uncapped. Beyond 2km you cannot be healed by any means. | NEEDS: rest-point distance. A greed run turned into an expedition. Hollow Crown and Prospector's Curse compound it, and the healing ban means Adamant or Unbreakable, not lifesteal. |
| Pathfinder's Tithe | Epic | Discovering a new place scatters reagents worth a small chest and grants +25% rarity find for 5 minutes. | NEEDS: discovery event. Map-filling becomes a farming activity. Alchemist's Eye and Cartographer turn one discovery sweep into a full material stock. |
| The Wanderer's Wage | Mythic | Once every 3 minutes you may recall to any place you have discovered. Arriving deals 500 in 8m and staggers. | NEEDS: on-demand recall. The travel capstone: the map becomes an ability list. Escape a losing fight, drop onto a boss, or cross a region mid-hunt without losing the trail. |

## The hunt

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Coursing | Rare | You move 25% faster toward any foe moving away from you, and deal +25% to a fleeing target. | The answer to every runner in the game. Terror and The Long Chase create exactly the fleeing target this talent is built to catch. |
| Spoor Reader | Epic | Striking a creature reveals every creature of its family within 100m for 5 minutes, and they take +20% from you. | NEEDS: creature family tags, reveal verb. Deathmark for a whole species. One chance encounter becomes a planned cull, and Cull the Herd finishes what it starts. |
| Blood on the Leaves | Legendary | A bleeding creature leaves a visible trail. Killing it at the end of that trail yields triple loot. | NEEDS: spoor system. Bleed appliers stop being damage and become a treasure map. Tracks in Snow and Trailwise both make the trail easier to hold onto. |
| The Long Chase | Epic | Each second a foe spends fleeing from you adds +10% to your damage against it, to +100%. Resets if it turns and fights. | Terror and Coursing make the chase happen and let you win it. The reset clause makes it worthless against anything brave, which is deliberate. |
| Crown of Antlers | Legendary | Kill an apex beast and every lesser creature of its family flees you on sight for 10 minutes. Those that do not flee take +50%. | NEEDS: apex tier on creatures. The reward for punching up. It empties a region of small game so you can hunt what matters, and it feeds The Long Chase constantly. |
| Varied Quarry | Epic | Each distinct creature family you have killed this session grants +3% damage, with no cap. | NEEDS: per-session family counter. Rewards hunting widely instead of farming one spawn. A long ride through three regions is worth more than an hour in one. |
| Antler and Tooth | Legendary | Carrying a creature's trophy grants you that creature's resistance and lets you apply its status on hit. | NEEDS: trophy items with family tags. The most build-defining talent here: your loadout is decided by what you last killed. Widowmaker's Ledger and Compounding want a full bag. |
| The Naming | Epic | The first creature of any family you kill each day drops a guaranteed rare crafting part, and you deal +40% to that family until you sleep. | NEEDS: family tags, day boundary. A daily routine with real teeth. Varied Quarry wants the same first-of-each-family kill, so one morning's hunt pays twice. |
| Cull the Herd | Epic | Against four or more creatures of one family, each kill weakens the survivors by 15%, stacking. | NEEDS: family tags. Herds collapse instead of grinding. Reaping Arc and Culling Tide finish what the debuff starts, and Spoor Reader finds the herd to begin with. |
| Carrion Bait | Epic | A corpse you leave draws scavengers within 60s. They arrive unaware of you. | NEEDS: lure behaviour. Manufactured ambushes. Unseen Hand, Spider's Vigil and Slip the Noose all need an unaware target, and this produces them on demand. |
| Clean Kill | Rare | A creature killed with no status on it yields double hides and a flawless trophy. | Openly hostile to every status build in the set. It asks a status player to carry a second weapon for hunting days, which is exactly the decision a talent should force. |
| One Arrow | Legendary | Your first ranged strike on each hunt deals x4.0 against creatures. Every ranged strike after it deals -25% for that hunt. | NEEDS: hunt-scoped counter. Longsight and Spider's Vigil make the single shot enormous, and Clean Kill wants the same one unstatused kill. A bow build that punishes volume. |
| The Great Hunt | Mythic | Name one creature family. You deal double damage to it and take half from it. You deal half to everything else. Changes when you sleep. | NEEDS: player-set quarry family. The hunt capstone: a decision made in camp, not in a fight. Every other talent in this section gets better against the named family. |

---

# Domain VI - Greed, professions and survival

## Loot, magic find and what drops

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Coffer's Tally | Legendary | Every 10s without picking up an item grants +8% rarity find, to +80%. Picking anything up drops it to zero. | NEEDS: item pickup event. Turns Gleaner and Magpie into traps; pairs with Funeral Rites, which has nothing on the floor to tempt you |
| Funeral Rites | Legendary | Foes drop nothing while the pack lives. When the last one dies, all of it falls at once, one rarity tier higher. Die first and you get none of it. | NEEDS: deferred drop queue. Death's Door and Unbreakable are the insurance that makes it playable; Reaping Arc closes the pack before you can lose it |
| Rag and Bone | Epic | Items below Rare crumble as you pick them up and leave a scrap. Twenty scraps become one Epic of your weapon's type. | NEEDS: scrap currency and item grant. Quantity find and Prospector's Instinct — this is what finally makes junk worth walking to |
| The Last Roll | Epic | Your rarity find applies only to the final item a pack drops, at triple value. Everything before it rolls at zero. | NEEDS: drop ordering. Wants the largest pack you can find — Cull and Whirl compress a crowd into one enormous roll |
| Bitter Spoils | Epic | A foe killed under a status drops that status as a reagent: ash from burning, rime from frozen, black blood from bleeding. | NEEDS: status-conditional drop table. Turns every status applier into an alchemy supply line; feeds Brewer's Dozen and Vitriol Flask |
| Sealed Purse | Legendary | Coin never drops. Each kill seals its coin away and the purse pays triple at the next vendor. Dying empties it. | NEEDS: banked coin currency. Weight of Coin and Gilded Edge both want a full purse; the walk home becomes the real risk |
| Avarice | Epic | Every fifth kill grants +10% rarity find for 25s, stacking to four — and −5% damage per stack. | Pure data. The greed ramp with a cost you feel; Cull and Reaping Arc keep the count moving faster than the damage loss can hurt |
| Beggar's Bargain | Epic | You find no coin at all. Every coin you would have found arrives as crafting material of equal worth. | NEEDS: coin-to-material conversion. Tinker's Hand, Salvager's Grip and Second Forging — a build that never needs a shop |
| Salt the Field | Legendary | A foe killed while standing on an existing corpse drops that corpse's loot a second time. | NEEDS: corpse persistence and reroll. Deep Roots and Turtle already want you rooted; this pays you for holding one patch of ground |
| Pauper's Blade | Legendary | While you carry nothing above Rare, +100% rarity find. A single Epic in your pack switches it off entirely. | NEEDS: inventory rarity gate. Forces a sell-and-return loop — Far Market and Patron's Favour are how you make the loop pay |
| Rightful Plunder | Mythic | Every foe drops the weapon it was actually swinging, at its own item level. | NEEDS: enemy loadout as loot. Turns a specific camp into a specific weapon farm; the only reliable way to hunt a family for Weaponmaster |

## Mining and stone

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Faultline | Legendary | Breaking an ore vein cracks every vein within 15m. A cracked vein breaks in a single strike. | NEEDS: gather node event. Deepest Seam and Miser's Vein — one swing opens the whole pocket |
| Deepest Seam | Epic | Each vein broken with no other kind of gathering in between grants +1 ore on the next, to +8. Touching wood, plant or fish resets it. | NEEDS: gather node streak. The specialist's rebuttal to Master of Trades; Faultline is what keeps the chain alive |
| Ringing Stone | Legendary | A struck vein rings. Every enemy within 40m walks toward the sound, and the vein yields double. | NEEDS: gather node event and AI lure. Mining becomes a pull — Avalanche, Briar Coat and Reaping Arc all want a crowd delivered to them |
| Pickmarked | Legendary | Your weapon breaks ore veins, and every strike on a vein counts as a hit for your other talents. | NEEDS: nodes as damageable targets. Thirdstrike, Momentum and Frenzy all ramp while you mine, so you walk into the fight already stacked |
| Motherlode | Epic | Every eighth vein is a motherlode worth five veins, and its collapse deals 200 damage to you and knocks you down. | NEEDS: gather node counter. Adamant and Unbreakable make the collapse a formality; rhythm counting for a player who never fights |
| Ironblood | Epic | Every 10 ore in your pack grants +2 Armor, to +100. Selling the ore strips the armour off you. | NEEDS: inventory count read. Packmule and Beast of Burden let you wear more of it; it argues with Pauper's Blade over your inventory |
| Deepdelver's Lung | Legendary | With no sky above you, +50% ore yield and −20% damage taken. Under open sky your stamina regenerates half as fast. | NEEDS: indoor check. The underground answer to every weather talent — Sunless and Nightworker keep the same hours |
| Sparkfall | Epic | Striking stone throws sparks: 60 Burn buildup to everything within 6m, yourself included. | NEEDS: gather node event. Mining is now an opener — Plaguewarden lets you stand in it, Kindled and Wildfire collect on it |
| Miser's Vein | Epic | Veins never deplete, but each strike yields 20% less than the last, down to a tenth. | NEEDS: node depletion override. With Deepdelver's Lung a single cave becomes a self-contained afternoon |
| Vein of the World | Mythic | Every rock, wall and cliff face is a vein, yielding at a tenth the rate of a real one. | NEEDS: world geometry as nodes. The mining capstone — Faultline turns a canyon wall into a payday |

## Woodcutting, harvest and the water

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Deadfall | Legendary | A tree you fell keeps falling. The trunk crushes everything in its path for 400 damage and knocks it flat. | NEEDS: felled trunk as a damage volume. Fight with your back to a treeline; Ringing Stone delivers the crowd to stand under it |
| Splitting Grain | Epic | Each log has a 25% chance to split in two, and a split log can split again. | NEEDS: recursive gather yield. Construction's supply line — Foundation Stone and Timberwright eat everything it makes |
| Reading the Rings | Rare | You see a tree's age before you swing. Trees over a century old yield heartwood and take three times as long to fell. | NEEDS: node age data and preview. Heartwood is what Alchemist's Debt and The Unfinished Blade are both waiting on |
| Wildcrop | Legendary | Harvesting a plant seeds two more of its kind within 20m, which mature in five minutes. | NEEDS: runtime node spawning. Green Thumb hurries the seedlings; turns any clearing into a farm you never had to till |
| Bitterleaf | Epic | Every plant also yields its poisonous part — worthless to a vendor, free reagent to an alchemist. | NEEDS: secondary yield table. Feeds Brewer's Dozen and The Sour Mash; Beggar's Bargain had already given up on selling |
| Dawn Picking | Epic | Plants gathered in the first hour of morning come out one quality tier higher. Plants gathered at night come out one lower. | NEEDS: quality tiers on gathered goods. The peaceful twin of Dawnbreaker; Nightworker pulls the other way and you cannot serve both |
| Deep Line | Legendary | Your line will not take a common fish. Only Rare and better bite, and bites take four times as long. | NEEDS: rarity-filtered catch table. Chum is the only thing that makes the wait bearable; Angler's Patience halves the rest |
| Chum | Epic | A kill within 20m of water draws fish for 3 minutes: bites come three times as fast. | NEEDS: bite rate hook and water proximity. The cleanest combat-to-profession loop here — clear the shoreline, then fish it |
| The One That Got Away | Epic | Every fish that escapes adds +10% size and rarity to the next, stacking without limit until you land one. | NEEDS: fishing escape event. The angler's Unlucky; Deep Line makes each escape hurt and each landing enormous |
| Everything Bites | Mythic | You can fish any liquid — a blood pool, a tar pit, lava, a rain barrel — and each has a catch table of its own. | NEEDS: liquid volumes as fishing spots. The angler capstone; Petrichor and a rainstorm become a working day |

## Cooking, brewing and alchemy

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Feast Sitting | Epic | You may hold three food buffs at once instead of one, each at 60% strength. | NEEDS: multiple food buff slots. The generalist's table; Cook's Instinct stretches all three at the same time |
| Burnt Offering | Legendary | A dish cooked with an enemy within 30m becomes a war ration: +25% damage for 10 minutes instead of its normal buff. | NEEDS: cooking event with a hostile proximity gate. Cook inside the camp you are about to clear; Ashes of the Camp carries the fire out with you |
| Brewer's Dozen | Epic | Every potion you brew comes with one extra potion of a random lower tier. | NEEDS: crafting yield hook. Bitterleaf and Bitter Spoils keep the shelf stocked; Vitriol Flask gives the spares somewhere to go |
| The Sour Mash | Legendary | A failed brew is not lost. It becomes a throwable flask that applies 100 Poison buildup on impact. | NEEDS: craft failure event and item grant. Journeyman's Hand fails constantly on purpose; Cull the Sick and Toxic Bloom collect the bill |
| Taster's Tongue | Rare | Eating a dish once teaches you its recipe. | NEEDS: recipe learning from consumption. Vendors and hunting both become recipe sources; Far Market's circuit is the shopping list |
| Iron Cauldron | Epic | Alchemy spends 50% fewer reagents, but nothing may be brewed except in batches of five. | NEEDS: batch crafting. A real trade — excellent at a stocked bench, useless in the field; Packmule carries the batch out |
| Vitriol Flask | Legendary | Any potion you drink also spills: enemies within 8m take the potion's value as poison damage. | NEEDS: consumption event with an AoE payload. Turns healing into offence; Bitter Draught's stronger potions hit harder in both directions |
| Slow Simmer | Rare | A dish left on the fire for ten real minutes finishes one quality tier higher. | NEEDS: cook timer with an overcook window. Pairs with everything you do while it cooks; Ashes of the Camp is the fire it sits on |
| Alchemist's Debt | Legendary | Brewing costs no reagents at all. Each brew instead takes 5% of your maximum health until you next sleep. | NEEDS: health as a crafting cost. Sleepless Vigil makes it lethal and Dreamfed is the cure; the purest cost in the profession set |
| Philosopher's Pot | Mythic | Any two items may be cooked together. The result is a random item of the higher of the two rarities. | NEEDS: item-to-item transmutation. The junk sink every greed talent needs — Rag and Bone and Rightful Plunder finally have somewhere to put it |

## Crafting and construction

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Salvager's Grip | Epic | Breaking an item down returns every material it was made from instead of a fraction, and destroys one lower-rarity item in your pack at random. | NEEDS: full-return salvage with collateral. Beggar's Bargain and Tinker's Hand — a closed loop that never sees a vendor |
| Mastercraft Streak | Epic | Each item crafted at the same bench without walking away grants +5% quality to the next, to +50%. Leaving resets it. | NEEDS: bench session tracking. The crafting Deep Roots; Iron Cauldron's batches spend the whole streak in one sitting |
| Foundation Stone | Epic | A structure placed within 20m of one of your own costs 40% less and raises twice as fast. | NEEDS: proximity check on placement. Rewards a compound over scattered outposts, and Hearthbound turns that compound into armour |
| Timberwright | Legendary | Wooden structures you build have the armour value of stone ones. They still burn. | NEEDS: material stat override. Splitting Grain feeds it; keep Sparkfall and every fire build well away from home |
| Bloodforge | Legendary | An item forged while you are burning comes out one quality tier higher. | NEEDS: crafting event with a self-status gate. Sparkfall or your own Sunwrought sets you alight deliberately; Plaguewarden keeps you upright for it |
| Journeyman's Hand | Legendary | You may craft one tier above your proficiency. Those crafts consume triple materials and fail half the time. | NEEDS: recipe tier gate override. The Sour Mash turns every failure into a weapon, which is the only reason to accept that failure rate |
| The Unfinished Blade | Legendary | An item may be left unfinished, gaining +2% power for each real hour before you complete it, to +50%. | NEEDS: persistent in-progress craft state. The long game — start one before a week of expeditions and finish it on the way back |
| Hearthbound | Epic | Each structure of yours within 100m grants +1% damage reduction, to +25%. | NEEDS: owned structure count. Fight at home and win; Foundation Stone builds the wall of buildings that carries it |
| Second Forging | Legendary | Any item may be reforged once into a different item of the same rarity. | NEEDS: item reroll into another base type. The answer to a Mythic talent sitting on a weapon family you cannot use; pairs with Weaponmaster |

## Trade, coin and contraband

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Fence's Welcome | Legendary | Vendors buy stolen and contraband goods at full price, and every guard in the settlement is hostile to you. | NEEDS: contraband flag and faction hostility. Contraband Run supplies the goods; you now fight your way into your own market |
| Haggler's Nerve | Epic | Each consecutive sale to the same vendor without leaving pays 5% more, to +50%. | NEEDS: per-visit sale counter. Rewards hauling one enormous load in — Packmule and Beast of Burden are the setup |
| Weight of Coin | Legendary | Every 500 coin you carry grants +1 Power, to +60. Spending it spends the power. | NEEDS: carried coin read. Fights Debtor's Blade and Gilded Edge over the same pile, and that argument is the whole build |
| Debtor's Blade | Legendary | You may buy with no coin at all, taking the price as debt. While in debt you take +20% damage. | NEEDS: negative balance and debt state. Buy the armour before you can afford it and survive long enough to pay; Adamant covers the window |
| Contraband Run | Legendary | Carrying contraband grants +30% rarity find, and ambushes on the road are twice as likely. | NEEDS: contraband flag and encounter weighting. Fence's Welcome is where you cash it in; heat becomes a farming stat |
| Guild Tithe | Epic | A tenth of every sale goes to a guild ledger. Each 10,000 coin banked has the guild send you a Legendary. | NEEDS: persistent guild balance and delivery. The long sink for a trader; Sealed Purse's tripled payouts fill it three times as fast |
| Patron's Favour | Epic | Buying raises vendor reputation twice as fast, and a vendor at full reputation restocks the moment you leave the settlement. | NEEDS: reputation and restock hooks. Turns one town into a farm, and Far Market is what you do with the stock |
| Gilded Edge | Legendary | Each hit spends 5 coin and deals +15%. At zero coin the bonus stops. | NEEDS: coin as a combat cost. Coinsight and Sealed Purse are the ammunition supply — the only talent in the game that can run dry mid-fight |
| Far Market | Epic | Goods sell for 50% more in a settlement more than a kilometre from where you gathered them. | NEEDS: origin tagging on goods. Makes fast travel a trade route; Farthest Camp already sends you that far out |
| The King's Coin | Mythic | A quarter of every coin you spend finds its way back to you ten minutes later. | NEEDS: delayed refund on spend. Makes Debtor's Blade and Gilded Edge sustainable and Patron's Favour nearly free — the economy capstone |

## Survival and the long expedition

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Hollow Belly | Epic | While hungry you deal +25% damage and recover no health from any source. Eating ends both at once. | NEEDS: hunger state gate. Starve on purpose and bring Death's Door; every sustain talent you own goes dead while it runs |
| Ashes of the Camp | Epic | Leaving a campfire you lit carries its warmth for 10 minutes — you keep the fire's buff wherever you walk. | NEEDS: portable campfire buff. Slow Simmer and Burnt Offering start at the same fire; makes a frozen region crossable |
| Red Draught | Rare | Each kill restores 5% of your thirst. | NEEDS: kill event writing to a survival stat. Combat pays for the expedition, which is exactly what Farthest Camp needs when there is no river |
| Coldforged | Legendary | While your body is in the freezing band, every hit applies 40 Freeze buildup and your stamina drains 50% faster. | NEEDS: body temperature gate. Underdress deliberately to feed a Shatterpoint build; Winter's Due and falling snow do the rest |
| Sun-Cured | Epic | In heat, food in your pack cures instead of spoiling, and cured food holds its buff for a full day. | NEEDS: spoilage system. The desert answer to Cook's Instinct — cook once in the heat and carry the week |
| Sleepless Vigil | Legendary | You never need to sleep. Your maximum health falls 2% for each day awake, to −40%, and one full night clears it. | NEEDS: sleep debt tracking. The expedition enabler, and Grim Resolve and Cornered Beast get stronger the longer you stay out |
| Dreamfed | Epic | Sleeping a full night grants Rested: your next 20 gathering actions yield double. | NEEDS: sleep completion event and charge counter. Makes a bed the start of a mining run; Deepest Seam spends all 20 charges on one seam |
| Beast of Burden | Epic | You can no longer be encumbered. Instead every 10 units of weight costs you 1% sprint speed. | NEEDS: encumbrance curve override. Retires Packmule and rescues Ironblood — carry the mountain and walk slowly |
| Farthest Camp | Legendary | Each kilometre from the nearest settlement grants +5% rarity find and +5% damage taken, both to +50%. | NEEDS: distance-to-settlement read. The expedition greed talent; Sealed Purse makes the walk home matter twice over |
| The Cold Hearth | Mythic | You never eat, drink or sleep again. Your maximum health, stamina and shield are each a quarter lower. | NEEDS: survival opt-out. The survival capstone — it deletes the chore layer and charges a permanent tax for the privilege |

## Farming and husbandry

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Furrow and Bone | Epic | A crop planted where something died matures twice as fast. | NEEDS: death location memory on soil. Clear the field, then sow it; Wildcrop's volunteers land on the same ground |
| Fallow Bargain | Epic | A field left unplanted for a full day yields triple on its next crop. | NEEDS: field rest timer. Rewards a farmer who leaves — Farthest Camp and Sleepless Vigil are what you do while it rests |
| Seedbearer | Epic | Every crop returns two of its own seeds and one seed of a random other crop. | NEEDS: seed yield table. The generalist's engine; Green Thumb and Wildcrop turn the spare seeds into a spreading garden |
| Culling Herd | Rare | Livestock slaughtered at full growth yields double. Anything killed early yields nothing at all. | NEEDS: growth stage on livestock. Discipline as a stat, and Shepherd's Mark is how you get them to full growth faster |
| Bloodline | Legendary | Two animals you bred produce offspring whose best trait exceeds both parents by 10%. | NEEDS: breeding with inherited traits. A ladder with no ceiling — the husbandry answer to Warlord's Tally |
| Shepherd's Mark | Legendary | Your livestock follow you and never fight. Each predator killed within 20m of them advances every animal one growth stage. | NEEDS: livestock following and growth hook. Combat is now feed; take the herd on patrol and come home with a harvest |
| Scarecrow's Watch | Epic | Crops within 15m of a structure you built deal 100 poison damage to anything that walks through them. | NEEDS: crops as damage volumes. Foundation Stone and Hearthbound already want a compound; this gives the compound teeth |
| Muck and Mire | Epic | Ten hides worked into a field raise every crop in it one quality tier for one growth cycle. | NEEDS: fertiliser consuming hunting goods. Hunting feeds farming, and Beastbane Trophy's spare hides finally have a buyer |
| Winter Store | Epic | In winter every crop yields as though it were its own season, and each harvest costs 10% of your food stores. | NEEDS: seasonal yield override with a consumption cost. Iron Stomach and Sun-Cured keep the larder deep enough to pay it |
| The Green Year | Mythic | Every season is the right season. Every crop, fish and beast behaves as though it were at its own peak. | NEEDS: per-track season override. The calendar capstone; Long Winter and Harvest Reaper stop being a schedule and become a choice |

## Proficiency and progression

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Even Hand | Epic | All proficiency gains rise 50%, and your highest track gains nothing until it is no longer the highest. | NEEDS: rank comparison across tracks. The generalist's engine and the exact opposite of Sworn to One — no weapon can carry both |
| Sworn to One | Legendary | The single track this weapon is sworn to gains at triple rate. Every other track gains nothing at all. | Pure data. The specialist's oath; Deepest Seam and Deep Line exist for the player who accepts it |
| Toll of Mastery | Legendary | Passing a milestone in any track immediately grants half a level in every other track. | NEEDS: milestone event broadcast. Turns one deep track into a lever on all twelve, and Even Hand spreads what it pays out |
| Sweat Equity | Epic | Proficiency gained while over-encumbered is doubled. | NEEDS: encumbrance gate on XP. Beast of Burden removes the penalty but not the weight, so together they are free XP at the price of speed |
| Veteran's Trade | Legendary | Your Combat proficiency level is added to whichever track you used last. | NEEDS: cross-track level read. The bridge talent — a fighter arrives at a brand new profession already competent |
| Beginner's Grace | Epic | Tracks below level 10 gain at five times the rate. Tracks above level 50 gain at half. | NEEDS: per-track level gate. Rewards picking something up for the first time; the antidote to a maxed character with nothing left to do |
| Toil's Reward | Epic | Each gathering action grants +5 Power for 30s, stacking to 10. Taking any damage clears every stack. | NEEDS: gather event. Gathering is now the buff you fight with, and the fight ends it — so you gather first and swing once |
| Bone Memory | Rare | Death costs you no proficiency XP. Instead your highest track is frozen for 10 minutes. | NEEDS: death penalty override. Makes a lethal region survivable for a gatherer; Even Hand wanted that track quiet anyway |
| Scars Teach | Epic | A kill made below 50% health raises Mining, Woodcutting, Harvesting and Farming gains by 40% for 60s, stacking to three. | Pure data. Brinkmanship pays the farmer — Cornered Beast and Red Mist already want you at exactly that health |
| The Guildmaster's Seal | Mythic | Every milestone reward you have ever passed is active at once, instead of only the newest. | NEEDS: cumulative milestone rewards. The progression capstone; Toll of Mastery and Master of Trades feed it milestones from tracks you barely touched |

---

# Domain VII - Spectacle, curses and capstones

## Summons and companions

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Second Blade | Legendary | Every 20s your weapon tears free and fights alone for 12s, striking every 1.5s for 50% of your weapon damage. You are unarmed until it returns. | NEEDS: detached weapon pet. Bare-Knuckle turns the unarmed window from a dead 12s into the strongest part of the rotation; Elder Grudge and Threefold Sigil both multiply the blade |
| The Whetstone Choir | Epic | Every 10th kill leaves a blade orbiting you. Each orbiting blade strikes one enemy within 5m every 2s for 40% weapon damage. Maximum 4. You lose one blade every time you are wounded. | NEEDS: orbiting pet. Wants Culling Tide or Whirl to reach four blades in one pack, and dodge or shield talents to keep them — it is deliberately hostile to Retaliation Tank builds that want to be hit |
| Houndmaster's Bargain | Legendary | A wolfhound fights beside you at all times with 40% of your max health and 60% of your damage. It cannot be healed. When it dies it stays dead for 5 minutes and you lose 20% attack speed until it returns. | NEEDS: persistent pet with a death timer. The only permanent body in the pool, so Elder Grudge stacks on it forever; Enfeeble and Weakening Presence are how you keep it alive past the first elite |
| Elder Grudge | Legendary | Every summon you control gains +10% damage and +10% health for each 10s it survives, with no cap. | NEEDS: minion system. The multiplier for every other summon talent — worthless with Bound Spirit's short leases, enormous with Houndmaster's Bargain or The Dead King's Levy, and it turns Hollow King's brief risen dead into a reason to fight slowly |
| Locust Shroud | Legendary | A swarm surrounds you, dealing 12 damage per second to everything within 4m. Each enemy that dies inside the swarm permanently adds +2 damage per second, to +40. The bonus is lost when you die. | NEEDS: persistent damage aura. Wants Cinderlung's stand-in-the-pack positioning and Vortex-affix elites that drag the pack onto you; Adamant or Grim Resolve are what let you hold the middle long enough to reach +40 |
| Stag of the Deep Wood | Epic | Sprint unbroken for 4s and a white stag runs at your side; your next strike gores for 300 extra damage and knocks the target down for 2s. | NEEDS: escort pet. Runner's Debt, Windfoot and Quickstep make the 4s trivial to maintain between packs, so every engagement opens with a knockdown for Stunbreaker or Shatterpoint to convert |
| Empty Harness | Legendary | Every 90s your armour steps out of you and fights for 15s with your full health and 25% of your damage. While it fights you take +30% damage. | NEEDS: player-clone pet. The clone taunts, so it is real defence disguised as offence — pair with Thin Places or Death's Door to survive the +30% window, and with Ghostwalk to reposition behind the thing your armour is holding |
| Feeding Ghoul | Legendary | A ghoul follows you and eats corpses. Each corpse heals you 40 and makes the ghoul 5% stronger. At 20 corpses it turns on you; killing it empties its count and it returns tame. | NEEDS: pet with a hostility flip and corpse consumption. Charnel Crown fights it for corpses, which is a genuine choice; Culling Tide feeds it to 20 in a single pack, so the talent is a timer you set yourself |
| Second Sheath | Epic | The last weapon you unequipped fights beside you, attacking every 2s for 40% of its own damage. Swapping weapons swaps which one fights. | NEEDS: pet driven by an inventory item. Turns a second loadout into a permanent companion — a seasonal weapon like Winter's Due keeps working out of season from the sheath, and Weaponmaster makes both count as every family |
| Tithe of Bone | Legendary | Any single blow that costs you 20% or more of your max health raises a thrall from the spilled blood with that much health, dealing 50% of your damage until killed. Maximum 4. | NEEDS: minion system. Being hit hard becomes an army, so it is the summon talent for Brinkmanship — Cornered Beast and Grim Resolve want the same big hits, and Bonebreak Rite pays you again when the thralls die |
| Turncoat's Brand | Legendary | Striking an enemy below 20% health turns it to your side for 12s instead of wounding it. When the charm ends it dies and explodes for 400 damage in 6m. | NEEDS: charm. It steals the pack's biggest survivor and hands you a walking bomb; Culling Tide and Cull both fight it for the same targets, so you run one or the other, never both |
| Bonebreak Rite | Epic | Whenever a summon of yours dies, every cooldown drops by 6s and you heal 15% of your max health. | NEEDS: minion death event. Makes short-lived summons a resource rather than a loss — Bound Spirit, Wolfcall and Tithe of Bone become cooldown batteries, and it is the reason to run a summon build with no Elder Grudge |
| Shieldwall of the Dead | Epic | Dropping below 40% health raises the three enemies you killed most recently as shades for 8s; they taunt everything within 10m and cannot be killed. 60s cooldown. | NEEDS: minion system with taunt. The escape that a Red Mist or Martyr's Crown build cannot buy any other way, and it wants you to have killed something recently, which pushes you to open on trash rather than the elite |
| Dead Man's Squire | Rare | Dropping below 50% health calls a spectral squire who reaches you in 2s and grants 200 shield. 45s cooldown. | NEEDS: escort pet. The cheapest insurance in the pool and the reason Bloodprice and Cornered Beast are playable early; Aegis doubles the shield's life and Ironhusk Reprisal detonates it when it breaks |

## Curses and doom

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Seven Nails | Epic | Each strike drives a nail into the target. The seventh nail deals 700 damage and the count resets. Nails fade after 10s without a hit. | Attack speed is the whole build — Tempo Sigil, Momentum and Duel Wielder all shorten the count. It punishes target-swapping exactly as hard as Drumbeat does, so the two want the same duelling discipline |
| Whispering Rot | Legendary | A cursed enemy curses anything that comes within 4m of it, once every 2s. The curse cannot be removed while any cursed enemy lives. | The applier every other curse talent wants — one curse seeds a whole pack, which is what makes Anathema, Kinsbane and Sympathy pay. Vortex-affix elites that gather the pack for you are a jackpot |
| Widow's Tithe | Epic | A cursed enemy that dies heals you for 15% of its maximum health. | Sustain that scales with enemy size instead of your damage, so it is the only healing that keeps up in Champion and Boss regions; feed it with Whispering Rot and it outheals Bloodprice on its own |
| Sin Eater | Legendary | Striking a cursed enemy sets all six of its resistances to zero for 6s, and you gain those resistances for the same 6s. | The answer to Boss FreezeResistance that Frostbitten Oath only half-solves, and the resistances you steal are the ones the boss is about to use on you. Deepfreeze and Ashmaker land at full value in the window |
| The Long Sentence | Legendary | Damage you deal to a cursed enemy is not applied. It is stored, and lands all at once at 130% when the curse ends after 5s. | A pure detonator chassis — Stillblade Covenant, Rupture and Shatter all pour into the same delayed payload. The risk is real: an enemy that dies to someone else, or is healed, or walks away, wastes the whole store |
| Bitter Vow | Epic | Cursed enemies cannot be healed, and their health regeneration runs backwards — they lose what they would have gained. | The dedicated counter to regenerating elites and healer packs; it is worth more the longer a fight runs, which makes it the natural partner for Gathering Storm and Doomtouch on boss loadouts |
| Kinsbane | Epic | When a cursed enemy dies, every enemy of the same kind within 8m takes damage equal to 25% of the dead one's maximum health. | Punishes the game's own pack composition — wolf packs and bandit camps delete themselves. Whispering Rot spreads the curse across the whole kind first; useless against mixed packs, which is the honest cost |
| Palsy | Epic | Cursed enemies attack 35% slower, and any attack of theirs that misses you staggers them for 1.5s. | Turns dodging into crowd control, so it is the curse for Evasive and Ghostwalk builds; Riposte and Deflection convert every stagger into a free critical, and it makes Locust Shroud's stand-still positioning survivable |
| Gilded Hex | Rare | A cursed enemy that dies drops coin equal to 10% of the damage you dealt to it. | The greed curse — Coinsight and Hollow Crown compound it, and unlike rarity find it scales with how hard you hit rather than how many you kill, so it rewards Executioner's Weight over Culling Tide |
| Appointed Hour | Legendary | Mark one enemy: in 20s it dies, whatever its health. Until then it deals double damage and cannot be stunned, frozen or slowed. Only one at a time. 60s cooldown. | NEEDS: a scheduled kill that ignores health. The boss-phase answer and the boss-phase risk in one line — Adamant or Grim Resolve are how you survive the 20s, and any control build has to sit the whole timer out |
| Sympathy | Epic | Statuses you apply to a cursed enemy are also applied to the nearest other enemy at half buildup. | The cheapest way to get a second target to reaction threshold, so it feeds Shatter, Rupture and Blood Boil without a second applier; stack it with Metronome or Sixfold Curse and the pack arrives pre-loaded |
| Slanderous Brand | Legendary | A cursed enemy's attacks damage its own allies at full value, including its area attacks. | Best in exactly the fights that are worst — dense packs with a heavy hitter in them. Terror works against it by scattering the pack, so pick one; Whispering Rot's spread means the whole group fights itself |
| Bearer's Hex | Epic | You are permanently cursed and take +20% damage. Every enemy that wounds you catches the curse. | Being hit is the applier, which makes it the only curse talent a tank can run — Ironhide, Thornbound Ward and Vengeance Ledger already want the same incoming hits, and it hands a whole pack to Hex of Frailty for free |

## Transformation and states

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Skinchanger's Pelt | Legendary | Eight kills in 20s put you in a beast's shape for 15s: +60% attack speed, no weapon abilities, and no healing of any kind. | NEEDS: a form that suspends abilities and healing. The pure applier window — every Apply-on-hit prefix fires at 1.6x the rate, so Metronome, Sixfold Curse and Contaminant all pay double; Bloodfast is the only sustain that works inside it |
| Cairnhide | Epic | Stand still for 3s and you turn to stone: you take no damage and cannot move or attack. Moving again shatters the stone for 500 damage in 8m. | An offensive cooldown you pay for with tempo. Deep Roots and Turtle already reward standing still, so the three stack into a genuinely immobile build; Anvilfall's slow swings lose nothing to the wait |
| The Two Masks | Legendary | You are always in one of two stances and each kill flips it. Ox: +40% damage, -40% movement speed. Crane: +40% movement speed, -40% damage. You cannot choose. | NEEDS: an involuntary stance flip on kill. The build is about kill order, not gear — you plan which enemy dies last so you end the fight in the stance you need. Culling Tide flips it constantly; Executioner's Weight lets you sit in Ox for a whole boss |
| Kindling Flesh | Legendary | Every 3s in combat you gain +8% damage and lose 2% of your maximum health. Both stack without limit and both reset when combat ends. | The purest "how long dare you" in the pool. Bloodlust and Sanguine Rite are what buy extra minutes; Death's Door and Unbreakable are what stop the last stack from killing you. Bloodprice charges the same currency twice, so pick one |
| The Red Hour | Legendary | Taking 40% of your maximum health in damage within 5s sends you into a rage for 12s: abilities cost no stamina, +30% damage, and you cannot be healed. | Being nearly killed is the trigger, so it pairs with Blood Debt, which spreads the burst out — take that pairing and the rage almost never fires, which is the decision. Overclock and Ceaseless Rotation turn the free stamina into constant casts |
| Thin Places | Legendary | Dropping below 25% health makes you incorporeal for 4s: you pass through everything and take no damage, and you deal none. 60s cooldown. | The clean escape for every Brinkmanship talent that has no exit — Red Mist, Martyr's Crown and Kindling Flesh all live or die on it. It walks you out of a Vortex pull and through a boss's wind-up rather than around it |
| Mimic's Mask | Legendary | Killing an Elite or better lets you wear its shape for 30s, gaining one of its affixes — Molten, Frozen, Shielded or Vortex — at full enemy strength. | NEEDS: granting monster affixes to the player. Vortex on a player is a pack-gathering tool that makes Locust Shroud, Whirl and Reaping Arc absurd; the affix you get is the pack's own, so danger and reward rise together |
| Hourglass Vessel | Epic | Entering combat starts a 20s glass. While it runs you deal +35%. When it empties you deal -20% until the fight ends. | Every burst talent in the game gets a deadline — Opening Gambit, Envious Edge and Stillblade Covenant all want the same first 20s. It is the anti-Gathering Storm, and running both leaves you flat, which is the point |
| Titan's Draught | Epic | Every 10th kill grows you one size: +15% reach and +10% damage, -5% dodge chance. Five sizes maximum, lost when you leave combat. | NEEDS: player scaling. Reach is the real prize — at five sizes a Hafted Reach polearm or Greatweapon Doctrine cleave covers a whole pack. The dodge loss pushes you off Ghostwalk and onto Adamant or Bulwark's Grudge |
| Oathbound Guard | Epic | Blocking for 2s locks you into a guard: you cannot be moved or staggered and reflect 50% of damage taken, but you cannot attack. Releasing has a 6s cooldown. | NEEDS: a locked stance you cannot leave at will. Mirror Skin, Ward of Thorns and Shieldbearer all multiply the reflect, and the lock is what makes it a decision — you commit to a boss's whole attack chain before you know how long it is |
| Bloodfast | Epic | After 30s without receiving any healing you gain +50% critical hit chance. Any healing at all ends the fast and stuns you for 1s. | Actively fights Leech Fang, Bloodlust and Vampiric — the build is about what you take OFF. Perfect Strike, Ruin and Unlucky all convert the crit chance, and Grim Resolve replaces the sustain you gave up |
| Coalborn | Legendary | Applying Burn 20 times ignites you for 15s: everything within 5m takes 40 burn damage per second, you cannot be burned, and you lose 4% of your maximum health per second. | The self-immolator's endgame — Sunwrought and Ashmaker reach 20 applications in one pack, Wildfire carries the ignition outward, and only Undying Rot or Widow's Tithe can pay the 4% per second back |
| Deadman's Pallor | Rare | While at full health you look like a corpse. Enemies further than 10m away do not notice you. | NEEDS: an aggro suppression state. Opening talents get their opener back — Envious Edge, Opening Gambit and Assassin's Arithmetic all need the first strike, and this hands you the choice of which enemy in the camp it lands on |

## Time, fate and luck

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Second Yesterday | Legendary | Your position and health from 5s ago are remembered. A blow that would kill you instead returns you to both. Once per 45s. | NEEDS: rewind of position and health. Insurance that also undoes the mistake — unlike Death's Door it puts you back out of the fire, so Red Mist, Kindling Flesh and Bloodprice can commit further than any other safety net allows |
| Thunder After Lightning | Epic | 30% of the damage you deal is held back and lands 3s later at 150%. Damage held on an enemy that dies first is lost. | Turns overkill into a real mistake and rewards choosing a target that will survive three seconds — brilliant on bosses, actively bad with Cull and Culling Tide. The Long Sentence stacks the same delay for a genuinely absurd single payload |
| The Repeating Hour | Legendary | Every 12s the last 3 seconds of your attacks happen again in front of you at 40% damage, in the same order. | NEEDS: action recording and replay. It repeats status applications too, so a 3s burst from Metronome or Triplet arrives twice; Echo doubles casts and this doubles swings, and together an ability build fires four times for one input |
| Loaded Dice | Legendary | Any chance you roll below 10% is treated as 10%. Any chance above 90% is treated as certain. | The floor and the ceiling on every proc you own. It rescues rare, huge triggers like Long Count and Skullcracker from never firing, and it makes any applier past 90% permanent — the cheapest way to reach Deepfreeze-grade reliability |
| The Wager | Legendary | Every strike flips a coin. Heads deals double damage. Tails deals none at all. | The variance talent — average damage is unchanged, so it is only worth taking with something that reads the outcome. Loaded Dice does nothing for it, Frenzy and Butcher's Rhythm correct for the misses, and Seven Nails counts tails as a nail anyway |
| Reliquary of Hours | Epic | Each second out of combat stores an hour-mark, to 60. Your first strike of a fight spends every mark for +2% damage each. | Rewards exploration and punishes chain-pulling, which is the opposite of every farm talent. Stillblade Covenant, Opening Gambit and Envious Edge all land on the same swing, and Hourglass Vessel makes the whole fight front-loaded |
| Threadcutter | Legendary | The first blow from any given enemy that would kill you misses entirely. Each enemy gets one pardon per fight. | NEEDS: forced miss keyed to attacker identity. Scales inversely with pack size, so it is a boss talent that trash makes worse — the exact opposite of Second Wind. Bosses with one big attack pattern effectively lose their opener |
| The Held Breath | Legendary | A critical hit slows everything within 8m to 40% speed for 2s. 15s cooldown. | NEEDS: localised time dilation. Two seconds of free positioning every fifteen — Phase Debt and Flicker put you behind the target inside it, and any guaranteed-crit source like Eclipse Tithe or Opening Gambit decides when the window opens |
| Debt of Hours | Epic | Your first three ability casts each fight have no cooldown. Every cooldown is then doubled for the rest of that fight. | The clearest front-load in the pool. It makes short fights free and long fights miserable, so it wants Culling Tide, Cull and a fast weapon; running it with Gathering Storm or Bitter Vow is a contradiction you can feel |
| Bones and Knuckles | Epic | Each kill rolls a die. On a one the kill drops nothing. On a six it drops twice. | Honest variance on the loot axis, which nothing else in the pool touches. Loaded Dice removes the one and guarantees the six, and that pairing is the single best farming combination in the game — two talents, one weapon |
| Stormvessel | Legendary | Damage you take is stored, up to 2000. Your next critical hit deals the whole store to the target and empties it. | Being hit becomes a magazine. Thornbound Ward, Vengeance Ledger and Grim Resolve already want the same punishment, and a guaranteed-crit source decides when it discharges — hold the store through a boss's whole rotation, then spend it |
| Weighted Dice | Epic | Every chance-based talent you own raises its own chance by 5% each time it fails, and returns to its printed chance when it succeeds. | The pity timer for the whole build, so it is worth the most on the rarest triggers — Long Count, Skullcracker and Wildlash go from lottery to schedule. It is the honest alternative to Loaded Dice: slower, but it never leaves anything dead |
| Beggar's Luck | Rare | While you have no shield and no active buff of any kind, +25% critical hit chance. | NEEDS: a check for having zero buffs. Actively fights every stacking talent in the game, which makes it the crit floor for a stripped-down build — Bloodfast, Unbroken Vow and Grave Tithe all give something up already, and this pays them for it |

## Death and the afterlife

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| Borrowed Time | Legendary | A killing blow leaves you at 1 health and fighting for 6s. Kill anything in that window and you live at 30% health. Kill nothing and you die. | NEEDS: cheat death with a conditional resolution. The best gamble in the pool and the reason to carry an execute — Cull, Executioner and Vulture's Patience turn a coin flip into a near-certainty, which is the whole build |
| Testament | Legendary | When you die your weapon stands where you fell and fights on for 20s at 100% of your damage. | NEEDS: a pet that outlives its owner. Death stops being a full stop — Elder Grudge keeps the blade growing, Threefold Sigil raises three of them, and in co-op your corpse is still holding the line while a partner works |
| Widow's Portion | Epic | Every enemy you damaged in the 10s before you died keeps losing 5% of its maximum health per second for 10s afterwards. | NEEDS: damage over time that survives the owner. Rewards spreading damage wide before you go down, so Whirl, Cleave Wide and Reaping Arc are what load it; the percentage means it kills the elite that killed you |
| Last Rites | Epic | Where you die, the ground is consecrated for 30s: it heals 30 health per second and no enemy will step onto it. | NEEDS: a persistent zone placed on death. Solo it is a guaranteed safe landing to return to; in co-op it is a field hospital that costs your partner nothing. Petrichor and Carrion Feast stack their regeneration on top of it |
| Gravedigger's Swing | Legendary | A heavy attack made within 3m of a corpse hurls it instead: 250 damage in a 4m circle where it lands, and the corpse is spent. | NEEDS: corpses as physical objects. Corpses become ammunition, which puts it in direct competition with Feeding Ghoul and Charnel Crown for the same resource; Corpse Bloom detonates whatever you throw when it lands |
| Deathknell | Epic | Any enemy that dies within 6m of you takes 1s off every cooldown, whoever or whatever killed it. | Counts kills you did not make — a pet's, a trap's, a fall, an ally's — so it is the uptime talent for summon builds specifically. The Dead King's Levy and Locust Shroud generate deaths you never swing at, and Reaper's Momentum stacks on top |
| Vendetta | Epic | Whatever killed you last takes +100% damage from you and cannot be healed until you kill it. | NEEDS: memory of the killing enemy across a death. The revenge talent, and it is strongest exactly where you are weakest — the elite that wiped you is now the easiest thing in the region. Bitter Vow makes the no-healing clause permanent |
| Soulcount | Legendary | Every enemy that dies within 10m leaves a soul that drifts to you over 2s. Each soul grants +1 Power for 30s, with no stack limit. | The delay is the design — souls from a kill you walked away from are wasted, so it forces you to fight in the middle of the pack rather than at its edge. Locust Shroud and Cinderlung want the same position, and Ascendant doubles every fifth soul |
| Undertaker's Fee | Epic | When you die you rise again where you fell at full health after 10s. It costs 20% of the proficiency XP you earned this session. | NEEDS: control of the respawn. Makes death a bill instead of a run reset, which is what lets Kindling Flesh, Martyr's Crown and Warlord's Tally be played honestly; Scholar's Edge and Nightworker earn the fee back between attempts |
| Ash and Nothing | Epic | Enemies you kill leave no corpse and cannot be raised by anything. Each denied corpse heals you 20. | The dedicated counter to enemy necromancers and to any pack that resurrects, and it deliberately shuts off your own Feeding Ghoul, Charnel Crown and Gravedigger's Swing — you are choosing denial over harvest |
| The Hungry Ground | Legendary | Each enemy that dies within 6m leaves the ground hungry for 20s: enemies standing there take 40 damage per second and you regenerate 10 health per second. | The battlefield gets better the longer you hold it, which is the one thing kiting cannot do. Deep Roots, Turtle and Cairnhide all want you rooted; Terror is a trap, since fleeing enemies leave the ground you built |
| Reading the Bones | Rare | Each time you die, your rarity find is raised by 20% for the next five minutes. | The consolation prize, and the only talent that makes a wipe worth something. Hollow Crown and Prospector's Curse both raise the odds of dying and the value of dying, which is a farming loop nobody expects to work |

## Mythic capstones

| Talent | Rarity | Effect | Synergy |
|---|---|---|---|
| The Ninth Life | Mythic | You have nine lives. Dying spends one and returns you to full health where you fell. One life returns per hour of play. Spend all nine and the weapon is destroyed. | NEEDS: cheat death plus permanent item destruction. The only talent in the game you can lose forever, which makes every reckless build — Martyr's Crown, Kindling Flesh, Red Mist — a countdown you can watch. Undertaker's Fee is the cheap version; this is the one you tell people about |
| The Unbound Hour | Mythic | Your abilities have no cooldown. Each cast costs 10% of your current health instead. | The cooldown rule simply stops existing, and health becomes your only resource. Bloodlust, Sanguine Rite and Widow's Tithe are mandatory, not optional; Scholar's Blade and Attunement finally have somewhere to put their ability damage, and it makes Debt of Hours worthless overnight |
| Threefold Sigil | Mythic | Every summon, orbiting blade, chain, wisp and thrown weapon you produce exists three times over, each at 40% strength. | NEEDS: multiplying spawned entities. The one that makes players build around a single word. Three Second Blades, three Testaments, three of Hollow King's risen dead — and 120% of the original on the chains, so Stormtongue and Emberchain are quietly the best hosts |
| The Long Grudge | Mythic | You cannot die while any enemy that has damaged you still lives. Lethal blows leave you at 1 health and record the damage. When the last of them dies, all of it lands at once. | NEEDS: deferred lethal damage with an enemy-list condition. Immortality with a bill at the end — the fight becomes a race to kill everyone who touched you before the ledger closes. Cull, Reaping Arc and Culling Tide are how you close it; anything that lets an enemy flee kills you |
| The Sealed Mouth | Mythic | Statuses you apply never decay and never expire. You may only have one status type in the world at a time — applying another wipes every instance of the old one. | Solves the 6-per-second buildup decay permanently and then takes away every reaction that needs two statuses. Rupture, Shatter, Blood Boil and Compounding all die; Deepfreeze, Ashmaker and Plaguebearer become absolute. It is a build commandment, not a bonus |
| Hour of Iron | Mythic | Once per fight, the moment you would drop below 20% health, time stops for 4s for everything except you. | NEEDS: a global time stop. Four seconds of a completely static world — you reposition, land a full Stillblade Covenant charge, discharge Stormglass, and let go. It is the only talent that turns a near-death into the best window of the fight |
| Rout | Mythic | Killing an enemy makes every enemy of the same kind within 30m drop its loot on the spot and flee the region permanently. | NEEDS: permanent flee behaviour and loot on flee. It ends encounters instead of winning them, so you get the drops and none of the kills — which turns off Blood Rhythm, Soulcount, Deathknell and every kill-fed ramp you own. Pure greed, and it clears a camp in one swing |
| The Dead King's Levy | Mythic | Every enemy you kill rises and follows you until it dies, with no limit and no timer. You deal 5% less damage for each one still standing. | NEEDS: an uncapped persistent minion roster. The army pays for itself in exactly the wrong currency — at twenty thralls you deal nothing and they deal everything, so Elder Grudge, Bonebreak Rite and Deathknell become the real build. Ash and Nothing switches it off entirely |
| Wearing the Wolf | Mythic | Below 25% health you become the beast for the rest of the fight: triple attack speed, no abilities, no healing. You cannot leave combat until everything within 30m is dead or you are. | NEEDS: a form with a forced combat lock. Skinchanger's Pelt with the exit removed. Every applier fires three times as often, so Sixfold Curse and Metronome cover a pack in seconds; Thin Places and Second Yesterday are useless inside it, so the insurance has to be armour |
| The Mirror Hour | Mythic | Every 60s, everything you did in the previous 10 seconds happens again exactly — your attacks, your casts, your movement, and the damage you took. | NEEDS: full action replay including damage received. Free damage that also replays your worst mistake, so it rewards a clean minute rather than a strong one. Adamant caps what the replay can do to you; the Hungry Ground and Corpse Bloom get seeded twice from one set-up |
| The Weighted World | Mythic | Every chance you roll is decided by the last one: a failure guarantees the next success, a success guarantees the next failure. Nothing you own is random any more. | NEEDS: deterministic alternation across all proc rolls. Turns every percentage in your build into "every other trigger", which is a colossal buff to 20% talents and a gutting of 90% ones. It makes The Wager exactly half damage and makes Loaded Dice meaningless — read your sheet before you equip it |
| The Unspent Blow | Mythic | Damage beyond what was needed to kill an enemy is not wasted. It carries to the next enemy you strike within 10s, uncapped, and can carry again. | Overkill becomes a chain reaction, so the biggest single hit you own is the fuse: Stillblade Covenant, Long Count and The Wager's heads all pour into a pack. Culling Tide's instant executes carry nothing, which is the trap — you want overkill, not efficiency |
| Bearer of Storms | Mythic | The sky obeys the weapon: weather becomes whatever your talents want and stays there. Enemies in the region receive the same weather bonuses you do. | NEEDS: player-driven weather control. The Weather Nomad archetype stops being a schedule and becomes a choice — Sunwrought, Gloomtithe, Stormcaller's Toll and Snowbound all run permanently. Handing the enemy the same multiplier is what stops it being free, and rain's stun bonus cuts both ways |
| Anathema | Mythic | Everything hostile within 25m of you is permanently cursed. Cursed enemies take +25% damage from every source and deal +25% damage. Their deaths heal you 5% of your maximum health. | The curse capstone: no applier, no upkeep, no target selection — the whole field is already marked. It makes Hex of Frailty, Curse of Echoes, Kinsbane, Widow's Tithe and Slanderous Brand all fire at once, and the +25% they deal is what makes it a Mythic rather than a gift |
| Charnel Crown | Mythic | Corpses never disappear. Every corpse within 15m grants you +2% damage, with no cap. Leaving the area drops you to nothing. | NEEDS: permanent corpse persistence. The room you have been fighting in for ten minutes is the strongest place in the world, and stepping outside it makes you ordinary. It is the anti-mobility capstone — Deep Roots, Turtle and The Hungry Ground want the same ground, and Ash and Nothing is its exact negation |

---

# Counts

**763 distinct talents** across 7 domains and 71 sections.

| Domain | Talents |
|---|---|
| I — Core combat loops | 257 |
| II — Elements, chains and reactions | 87 |
| III — Weapons, tempo and stance | 87 |
| IV — Defence, survival and risk | 89 |
| V — Movement, the world and the hunt | 90 |
| VI — Greed, professions and survival | 90 |
| VII — Spectacle, curses and capstones | 80 |

A talent may appear twice on purpose: the Mythic capstones are listed in their own archetype and again in the capstone
section, and the 18 currently-built talents appear in both the implementation table and the catalogue. Names are
otherwise unique across the whole document.

Rarity runs roughly 8% Rare, 45% Epic, 35% Legendary, 12% Mythic.

# How the set holds together

None of this is a list of isolated effects. It is built as loops, and the loops are the design:

- **Appliers feed hunters.** A talent that applies a status is nearly worthless until something pays that status off.
  Hoarfrost Edge wants Shatterpoint. Serpent's Kiss wants Toxic Bloom. Half the value of Domain II is in the pairing,
  not the row.
- **Rhythm quietly raises everything.** Every-Nth talents are worth more on a fast weapon, so a single tempo talent
  changes the value of a hundred others. That is why Domain III's attack-economy cluster matters more than it looks.
- **Risk needs insurance.** Red Mist and Martyr's Crown are unplayable on their own. Death's Door, Unbreakable and
  Second Heart are what make them a build. Designed as pairs, deliberately.
- **Ramps pull damage builds toward defence.** Warlord's Tally and Gathering Storm only pay out if you survive, which
  is how a glass cannon ends up wanting armour.
- **Elements have different shapes, not different tags.** Fire spreads and grows. Frost locks down and detonates.
  Lightning jumps. Poison is patient. Bleed punishes movement. If two elemental talents differ only by which status
  they name, one of them is redundant.
- **Weather and season change the mechanic, not the number.** Rain extends chain range. Fog removes line-of-sight
  requirements. Overcast removes crit variance. Summer makes burn permanent. Winter trades regeneration for
  kill-healing.
- **Solo is never the weak option.** Lone Wolf and Pack Leader explicitly reward playing alone, and every
  co-op-flavoured talent — Transfusion, Crownfall, Hex of Frailty — does its full job with no allies present. It just
  does it to you. See [[Build Systems]].

# What the engine still needs

Roughly 40% of the catalogue is marked `NEEDS:` — authorable design waiting on an engine hook. Ranked by how many
talents each unlocks:

| Missing hook | Roughly unlocks | Notes |
|---|---|---|
| Non-combat events (gather node, craft, vendor, survival state) | ~85 | Domain VI is almost entirely blocked on this. Every current proc event is a combat event. |
| Awareness, facing and line-of-sight state | ~45 | Ambush, stealth, backstabs, the whole opener cluster. |
| Terrain, region and height queries | ~40 | "On high ground", "in water", "underground", "far from a road". |
| A minion / pet system | ~35 | Summons, companions, risen dead, swarms. |
| Nearby-enemy and nearby-ally counts | ~30 | Outnumbered, solo identity, crowd scaling. |
| Attack type (light / heavy / charged) and block hooks | ~28 | Stance, guard, riposte, wind-up. |
| Status-applied-to-self event | ~20 | Most of the control and defiance cluster. |
| Distance odometer, mounts, encumbrance | ~18 | The long-road cluster. |
| Cheat-death with conditional resolution | ~12 | Partly solved — `GAS.Event.Death.Pre` now fires before the death latch commits, so a rule bound to it that heals genuinely prevents the death. |
| Corpses as persistent objects | ~10 | Corpse explosion, harvesting, raising. |

The single highest-leverage item is **non-combat events**. It is the difference between a weapon that only matters in
a fight and a weapon that changes how you play the whole game.

# Cut list

The nine weather-plus-status talents currently in the project collapse into Domain V, which does the same job with
distinct mechanics per condition. Bloodwake Reaper is Emberwake. Winterkiller is Winter's Due. Skullcracker has no
rule behind it at all. Replace them; do not keep them.

