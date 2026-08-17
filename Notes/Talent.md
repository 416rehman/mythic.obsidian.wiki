#gameplay 
Talents are a per-item element that are activated when the item is equipped by the player, and can be triggered depending on the Talent's trigger condition.

Talents can only drop on Legendary and Exotic Items.
Talents are unique to their item type (i.e head, torso, weapons, all have separate talent pools)
Talents can be extracted, and applied to other Legendary items.
Exotic Items have UNIQUE talents, and they cannot be extracted or changed.

Talents are the equivalent of Legendary affixes in Diablo 3, such as `Winter Flurry`: `Enemies killed by Cold damage have a 15–20% chance to release a Frost Nova`.

![](Drawings/_GearItem.svg)
<center>The Item Talent is highlighted RED in this prototype image (The item color is RED, indicating this is an EXOTIC item).</center>

Example Talents:
-   Blaze: Your attacks ignite enemies for 5s.
-   Tempest: Your critical hits summon a lightning bolt that deals 100% damage.
-   Iceheart: You gain a 10% chance to freeze enemies on hit.
-   Thunderfist: Your punches shock enemies and deal 25% extra damage.
-   Frostbite: Your cold attacks have a 30% chance to freeze enemies.
-   Firestorm: Your attacks create a firestorm that deals 50% damage per second.
-   Shadowstep: You teleport behind enemies and deal 30% extra damage.
-   Bloodhound: Your critical hits cause enemies to bleed, dealing 25% damage over 5s.
-   Deathmark: Your critical hits mark enemies for death, increasing all damage done to them by 10% for 5s.
-   Skybreaker: Your critical hits call down a meteor, dealing 200% damage in an area.
-   Steelclaw: Your attacks have a 10% chance to disarm enemies.
-   Bloodlust: Your attacks heal you for 10% of the damage dealt.
-   Steelheart: You gain 10% increased armor.
-   Poisonbite: Your attacks have a 30% chance to poison enemies, dealing 10% damage per second for 5s.
-   Stonefist: Your punches turn enemies to stone for 5s.
-   Windblade: Your attacks have a 20% chance to knock enemies back.
-   Infernobolt: Your critical hits release a bolt of fire that deals 150% damage.
-   Icebolt: Your critical hits release a bolt of ice that deals 100% damage and slows enemies.
-   Thunderbolt: Your critical hits release a bolt of lightning that deals 200% damage.
-   Flamelash: Your critical hits release a wave of fire that deals 50% damage in an area.
-   Frostnova: Your cold attacks have a 15% chance to release a frost nova that deals 100% damage and slows enemies.
-   Shadowstrike: Your critical hits release a wave of darkness that deals 50% damage in an area.
-   Bloodsurge: Your critical hits increase your attack speed by 20% for 5s.
-   Deathwish: Your critical hits increase your damage dealt by 25% for 5s.
-   Skyfall: Your critical hits summon a meteor that deals 300% damage in an area.
-   Steelgaze: Your critical hits have a 20% chance to stun enemies.
-   Poisoncloud: Your attacks leave a poison cloud that deals 20% damage per second for 5s.
-   Stonegaze: Your critical hits have a 20% chance to petrify enemies.
-   Windshear: Your attacks have a 30% chance to knock enemies back and interrupt their actions.

---

## Full catalogue

Talents are innate to high-rarity weapons. You do not pick them, you find the weapon — so they can be stranger and more build-defining than runes.

**51 designs. 23 can be authored with the systems that exist today; 28 need new code.** "Needs code" means a plain attribute modifier cannot express it — usually a trigger, a stacking counter, or a conditional.

