#gameplay

# Affixes

Affixes are the random modifiers rolled onto gear. They are what makes one axe different from
another axe.

Distinguish from the neighbours:

- **Affix** — rolled, random, on any item. This note.
- [[Talent]] — a fixed passive built into a high-rarity item (Rare and better; weapons, armour,
  jewellery and tools all roll them). Not rolled per drop.
- [[Rune]] — a passive you slot on your character, not on an item.
- **Monster affix** — the elite modifiers on enemies. Same word, different system. See [[Enemies]].

> **Perks are retired — 2026-08-20.** The **Works with** column of the catalogue below repeatedly
> names *perks*: Kindling, Frostbite, Venomancer, Opportunist, GiantSlayer, Executioner, Duelist,
> Warbringer, Ironhide, Bulwark, Vampiric, Unbreakable, Evasive, Windrunner, Quickened,
> TreasureHunter, Scholar, Attuned. **There is no Perk system.** The canonical build systems are
> Abilities, Runes, Talents, Affixes, Proficiency unlocks, Mythic items and Incantations — see
> [[Build Systems]]. [[Rune|Runes]] took over the slot mechanic; the C++ still says
> `PerkComponent`, which is naming debt, not a second system.
>
> Those eighteen names do still exist as `Perk.*` identity tags in `Config/DefaultGameplayTags.ini`,
> and none of the 210 authored runes carries any of them. **NEEDS REVIEW:** which rune (if any)
> replaces each named perk is recorded nowhere. Read every "perk" below as a build role, not as a
> system that exists.

---

## How a roll works

Each affix definition has:

- an **attribute** it modifies,
- a **group** — prefix or suffix,
- an optional **applicability** query, so an affix can be restricted to certain item types.
  Empty means it can appear on anything,
- and a list of **tiers**.

Each tier has a minimum item level, a weight, a min and max roll, and a **name**. The name is
the point. A tier without a label is just a number.

Rarity decides how many affixes an item gets. Item level decides which tiers are reachable.

---

## The current weapon pool

Nine definitions: five prefixes, four suffixes.

**NEEDS REVIEW (2026-08-20):** the Pools table further down says the weapon pool holds **21**
definitions. The two numbers cannot both be current. "Nine" reads as the original hand-authored set
(the Jarring entry in the catalogue calls it "the existing nine"), and 21 as the count after the
tiered pool landed. `DA_AffixPool_Weapon` was not opened to settle it.

| Prefix | Modifies | Tiers |
|---|---|---|
| Power | flat damage | Crude → Honed → Masterwork |
| Burn on hit | chance to ignite | Smouldering → Blazing |
| Bleed on hit | chance to cause bleeding | Jagged → Serrated |
| Freeze on hit | chance to chill | Frostbitten → Glacial |
| Poison on hit | chance to poison | Tainted → Venomous |

| Suffix | Modifies | Tiers |
|---|---|---|
| Critical chance | | of Precision → of Deadly Aim → of Assassination |
| Critical damage | | of Wounding → of Butchery |
| Ability damage | [[Ability]] hits only | of Mastery → of Dominion |
| Damage vs afflicted | targets with a status | of Opportunity → of the Vulture |

So a drop reads like **"Masterwork Axe of Assassination"** or **"Blazing Axe of Opportunity"**,
and the name tells you what it does.

---

## Why the status prefixes matter most

The four status prefixes are the load-bearing ones. They are how a *dropped weapon* gets into
the [[Reactions and Status Combos|reaction]] system.

Without them, only abilities and runes can apply statuses, so loot is disconnected from the
deepest system in the game. With them, finding a Blazing axe changes which combos you can
start. That is loot affecting strategy, not just numbers.

There is one prefix for each of Burn, Bleed, Freeze and Poison, so every reaction line is
reachable from a drop.

## The self-synergy trick

**"of Opportunity"** boosts damage against targets that already have a status. On its own it is
mediocre. On a weapon that also rolled a status prefix, it doubles up — the weapon applies the
status and then punishes it.

So a "Blazing Axe of Opportunity" is worth more than the sum of its two affixes, and nothing
tells the player that. They work it out by reading the name and noticing the numbers. That is
the kind of discovery the whole item system should aim for.

It is also the item-level echo of `Opportunist`, which means a player who found that weapon has a
reason to build the same condition into the rest of their kit, and vice versa.

**Corrected 2026-08-20.** This used to call `Opportunist` a [[Rune|rune]]. It is not one — it is a
retired perk name (`Perk.Offense.Opportunist`), and no rune in the 210-rune set is called
Opportunist. **NEEDS REVIEW:** whether a rune now covers "damage against the afflicted" is
unverified.

---

## Crafting reads the same pool

Three verbs all read the affix pool, so authoring one asset lights up all of them:

- **Add affix** — rolls a new one onto an item.
- **Upgrade tier** — bumps an existing affix up a tier. Honed becomes Masterwork.
- **Corruption** — the gamble. Outcomes are `EMythicCorruptOutcome`
  (`Source/Mythic/Itemization/Crafting/MythicItemCorruption.h`); [[Proficiencies]] records that the
  roll runs on a shortened, visible table and that a bricked item now leaves a 'Cinder' material
  instead of vanishing. **NEEDS REVIEW:** no wiki note holds the outcome table itself. The old
  pointer here said "See [[Item]]", and [[Item]] has never had one.

That is why tier names matter for crafting too: "Honed → Masterwork" is a readable result. "+3
Power" is not.

---

## Rules worth keeping

- **A tier with weight 0 can never be picked.** Silent dead content.
- **Do not empty both the legacy affix map and the core affixes** on an item's fragment. The
  asset check errors out. Adding the tiered pool is additive and safe.
- Chance attributes clamp to 0–1, so roll ranges are fractions.

## Pools

Three pools exist:

| Pool | Defs |
|---|---|
| Weapon | 21 |
| Armour | 40 |
| Accessory | 40 |

Six weapons are wired to the weapon pool, one per class (sword, axe, dagger, spear, hammer,
sickle). Each also carries a **guaranteed core affix** for its own class damage, so a sword
always helps a sword build even before random affixes roll.

## Still to do

- ~~No armour or accessory **items** exist yet, so those two pools have nothing to roll on.~~
  **Fixed — they do now.** Four armour pieces (`Gear_IronboundCuirass`, `Gear_WardensHelm`,
  `Gear_StriderGreaves`, `Gear_PathwornBoots`) and five accessories (`Acc_AmuletOfTheVigil`,
  `Acc_BandOfEmbers`, `Acc_BracersOfTheHunt`, `Acc_HoarfrostSignet`, `Acc_TorcOfPatience`) exist in
  `Content/Mythic/Itemization/ItemDefinitions/`. See [[Loot]] — they were the "15 authored items
  that could not drop" and are now in `EnemyGear_LT` and the global table.
- `JohnsWeapon` has no affix fragment, so it can never roll anything.


---

## Full catalogue

Affixes roll on items with named tiers. The tier name is what makes a drop readable at a glance.

**63 designs. 51 can be authored with the systems that exist today; 12 need new code.** "Needs code" means a plain attribute modifier cannot express it — usually a trigger, a stacking counter, or a conditional.

