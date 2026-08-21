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
do. `DA_MonsterAffixPool_Default` now holds **17**: the four original ability-driven ones, plus the
thirteen effect-driven ones listed in the catalogue below.

The four originals:

- **Molten** — burns you for standing close. Aura applies `Status.Type.Burn`.
- **Frozen** — chills your approach. **Applies `Status.Type.Slow`, not Freeze** — it is a chill aura, and
  the name misleads. (A hard-CC variant is one constructor line away but was deliberately not taken: a
  real freeze aura is a permanent-freeze lock.)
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
Burn applicator you can Bleed into a Rupture. That cuts both ways.

**NEEDS REVIEW:** this used to end "which is what makes the `Unbreakable` [[Rune|rune]] worth a slot".
Unbreakable is one of the retired `GE_Perk_*` stat-boosters, not a rune — perks are not a system, see
[[Build Systems]] — and no current rune is known to reduce incoming status. What answers a status-applying
elite today is unverified.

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

There is a fourth axis on enemy ability systems that this note used to ignore: **`AI.Affiliation.*`**,
19 hierarchical tags (`Animal.Carnivore.Wolf`, `Monster.Undead.Skeleton`, `Human.Bandit`, and so on),
defined natively in `MythicTags_AI.cpp`. It is **read by nothing** — no loot rule, no affix gate, no
targeting rule uses it. There is no `AI.Family` tag root; anything referring to one is wrong.

Codex credit goes to whoever lands the killing blow, unlike XP and objective credit which are
shared by proximity. Studying a creature is earned.

---

## Performance note

Two affixes cost real frame time and should stay rare:

- **Status auras** pulse on a timer inside a radius: Molten every 1.5s at 350cm, Frozen every 2.0s at
  450cm. The wider one is the cheaper one only because it pulses less often.
- **Vortex** pulses every 2s in a 700cm radius and applies movement impulses, which replicate to
  every pulled client.

Keep Elite and above to a minority of spawns, and keep Champion genuinely rare. The default pool
already gates Vortex to Champion and to Moderate danger or worse. Do not relax either gate.

---

## Still to do

- **Five pawns, one body.** `Pawn_Dummy` plus `Pawn_Humanoid_{Superior,Elite,Champion,Boss}` cover the
  tier ladder, but they are all the same humanoid. The bestiary still needs actually different creatures.
- Poisoner, Summoner, Fast and Insidious from the drawing are not implemented.
- No boss encounters authored — the Boss-tier pawn exists, the fight around it does not.


---

## Full catalogue

Monster affixes are bought from a budget that widens with enemy tier and regional danger. Each should change how a fight is fought, not just how big the numbers are.

**36 designs. 23 need new code.** "Needs code" means a plain attribute modifier cannot express it — usually a trigger, a stacking counter, or a conditional.

> **The 13 "ready" rows are built and live.** Every one of them now exists as a
> `GE_MonsterAffix_*` asset and sits in `DA_MonsterAffixPool_Default` alongside the four originals —
> seventeen affixes in the shipping pool. This section used to read "13 *can be* authored"; that work is done.
>
> **The "Works with" column still names retired perks.** Ironhide, Bulwark, Executioner, Opportunist,
> Vampiric, Windrunner, Evasive, Duelist, Quickened, Attuned, Scholar, TreasureHunter, Warbringer,
> Unbreakable, Kindling and Frostbite are the old `GE_Perk_*` stat-boosters. Perks are not a system — see
> [[Build Systems]] — and stat-booster runes were cut on 2026-08-20. **NEEDS REVIEW:** which current
> [[Rune|rune]] fills each of those counterplay roles is not established. Read those cells as "a build that
> does X", not as an asset you can go and equip.