| Name | Effect | Build | Works with | Status |
|---|---|---|---|---|
| **Anvilfall** | BonusHammerDamage +0.40, ApplyStunOnHitChance +0.30, DamagePerHit +25, AttackSpeed -0.20. | Shatter Co-op - the stun half | The dedicated Stunned supplier for Shatter (x2.00) - hand it a Shatterpoint Oath or Snowbound Executioner partner and the apex combo is on demand. Rai | ready |
| **Bloodwake Reaper** | On kill, a 600cm pulse applies 60 Bleed buildup to every enemy in range and grants you +0.15 AttackSpeed for 5s, stacking to 3. | Blood Boil Spread - pack momentum | Every kill pre-loads the pack for a Blood Boil detonation, so it is the natural partner talent to Sunwrought's Burn; Cleave and Nova convert the attac | ready |
| **Bulwark's Grudge** | Armor +120, MaxShield +300, ShieldRegenRate +15, AttackSpeed -0.25, BonusSprintSpeed -0.15. | Retaliation Tank - the immovable object | Ironhide, Bulwark and Block build the same wall; it is the chassis Ironhusk Reprisal, Eclipse Tithe and Thornbound Ward all want to sit on, and it is  | ready |
| **Coldblooded Ledger** | FreezeResistance +0.60, StunResistance +0.40, SlowResistance +0.35, FreezeBuildup -0.40, DodgeChance -0.10. | Anti-Control Anchor - Champion-affix counter | The dedicated answer to the Frozen monster affix and to Champion crowd control; in co-op it lets you stand inside an ally's Long Winter or Frostbitten | ready |
| **Executioner's Weight** | DamagePerHit +45, CriticalHitDamage +0.50, AttackSpeed -0.30, StaminaCostReduction -0.20. | Statusless Purist - per-hit maximalist | The purest expression of the slow-heavy chassis: Executioner, GiantSlayer and Opportunist perks plus crit-damage suffixes all multiply the same enormo | ready |
| **Gloomtithe** | While Environment.Weather.Overcast, every hit has a 0.35 chance to apply 100 Poison buildup outright (threshold in one hit). Enemies killed while Poisoned roll one extra loot attem | Weather Nomad - overcast harvester | Overcast multiplies poison x1.10; Venomancer perk plus this makes Poisoned effectively permanent on a pack, which is exactly the Toxic Bloom precondit | ready |
| **Grave Tithe** | Your HealthRegenRate and LifePerHit are set to 0. In exchange, LifePerKill +90. | Sustain by Slaughter - momentum survivalist | Turns pack clearing into a healing engine alongside Bloodwake Reaper, Culling Tide and Cleave; Executioner perk shortens the gap between heals. It is  | ready |
| **Hollow Crown** | ItemRarityFind +0.35, ItemQuantityFind +0.25, Resolve +15, MaxHealth -250. | Greed - glass-cannon treasure hunter | TreasureHunter perk multiplies the same axis; Culling Tide and Bloomwright turn farm speed into throughput; Gloomtithe's poisoned-kill loot roll stack | ready |
| **Last Ember** | While below 35% Health: AttackSpeed +0.35, LifePerHit +18, ApplyBurnOnHitChance +0.35. You permanently take +10% incoming damage. | Berserker - low-health comeback carry | Unbreakable and Vampiric perks are what make the window survivable; the burn chance turns the panic window into a Rupture setup with a Bleed prefix. T | ready |
| **Painbearer** | OutgoingDamageMultiplier +0.45, IncomingDamageMultiplier +0.25, LifePerHit +12. | Statusless Purist - unconditional glass cannon | The simplest, most universally strong damage talent in the pool - no condition, no weather, no partner - which makes it the correct baseline every oth | ready |
| **Plaguewarden** | PoisonResistance +0.50, BurnResistance +0.30, PoisonBuildup -0.40, BurnBuildup -0.30, IncreasedDamageToEnemiesUnderStatusEffects +0.35, DecreasedDamageFromEnemiesUnderStatusEffects | Afflictionist - the field medic's blade | Lets you fight inside your own Toxic Bloom cloud (300cm) and a partner's Bloomwright field (500cm) without dissolving, while the damage-vs-afflicted l | ready |
| **Runner's Debt** | BonusSprintSpeed +0.35, MaxStamina +60, StaminaRegenRate +8, StaminaCostReduction +0.25, MaxHealth -200. | Skirmisher - kiting and traversal | Windrunner, Evasive and Quickened perks plus Evade and DashStrike make this the highest-uptime mobility build; it is what funds Skysunder's distance s | ready |
| **Scholar's Blade** | ProficiencyXPBonus +0.40, BonusSkillDamage +0.30, CooldownReduction +0.15, DamagePerHit -15. | Skill Rotation - ability-centric caster | Scholar and Attuned perks plus the skill-damage weapon suffix all push the same number; Nova, Cleave and DashStrike become the primary damage source r | ready |
| **Serpent's Patience** | BonusSickleDamage +0.35, ApplyPoisonOnHitChance +0.40, PoisonResistance +0.30, DamagePerHit -10. | Toxic Bloom Crowd - attrition poisoner | Venomancer perk plus Overcast (poison x1.10) makes Poisoned permanent, which is exactly the Toxic Bloom precondition; the PoisonResistance keeps you a | ready |
| **Snowbound Executioner** | While Environment.Weather.Snow: ApplyFreezeOnHitChance +0.30 and Frozen targets take +25% damage from you. | Weather Nomad - blizzard skirmisher | Snow multiplies freeze x1.15 and adds Slow for free, which chains straight into Deep Freeze; Frostbite perk pushes it further; Executioner perk covers | ready |
| **Spearpoint Doctrine** | BonusSpearDamage +0.35, CriticalHitChance +0.12, BonusSprintSpeed +0.15, Armor -40. | Skirmisher - reach and repositioning | Windrunner and Evasive perks plus DashStrike make hit-and-run actually viable; Opportunist and Duelist reward the isolated single target the reach let | ready |
| **Stormcaller's Toll** | While Environment.Weather.Rain is active: +0.35 OutgoingDamageMultiplier and ApplyStunOnHitChance +0.25. While Environment.Weather.Clear: -0.15 OutgoingDamageMultiplier. | Weather Nomad - rain-chasing stunlocker | Rain already multiplies stun x1.25 and adds Slow, so the +0.25 stun chance compounds twice; hand the resulting Stunned target to a Shatterpoint Oath p | ready |
| **Sunwrought** | While Environment.Weather.Clear: ApplyBurnOnHitChance +0.40 and hits vs Burning targets deal +30%. While Environment.Weather.Rain: ApplyBurnOnHitChance -0.20. | Weather Nomad - clear-sky pyromancer | Clear already multiplies burn x1.15, so this is the highest burn-uptime talent in the game; it is the Burning half of both Rupturewake and Blood Sermo | ready |
| **Tempo Sigil** | AttackSpeed +0.25, StaminaCostReduction +0.20, BonusDaggerDamage +0.30, CriticalHitDamage -0.25. | Dagger Flurry - buildup-rate applier | Status buildup decays 6/sec, so raw hit RATE is the real status stat - this is the best chassis in the game for stacking Apply-on-hit prefixes past th | ready |
| **Tidewalker's Bargain** | While Environment.Weather.Rain: HealthRegenRate +20 and StaminaRegenRate +8. While Environment.Weather.Snow: IncomingDamageMultiplier +0.15. | Weather Nomad - storm-season survivalist | The sustain partner to Stormcaller's Toll - the same weather that makes you hit harder keeps you standing; Unbreakable perk and the stamina regen turn | ready |
| **Unbroken Vow** | You can no longer apply ANY status effect - all eight Apply*OnHitChance are forced to 0. In exchange: +0.45 OutgoingDamageMultiplier and +0.35 CriticalHitDamage. | Statusless Purist - pure-damage duelist | The cleanest crit chassis in the game: Duelist, Executioner, GiantSlayer and Opportunist perks plus crit-chance and crit-damage suffixes all multiply  | ready |
| **Verdant Reap** | ProficiencyXPBonus +0.30, BonusSickleDamage +0.25, ItemQuantityFind +0.15, Power -15. | Harvester - gathering and combat hybrid | Scholar perk and the world's proficiency systems (Farming, Harvesting, Alchemy) mean this weapon levels you while you fight; pairs with Serpent's Pati | ready |
| **Woodsman's Grudge** | BonusAxeDamage +0.35, ApplyBleedOnHitChance +0.45, BleedResistance +0.25, DodgeChance -0.05. | Rupture Burst - the bleed half | The most reliable Bleeding supplier in the set, which is the precondition for Rupture (x1.60), Blood Boil (x1.35) and Brittle (x1.45) all at once - it | ready |
| **Assassin's Arithmetic** | Your first hit on a target that has taken no damage this encounter deals x2.2 and applies 100 buildup of a random status. Every subsequent hit on that same target deals -10%. | Ambusher - opener specialist | Instantly seeds a status at threshold, which means an ally can detonate a reaction on the FIRST exchange - the fastest Shatter or Rupture setup in the | needs code |
| **Beacon of the Vanguard** | When an ally within 1000cm drops below 40% Health they gain 300 Shield and you gain +0.20 AttackSpeed for 10s. 45s cooldown. | Support Aura - the emergency seat | The safety net that makes a partner's Last Ember or Painbearer build actually playable, and the AttackSpeed kickback means saving them is also your da | needs code |
| **Blood Sermon** | Your Blood Boil reactions (Burning+Bleeding, x1.35 + Bleed in 250cm) spread in 400cm instead and apply 70 Bleed buildup instead of the default. Each enemy newly bled by the spread  | Blood Boil Spread - pack-clearing bruiser | Cleave and Nova to seed Burn across a pack first; Kindling perk for the Burn half; Vampiric perk turns the spread into a heal engine; pays an assist e | needs code |
| **Bloomwright** | Your Toxic Bloom reactions (Poisoned+Burning) seed Poison in 500cm instead of 300cm and apply 80 buildup. Each enemy poisoned by a bloom grants +0.02 ItemQuantityFind for 30s, stac | Toxic Bloom Crowd - farm-speed cultivator | Venomancer perk plus Kindling to hold both halves; Overcast (poison x1.10) is the farming weather; TreasureHunter perk and Hollow Crown compound the s | needs code |
| **Ceaseless Rotation** | Casting a skill reduces the cooldown of your OTHER skill by 2.5s. Nova and Cleave refund 8 Stamina per enemy hit. | Skill Rotation - two-button engine | With two active skills (Q/E) this converts them into a self-sustaining loop; Quickened and Attuned perks plus Scholar's Blade make it near-permanent u | needs code |
| **Choirbreaker** | Landing a critical hit on an Elite-tier-or-above enemy suppresses its monster affixes (Molten, Frozen, Shielded, Vortex) for 8s. You deal -15% to Normal-tier enemies. | Tier Hunter - affix-stripping co-op enabler | Scales with regional danger - the wider the affix budget, the more this is worth, so it gets better exactly where the game gets harder. GiantSlayer pe | needs code |
| **Chorus of Nine** | +0.12 OutgoingDamageMultiplier and +0.10 CooldownReduction for each ally within 2500cm (two allies = +0.24 / +0.20). While no ally is in range you instead take -0.10 OutgoingDamage | Party Carry - the co-op damage seat | The designed passenger for Warden's Chorus and Beacon of the Vanguard; the CDR half makes Ceaseless Rotation and Nova spam viable in groups, and every | needs code |
| **Cinderlung** | +0.05 OutgoingDamageMultiplier for each Burning enemy within 800cm, capped at +0.40. While any enemy within 800cm is Burning you lose 3% of MaxHealth per second. | Burn Aura Brawler - the self-immolator | Kindling perk plus Sunwrought keeps the pack alight; Blood Sermon's spread and Nova are how you get to the +0.40 cap fast; Clear weather (burn x1.15)  | needs code |
| **Culling Tide** | +0.80 damage against Normal-tier enemies, and Normal enemies below 20% Health die instantly when struck. -0.20 damage against Elite tier and above. | Farm Speed - trash annihilator | The clear-speed engine for Bloomwright and Hollow Crown farming runs; Cleave and Nova turn the execute into pack deletion; TreasureHunter and ItemQuan | needs code |
| **Detonator's Pact** | When an ALLY triggers any reaction that consumes a status YOU applied, both of you gain +0.25 CriticalHitChance for 4s, and your cross-player assist pays double. | Support Aura - the setup specialist | Rewards the exact play the reaction matrix was built for - you apply, they detonate. Works with all six reactions, so it never forces one element; str | needs code |
| **Duelist's Verdict** | +0.40 OutgoingDamageMultiplier while exactly one enemy is within 1200cm. -0.20 while three or more are. | Statusless Purist - isolation fighter | Duelist perk, Block ability and Spearpoint Doctrine's mobility all serve the same fantasy of choosing your fight; it is the highest single-target mult | needs code |
| **Eclipse Tithe** | While your Shield is full, every hit you land is treated as a critical, but your CriticalHitDamage is halved for the duration. | Retaliation Tank - guaranteed-crit bulwark | Extends the TotalEclipse family: turns every on-crit proc in the game into a guaranteed one, so it is the single best host for Emberchain, Choirbreake | needs code |
| **Emberchain** | Critical hits chain Burn to up to 3 additional enemies within 500cm, each hop dealing 60% of the previous hop's damage and applying 45 Burn buildup. | Blood Boil Spread - crit-driven burn propagation | The CHAIN descriptor already exists in the frozen contract (BounceCount / FalloffPerBounce / ChainRadius); Eclipse Tithe's guaranteed crits or a crit- | needs code |
| **Frostbitten Oath** | You are permanently Slowed (BonusSprintSpeed -0.20). Your Freeze applications ignore 50% of the target's FreezeResistance, and Frozen enemies within 600cm of you take 8 damage per  | Shatter Co-op - the immovable freezer | The resistance pierce is the only answer to Champion and Boss FreezeResistance, which is precisely where Shatter's x2.00 is worth the most - hand it t | needs code |
| **Giant's Errand** | Against Elite, Champion and Boss tiers your hits ignore 30% of Armor and gain +0.60 CriticalHitDamage. Against Normal enemies you deal -25%. | Tier Hunter - Boss and Champion specialist | GiantSlayer perk and the BonusDamageToSuperiorEnemies suffix stack on the same axis; the armor pierce is what lets Rupturewake's x1.85 window actually | needs code |
| **Hoarfrost Verdict** | Brittle reactions you cause (Frozen+Bleeding) resolve at x1.70 instead of x1.45 and strip 25% of the target's Armor for 6s. | Brittle Assassin - armored-target specialist | Frostbite perk plus a Bleed-on-hit prefix is the whole engine; Snow (freeze x1.15) makes the Frozen half nearly free. The armor strip is what lets a d | needs code |
| **Ironhusk Reprisal** | While Shield > 0 you take -25% damage, and 15% of all damage you deal is converted into Shield. When your Shield is broken by a hit, it detonates for 250 damage in 400cm. | Retaliation Tank - shield-cycling brawler | Bulwark and Ironhide perks plus Block ability make the shield an actual resource loop rather than a buffer; the break detonation is the only AoE a pur | needs code |
| **Lone Wolf's Verdict** | While no ally is within 3000cm: +0.30 OutgoingDamageMultiplier and DodgeChance +0.20. | Solo Specialist - the deliberate mirror of Chorus of Nine | The solo player's answer to every co-op talent in this pool - it pairs with Unbroken Vow, Duelist's Verdict and Evasive into a completely self-suffici | needs code |
| **Phase Debt** | Every 6s your next hit teleports you behind a random enemy within 900cm and is a guaranteed critical. For 1.5s afterwards you take +50% damage. | Brittle Assassin - repositioning executioner | Extends the Flicker family: Opportunist perk (behind-target bonus) fires on every single guaranteed crit, and any on-crit talent - Emberchain, a crit- | needs code |
| **Reliquary Edge** | Each kill has a 0.20 chance to permanently grant this weapon +2 Power, stacking to +60. All accumulated stacks are lost when the weapon is unequipped. | Greed - long-session snowball | Rewards committing to one weapon for a whole session, which is the payoff structure a talent-on-drop system should have; Culling Tide, Bloodwake Reape | needs code |
| **Rupturewake** | When YOU trigger Rupture (Bleeding+Burning, x1.60, both consumed) the target instantly regains 55 Bleed buildup and 45 Burn buildup, and your next Rupture on that target within 6s  | Rupture Burst - single-target boss deleter | Kindling perk and any Burn-on-hit prefix keep the re-armed burn alive; Clear weather (burn x1.15) makes the 45 refunded buildup cross threshold in one | needs code |
| **Shatterpoint Oath** | While this weapon is drawn, allies within 1500cm gain ApplyStunOnHitChance +0.20. When an ALLY triggers Shatter (Frozen+Stunned, x2.00) on a target YOU froze, you gain +0.25 Outgoi | Shatter Co-op - the freeze half of the apex combo | The single strongest co-op talent in the set: you supply Frozen, the aura supplies your partner's Stun, and Shatter's x2.00 lands with the stun still  | needs code |
| **Skysunder** | Evade and DashStrike end in a 700cm slam that applies 70 Stun buildup. The slam's damage scales with distance travelled, up to +100% at 1500cm. | Mobility Bruiser - gap-closing controller | Extends the Skyfall family without duplicating it: Windrunner and Evasive perks, plus Quickened's cooldowns, mean a slam every few seconds; the 70 Stu | needs code |
| **Stillblade Covenant** | If you do not attack for 2.5s, your next hit deals x3.0 and cannot be dodged. While charged you take +20% damage. | Rupture Burst - patient heavy hitter | The single biggest one-hit multiplier in the set, which makes it the perfect Rupture (x1.60) or Shatter (x2.00) DETONATOR - one charged strike on a pr | needs code |
| **The Long Winter** | Your Deep Freeze conversions do not consume the Slow - the target ends the conversion both Slowed AND Frozen. 10s internal cooldown per target. | Deep Freeze Control - lockdown enabler | Snow (freeze x1.15, applies Slow) and Rain (stun x1.25, applies Slow) both feed it for free. The surviving Slow means the target re-enters Deep Freeze | needs code |
| **Thornbound Ward** | 25% of damage you take is returned as a 500cm pulse applying 40 Bleed buildup to everything around you. | Retaliation Tank - passive pack seeder | Ironhide, Bulwark and Block turn the incoming damage into a resource; the Vortex monster affix pulling a pack onto you is a jackpot rather than a deat | needs code |
| **Warden's Chorus** | Allies within 2000cm gain +0.15 OutgoingDamageMultiplier and +6 HealthRegenRate. You gain nothing from this talent while no ally is in range. | Support Aura - the party seat | Pure co-op multiplier: it makes a Chorus of Nine carry hit harder and keeps a Last Ember berserker alive inside their own low-health window. Attuned p | needs code |
| **Widowmaker's Ledger** | +0.10 OutgoingDamageMultiplier for each DISTINCT status currently on the target (Burn, Bleed, Poison, Slow, Freeze, Stun), capped at +0.40. Against a target with no status at all y | Afflictionist - the status-stacking generalist | Wants every Apply-on-hit prefix at once and pairs with the damage-vs-afflicted suffix and Venomancer/Kindling/Frostbite together. In co-op it is the b | needs code |

