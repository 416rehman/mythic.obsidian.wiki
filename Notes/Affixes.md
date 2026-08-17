#gameplay

# Affixes

Affixes are the random modifiers rolled onto gear. They are what makes one axe different from
another axe.

Distinguish from the neighbours:

- **Affix** — rolled, random, on any item. This note.
- [[Talent]] — a fixed passive built into a high-rarity weapon. Not rolled per drop.
- [[Rune]] — a passive you slot on your character, not on an item.
- **Monster affix** — the elite modifiers on enemies. Same word, different system. See [[Enemies]].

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

It is also the item-level echo of the `Opportunist` [[Rune|rune]], which means a player who found
that weapon has a reason to build into that rune, and vice versa.

---

## Crafting reads the same pool

Three verbs all read the affix pool, so authoring one asset lights up all of them:

- **Add affix** — rolls a new one onto an item.
- **Upgrade tier** — bumps an existing affix up a tier. Honed becomes Masterwork.
- **Corruption** — the gamble. See [[Item]] and the corruption outcome table.

That is why tier names matter for crafting too: "Honed → Masterwork" is a readable result. "+3
Power" is not.

---

## Rules worth keeping

- **A tier with weight 0 can never be picked.** Silent dead content.
- **Do not empty both the legacy affix map and the core affixes** on an item's fragment. The
  asset check errors out. Adding the tiered pool is additive and safe.
- Chance attributes clamp to 0–1, so roll ranges are fractions.

## Still to do

- Only weapons have a pool. Armour and accessories need their own, with defensive affixes.
- `JohnsWeapon` has no affix fragment at all, so it can never roll anything.
- No affix pool covers armour or accessories yet.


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
| **Vital / Stalwart / Titanic (prefix)** | Additive MaxHealth +40 / +90 / +160 (base 500). Slots: Chest, Belt, Amulet, Ring. Tiers: iLvl 1 w10, iLvl 25 w4, iLvl 50 w1, LevelScaling 1.2. | Any survival build / Champion+ content | Raw health is the only defense that scales against every damage type including status ticks, so it is the correct partner to Plated for deep-danger re | ready |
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

## Related

[[Item]] · [[Item Composition]] · [[Talent]] · [[Rune]] · [[Ability]] · [[Enemies]] ·
[[Reactions and Status Combos]]