| Name                   | Effect                                                                                                                                                                               | Build                                                        | Works with                                                                                                                                             | Status     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| **Adamant Carapace**   | Cost 2 / Elite+ / Safe+ / Excl: Quicksilver, Juggernaut, Untouchable — Armor +250 (roughly -35% incoming direct damage in band), DodgeChance set to 0.00, FreezeResistance set to 0. | Pressures raw-DPS trade builds; rewards control/reaction bui | Its zeroed FreezeResistance and StunResistance make it the single best Shatter (Frozen+Stunned x2.00) target in the game — a Frostbite player freezes, | ready      |
| **Bulwarked**          | Cost 2 / Elite+ / Low+ / Excl: Shielded (existing) — MaxShield +350, ShieldRegenRate +40/sec, Armor +180. The shield fully restores in roughly nine seconds of unpressured time, so  | Pressures burst/cooldown-cycle builds; rewards sustained-pre | An uptime check rather than a damage check. Persistent Burn/Bleed/Poison ticks keep the ShieldRegenRate from ever getting a clean window, so a status  | ready      |
| **Deathwail**          | Cost 2 / Elite+ / Moderate+ / Excl: Juggernaut, Frenzied — MaxHealth x0.55, DamagePerHit x1.90, CriticalHitChance 0.45, CriticalHitDamage 2.50. Any two connecting hits are lethal t | Pressures flat-mitigation tank builds (Ironhide, Bulwark); r | A pure race that rewards Executioner and Opportunist — its MaxHealth x0.55 puts it in execute range almost immediately. Block converts its crit spikes | ready      |
| **Emberborn**          | Cost 2 / Elite+ / Safe+ / Excl: Rimeborn, Blizzardheart — BurnResistance 1.00, FreezeResistance 0.00, BurnBuildup permanently suppressed. Completely immune to fire; wide open to ic | Pressures Kindling/burn builds; rewards Frostbite and physic | Pairs naturally with the existing Molten affix (shared fire fantasy, no exclusion needed) for a fire-elite that punishes fighting fire with fire. Its  | ready      |
| **Feverish**           | Cost 1 / Elite+ / Safe+ / Excl: Ravenous — HealthRegenRate +20/sec, BurnResistance set to 0.00, PoisonResistance set to 0.00. It out-regenerates chip damage but has no defence agai | Pressures burst-and-retreat hit-and-run builds; rewards DoT/ | A cost-1 tutorial in why DoTs exist. Burn and Poison land instantly at 0.00 resistance and tick through the regen; Toxic Bloom (Poisoned+Burning) both | ready      |
| **Gravebound**         | Cost 3 / Elite+ / Low+ / Excl: Ravenous — BleedResistance 1.00, PoisonResistance 1.00, MaxHealth x1.8, HealthRegenRate +15/sec, AttackSpeed x0.75, DodgeChance 0.00. Undead: it has  | Pressures Bleed and Poison builds (Venomancer, bleed-Daggers | A surgical build-punisher that still leaves two full lanes open. With Bleed and Poison dead, Rupture, Blood Boil, Brittle and Toxic Bloom are all offl | ready      |
| **Juggernaut**         | Cost 3 / Champion+ / Moderate+ / Excl: Quicksilver, Deathwail, Adamant Carapace — MaxHealth x2.2, AttackSpeed x0.65, StunResistance 1.00, FreezeResistance 1.00, SlowResistance 1.00 | Pressures control/Shatter builds; rewards sustained-DPS and  | The explicit answer to a party that has over-invested in CC. Because it cannot be Frozen or Slowed, Shatter, Brittle and Deep Freeze all go dead — the | ready      |
| **Quicksilver**        | Cost 2 / Elite+ / Low+ / Excl: Adamant Carapace, Juggernaut, Rootbound — AttackSpeed x1.60, BonusSprintSpeed +300, MaxHealth x0.70, SlowResistance set to 0.10. It closes distance f | Pressures slow big-hit builds (Hammer, Executioner); rewards | SlowResistance 0.10 means ApplySlowOnHitChance lands almost every swing, and Slowed feeding into Frozen triggers Deep Freeze — Slow becomes Frozen out | ready      |
| **Ravenous**           | Cost 2 / Elite+ / Low+ / Excl: Feverish — LifePerHit +60 and LifePerKill +200. Every landed blow on a player restores a meaningful chunk of its health; it wins any fight where you  | Pressures face-tank/trade builds; rewards evasion, Block and | The Block ability is the clean answer — a blocked hit is not a landed hit, so it heals nothing, which turns Block from a survival tool into a damage-r | ready      |
| **Rimeborn**           | Cost 2 / Elite+ / Low+ / Excl: Emberborn, Sunburnt — FreezeResistance 1.00, SlowResistance 1.00, BurnResistance 0.00. Immune to all cold and all slowing; wide open to fire.         | Pressures Frostbite/Shatter/control builds; rewards Kindling | The exact mirror of Emberborn. Shatter, Brittle and Deep Freeze are all offline, so the Bleed+Burn Rupture (x1.60) lane becomes the play, or Blood Boi | ready      |
| **Thickblood**         | Cost 3 / Elite+ / Moderate+ / Excl: Volatile Humors — BurnResistance, BleedResistance, PoisonResistance, SlowResistance and FreezeResistance all set to 0.50. Status buildup effecti | Pressures status/reaction builds; rewards raw Power and crit | The set's designated anti-reaction affix. Counterplay is real and readable: buildup decays at 6/sec, so the answer is application RATE, not applicatio | ready      |
| **Untouchable**        | Cost 2 / Elite+ / Moderate+ / Excl: Adamant Carapace — DodgeChance 0.45. Forty-five percent of direct hits whiff entirely. DoT ticks and reaction detonations are NOT dodgeable and  | Pressures slow high-per-hit builds; rewards fast multi-hit a | Because DoTs and reactions ignore dodge, the counterplay is to stop swinging for damage and start swinging for buildup — land enough on-hit procs to c | ready      |
| **Volatile Humors**    | Cost 2 / Elite+ / Low+ / Excl: Thickblood — all of BurnResistance, BleedResistance, PoisonResistance, SlowResistance, FreezeResistance set to 0.00, but IncomingDamageMultiplier x0. | Pressures raw-crit and Power builds; rewards reaction and co | The exact inverse of Thickblood, and the reason neither element is ever always right. Reaction multipliers are the intended damage source: Rupture x1. | ready      |
| **Aegis Bearer**       | Cost 3 / Champion+ / Moderate+ — grants every ally within 1500cm a 250-point Shield and Armor +100. The aura collapses for 6 seconds each time the bearer is Stunned or Frozen, and  | Pressures pure-damage builds; rewards control builds (Warbri | Makes ApplyStunOnHitChance and ApplyFreezeOnHitChance into party-wide utility rather than personal damage. Deep Freeze (Slowed+Frozen) is a reliable w | needs code |
| **Anchorbound**        | Cost 3 / Elite+ / Moderate+ / Excl: Splitter, Displacing, Vortex (existing) — visibly tethers to every non-affixed ally within 1200cm. While at least one tether is live it takes 60 | Pressures tunnel-vision single-target builds; rewards AoE, a | Rewards Cleave and Nova enormously — AoE both breaks tethers and kills the anchors at once. Blood Boil and Toxic Bloom, which spread status in a radiu | needs code |
| **Blizzardheart**      | Cost 3 / Champion+ / Moderate+ / Excl: Stormcaller, Sunburnt, Emberborn — forces local weather to Snow for the fight (freeze x1.15 and freeze additionally applies Slow, burn x0.85) | Pressures burn builds; rewards Frostbite, Deep Freeze and Sh | A wonderfully perverse affix: it hands the party a freeze x1.15 buff that works on everything in the fight EXCEPT itself, so a Frostbite player shreds | needs code |
| **Cinderhide**         | Cost 2 / Elite+ / Low+ / Excl: Emberborn — BurnResistance 0.80. Whenever a Burn status EXPIRES on it naturally (decays out without being consumed by a reaction) it heals 4% of MaxH | Pressures lazy DoT-stacking builds; rewards precise reaction | Turns Kindling from 'apply and forget' into 'apply and cash in'. Every Burn you land is a loaded gun you must fire — Rupture (Bleeding+Burning x1.60)  | needs code |
| **Consecrated Ground** | Cost 2 / Elite+ / Moderate+ / Excl: Nullifying Aura — leaves a visible 600cm scorched zone centred on itself in which player Healing is multiplied by 0.30 and LifePerHit and LifePe | Pressures lifesteal/sustain builds (Vampiric, LifePerHit); r | The 1-second lag is the whole design — a mobile player is never actually in the zone, which rewards Windrunner, BonusSprintSpeed and Evade for constan | needs code |
| **Contagion Host**     | Cost 2 / Elite+ / Moderate+ — applies +15 Poison buildup per second to every player within a visible 1200cm ring, and gains Armor +5% for each player currently Poisoned anywhere in | Pressures stack-up melee parties; rewards PoisonResistance b | The rare affix whose difficulty scales with party sloppiness rather than party size — a spread party barely feeds it, a clumped one doubles its Armor. | needs code |
| **Discordant**         | Cost 3 / Champion+ / High+ — the FIRST reaction detonated on it in any 12-second window is nullified: the statuses are still consumed but no bonus damage is dealt, and it gains Pow | Pressures pure-reaction builds; rewards two-status builds an | The most interesting counterplay in the set: bait the nullifier with a cheap throwaway reaction (a Toxic Bloom at x1.15 is the obvious sacrifice) and  | needs code |
| **Displacing**         | Cost 2 / Elite+ / Moderate+ / Excl: Vortex (existing), Rootbound, Anchorbound — every 6 seconds it blinks to a position behind the nearest player, with a 0.6-second telegraph at bo | Pressures turret/wind-up and Block-facing builds; rewards mo | Makes the Nova ability (centred on self, no facing requirement) and Evade into the reliable answers, and rewards Windrunner and BonusSprintSpeed for r | needs code |
| **Echoing**            | Cost 2 / Elite+ / Low+ — every attack it lands strikes twice: the echo hits 0.4 seconds later for 40% of the original damage, from the same direction, and cannot be blocked by the  | Pressures i-frame and shield-buffer builds; rewards flat-mit | A precision counter to the Evade/Block timing game — the echo lands after the i-frames expire, so a player must actually create space rather than fram | needs code |
| **Enraging**           | Cost 2 / Elite+ / Moderate+ / Excl: Rootbound — after 45 seconds of continuous combat, gains OutgoingDamageMultiplier x2.0, then a further x0.5 every 20 seconds thereafter. Resets  | Pressures turtle/attrition builds (Ironhide, Bulwark, Unbrea | A pacing valve, not a difficulty knob — it makes disengaging a legitimate strategy since the timer resets on a full reset, which rewards Windrunner an | needs code |
| **Frenzied**           | Cost 2 / Elite+ / Low+ / Excl: Deathwail — gains +12% AttackSpeed and +8% Power for each 10% of MaxHealth it is missing, to a maximum of +120% AttackSpeed and +80% Power at 1 healt | Pressures slow-grind and Executioner builds; rewards burst a | Inverts the usual execute fantasy — the last 20% is the dangerous part, not the free part. Rewards saving a hard CC for the end: a Shatter (x2.00) lan | needs code |
| **Hoarder**            | Cost 1 / Elite+ / Safe+ — IncomingDamageMultiplier x0.75, but it drops +100% loot quantity, and if killed within 60 seconds of first being engaged it additionally guarantees one it | Pressures nothing; rewards speed-kill and loot builds (Treas | Pure player agency: a visible, optional, self-imposed damage check that you can simply choose to fight slowly for the base reward or race for the guar | needs code |
| **Mirror Guard**       | Cost 2 / Elite+ / Low+ / Excl: Retribution — every 4th melee hit it receives is parried: zero damage, and the attacker is staggered for 0.8 seconds. A 0.5-second glint telegraphs t | Pressures attack-speed-spam builds; rewards deliberate spaci | Rewards reading over mashing, which pairs with the Block and Evade abilities as active tools rather than panic buttons. Skills bypass the parry entire | needs code |
| **Nullifying Aura**    | Cost 3 / Champion+ / Moderate+ / Excl: Consecrated Ground — inside a visibly-ringed 900cm radius, players' CooldownReduction is treated as 0.00 and ability cooldowns tick at 0.5x r | Pressures cooldown/skill builds (Quickened, Attuned, Scholar | Makes the arena itself the mechanic — you fight at the ring's edge, darting in for weapon damage and stepping out to let skills come back. Rewards Win | needs code |
| **Phylactery**         | Cost 4 / Champion+ / High+ / Excl: Splitter — the first time it reaches 0 health it enters a 3-second glowing revival state, then returns at 35% MaxHealth. If it takes ANY reaction | Pressures pure-Power builds; rewards reaction builds and co- | The set's flagship co-op moment and the clearest 'the reaction matrix is the answer' statement in the game. Solo it is a patience-and-preparation chec | needs code |
| **Retribution**        | Cost 2 / Elite+ / Low+ / Excl: Mirror Guard — reflects 18% of all MELEE damage taken back to the attacker as unmitigated damage, capped at 6% of the attacker's MaxHealth per hit. R | Pressures high-AttackSpeed melee builds (Dagger, Duelist); r | Flips the value of BonusSkillDamage and the skill-damage weapon suffix — Nova, Cleave and Skyfall become the safe damage source. DoTs are entirely fre | needs code |
| **Rootbound**          | Cost 1 / Elite+ / Safe+ / Excl: Displacing, Quicksilver, Vortex (existing), Enraging — cannot move at all. Instead it fires a ranged volley every 3 seconds for 60% of its weapon da | Pressures ranged/standoff builds; rewards melee, cover-use a | Inverts the entire fight geometry: line-of-sight and cover become the mechanic, and melee gets guaranteed uninterrupted damage windows once it closes. | needs code |
| **Sanguine Ward**      | Cost 2 / Elite+ / Moderate+ — each time any status effect is APPLIED to it, it gains a 120-point Shield, stacking to a maximum of 600. Reaction damage bypasses Shield entirely and  | Pressures scattergun on-hit-chance builds; rewards deliberat | Punishes the 'stack five different ApplyXOnHitChance prefixes and hope' pattern and rewards knowing exactly which two statuses you are pairing. Any of | needs code |
| **Siphon**             | Cost 2 / Elite+ / Moderate+ — inside a visible 1000cm ring, drains 6 CurrentStamina/sec from each player and heals itself 1% of MaxHealth per 10 stamina drained. Draws no stamina f | Pressures dodge-spam and stamina-hungry builds (Evasive, Win | Turns MaxStamina, StaminaRegenRate and StaminaCostReduction from quiet quality-of-life stats into a build-defining answer. Resolve investment reads as | needs code |
| **Soulbrand**          | Cost 2 / Elite+ / Moderate+ — marks one random player with a visible brand for 15 seconds, then rotates. The branded player takes x1.35 damage from it; every other player takes x0. | Pressures uncoordinated parties; rewards designated-tank bui | The set's clean tank-swap mechanic and a genuine reason for Ironhide, Bulwark and Unbreakable to exist in a game with no aggro table. The 15-second ro | needs code |
| **Splitter**           | Cost 3 / Elite+ / Moderate+ / Excl: Phylactery, Anchorbound — on death, splits into two Superior-tier copies at 30% of its MaxHealth with no affixes of their own and no status-buil | Pressures single-target burst builds; rewards AoE and cleave | Rewards the Explode talent and the Nova/Cleave abilities directly — kill the parent inside an AoE and both copies spawn into ongoing damage. Blood Boi | needs code |
| **Stormcaller**        | Cost 3 / Champion+ / Moderate+ / Excl: Blizzardheart, Sunburnt — forces local weather to Rain for the duration of the fight, applying the live Rain table to everyone: burn x0.75, s | Pressures Kindling/burn builds; rewards stun and control bui | The highest-emergence hook in the set because it retunes the entire live weather multiplier table mid-fight rather than adding a number. Stun at x1.25 | needs code |
| **Sunburnt**           | Cost 2 / Elite+ / Low+ / Excl: Stormcaller, Blizzardheart, Rimeborn — forces local weather to Clear for the fight (burn x1.15) and takes x1.20 damage from Burn specifically, but ga | Pressures every non-burn build; rewards Kindling and burn bu | The clearest risk/reward statement in the set — it is strictly worse for you than a normal Elite unless you brought fire, in which case burn x1.15 sta | needs code |

## Related

[[NPC]] · [[Regions]] · [[Reactions and Status Combos]] · [[Rune]] · [[Death]] · [[Level]]

---

## Wildlife ecology — the food chain (2026-08-17)

Creatures are separate from enemies. They run as MASS entities under the Living World, and they hunt each other.

### The aggression matrix

`DT_CreatureAggression` scores how much each species wants to attack each other species, 0 to 1. It is wired on
`DA_LivingWorldSettings.CreatureAggressionMatrix`.

This one asset matters more than it looks. **Every other Living World asset has a code default; this one does
not.** While it was unset, every cross-species lookup returned 0 — no predator ever hunted anything, and the
wilderness was a static diorama of animals ignoring each other.

There are 18 species across 6 biomes, defined in code (`MythicCreatureDefaults::GetCodeDefaultSpecies`). The rows
are **directed and stay within a biome**, because a predator only hunts what shares its habitat.

| Biome | Who hunts whom |
|---|---|
| Plains | Coyote→Deer 0.70, Coyote→Boar 0.30, Boar→Deer 0.10 |
| Forest | Wolf→Stag 0.80, Bear→Stag 0.50, Bear→Wolf 0.30, Wolf→Bear 0.15 |
| Mountain | Cougar→Goat 0.80, Cougar→Ram 0.50, Ram→Goat 0.10 |
| Wetland | Croc→Heron 0.70, Croc→Boar 0.60, Boar→Heron 0.05 |
| Wasteland | Hyena→Jackal 0.40, Hyena→Vulture 0.30, Jackal→Vulture 0.25 |
| Desert | Jackal→Antelope 0.60, Jackal→Scorpion 0.20, Scorpion→Antelope 0.10 |

**Prey is expressed by omission.** Deer, stags, goats, herons and antelope have no rows at all, because an absent
pair reads 0. That is cleaner than writing out dozens of explicit zeroes, and it means adding a predator is a
one-row change.

A few pairs run both ways on purpose. Bear→Wolf is 0.30 while Wolf→Bear is 0.15 — that is competition rather than
predation. A bear drives off a wolf pack readily; a pack rarely commits to a bear. The wasteland has no clean chain
at all, just scavengers squabbling: the vulture attacks nothing and is harassed by both hyena and jackal.

### Why this is worth having

Nobody scripts a hunt. A wolf pack brings down a stag because the numbers say it should, and the player who notices
that learns to follow predators to find prey, and that a fresh kill draws scavengers. That is emergent hunting
strategy with zero scripted content behind it.

### Embodied, but invisible

`EmbodiedCreatureClass` is still unset — but that no longer means "no actor". The spawn processor falls back to
`SpawnCreatureClass`, and failing that to the bare C++ `AMythicCreatureCharacter`, which is a **functional,
AI-possessed, invisible-but-real creature**. So creatures do embody, they fight, they die, and the GAS wiring
runs; they just have no mesh.

That matters for the perf argument: the actor-count and bandwidth cost is **already being paid**, not deferred.
Assigning a mesh-bearing Blueprint makes them visible, it does not turn the cost on. `AMythicCreatureCharacter`
exposes `SpeciesId` through a `BlueprintImplementableEvent` so one BP can swap mesh and anim per species with no
C++ asset coupling.

The caps that guard it (`MaxCreatureActors` 12, `MaxEmbodiedActors` 40, `MaxCreaturesPerBiomeCell` 6) are at
their defaults and must not be raised in the same change as the mesh. Do it on its own, with profiling.

## Related

[[Codex]] · [[Loot]] · [[NPC]] · [[Resource]]

---

## The practice dummy had no health (fixed 2026-08-17)

`Pawn_Dummy` — the reference enemy everything else is measured against — had an **empty list of starting effects**.
Nothing set its health at all, so it ran on the raw attribute default.

`GE_LifeDefaults` (500 max health, 250 current) already existed and is exactly the asset for this. It simply was
not attached to anything. Now it is.

## Weapon damage did not match anyone's health (fixed 2026-08-17)

> **The table below is the state BEFORE the fix.** It is kept because it explains why the numbers look the
> way they do. "Weapons were rescaled" further down is what shipped — do not tune against these figures.

The problem as found:

| | |
|---|---|
| Player health | 500 |
| Enemy health | 500 |
| Fall damage cap | 100 |
| **John's Weapon** (Mythic, top rarity) | **35–50 damage** |
| Every other weapon | 12,000–65,000 damage |

Damage is `Power x DamagePerHit` and Power starts at 1, so a 24,000 weapon kills a 500-health target about fifty
times over per swing — and enemies hitting back do the same to you.

John's Weapon is the only weapon whose numbers fit the health values, and the only one with level scaling set,
which makes it look like the intended reference rather than the outlier. The other twelve agree with each other
and with nothing else.

### The dummy IS every enemy

`Pawn_Dummy` is not a practice target. It is set as **`EmbodiedNPCClass`** in the living-world settings, so it is
the class the world spawns for every NPC that becomes physical — up to 40 at a time. Giving it health gave every
enemy in the game health.

That also settled the scale question: normal enemies have **500** health. A boss at the very top of tier and party
scaling reaches about 14,700, and nothing else comes close.

### Weapons were rescaled

Every weapon except John's was doing 12,000–65,000 against 500-health enemies — fifty times overkill per swing, in
both directions. All eleven were divided by exactly 1000, keeping every ratio between them intact.

A Bearded Waraxe now takes roughly 8–20 hits to kill a normal enemy. Tools stay deliberately terrible as weapons.

The numbers are coherent on paper. **None of it has been played.**

### Careful: the damage "percentage" flag

Every weapon had its damage roll flagged as a percentage. It is not — damage is applied as a flat number, and the
flag only affects the tooltip, where it multiplies by 100. A 24,000 weapon would have displayed **2,400,000%**.

All 13 are now flagged correctly. No damage value changed.