---

## Authored talents

16 talents built, on top of the 4 that already existed. Pool is 20.

A talent is granted by the weapon, so it should do something an **[[Affixes|affix]] cannot**. A
talent that is just "+35% axe damage" is an affix wearing a costume. Every one below fires on an
event instead.

They reuse the proc system (`FMythicTriggerSpec`), same as trigger [[Rune|runes]] — so they took
no new code.

### Condition-gated

The interesting ones. The proc gate can require **weather, time of day or season**, so a weapon
can be asleep most of the time and terrifying under the right sky.

| Talent | Only when | Does | Rarity |
|---|---|---|---|
| Stormcaller's Toll | Rain | 25% on hit — Stun | Epic |
| Sunwrought | Clear | 30% on hit — Burn | Epic |
| Snowbound Executioner | Snow | 28% on hit — Freeze | Epic |
| Gloomtithe | Overcast | 35% on hit — Poison, full threshold in one hit | Legendary |
| Nightfeeder | Night | 45% on kill — Bleed within 5.5m | Legendary |
| Dawnbreaker | Morning | 40% on crit — Burn | Epic |
| Winter's Due | Winter | 30% on hit — Freeze | Legendary |
| Harvest Reaper | Autumn | 40% on kill — Poison within 5m | Epic |

This is the best emergence-per-effort in the whole item system. A Sunwrought sword is a different
weapon at noon than in the rain, and [[Weather and Combat|weather already changes damage]] on top
of that — so Clear weather boosts burn **and** switches the talent on. Two systems agreeing
without either knowing about the other.

