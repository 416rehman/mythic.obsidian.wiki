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

---

# Catalogue v2 â€” 230 talents

*Supersedes the earlier draft lists on this page. Every talent below bends a rule â€” none is a flat stat. Written
against the proc vocabulary above, so most are a row of data rather than new code. Rarity is a promise: Rare smooths
play, Epic shapes it, Legendary changes it, Mythic is why you keep the weapon.*

**Reading the table.** *Effect* is the mechanic. *Synergy* names what it wants to be paired with â€” talents are meant
to combine, and the ones that only work alone are the weak ones.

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
| Triplet | Epic | Every third strike hits three times for a third each. | Status appliers â€” three buildup applications, not one |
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
| Transfusion | Legendary | Healing yourself heals the nearest ally the same. | Co-op support â€” and it still works solo, on you |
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

Make a target worse rather than your hit bigger. These are the co-op and setup talents â€” and every one still functions solo.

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

## Counts

| Section | Talents |
|---|---|
| Execute and opening | 14 |
| Rhythm and counting | 14 |
| Brinkmanship | 14 |
| Sustain and lifesteal | 12 |
| Ramping stacks | 14 |
| Cooldown and uptime | 12 |
| Chain, ricochet and spread | 14 |
| Retaliation and thorns | 12 |
| Mobility and repositioning | 12 |
| Status hunters | 16 |
| Status appliers | 14 |
| Weather, time and season | 14 |
| Crit architecture | 12 |
| Weapon family identity | 14 |
| Defence and mitigation | 14 |
| Anti-elite and boss | 10 |
| Greed and magic find | 12 |
| Proficiency and the world | 12 |
| Summons and spectacle | 12 |
| Curses and amplification | 12 |
| Mythic capstones | 12 |
| **Total** | **272 rows — 257 distinct talents.** The 15 Mythic capstones are listed twice: once in their own archetype and once in section 21. |

## How this holds together

Nothing here is a lone effect. The set is built as loops:

- **Appliers feed hunters.** Section 11 exists to make section 10 pay. Hoarfrost Edge is worth little until
  Shatterpoint is on the other weapon.
- **Rhythm feeds everything.** A talent that fires every Nth strike is worth more on a fast weapon, so Tempo Sigil and
  Momentum quietly raise the value of half the catalogue.
- **Brinkmanship needs insurance.** Red Mist and Martyr's Crown are unplayable without Death's Door, Unbreakable or
  Second Heart. That pairing is the build.
- **Ramps need survival.** Warlord's Tally and Gathering Storm only pay if you live, which pulls a damage player
  toward defensive talents rather than away.
- **Solo is never the weak option.** Lone Wolf and Pack Leader explicitly reward playing alone, and every co-op-flavoured
  talent (Transfusion, Crownfall, Hex of Frailty) still does its full job with no allies present â€” it just does it to you.
  See [[Build Systems]].

## Cut list

The nine weather-plus-status talents currently in the project collapse into section 12, which does the same job with
distinct identities. Bloodwake Reaper is Emberwake, Winterkiller is Winter's Due, and Skullcracker has no rule behind
it. Replace, do not keep.