| Name | Effect | Build | Works with | Status |
|---|---|---|---|---|
| **Axeman's / Berserker's (prefix)** | Additive BonusAxeDamage +0.11 / +0.22. Slots: Gloves, Ring, Belt. Tiers: iLvl 5 w8, iLvl 35 w2. | Axe specialist / bleed-attrition bruiser | Axe is the natural Bleed platform, so this stacks with the existing Bleed-on-hit weapon prefix and with Vampiric plus of Leeching (LifePerHit) to self | ready |
| **Cinderward / Fireproof / of the Ashen Vow (suffix)** | Additive BurnResistance +0.10 / +0.20 / +0.33. Slots: Chest, Helm, Cloak, Ring. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Volcanic-region tank / Molten-elite counter | The direct hard counter to Molten monster-affix Elites and to Clear weather (burn x1.15), which is the most common weather state. In co-op this is the | ready |
| **Cutthroat's / Shadowblade's (prefix)** | Additive BonusDaggerDamage +0.13 / +0.26. Slots: Gloves, Ring, Cloak. Tiers: iLvl 5 w8, iLvl 35 w2. | Dagger assassin | Highest percentage in the specialist group because Dagger has the lowest base DamagePerHit. The fast base makes it the best carrier for on-hit status  | ready |
| **Deadeye's / Assassin's / Widowmaker's (prefix)** | Additive CriticalHitChance +0.04 / +0.07 / +0.11. Slots: Gloves, Ring, Helm — NOT Weapon (weapon crit-chance suffix already exists). Tiers: iLvl 5 w10, iLvl 28 w4, iLvl 55 w1. | Crit assassin | Moving crit chance onto gloves and rings is what lets an Opportunist/Duelist build free its weapon suffix for of Assassination or of Devastation. Crit | ready |
| **Dreadful / Nightmarish / Terror-Wrought (prefix)** | Additive ApplyTerrifyOnHitChance +0.05 / +0.09 / +0.14. Slots: Weapon, Helm, Cloak. Tiers: iLvl 15 w8, iLvl 35 w3, iLvl 60 w1. | Spear/ranged skirmisher / solo crowd management | Terrify scatters a pack, which is the single best solo answer to a Champion escort or a Vortex monster-affix pull. Pairs with Lancer's/Dragoon's reach | ready |
| **Efficient / Frugal / of Perfect Economy (prefix)** | Additive StaminaCostReduction +0.08 / +0.15 / +0.25 (fraction). Slots: Gloves, Belt, Boots. Tiers: iLvl 12 w8, iLvl 35 w3, iLvl 60 w1. | Attack-speed status engine / Evade skirmisher | Cost reduction multiplies with BOTH stamina affixes and with attack speed simultaneously, so it is the third leg of the Merciless + Vigor triangle tha | ready |
| **Emberheart / of the Unfrozen (suffix)** | Additive FreezeResistance +0.10 / +0.20 / +0.33. Slots: Chest, Helm, Boots. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Snow-region survivor / anti-control | Frozen is the input to the two biggest ENEMY-side combos as well (Shatter x2.00, Brittle x1.45) — being frozen next to a stunning Champion is how play | ready |
| **Emberwake / Pyreborn (prefix)** | ProcSpec — TriggerEvent GAS.Event.Kill, Verb AoEPulse (Status.Type.Burn), AoERadius 300 / 400cm, ProcChance 0.50 / 0.85, ICD 1.0. Slots: Weapon, Gloves, Belt. | Burn chain-clear / Kindling detonator | On-kill ignition is the missing half of the burn loop: kill one, ignite the pack, then any Bleed source detonates Blood Boil (x1.35 + Bleed in 250cm)  | ready |
| **Fleet / Windswept / of the Coursing Wind (prefix)** | Additive BonusSprintSpeed +0.06 / +0.12 / +0.20. Slots: Boots, Cloak, Belt. Tiers: iLvl 1 w10, iLvl 26 w4, iLvl 52 w1. | Explorer / kiter / co-op rotator | Open-world traversal value plus real combat value with Windrunner and DashStrike, and in co-op it is what lets a support player rotate between two eng | ready |
| **Hermetic / of the Sealed Lung (suffix)** | Multiplicitive PoisonBuildup x0.80 / x0.65 (buildup accrued ON the wearer, so lower is better). Slots: Chest, Helm. Tiers: iLvl 20 w5, iLvl 50 w1. | Attrition tank | Attacks the 0-100 buildup meter instead of the damage, so combined with the 6/sec natural decay it can keep you permanently BELOW the poison threshold | ready |
| **Honed / Tempered / Ruinous (prefix)** | Additive DamagePerHit +4 / +9 / +16. Slots: Weapon only. Tiers: iLvl 1 w10 (3-5), iLvl 25 w4 (7-11), iLvl 50 w1 (13-19), LevelScaling 0.08. | Heavy-hitter / Hammer + Executioner big-swing build | Flat per-hit damage is the only offense stat that survives AttackSpeed being LOW, so it is the correct prefix for Hammer bases and pairs with the Smas | ready |
| **Impervious / Unyielding (prefix)** | Multiplicitive IncomingDamageMultiplier x0.95 / x0.90 (base 1.0). Two tiers only, both rare: iLvl 35 w3, iLvl 65 w1. Slots: Chest, Helm. Never rolls below Epic. | Progression tank / Unbreakable capstone | A flat global multiplier that applies to status ticks, monster-affix damage and Boss slams alike — the only defense in the set with no type hole, whic | ready |
| **Ironclotted / of the Slow Wound (suffix)** | Multiplicitive BleedBuildup x0.80 / x0.65. Slots: Chest, Gloves, Belt. Tiers: iLvl 20 w5, iLvl 50 w1. | Melee attrition tank | Same threshold logic as Hermetic but aimed at the most frequent melee status. Because Bleed is one input to enemy-side Rupture and Brittle, staying un | ready |
| **Jarring / Concussive / Skullsplitting (prefix)** | Additive ApplyStunOnHitChance +0.05 / +0.09 / +0.15. Slots: Weapon (Hammer/Axe/Spear applicability), Gloves. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Control / Shatter detonator | The missing fourth status prefix — the existing nine cover Burn/Bleed/Freeze/Poison but never Stun. This is the direct enabler of Shatter (Frozen+Stun | ready |
| **Keen / Vicious / Merciless (prefix)** | Additive AttackSpeed +0.06 / +0.11 / +0.17 (base 1.0). Slots: Weapon, Gloves. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1, LevelScaling 0. | Status-stacker / buildup engine | Buildup decays 6/sec against a 0-100 threshold, so application RATE is what actually breaks the threshold — this is the multiplier behind every on-hit | ready |
| **Lancer's / Dragoon's (prefix)** | Additive BonusSpearDamage +0.11 / +0.22. Slots: Gloves, Ring, Boots. Tiers: iLvl 5 w8, iLvl 35 w2. | Spear skirmisher / reach-and-kite | Spear's reach makes it the safest weapon to hold a Terrified target at range, so it is the natural home for the Dreadful ladder and for Evasive/Windru | ready |
| **Lucky / Fortunate / Auspicious (prefix)** | Additive ItemRarityFind +0.08 / +0.16 / +0.28. Slots: Helm, Ring, Cloak, Belt. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1. | Loot farmer | Rarity find raises the RARITY roll, and rarity determines the affix COUNT (Common 1 through Mythic 5 via ComputeAffixBudget) — so this affix is litera | ready |
| **Miring / Tarpitch / Glaciergrasp (prefix)** | Additive ApplySlowOnHitChance +0.07 / +0.13 / +0.20 (higher numbers than other status prefixes because Slow deals no damage). Slots: Weapon, Boots, Belt. Tiers: iLvl 5 w10, iLvl 26 | Control / Deep Freeze enabler | Slow is the cheapest status to apply and the only one with an UPGRADE path: Deep Freeze converts Slowed into Frozen when you land Freeze, so a Miring  | ready |
| **Mithridatic / of the Antivenom (suffix)** | Additive PoisonResistance +0.10 / +0.20 / +0.33. Slots: Chest, Amulet, Boots. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Swamp/attrition survivor | Overcast weather multiplies poison x1.10 and Overcast is common, so this is quietly one of the highest-uptime resistances. Essential when running with | ready |
| **Plated / Ironbound / Adamantine (prefix)** | Additive Armor +14 / +30 / +52. Slots: Chest, Helm, Boots, Belt. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1, LevelScaling 0.35. | Tank / Ironhide frontliner | The baseline defensive prefix and the prerequisite for the whole Bulwark/Unbreakable/Block identity — you cannot hold a Champion's attention without i | ready |
| **Reaper's / Harvester's (prefix)** | Additive BonusSickleDamage +0.11 / +0.23. Slots: Gloves, Ring, Belt. Tiers: iLvl 5 w8, iLvl 35 w2. | Sickle crowd-clear / poison attrition | Sickle's sweeping arc hits multiple targets, which is what the SPREAD reactions were built for — Blood Boil (Burning+Bleeding, Bleed in 250cm) and Tox | ready |
| **Resolute / Ironwilled / of the Unshaken (prefix)** | Additive Resolve +5 / +11 / +19. Slots: Helm, Amulet, Chest. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Frontline anchor / control-resistant tank | Resolve is the composure stat, so it is the thematic and mechanical partner to Steadfast (StunResistance) and Emberheart (FreezeResistance) for a play | ready |
| **Sapping / Withering / Enfeebling (prefix)** | Additive ApplyWeakenOnHitChance +0.06 / +0.11 / +0.18. Slots: Weapon, Gloves, Amulet. Tiers: iLvl 12 w10, iLvl 32 w4, iLvl 58 w1. | Party tank / survival bruiser | Weaken is the defensive status, so it converts an offensive prefix slot into raw party survivability — the correct pick for an Ironhide/Bulwark/Unbrea | ready |
| **Smasher's / Earthbreaker's (prefix)** | Additive BonusHammerDamage +0.12 / +0.24. Slots: Gloves, Ring, Belt. Tiers: iLvl 5 w8, iLvl 35 w2. | Hammer control / Shatter setup | Hammer is the Stun platform, so this is the co-op partner half of Shatter (Frozen+Stunned, x2.00): a Frostbitten ally freezes, the Earthbreaker hammer | ready |
| **Staunching / of the Clotted Vein (suffix)** | Additive BleedResistance +0.10 / +0.20 / +0.33. Slots: Chest, Belt, Gloves. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Frontline bruiser | Bleed is the most common enemy melee status and the one that punishes long fights, so this is the correct pairing with Plated/Adamantine and Unbreakab | ready |
| **Steadfast / of the Anchored Mind (suffix)** | Additive StunResistance +0.10 / +0.20 / +0.32. Slots: Helm, Chest, Amulet. Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 55 w1. | Boss-fight frontliner | Stun is the status that takes your inputs away, so this is the highest-value resistance in Champion and Boss content and the one that protects a Block | ready |
| **Stormborn / of the Thunderhead (suffix)** | UTriggerAffixFragment ProcSpec — TriggerEvent GAS.Event.Dmg.Delivered, RequiredWorldTags Environment.Weather.Rain, Verb ApplyStatus (Status.Type.Stun), ProcChance 0.20 / 0.35, Inte | Weather opportunist / control | Free weather conditionality — FMythicTriggerSpec.RequiredWorldTags already gates on live world tags, so this costs no new code. In Rain, stun is x1.25 | ready |
| **Swordsman's / Bladelord's (prefix)** | Additive BonusSwordDamage +0.10 / +0.20. Slots: Gloves, Ring, Belt (weapon-class bonus on ACCESSORIES so it is a build commitment, not a weapon tax). Tiers: iLvl 5 w8, iLvl 35 w2. | Sword specialist / balanced duelist | Sword is the balanced mid-speed base, so it is the class where Duelist and Opportunist both fire consistently; a Bladelord's ring plus a Blazing sword | ready |
| **Vital / Stalwart / Titanic (prefix)** | Additive MaxHealth +40 / +90 / +160 (base 500). Slots: Chest, Belt, Amulet, Ring. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1, LevelScaling 1.2. | Any survival build / Champion+ content | Raw health is the only defense that scales against every source of damage including status ticks, so it is the correct partner to Plated for deep-danger re | ready |
| **Warded / Aegis-Bearing / of the Standing Ward (prefix)** | Additive MaxShield +30 / +65 / +110. Slots: Chest, Amulet, Cloak. Tiers: iLvl 15 w8, iLvl 35 w3, iLvl 60 w1, LevelScaling 0.5. | Shield-recharge caster / Attuned build | Shield refills between fights and never needs healing items, which makes it the correct defense for a skill-caster running of Channeling and of Haste  | ready |
| **Warlord's / Conqueror's / Godslayer's (prefix)** | Additive Power +8 / +18 / +32 (base 100). Slots: Chest, Amulet, Belt — explicitly NOT Weapon (the weapon Power prefix already exists). Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1, Le | Generalist damage / any archetype's floor | Moves Power off the weapon so a player can keep a Blazing or Frostbitten weapon prefix for reaction setup and still scale raw damage from their chest  | ready |
| **of Assassination / of the Silent Verdict (suffix)** | Additive CriticalHitDamage +0.25 / +0.45 (base multiplier). Slots: Amulet, Ring, Cloak — NOT Weapon. Tiers: iLvl 20 w6, iLvl 50 w1. | Crit assassin | The accessory half of the crit pair with Deadeye's; together they let a Dagger build with the Cutthroat's suffix and the Opportunist perk turn every b | ready |
| **of Boundless Recall / of the Unbound Hour (suffix)** | Additive MaxCooldownReduction +0.05 / +0.10 (raises the CAP, not the value). Two tiers, rare: iLvl 40 w3, iLvl 70 w1. Slots: Amulet, Helm. Epic+ only. | Skill-caster capstone | The unlock affix for the caster archetype: it converts otherwise-dead of Haste rolls back into real value, which makes it a build-defining chase item  | ready |
| **of Channeling / of the Deep Current (suffix)** | Additive BonusSkillDamage +0.10 / +0.19 / +0.30. Slots: Helm, Amulet, Cloak — NOT Weapon (weapon skill-damage suffix exists). Tiers: iLvl 8 w10, iLvl 30 w4, iLvl 58 w1. | Skill caster (Nova / Cleave / DashStrike) | Pairs with of Haste (CooldownReduction) and the Quickened and Attuned perks to make the two active skill slots the primary damage source instead of au | ready |
| **of Contagion / of the Rotting Bloom (suffix)** | ProcSpec — GAS.Event.Kill, Verb AoEPulse (Status.Type.Poison), AoERadius 350 / 450cm, ProcChance 0.45 / 0.80, ICD 1.0. Slots: Weapon, Cloak, Ring. | Poison attrition farmer | Chains with Venomancer and Overcast weather (poison x1.10), and its real payoff is Toxic Bloom: your on-kill poison cloud plus any ally's Burning deto | ready |
| **of Cruel Symmetry / of the Tormentor's Grace (suffix)** | Additive DecreasedDamageFromEnemiesUnderStatusEffects +0.08 / +0.15 / +0.25. Slots: Chest, Amulet, Cloak. Tiers: iLvl 20 w6, iLvl 45 w2, iLvl 65 w1. | Status-applying frontliner / Sapping tank | The defensive mirror of the existing damage-vs-afflicted suffix, and the reason a tank should carry Sapping (Weaken) — every status you apply now also | ready |
| **of Devastation / of Annihilation (suffix)** | Multiplicitive OutgoingDamageMultiplier x1.05 / x1.09 (base 1.0). Two tiers only, both rare: iLvl 30 w3, iLvl 60 w1. Slots: Weapon, Amulet. Cannot roll on Common or Rare rarity (ga | Endgame multiplier / crit-assassin capstone | This is the only true global multiplier in the suffix pool, so it multiplies reaction results too — a Shatter (x2.00) on a Devastation weapon is the s | ready |
| **of Freedom / of the Unfettered Step (suffix)** | Additive SlowResistance +0.12 / +0.24 / +0.38. Slots: Boots, Belt, Cloak. Tiers: iLvl 6 w10, iLvl 28 w4, iLvl 52 w1. | Mobility / kiter | Slow is the gateway status on the ENEMY side too — resisting it denies the Deep Freeze conversion that would otherwise turn you Frozen, so this indire | ready |
| **of Haste / of the Swift Mind (suffix)** | Additive CooldownReduction +0.06 / +0.12 / +0.20. Slots: Helm, Amulet, Ring. Tiers: iLvl 10 w10, iLvl 32 w4, iLvl 58 w1. | Skill caster (Nova / Cleave / DashStrike) | With only two active skill slots, cooldown is the caster's real damage stat — this plus of Channeling plus Quickened and Attuned is a complete archety | ready |
| **of Leeching / of the Sanguine Draught (suffix)** | Additive LifePerHit +2 / +5 / +9. Slots: Weapon, Ring, Gloves. Tiers: iLvl 10 w10, iLvl 32 w4, iLvl 58 w1. | Sustain bruiser / Vampiric build | Scales with HIT COUNT, so it is the natural partner of Keen/Vicious/Merciless and of Cutthroat's dagger play — the same two affixes that drive status  | ready |
| **of Mending / of the Quiet Knit (suffix)** | Additive HealthRegenRate +1.5 / +3.5 / +6.0 per second. Slots: Belt, Ring, Chest. Tiers: iLvl 5 w10, iLvl 28 w4, iLvl 55 w1. | Open-world explorer / attrition survivor | The only sustain that works while you are NOT fighting, which makes it the affix that reduces downtime between packs and supports long expeditions int | ready |
| **of Mistwalking / of the Untouched (suffix)** | Additive DodgeChance +0.03 / +0.06 / +0.10. Slots: Boots, Cloak, Gloves. Tiers: iLvl 10 w8, iLvl 32 w3, iLvl 58 w1. | Evasive skirmisher | The Evasive perk plus Evade ability plus Windrunner is a real alternative to Armor, and dodging avoids the HIT entirely — meaning it also avoids the s | ready |
| **of Plunder / of Insatiable Avarice (suffix)** | Additive ItemQuantityFind +0.10 / +0.20 / +0.34. Slots: Belt, Ring, Cloak, Gloves. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1. | Loot farmer / crafting-material grinder | Quantity pays out per KILL rather than per encounter, so its true home is the sickle chain-clear build: Reaper's plus of Contagion plus Toxic Bloom ki | ready |
| **of Second Wind / of the Tireless (suffix)** | Additive StaminaRegenRate +1.5 / +3.2 / +5.5 per second. Slots: Belt, Boots, Ring. Tiers: iLvl 5 w10, iLvl 28 w4, iLvl 55 w1. | Stamina brawler / Evade skirmisher | Regen beats capacity for sustained fights, so this is the pick for a Merciless dagger build that intends to swing continuously through a Champion figh | ready |
| **of Slaughter / of the Red Harvest (suffix)** | Additive LifePerKill +25 / +55 / +95. Slots: Weapon, Belt, Amulet. Tiers: iLvl 10 w10, iLvl 32 w4, iLvl 58 w1. | Crowd-clear farmer | Pays out per corpse, so it is the sustain twin of the Reaper's/Harvester's sickle build and of the on-kill AoE procs (Emberwake, of Contagion) — the s | ready |
| **of Titanbane / of the Giantfell (suffix)** | Additive BonusDamageToSuperiorEnemies +0.12 / +0.22 / +0.35 (fraction). Slots: Weapon, Ring, Amulet. Tiers: iLvl 10 w10, iLvl 30 w4, iLvl 55 w1. | Elite hunter / boss specialist | Reads directly off the enemy tier system, paying out on Superior, Elite, Champion and Boss — the tiers that also roll monster affixes from the regiona | ready |
| **of Vigor / of the Long March (suffix)** | Additive MaxStamina +12 / +26 / +45 (base 100). Slots: Belt, Boots, Chest. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1. | Stamina brawler / any attack-speed build | The hard prerequisite of Keen/Vicious/Merciless — attack speed converts stamina into buildup, so this is the fuel tank behind every status build. Also | ready |
| **of the Archivist / of Hard-Won Insight (suffix)** | Additive ProficiencyXPBonus +0.10 / +0.20 / +0.35. Slots: Helm, Amulet, Ring, Cloak. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1. | Progression / weapon-class specialist leveling | Accelerates weapon proficiency, which is the ramp into the weapon-class specialist affixes (Bladelord's, Earthbreaker's and friends) — this is the aff | ready |
| **of the Opening Wound (suffix)** | ProcSpec — GAS.Event.Dmg.Delivered, bRequiresCrit true, Verb ApplyStatus (Status.Type.Bleed), ProcChance 0.60 / 1.00, ICD 0. Slots: Weapon, Gloves. | Crit-assassin / solo Rupture self-combo | Converts crit chance into guaranteed Bleed application, which lets a Deadeye's + of Assassination crit build reach Rupture (Bleeding+Burning, x1.60) S | ready |
| **of the Rekindled Ward / of Swift Reforming (suffix)** | Additive ShieldRegenRate +2.5 / +5.0 / +8.5 per second. Slots: Amulet, Ring, Cloak. Tiers: iLvl 18 w8, iLvl 38 w3, iLvl 62 w1. | Shield-recharge caster | The other half of Warded. Fast shield recovery rewards the hit-and-disengage rhythm of Evade and Windrunner and makes a caster's cooldown downtime pro | ready |
| **of the Whiteout / of the Long Winter (suffix)** | ProcSpec — GAS.Event.Dmg.Delivered, RequiredWorldTags Environment.Weather.Snow, Verb ApplyStatus (Status.Type.Freeze), ProcChance 0.22 / 0.38, ICD 4.0 / 2.5. Slots: Weapon, Chest,  | Freeze control / winter specialist | Snow already multiplies freeze x1.15 and adds Slow, so this proc lands harder and self-chains: the added Slow means the NEXT freeze converts via Deep  | ready |
| **Beaconed / of the Shared Flame (prefix)** | Aura: allies within 900cm gain +0.04 / +0.07 CriticalHitChance and +0.05 / +0.09 ApplyBurnOnHitChance. Does NOT affect the wearer. Slots: Amulet, Cloak, Chest. Tiers: iLvl 30 w4, i | Co-op aura support | An affix that is worth zero to you and a lot to your party is exactly the kind of decision co-op design needs. The burn component seeds the ally's hal | needs code |
| **Voidtouched / Doomforged (prefix, CURSED)** | Linked pair: +0.12 / +0.20 OutgoingDamageMultiplier AND +40% / +70% to your own BurnBuildup, FreezeBuildup and BleedBuildup (you reach status thresholds much faster). Slots: Weapon | High-risk glass cannon / resistance-stacking specialist | The affix that makes the resistance and buildup suffixes (Cinderward, Ironclotted, Hermetic, Emberheart) into an ENABLING investment rather than a def | needs code |
| **of Cold Iron / of the Refunded Hour (suffix)** | On kill, reduce all skill cooldowns by 1.0s / 2.0s. ICD 0.5s. Slots: Amulet, Helm, Ring. Tiers: iLvl 25 w5, iLvl 55 w1. | Skill-caster crowd-clear | Closes the caster loop: Nova clears a pack, each kill refunds cooldown, Nova comes back. Combines with of Haste and of Boundless Recall so a Skyfall o | needs code |
| **of Communion / of the Shared Wound (suffix)** | When an ALLY detonates a reaction using a status YOU applied, both of you heal 4% / 7% of MaxHealth. Solo floor: detonating your own two-status combo heals 2% / 3.5%. ICD 3s. Slots | Co-op support / setup player | Directly pays the cross-player assist the reaction system already tracks, so a setup player running Miring or Sapping finally has a sustain source tha | needs code |
| **of Rising Fury / of the Gathering Storm (suffix)** | Each hit on the same target grants +0.03 AttackSpeed, stacking to 5 (tier 1) or 8 (tier 2); all stacks drop 3s after you stop hitting or on target swap. Slots: Weapon, Gloves. Tier | Single-target duelist / Champion-fight ramp | Rewards committing to one target, which is precisely the Duelist perk fantasy and the Titanbane elite-hunting plan. The ramp compounds with of Leechin | needs code |
| **of the Cascade / of the Chain Unbroken (suffix)** | Adds +0.15 / +0.30 to the FINAL multiplier of any reaction YOU detonate (Rupture 1.60 -> 1.90, Shatter 2.00 -> 2.30, Blood Boil 1.35 -> 1.65, Brittle 1.45 -> 1.75, Toxic Bloom 1.15 | Reaction detonator (the archetype's chase affix) | The first affix in the game that scales the reaction matrix ITSELF rather than the hit that triggers it, which makes reaction builds a real damage cei | needs code |
| **of the Coup / of the Merciful End (suffix)** | +0.30 / +0.55 OutgoingDamageMultiplier against targets below 20% Health. Slots: Weapon, Ring, Gloves. Tiers: iLvl 20 w6, iLvl 50 w1. | Executioner / burst finisher | Compresses the kill window, which cascades into every on-kill system at once: Emberwake ignition, of Contagion clouds, of Slaughter healing and of Plu | needs code |
| **of the Glacier's Heart / of the Long Cold (suffix)** | Freeze effects YOU apply last 25% / 45% longer. Slots: Weapon, Amulet, Cloak. Tiers: iLvl 28 w5, iLvl 58 w1. | Freeze control / co-op Shatter setup | Extends the exact window a partner needs — a longer Frozen means more chances for a hammer partner's Jarring proc to land Shatter (x2.00) and more tim | needs code |
| **of the Last Stand / of the Cornered Beast (prefix)** | While below 35% Health: +0.20 / +0.35 OutgoingDamageMultiplier and +0.15 / +0.25 DodgeChance. No effect above 35%. Slots: Chest, Belt, Ring. Tiers: iLvl 25 w5, iLvl 55 w1. | High-risk brawler | Creates a deliberate low-health play pattern that pairs with the Evade ability, of Mistwalking, and the Unbreakable perk as a safety net. It is the on | needs code |
| **of the Menagerie / of Manifold Suffering (suffix)** | +0.06 / +0.10 OutgoingDamageMultiplier per DISTINCT status currently on the target (Burn, Bleed, Poison, Slow, Freeze, Stun, Weaken, Terrify), capped at 4 distinct (max +0.24 / +0. | Multi-status generalist / co-op party payoff | Deliberately DIFFERENT from the existing flat damage-vs-afflicted suffix: it rewards status VARIETY, which means it pays a party where one player brin | needs code |
| **of the Tithe / of the Shared Fortune (suffix)** | Aura: allies within 1200cm gain +0.06 / +0.12 ItemRarityFind. Wearer gains half (+0.03 / +0.06). Slots: Cloak, Amulet, Belt. Tiers: iLvl 30 w4, iLvl 60 w1. | Co-op farm support | Makes ONE player's loot investment benefit the whole group, so a party can designate a single farming-specced member instead of every player crippling | needs code |
| **of the Vanguard / of the Held Breath (suffix)** | Status buildup YOU apply decays at 3.5/sec instead of 6/sec (tier 1) or 2.0/sec (tier 2), giving a partner a 1.7x / 3x longer window to detonate. Slots: Weapon, Gloves, Belt. Tiers | Co-op setup player / slow-weapon status build | Attacks the 6/sec decay rate, which is the single hardest constraint in the buildup system — this is what makes a SLOW weapon (Hammer, Spear) viable a | needs code |


---

## Gems and runewords
Gems socket into items and grant affixes. An ordered sequence of gem types completes a **runeword** — a bonus the game never announces. 106 entries.

### Gems — Amber (Itemization.Gem.Amber)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Amber** | Woodcutting 4+ (resin) or Alchemy 5 refinement. | +0.03 CooldownReduction. |
| **Standard Amber** | 3x Chipped Amber + 1 Flux (Crafting 8). | +0.06 CooldownReduction, +0.01 MaxCooldownReduction. |
| **Flawless Amber** | 3x Standard Amber + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.11 CooldownReduction, +0.02 MaxCooldownReduction. |

### Gems — Amethyst (Itemization.Gem.Amethyst)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Amethyst** | T3 mining nodes (Mining 10+); rare Elite drop. | +0.02 CriticalHitChance. |
| **Standard Amethyst** | 3x Chipped Amethyst + 1 Flux (Crafting 8). | +0.04 CriticalHitChance, +0.02 DodgeChance. |
| **Flawless Amethyst** | 3x Standard Amethyst + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.07 CriticalHitChance, +0.03 DodgeChance. |

### Gems — Bloodstone (Itemization.Gem.Bloodstone)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Bloodstone** | Hunting 4+ or any Champion drop. | +2 LifePerHit. |
| **Standard Bloodstone** | 3x Chipped Bloodstone + 1 Flux (Crafting 8). | +5 LifePerHit, +6 LifePerKill. |
| **Flawless Bloodstone** | 3x Standard Bloodstone + 1 Prime Flux (Crafting 18, Alchemy 12). | +10 LifePerHit, +12 LifePerKill, +1 HealthRegenRate. |

### Gems — Citrine (Itemization.Gem.Citrine)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Citrine** | Drops in Clear weather; smelted from Fire Ash (Alchemy 4). | +0.05 ApplyBurnOnHitChance. |
| **Standard Citrine** | 3x Chipped Citrine + 1 Flux (Crafting 8). | +0.10 ApplyBurnOnHitChance, +0.04 BurnResistance. |
| **Flawless Citrine** | 3x Standard Citrine + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.18 ApplyBurnOnHitChance, +0.08 BurnResistance, +0.05 IncreasedDamageToEnemiesUnderStatusEffects. |

### Gems — Diamond (Itemization.Gem.Diamond)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Diamond** | Champion+ drop, or Mining 14 deep-vein nodes. | +0.08 CriticalHitDamage. |
| **Standard Diamond** | 3x Chipped Diamond + 1 Flux (Crafting 8). | +0.16 CriticalHitDamage, +0.03 BonusDamageToSuperiorEnemies. |
| **Flawless Diamond** | 3x Standard Diamond + 1 Prime Flux (Crafting 18, Alchemy 12). ~27 Champion kills or Mining 14 — the most expensive gem in the game. | +0.30 CriticalHitDamage, +0.05 BonusDamageToSuperiorEnemies. |

### Gems — Emerald (Itemization.Gem.Emerald)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Emerald** | Harvesting 3+ (Blightroot nodes) or any swamp Superior enemy. | +0.05 ApplyPoisonOnHitChance. |
| **Standard Emerald** | 3x Chipped Emerald + 1 Flux (Crafting 8). | +0.10 ApplyPoisonOnHitChance, +0.05 PoisonResistance. |
| **Flawless Emerald** | 3x Standard Emerald + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.18 ApplyPoisonOnHitChance, +0.08 PoisonResistance, +0.04 IncreasedDamageToEnemiesUnderStatusEffects. |

### Gems — Garnet (Itemization.Gem.Garnet)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Garnet** | Hunting 2+ (skinning Superior beasts); drops from any bleeding enemy you finish. | +0.05 ApplyBleedOnHitChance. |
| **Standard Garnet** | 3x Chipped Garnet + 1 Flux (Crafting 8). | +0.10 ApplyBleedOnHitChance, +2 LifePerHit. |
| **Flawless Garnet** | 3x Standard Garnet + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.18 ApplyBleedOnHitChance, +4 LifePerHit, +0.03 CriticalHitChance. |

### Gems — Jade (Itemization.Gem.Jade)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Jade** | Farming 3+ or Woodcutting 3+ (heartwood jade). Never drops in combat. | +0.03 ProficiencyXPBonus. |
| **Standard Jade** | 3x Chipped Jade + 1 Flux (Crafting 8). | +0.06 ProficiencyXPBonus, +0.03 ItemQuantityFind. |
| **Flawless Jade** | 3x Standard Jade + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.12 ProficiencyXPBonus, +0.04 ItemRarityFind, +0.06 ItemQuantityFind. |

### Gems — Lodestone (Itemization.Gem.Lodestone)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Lodestone** | Mining 6+ only (magnetite veins). No enemy drops it — a combat-only player must buy it (Trading). | +0.04 ApplySlowOnHitChance, +0.03 ApplyStunOnHitChance. |
| **Standard Lodestone** | 3x Chipped Lodestone + 1 Flux (Crafting 8). | +0.08 ApplySlowOnHitChance, +0.06 ApplyStunOnHitChance, +0.04 SlowResistance. |
| **Flawless Lodestone** | 3x Standard Lodestone + 1 Prime Flux (Crafting 18, Alchemy 12). Roughly 27 Chipped = Mining 6 grinding, which is why Lodestone builds are late. | +0.14 ApplySlowOnHitChance, +0.10 ApplyStunOnHitChance, +0.06 SlowResistance, +0.06 StunResistance. |

### Gems — Moonstone (Itemization.Gem.Moonstone)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Moonstone** | Cooking 5+ (moon-salt crystallisation) or night-time Harvesting nodes. | +5 Resolve. |
| **Standard Moonstone** | 3x Chipped Moonstone + 1 Flux (Crafting 8). | +12 Resolve, +0.04 StaminaCostReduction. |
| **Flawless Moonstone** | 3x Standard Moonstone + 1 Prime Flux (Crafting 18, Alchemy 12). Cooking-gated, so the party's cook is the party's Moonstone supplier. | +25 Resolve, +0.08 StaminaCostReduction, +0.10 BonusSprintSpeed. |

### Gems — Obsidian (Itemization.Gem.Obsidian)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Obsidian** | Any volcanic node (Mining 1+); cheap and everywhere. | +8 Armor. |
| **Standard Obsidian** | 3x Chipped Obsidian + 1 Flux (Crafting 8). | +18 Armor, +0.04 DecreasedDamageFromEnemiesUnderStatusEffects. |
| **Flawless Obsidian** | 3x Standard Obsidian + 1 Prime Flux (Crafting 18, Alchemy 12). | +35 Armor, -0.03 IncomingDamageMultiplier, +0.08 DecreasedDamageFromEnemiesUnderStatusEffects. |

> **Shipped now (2026-08-18).** Only two grades exist as assets: **Chipped** and **Flawless**. There is no
> Standard grade and no Flux item, so the shipped chain is **3x Chipped -> 1x Flawless**
> (`Recipe_ObsidianFlawless`, Smelt, 20 crafting XP) with the effects above.
> Chipped obsidian drops from **rock at 3%**, next to ObsidianOre at 2% — there is no volcanic node type yet,
> so "cheap and everywhere" is not true in the shipped world. Adding the Standard grade and Flux later slots in
> between without changing either end.
>
> Before this, the obsidian gems had **no source at all** — no loot table, no recipe — which made
> **Stoneword** (see [[#Runewords — 2 gems (ships as flat affixes, zero code)]]) impossible to form
> despite being registered in code.

### Gems — Onyx (Itemization.Gem.Onyx)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Onyx** | Elite+ drop only. There is no gathering path to Onyx. | +0.05 ApplyWeakenOnHitChance. |
| **Standard Onyx** | 3x Chipped Onyx + 1 Flux (Crafting 8). | +0.10 ApplyWeakenOnHitChance, +0.04 IncreasedDamageToEnemiesUnderStatusEffects. |
| **Flawless Onyx** | 3x Standard Onyx + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.18 ApplyWeakenOnHitChance, +0.06 ApplyTerrifyOnHitChance, +0.08 IncreasedDamageToEnemiesUnderStatusEffects. |

### Gems — Opal (Itemization.Gem.Opal)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Opal** | Fishing 5+ (deep-water pearls) or Alchemy 6 synthesis. No combat drop source. | +20 MaxShield. |
| **Standard Opal** | 3x Chipped Opal + 1 Flux (Crafting 8). | +45 MaxShield, +1 ShieldRegenRate. |
| **Flawless Opal** | 3x Standard Opal + 1 Prime Flux (Crafting 18, Alchemy 12). Fishing 5+ gate means a pure melee player must buy Opals from a fisher — the clearest cross-proficiency trade dependency in the gem table. | +90 MaxShield, +1.5 ShieldRegenRate, +0.05 BonusSkillDamage. |

### Gems — Ruby (Itemization.Gem.Ruby)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Ruby** | Drops from any Normal+ enemy and T1 ore nodes (Mining 1+). The floor-currency gem. | +5 Power (flat additive). Exact parity with the shipped UMythicRunewordRegistry::MakeRubyGemAffixes(0). |
| **Standard Ruby** | 3x Chipped Ruby + 1 Flux at a Gem Bench (Crafting 8). | +10 Power (flat additive). MakeRubyGemAffixes(1). |
| **Flawless Ruby** | 3x Standard Ruby (=9 Chipped) + 1 Prime Flux (Crafting 18). Prime Flux is an Alchemy 12 reagent, so a pure-combat player must trade for it. | +20 Power (flat additive). MakeRubyGemAffixes(2). Deliberately single-stat — Ruby is the honest baseline every other gem is priced against. |

### Gems — Sapphire (Itemization.Gem.Sapphire)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Sapphire** | Drops from any enemy in Snow weather at 2x rate; T2 mining nodes. | +0.04 ApplyFreezeOnHitChance. |
| **Standard Sapphire** | 3x Chipped Sapphire + 1 Flux (Crafting 8). | +0.08 ApplyFreezeOnHitChance, +0.04 FreezeResistance. |
| **Flawless Sapphire** | 3x Standard Sapphire + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.15 ApplyFreezeOnHitChance, +0.08 FreezeResistance, +0.04 SlowResistance. |

### Gems — Topaz (Itemization.Gem.Topaz)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Chipped Topaz** | T2 mining nodes; common drop from Superior enemies. | +0.03 AttackSpeed. |
| **Standard Topaz** | 3x Chipped Topaz + 1 Flux (Crafting 8). | +0.06 AttackSpeed, +1 StaminaRegenRate. |
| **Flawless Topaz** | 3x Standard Topaz + 1 Prime Flux (Crafting 18, Alchemy 12). | +0.11 AttackSpeed, +2 StaminaRegenRate, +0.05 StaminaCostReduction. |

### Runewords — 2 gems (conditional / rule-bending)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Frostbind** | 2 sockets. -0.10 AttackSpeed while active. | Sapphire → Sapphire. Your Slow applications also add 20 Freeze buildup, so Deep Freeze (Slow→Freeze) can trigger from a single weapon with no second source. |
| **Kindleveil** | 2 sockets. | Ruby → Citrine. +0.12 ApplyBurnOnHitChance, and while Clear weather is active +0.08 OutgoingDamageMultiplier. |
| **Serpentcoil** | 2 sockets. -15 Armor while active. | Emerald → Emerald. Poison you apply stops decaying for 8s after application (decay 6/sec → 0/sec), so partial buildup banks instead of bleeding away. |
| **Redgrin** | 2 sockets. -0.05 BleedResistance and -0.05 BurnResistance — you become flammable to make them flammable. | Garnet → Ruby. Rupture (Bleed then Burn) multiplier x1.60 → x1.85 for you. The gem order mirrors the reaction order: bleed first, fire second. |
| **Emberlash** | 2 sockets. -0.05 BurnResistance. | Ruby → Garnet. Blood Boil (Burn then Bleed) multiplier x1.35 → x1.55 and its AoE bleed radius +50%. |
| **Bloomrot** | 2 sockets. Your own PoisonResistance -0.08. | Emerald → Citrine. Toxic Bloom (Poison then Burn) multiplier x1.15 → x1.40 and its AoE poison also applies 25 Burn buildup, so the bloom can re-detonate itself once per enemy per 10s. |
| **Cinderrot** | 2 sockets. -0.06 CriticalHitChance. | Citrine → Emerald. There is no Burn→Poison reaction in the table — this word INVENTS one: burning enemies you then poison take 25 Poison buildup per Burn tick, and if Poison completes while Burn is st |
| **Glassfang** | 2 sockets. Non-crit hits deal x0.85 damage. | Amethyst → Diamond. +0.10 CriticalHitChance, +0.25 CriticalHitDamage, and your crits ignore 25% of enemy Armor. |
| **Ironwake** | 2 sockets. -0.15 BonusSprintSpeed. | Obsidian → Opal. +30 Armor, and while Shield > 0 your IncomingDamageMultiplier is x0.80. |
| **Wardlight** | 2 sockets. Your own ShieldRegenRate -25%. | Opal → Moonstone. CO-OP. Your MaxShield is mirrored onto the nearest ally within 15m at 50% value; while that ally holds shield from you, you gain +0.10 OutgoingDamageMultiplier. |
| **Quarrystone** | 2 sockets. -25% Power while active. | Jade → Jade. +0.20 ProficiencyXPBonus, and Mining/Woodcutting/Harvesting nodes have a 10% chance to drop a Chipped gem of a random type. |
| **Tideturn** | 2 sockets. -0.10 CriticalHitChance. | Sapphire → Topaz. +0.08 AttackSpeed, and every 4th hit applies 40 Freeze buildup regardless of ApplyFreezeOnHitChance. |
| **Hollowcall** | 2 sockets. -8 LifePerHit (you give up sustain for spread). | Onyx → Onyx. +0.20 IncreasedDamageToEnemiesUnderStatusEffects, and when a Weakened or Terrified enemy dies the status jumps to all enemies within 8m. |
| **Windgrace** | 2 sockets. -0.10 MaxCooldownReduction (your cap drops). | Amber → Bloodstone. +0.10 CooldownReduction, and each kill refunds 1.5s from both Q and E cooldowns. |
| **Ravenmark** | 2 sockets. -30% HealthRegenRate. | Garnet → Bloodstone. Hitting a Bleeding enemy restores 3x your LifePerHit instead of 1x. |
| **Shardbind** | 2 sockets. -0.10 FreezeResistance. | Sapphire → Lodestone. Freeze then Stun is Shatter — this word raises Shatter x2.00 → x2.35 and extends the surviving stun by 0.75s. |
| **Deepbind** | 2 sockets. -0.10 SlowResistance. | Lodestone → Sapphire. Slow then Freeze is Deep Freeze — this word makes Deep Freeze also apply 40 Stun buildup on the upgrade, so the Frozen target is one hit from Shatter. |
| **Lodefall** | 2 sockets. -0.10 StunResistance. | Lodestone → Obsidian. Rain's stun multiplier x1.25 becomes x1.55 for you, and Slow you apply reduces enemy AttackSpeed an extra 15%. |

### Runewords — 2 gems (ships as flat affixes, zero code)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Emberword** | 2 filled sockets on a Rare+ weapon. | Ruby → Ruby. +15 Power on top of both gems' Power. Two Flawless Rubies = 40 gem Power + 15 = 55 Power from two sockets. |
| **Stoneword** | 2 sockets, both spent on defence. | Obsidian → Obsidian. +45 Armor, -0.04 IncomingDamageMultiplier on top of both gems. |
| **Keenword** | 2 sockets; Amethyst is a Mining 10+ / Elite-drop gem so this is a mid-game unlock despite being length 2. | Amethyst → Amethyst. +0.06 CriticalHitChance, +0.15 CriticalHitDamage. |
| **Thriftword** | 2 sockets on your gathering weapon. | Jade → Amber. +0.10 ProficiencyXPBonus, +0.06 ItemRarityFind, +0.05 CooldownReduction. |

### Runewords — 3 gems (Legendary/Mythic host)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Bloodember** | 3 sockets on a Legendary+ weapon. -25% BurnResistance and you take 5% of your own AoE damage. | Garnet → Ruby → Citrine. Blood Boil's AoE bleed also applies 30 Burn buildup, chaining a second Blood Boil once per enemy per 10s, and its radius doubles. |
| **Shatterspine** | 3 sockets. -0.20 AttackSpeed. | Sapphire → Lodestone → Diamond. Shatter x2.00 → x2.60 with +1.0s stun, and your critical hits against a Frozen enemy auto-apply Stun (no chance roll). |
| **Toxicwake** | 3 sockets. -40 Armor while a cloud is active. | Emerald → Citrine → Emerald. Toxic Bloom leaves a lingering cloud for 6s applying 25 Poison buildup/sec in 6m. In Overcast (poison x1.10) the bloom multiplier becomes x1.30 for you. |
| **Sunderquiet** | 3 sockets. -20% ItemQuantityFind — terrified enemies die scattered and you lose loot. | Onyx → Obsidian → Amethyst. Terrified enemies cannot call reinforcements and take +0.35 IncreasedDamageToEnemiesUnderStatusEffects; you gain +0.08 DodgeChance against Terrified targets. |
| **Kingsbane** | 3 sockets. -30% OutgoingDamageMultiplier against Normal enemies. | Diamond → Ruby → Onyx. +0.40 BonusDamageToSuperiorEnemies, and your first hit on an Elite+ strips one of its monster affixes for 8s. |
| **Emberwarden** | 3 sockets. -50% HealthRegenRate. | Ruby → Obsidian → Ruby. +25 Power, +40 Armor, and when a hit would drop you below 30% Health you detonate 200 Burn buildup on all enemies within 10m (once per 45s). |
| **Harvestcant** | 3 sockets. Weapon deals -40% damage. -0.15 ItemRarityFind. | Jade → Moonstone → Jade. CO-OP + NON-COMBAT. +0.35 ProficiencyXPBonus, and every proficiency XP gain you earn also grants 25% of that amount to every ally within 40m — they gain it, you lose nothing. |
| **Anglerune** | 3 sockets on a weapon that will do nothing in combat. | Jade → Sapphire → Opal. NON-COMBAT. Fishing rare-catch and Farming rare-crop chance +25%; food you cook grants its buff to every ally who eats from your stack at 100% strength (normally self-only); fi |
| **Vowsworn** | 3 sockets. Solo, only the +40 Resolve applies. | Moonstone → Bloodstone → Moonstone. CO-OP. +40 Resolve, and when an ally detonates a reaction you set up (the existing cross-player detonation assist) you BOTH heal 8% MaxHealth and gain +0.12 Outgoin |
| **Stormtithe** | 3 sockets. -0.20 StaminaCostReduction. | Topaz → Amber → Topaz. +0.18 AttackSpeed, +0.15 CooldownReduction, and each ability cast grants +0.05 AttackSpeed stacking to 5, lost when that ability comes off cooldown. |
| **Grimthorn** | 3 sockets. -0.10 CriticalHitChance. | Garnet → Emerald → Garnet. Bleed and Poison on the same enemy each tick at 1.5x, and each tick has a 10% chance to refresh the other's duration. |
| **Deadweight** | 3 sockets. You cannot dodge at all — not reduced, zero. | Obsidian → Bloodstone → Obsidian. +70 Armor, +15 LifePerHit, IncomingDamageMultiplier x0.75. Your DodgeChance is forced to 0. |
| **Sicklesong** | 3 sockets, sickle-locked. -30 Armor. | Emerald → Jade → Garnet on a SICKLE. +0.25 BonusSickleDamage, and harvesting a crop or herb while a Poisoned enemy is within 15m yields double and grants +20% Power for 3s. |
| **Coldforge** | 3 sockets. Your Burn applications are halved. | Sapphire → Obsidian → Amber. Freezing an enemy grants you a shield equal to 10% of MaxShield and refunds 1s of ability cooldown. In Snow (freeze x1.15) the shield is 20%. |

### Runewords — 4 gems (corruption-gated)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Ashmourn** | 4 sockets, which only exist after an item-corruption add-socket. -25% MaxHealth. | Ruby → Garnet → Ruby → Citrine. Burn you apply detonates as Rupture at x1.60 WITHOUT consuming the Bleed — the Bleed persists and can Rupture again. Once per enemy per 6s. |
| **Winterheart** | 4 corrupted sockets. -0.35 AttackSpeed. | Sapphire → Sapphire → Lodestone → Diamond. Deep Freeze applies to ALL enemies within 8m of the target, and a Shatter on any of them refunds 30 Freeze buildup to every other frozen enemy in range. |
| **Plaguecrown** | 4 corrupted sockets. You gain 0 LifePerKill (the plague takes the life instead). | Emerald → Onyx → Emerald → Citrine. Poisoned enemies that die spread full Poison AND Weaken to everything within 12m; Toxic Bloom radius +150%. |
| **Godsplinter** | 4 corrupted sockets. | Diamond → Amethyst → Diamond → Ruby. +0.18 CriticalHitChance, +0.60 CriticalHitDamage. Every critical hit permanently reduces your MaxHealth by 1%, stacking to 20, resetting only on death or a full re |
| **Oathkeeper** | 4 corrupted sockets. Your own ShieldRegenRate -50%. | Moonstone → Opal → Moonstone → Bloodstone. CO-OP. Every ally within 30m shares one pooled Shield; damage to any linked player drains the shared pool first. With 2+ allies linked, every linked player g |
| **Worldroot** | 4 corrupted sockets. Weapon deals -60% damage. | Jade → Jade → Moonstone → Opal. NON-COMBAT. All 12 proficiencies gain XP at +50%; each proficiency milestone reached grants one random Standard gem; Construction placements cost 25% fewer materials. |
| **Tempestclad** | 4 corrupted sockets. Rain's burn penalty also doubles against you: x0.75 → x0.50. | Topaz → Lodestone → Topaz → Amber. Every weather combat modifier on YOUR applications doubles its distance from 1.0: Rain stun x1.25 → x1.50, Snow freeze x1.15 → x1.30, Clear burn x1.15 → x1.30, Overc |
| **Hollowking** | 4 corrupted sockets. -0.15 DodgeChance. | Onyx → Obsidian → Onyx → Diamond. Weaken and Terrify you apply never expire while you stay within 20m of the target; an Elite+ under BOTH takes +0.50 damage from you. |

### Runewords — weapon-family (2 gems, weapon-locked)

| Name | Cost / pattern | Effect |
|---|---|---|
| **Swordsong** | 2 sockets. Dead word on any non-sword — the gems still give their stats, the bonus simply never activates. | Ruby → Amethyst on a SWORD. +0.25 BonusSwordDamage, and every 3rd hit of an unbroken combo grants +0.10 CriticalHitChance for 4s. |
| **Axefall** | 2 sockets. Heavy attacks cost +25% stamina. | Ruby → Obsidian on an AXE. +0.25 BonusAxeDamage, and heavy attacks apply 30 Bleed buildup ignoring ApplyBleedOnHitChance entirely. |
| **Daggerlight** | 2 sockets. -20 Armor. | Amethyst → Topaz on a DAGGER. +0.25 BonusDaggerDamage, and +0.06 CriticalHitChance against enemies under ANY status effect. |
| **Sicklewind** | 2 sockets. -0.05 AttackSpeed. | Emerald → Jade on a SICKLE. +0.25 BonusSickleDamage, and Harvesting/Farming yields +20%. |
| **Spearcall** | 2 sockets. -0.05 DodgeChance. | Topaz → Lodestone on a SPEAR. +0.25 BonusSpearDamage, and Slowed enemies take +0.15 IncreasedDamageToEnemiesUnderStatusEffects from you. |
| **Hammerfall** | 2 sockets. -0.08 AttackSpeed on an already slow weapon. | Obsidian → Lodestone on a HAMMER. +0.25 BonusHammerDamage, +0.10 ApplyStunOnHitChance, and a Stun landed on a Frozen target (Shatter) also knocks the target down for 1.5s. |

### Socket & gem economy rules

| Name | Cost / pattern | Effect |
|---|---|---|
| **Socket count & the 4-gem wall** | Corruption sets FAffixesRuntimeReplicatedData::bCorrupted permanently — no crafting, refining, elevation or affix work on that item ever again. | Weapons/gear roll up to 3 sockets at Legendary/Mythic, accessories up to 2 (FMythicSocketMath::DefaultSocketCountTable). HardCap is 6. Every 4-gem runeword therefore requires USocketsFragment::ServerA |
| **Exact-order, exact-length matching** | — | MatchRuneword requires the pattern to equal ALL filled sockets exactly: same length, same order, no prefixes, no extras. A 3-socket weapon with 2 gems in it matches only 2-gem words; add a third gem a |
| **Gem type tag is grade-agnostic** | — | UMythicGemFragment::GemType must be the TYPE leaf (Itemization.Gem.Ruby), never a grade leaf. Grade lives in the GrantedAffixes values and a new Grade byte. This keeps the shipped {Ruby, Ruby} Emberwo |
| **Grade-gated runewords (MinGradeSequence)** | A 4-gem word costs 4 Flawless gems = ~108 Chipped gems plus 4 Prime Flux. | Add a parallel TArray<uint8> MinGradeSequence to FMythicRunewordPattern (0 = any grade). All 4-gem words require grade 2 (Flawless) in every position; all 3-gem words require grade 1+ in at least the  |
| **Chisel-out (unsocketing)** | Chisels are Crafting 12 + a Prime Flux each. | ServerUnsocketGem already returns the gem type. Content rule: unsocketing at a Gem Bench destroys the GEM and keeps the item; using a Chisel consumable (Crafting 12) destroys the ITEM and keeps the ge |
| **Socket colour restriction** | — | USocketsFragment::RolledSocketColor already colours every rolled socket. Content rule: ~15% of Legendary+ drops roll a colour-restricted socket set (e.g. Itemization.Gem.Ruby only), matched hierarchic |
| **Discovery, never announced** | Nothing mechanical — the cost is that players must experiment or trade knowledge. | Runewords are silent. On first activation, play the existing GC_Item_Corrupted_AddSocket-style cue variant, reveal the name on the tooltip, and record the tag in a per-save DiscoveredRunewords set. Ne |
| **Gem fusion bench** | 9 Chipped per Standard, 27 Chipped per Flawless, plus 4 Flux and 1 Prime Flux. | 3x Grade N of type T + Flux → 1x Grade N+1 of type T. Flux at Crafting 8, Prime Flux at Crafting 18 + Alchemy 12. Fusion is the ONLY way to Flawless — no Flawless gem drops from any enemy. |

## Item rules (trigger affixes)

Three layers sit on an item and they do different jobs:

| Layer | Fragment | What it is | Where it comes from |
|---|---|---|---|
| Numbers | `AffixesFragment` | +10-25% Bonus Dagger Damage | Rolled from a pool |
| Random rules | `TalentFragment` | Whatever the item happened to roll | Rolled from `TalentPool_Default` |
| **Fixed identity** | **`TriggerAffixFragment`** | **What this named item always does** | **Hand-authored, never rolled** |

The third layer is why an Ashen Longsword is an Ashen Longsword no matter what it rolled. Every named
weapon, armour piece, accessory and tool carries one or more authored rules.

A rule is: an event that arms it, gates that must all pass, and a verb. Nothing about it is bespoke
code — the same nineteen fields cover "backstabs bite deeper", "every fifth blow is enormous" and
"mining gives your wind back".

### The roster

**Weapons**

| Item | Rule |
|---|---|
| Bearded Waraxe | Every third strike shoves everything within 4.5m away from the target |
| Twin Fangs | +150% damage from behind. A kill knocks 1.5s off everything cooling down |
| Ironfall Maul | Against a foe above 90% health: +200% damage and a stun. 6s between |
| Reaper's Crescent | Cutting a foe below 30% health mends you. A kill grants +15% attack speed for 5s |
| Thornpike | 1 in 5 strikes drags every enemy within 6m into reach |
| Ashen Longsword | A kill sets fire to everything within 4m. Crits set the target alight |
| Obsidian Blade | Below 35% health, +40 armour for 6s. Crits freeze. A kill shatters into 3 nearby foes |

**Armour**

| Item | Rule |
|---|---|
| Ironbound Cuirass | Every blow taken thickens the plate: +8 armour for 4s, stacking |
| Warden's Helm | Below 30% health, mends you for 60. Once every 25s |
| Strider Greaves | A kill carries you: +20% sprint for 4s |
| Pathworn Boots | Any productive work grants +12% sprint for 15s |

**Accessories**

| Item | Rule |
|---|---|
| Band of Embers | 1 in 5 strikes sets the target alight |
| Hoarfrost Signet | A kill freezes the air within 3.5m |
| Amulet of the Vigil | Being hurt grants +12 armour for 5s — **and 15% of the time slows the nearest person, whoever that is** |
| Bracers of the Hunt | A kill grants +4% crit for 8s. 1 in 10 strikes closes the gap for you |
| Torc of Patience | Every fifth blow lands at +250% |

**Tools** — these are the reason a gathering tool is a build choice.

| Item | Rule |
|---|---|
| Iron Axe | Felling a tree grants +10% proficiency XP for 30s |
| Iron Pickaxe | Mining restores 10 stamina |
| Iron Sickle | Harvesting grants +10% item quantity find for 25s |

### Why these particular rules

They are written to **combine**, not to be individually strong.

- **Grouping enables everything.** Thornpike pulls a pack together; the Waraxe scatters it; Ashen and
  Hoarfrost both hit an area. Carrying a puller alongside an area effect is a build, and nobody
  authored that build — it falls out of two rules sitting next to each other.
- **Crits become elemental.** Ashen and Obsidian both key off crits, so stacking crit chance quietly
  turns into stacking status application, which then feeds [[Reactions and Status Combos]].
- **Gathering feeds combat.** The Sickle's item-quantity buff is read off the **killer's** stats when
  loot rolls. Harvest, then kill something within 25 seconds, and you loot more. Two systems that
  never referenced each other now have a loop between them.
- **One rule is a trap.** The Amulet of the Vigil slows *the nearest person of any faction*. Usually
  that is what hurt you. In co-op it is sometimes your friend. There is no faction sanity pass
  anywhere in this pipeline, deliberately — it is the only reason an item can turn out to be a bad
  item.

### Rules for authoring more

- **Prefer % of the triggering hit to a flat number.** Flat bonus damage is meaningful at level 5 and
  noise at level 50. `BonusDamagePct` stays relevant for the life of the weapon.
- **Gate, do not just add.** A gate is what turns a bonus into something a player builds around.
  Health thresholds, facing, every-Nth and event tags all cost nothing and all change how a fight is
  played.
- **Say the radius out loud.** `NearestOther` and the "around" target modes fall back to a hidden
  1500cm when no radius is authored. Author one.
- **Everything is server-authoritative.** The gate, the RNG roll and every verb run on the authority;
  movement verbs reach clients through ordinary character-movement replication.

## Related

[[Item]] · [[Item Composition]] · [[Talent]] · [[Rune]] · [[Ability]] · [[Enemies]] ·
[[Reactions and Status Combos]] · [[Proficiencies]] · [[Loot]]