Winter's Due and Harvest Reaper are season-gated, which means a weapon can be genuinely
out of season. That is a strong pull toward keeping a second loadout.

### Always on

| Talent | Fires on | Does | Rarity |
|---|---|---|---|
| Bloodwake Reaper | kill | 40% — Bleed within 6m | Legendary |
| Emberwake | kill | 35% — Burn within 5m | Epic |
| Winterkiller | kill | 30% — Freeze within 5m | Legendary |
| Opening Wound | crit | 50% — Bleed | Rare |
| Skullcracker | crit | 25% — Stun | Legendary |
| Hoarfrost Edge | crit | 30% — Freeze | Epic |
| Thornmail Oath | taking damage | 30% — Bleed within 3.5m | Epic |
| Wyrdward | **your death** | Stun everything within 7m | Mythic |

`MinRarity` gates each talent, so a Common weapon never rolls Wyrdward.

### Not built: stat talents

The design set also had weapon-class stat talents — "+35% axe damage, +45% bleed on hit,
−5% dodge". Those were **not** authored as talents on purpose. The talent system grants an
ability, not an effect, and more importantly a flat stat bonus is what affixes are for. Those
designs are better as guaranteed core affixes on the weapon.

## Related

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

Still missing, and worth building: `CheatDeath`, `SummonMinion`, and a conditional damage multiplier inside the damage
execution (`DamageAmp`).

Gates: `ProcChance`, `bRequiresCrit`, `EveryNthTrigger`, `TargetHealthBelowPct`, `TargetHealthAbovePct`,
`SelfHealthBelowPct`, `RequiredWorldTags`, `TargetTagQuery`, `InternalCooldownSeconds`.

## Live — data-authored (18)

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
