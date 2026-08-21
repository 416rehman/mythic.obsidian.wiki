#gameplay

# Mythic Items

Mythic is the top rarity: Common, Rare, Epic, Legendary, **Mythic**.

Every Mythic is **named** and carries one **unique talent** that appears on no other item. That talent is the reason to chase it.

Three rules hold across the whole set:

1. The talent must **change how you play**, not raise a number. If you cannot describe a build that only exists because this item exists, it is not a Mythic.
2. Every Mythic has a **real drawback**. Power with a cost is a decision. Power without one is a checklist.
3. They are found, not bought. See [[Build Systems]].

**109 items designed.** "Needs code" means the talent cannot be expressed with attribute modifiers alone.

> **Perks are retired — 2026-08-20.** The **Works with** and **Drawback** lines throughout this note
> name *perks*: Kindling, Frostbite, Venomancer, Opportunist, GiantSlayer, Executioner, Duelist,
> Warbringer, Ironhide, Bulwark, Vampiric, Unbreakable, Evasive, Windrunner, Quickened,
> TreasureHunter, Scholar, Attuned. **There is no Perk system.** The canonical build systems are
> Abilities, Runes, Talents, Affixes, Proficiency unlocks, Mythic items and Incantations — see
> [[Build Systems]]. [[Rune|Runes]] took over the slot mechanic; the C++ still says `PerkComponent`,
> which is naming debt, not a second system. There are also **no gear sets** — where a build note
> below says "the whole gear set" or "a full support accessory set" it means a loadout, not a set
> bonus.
>
> Those eighteen names do still exist as `Perk.*` identity tags in `Config/DefaultGameplayTags.ini`,
> and none of the 210 authored runes carries any of them. **NEEDS REVIEW:** which rune (if any)
> replaces each named perk is recorded nowhere. Read every "perk" below as a build role, not as a
> system that exists.
>
> **NEEDS REVIEW — name collision.** Two different items are both called **Cairnbreaker**: an Axe
> (Fault Line — detonates Shatter on Frozen enemies) and a Hammer (The Long Wind — banks Weight
> stacks for one loaded swing). Every cross-reference to "a Cairnbreaker" elsewhere in this note is
> therefore ambiguous. One of them needs renaming.

---

## Swords, Axes and Daggers

### Meridian, the Held Breath

*The duellist Meridian never took a second step in her life. She never needed one.*

- **Slot:** Weapon — Sword (one-hand)
- **Stillwater:** While you do not move, Meridian gains 1 Stillwater every 1.0s, max 5. Any movement input (step, sprint, dodge) empties the meter to 0 instantly — blocking and attacking in place do NOT. Your next landed attack consumes ALL Stillwater: +30% CriticalHitDamage per stack (max +150%) and applies 20 Slow buildup per stack. At 5 stacks the hit deposits exactly 100 Slow buildup, which is a guaranteed Slow application on a single swing.
- **Also rolls:** Power +52, DamagePerHit +34, CriticalHitChance +0.18, CriticalHitDamage +0.45, BonusSwordDamage +0.30, Armor +40, StunResistance +0.25, Resolve +12
- **Build:** The turret duelist. You root yourself in a doorway or chokepoint, hold Block to charge Stillwater without losing it, and answer every enemy commit with one loaded swing. It is the only build in the game where standing perfectly still is the damage rotation, and the only single-hit source of a guaranteed 100 Slow buildup.
- **Works with:** 5-stack Slow is a one-swing Deep Freeze primer — a partner running Frostbite (or Snow weather at freeze x1.15) converts it to Frozen, which opens Shatter (x2.00) or Brittle (x1.45). Block is the natural E slot since holding it charges the meter. Duelist and Opportunist both pay out on the loaded swing; Ironhide and Bulwark cover the fact that you refuse to move.
- **Drawback:** BonusSprintSpeed is overridden to 0 and dodge stamina cost is +50% while equipped. Any repositioning zeroes the meter, so kiting, adds, and Vortex-affix Elites that drag you are direct counters. You are choosing to be a stationary object in an open world.
- **Status:** needs code

### Vowbreaker

*An oath is only broken once. After that it is merely shared.*

- **Slot:** Weapon — Sword (one-hand)
- **Oathshare:** When you hit an enemy carrying a status effect applied by ANOTHER player, Vowbreaker copies that status's current buildup onto up to 3 enemies within 8m at 60% value (ICD 4s). Additionally, whenever a reaction you did not personally start detonates within 12m of you, gain +20% OutgoingDamageMultiplier for 6s (refreshes, does not stack).
- **Also rolls:** Power +44, DamagePerHit +28, AttackSpeed +0.20, BonusSwordDamage +0.25, ApplyWeakenOnHitChance +0.30, MaxShield +120, ShieldRegenRate +14, CooldownReduction +0.10
- **Build:** The co-op propagator. Your partner is the applicator; you are the distribution network. One Venomancer poison stack becomes four, and the whole pack crosses the Toxic Bloom threshold on the same tick. Solo you are a competent Weaken sword; in a duo you triple the group's reaction surface without ever pressing an ability.
- **Works with:** Copies whatever the party runs: a Kindling burn partner sets up mass Rupture (Bleed→Burn x1.60), a Venomancer partner sets up mass Toxic Bloom (x1.15 + AoE poison). Cross-player detonation still pays the original applier the assist, so your partner is rewarded for feeding you. Warbringer and Nova cover the cleanup.
- **Drawback:** Vowbreaker deals -35% damage to any enemy carrying no status effect at all. Against a fresh pull with nothing applied you are swinging a Rare. Solo, that penalty is on almost every opener, and Oathshare's copy clause never fires from your own statuses — only from other players'.
- **Status:** needs code

### Hearthlight, Sworn to the Clear Sky

*It was forged at noon, quenched at noon, and it has never forgiven a cloud.*

- **Slot:** Weapon — Sword (one-hand)
- **Solar Vow:** In Clear weather, ApplyBurnOnHitChance is doubled and every hit deposits an extra flat 25 Burn buildup. In Rain or Snow the heat is suppressed and banked instead: each hit stores 1 Ember, max 20. The bank discharges on the first hit after the weather turns Clear, or immediately on reaching 20 Embers — a 6m nova dealing 12 damage per Ember and 5 Burn buildup per Ember to everything caught, all Embers spent.
- **Also rolls:** Power +48, DamagePerHit +30, ApplyBurnOnHitChance +0.35, BonusSwordDamage +0.28, BurnResistance +0.50, IncreasedDamageToEnemiesUnderStatusEffects +0.35, HealthRegenRate +6
- **Build:** The weather-chaser. You read the sky like a cooldown: fight through the rain to bank 20 Embers, then hold the discharge for the moment it clears and open on a packed camp with a 240-damage, 100-buildup nova. The only build whose burst window is a forecast rather than a timer.
- **Works with:** Clear weather's native burn x1.15 rides on top of the doubled apply chance. The nova's 100 Burn buildup across a pack is a mass Blood Boil primer if a bleeder hits first (x1.35 + AoE bleed), or mass Rupture if you burn after. Kindling stacks directly. Thunderquell's forced Rain (see below) is a deliberate group anti-synergy worth arguing about.
- **Drawback:** -40% Armor in Rain and Snow — precisely the weather where the talent's offense is switched off. You are at your most fragile during the entire banking phase, and a long overcast stretch leaves you a plain sword with a debuff.
- **Status:** needs code

### Tollingsong, the Sixty-Fourth Bell

*Sixty-three swings are practice. The sixty-fourth is the sermon.*

- **Slot:** Weapon — Sword (one-hand)
- **Cadence:** Every 8th consecutive landed hit rings the Bell: refunds 40 stamina, grants +25% AttackSpeed for 4s, and that ringing hit deposits 100 Stun buildup (a guaranteed Stun). Whiffing an attack or taking any damage resets the count to 0. The AttackSpeed buff does not stack but refreshes, so a clean chain holds it permanently.
- **Also rolls:** Power +46, DamagePerHit +26, AttackSpeed +0.28, ApplyStunOnHitChance +0.12, MaxStamina +60, StaminaRegenRate +10, DodgeChance +0.10, Resolve +8
- **Build:** The flawless-uptime swordsman. Damage is not the point; the point is never being interrupted. You learn enemy tells so precisely that the 8th, 16th, 24th hit lands on schedule and the target is stunned before it ever swings — a self-sustaining stunlock built out of player skill instead of cooldowns.
- **Works with:** Rain multiplies stun x1.25 and adds Slow, so a rainy fight makes the Bell a hard lock. If a Frostbite partner freezes first, the Bell's guaranteed Stun is a guaranteed Shatter (x2.00). Quickened and Unbreakable protect the chain; Evade is a better E than Block here because a blocked hit still counts as taking damage.
- **Drawback:** Stamina costs +30% while equipped — you cannot mash your way to the 8th hit, and running dry mid-chain is a whiff and a reset. Every point of chip damage, every DoT tick from a Molten affix, resets you to zero. Chaotic pulls are its worst case.
- **Status:** needs code

### The Assayer's Edge

*He weighed every corpse before he cleaned the blade. Both were bookkeeping.*

- **Slot:** Weapon — Sword (one-hand)
- **Blood Price:** Every kill adds a Tally equal to 2% of that enemy's loot value in gold, scaling +0.1% per Trading proficiency level. While Tally > 0 you gain ItemRarityFind +0.15 and ItemQuantityFind +0.10. The Tally is only paid out when you sell anything to a vendor, at which point it converts to gold at 100% and resets to 0. Dying drops half the Tally on the ground for anyone to take, including other players.
- **Also rolls:** Power +38, DamagePerHit +22, BonusSwordDamage +0.20, CriticalHitChance +0.12, ItemRarityFind +0.10, ItemQuantityFind +0.10, ProficiencyXPBonus +0.25, BonusSprintSpeed +0.15
- **Build:** The greed run. You go out light, kill deep into hostile ground without banking, and every extra kill compounds both the payout and the risk of losing it. The rarity bonus only exists while the Tally is unbanked, so the correct play is always to stay out one fight longer than is safe — a farming loop with an actual gambling decision in it, not a passive drip.
- **Works with:** TreasureHunter and the Trading proficiency track both scale the Tally directly. In co-op the dropped-on-death half is a real social object: a partner can recover your bank, or not. Windrunner and the +0.15 BonusSprintSpeed exist because the answer to a full Tally is usually to run.
- **Drawback:** IncomingDamageMultiplier +0.15 while Tally > 0 — the richer you are, the softer you are. Base offense sits at the bottom of the Mythic band (a Legendary sword out-damages it against anything that fights back), and the death penalty means a single bad pull refunds an hour of farming to the floor.
- **Status:** needs code

### Sanguinary, the Red Answer

*It does not ask what you are. It asks what has already been done to you.*

- **Slot:** Weapon — Sword (one-hand)
- **Red Answer:** Sanguinary is unconditionally halved and conditionally monstrous: OutgoingDamageMultiplier -0.50 and IncomingDamageMultiplier +0.40 at all times, against IncreasedDamageToEnemiesUnderStatusEffects +1.50 and DecreasedDamageFromEnemiesUnderStatusEffects +0.50. Net result: x1.25 damage dealt and x0.70 damage taken against a status-afflicted target; x0.50 dealt and x1.40 taken against a clean one.
- **Also rolls:** Power +50, DamagePerHit +32, OutgoingDamageMultiplier -0.50, IncomingDamageMultiplier +0.40, IncreasedDamageToEnemiesUnderStatusEffects +1.50, DecreasedDamageFromEnemiesUnderStatusEffects +0.50, ApplyBleedOnHitChance +0.25, BonusSwordDamage +0.35
- **Build:** Status-first, always. The weapon refuses to participate in a fight until something is burning, bleeding, frozen or poisoned, and then flips both the offensive and defensive ledger at once. Every gem, gear roll and perk slot goes to guaranteeing turn-one application, because Sanguinary punishes you for opening any other way.
- **Works with:** Opportunist (+25% vs status-afflicted) doubles down on the same condition. Any reaction — Rupture, Blood Boil, Toxic Bloom, Brittle — leaves both statuses consumed, which briefly drops you back into the penalty band, so reaction-chaining builds must plan reapplication. Its own +0.25 ApplyBleedOnHitChance is deliberately not enough to be self-sufficient.
- **Drawback:** The -0.50 / +0.40 base is unconditional and permanent. Against status-immune targets, freshly spawned adds, or anything you cannot afflict, you are strictly worse than an Epic and taking 40% extra damage for the privilege.
- **Status:** ready

### Bittergreen, the Chef's Fault

*Salt it while it screams. That is the whole recipe.*

- **Slot:** Weapon — Sword (one-hand)
- **Aftertaste:** All consumable buffs (cooked food, alchemical draughts) last twice as long on you. Each kill while a consumable buff is active refunds 8s to that buff, up to a ceiling of twice its original duration — a well-cooked meal can be held indefinitely through a fight. Consuming a dish you cooked yourself additionally grants +0.20 OutgoingDamageMultiplier for its full duration.
- **Also rolls:** Power +42, DamagePerHit +24, AttackSpeed +0.18, BonusSwordDamage +0.22, LifePerKill +40, HealthRegenRate +5, ProficiencyXPBonus +0.30, MaxStamina +40
- **Build:** The cook-warrior. Farming, Cooking and Alchemy stop being side tracks and become your pre-raid loadout: you brew the exact resistance draught for the weather, cook the exact stat dish for the boss, and Aftertaste turns a 3-minute buff into a whole dungeon. The only build where the loot screen matters less than the pantry.
- **Works with:** Scholar and the +0.30 ProficiencyXPBonus accelerate the Cooking/Alchemy/Farming tracks that feed it. Weather-specific draughts pair with Hearthlight-style forecasts. Vampiric and the LifePerKill roll keep the refund loop alive in long fights.
- **Drawback:** With no consumable buff active, Bittergreen deals -45% damage and its LifePerKill is suppressed to 0. Get caught unstocked, or lose your buff to a dispel or a death, and you are holding a stick. The talent also does nothing at all for a player who does not engage with the crafting tracks.
- **Status:** needs code

### Quickstep, the Borrowed Minute

*She spent her armour on shoes and never once regretted it.*

- **Slot:** Weapon — Sword (one-hand)
- **Second Wind:** Quickstep trades every point of protection for an inexhaustible stamina economy: StaminaCostReduction +0.60, StaminaRegenRate +18/s, MaxStamina +80, AttackSpeed +0.30, BonusSprintSpeed +0.35, DodgeChance +0.15 — paid for with Armor overridden to 0, MaxHealth -0.40 and IncomingDamageMultiplier +0.20. You effectively never run out of stamina and you effectively cannot be hit twice.
- **Also rolls:** Power +40, DamagePerHit +20, AttackSpeed +0.30, DodgeChance +0.15, MaxStamina +80, StaminaRegenRate +18, StaminaCostReduction +0.60, BonusSprintSpeed +0.35, Armor override 0, MaxHealth -0.40, IncomingDamageMultiplier +0.20, BonusSwordDamage +0.26
- **Build:** Zero-armor perpetual motion. Dodge, dash, attack, dodge again, forever — the stamina bar stops being a resource and becomes a movement grammar. It is the only viable no-Armor build in the game, and it exists solely because Quickstep pays you enough stamina to substitute avoidance for mitigation.
- **Works with:** Evasive, Windrunner and Quickened all compound the same axis. Evade and DashStrike become spammable rather than rationed. Deliberately anti-synergistic with Ironhide, Bulwark and any Armor gem — those points are dead. Rain's Slow rider and Vortex-affix Elites are the hard counters.
- **Drawback:** Armor 0, 40% less MaxHealth and +20% incoming damage. Anything that lands once nearly kills you, and unavoidable damage — Molten affix ground, DoTs, boss AoE with no dodge window — has no counterplay at all. There is no defensive stat you can add to fix it.
- **Status:** ready

### Grudgefell

*Twenty-five reasons, and every one of them written on the same man.*

- **Slot:** Weapon — Axe (two-hand)
- **The Long Grudge:** Gain 1 Grudge whenever you are hit, and 1 whenever you land two consecutive hits on the same target (max 25). Each Grudge grants +4% BonusAxeDamage and -1% Armor. Killing the target that gave you Grudges converts each one into a heal for 2% MaxHealth. Voluntarily attacking a different target discards ALL Grudges immediately; being forced off-target by a knockback does not.
- **Also rolls:** Power +68, DamagePerHit +46, BonusAxeDamage +0.35, ApplyBleedOnHitChance +0.30, Armor +70, MaxHealth +150, LifePerKill +50, BonusDamageToSuperiorEnemies +0.25
- **Build:** The grudge duel. You pick one enemy — a Champion, a Boss, the one Elite with the Shielded affix — and you refuse to look at anything else while your armour bleeds away and your damage climbs to +100%. The kill heals back half your health bar. It is a self-imposed 1v1 in a game full of packs, and no other item rewards target fixation.
- **Works with:** Duelist, Executioner and GiantSlayer all key on the same single-target commitment. Ironhide and Bulwark exist to pay the -25% Armor tax. BonusDamageToSuperiorEnemies stacks natively. Block is the correct E slot — you want the incoming hits, you just do not want to die to them.
- **Drawback:** -1% Armor per Grudge, up to -25%, exactly when your damage peaks. And the target lock is real: swapping to save a downed partner, or cleaving an add that is about to detonate, throws away the entire ramp. Crowds are its worst matchup and it never gets to keep both damage and defence.
- **Status:** needs code

### Splitwood, the Second Trunk

*Fell the tree, fell the man. The axe has never learned the difference.*

- **Slot:** Weapon — Axe (two-hand)
- **Green Cut:** Gain +1% BonusAxeDamage per Woodcutting proficiency level, capped at +50%. Each tree felled while Splitwood is equipped grants 1 Heartwood (max 5, lasts 10 real minutes). Your next kill consumes 1 Heartwood to grow a 4m Thicket for 8s that deposits 15 Slow buildup per second on every enemy inside — yours and your allies' targets alike.
- **Also rolls:** Power +64, DamagePerHit +42, BonusAxeDamage +0.30, ApplySlowOnHitChance +0.25, MaxStamina +50, StaminaCostReduction +0.20, ProficiencyXPBonus +0.35, Armor +55
- **Build:** The gatherer-warrior. You do not sharpen this axe at a grindstone, you sharpen it on a forest. A pre-fight woodcutting run loads five Thickets, and every kill in the fight plants a slowing zone — you carve a battlefield out of terrain control rather than burst. Woodcutting proficiency becomes a damage stat, which no other item makes true.
- **Works with:** A Thicket parks 100+ Slow buildup on anything standing in it, which a Frostbite partner or Snow weather (freeze x1.15) converts through Deep Freeze into mass Frozen — then Cairnbreaker or a Stun source cashes Shatter (x2.00). Warbringer and Cleave harvest the slowed cluster. Pairs obviously with the Woodcutting and Construction tracks.
- **Drawback:** All Heartwood is lost on death, and at 0 Heartwood Splitwood suffers -20% AttackSpeed — a dull axe until you go chop. That means a wipe costs you a 10-minute detour before you are back to full, and a player who never touches the gathering loop is holding a permanently debuffed weapon.
- **Status:** needs code

### Cairnbreaker

*It has never once made ice. It has only ever finished an argument with it.*

- **Slot:** Weapon — Axe (two-hand)
- **Fault Line:** Heavy attacks deal no direct damage to Frozen enemies. Instead they immediately detonate Shatter (x2.00) without requiring a Stun to be applied, and the resulting shockwave deposits 60 Freeze buildup on every enemy within 6m — which can chain into further Shatters off the same swing.
- **Also rolls:** Power +72, DamagePerHit +50, ApplyFreezeOnHitChance override 0, BonusAxeDamage +0.40, FreezeResistance +0.60, IncreasedDamageToEnemiesUnderStatusEffects +0.40, Armor +65, DecreasedDamageFromEnemiesUnderStatusEffects +0.25
- **Build:** The pure detonator. Cairnbreaker cannot freeze anything, so it is built entirely around somebody else's Frozen: your Frostbite partner, a Nova, a sapphire gem, Snow weather. One frozen enemy in a pack becomes a chain reaction, because each Shatter re-freezes its neighbours at 60 buildup and the next heavy detonates them too. It is the strongest co-op payoff weapon in the category and the one that most obviously wants a second player.
- **Works with:** Explicitly built for a Frostbite partner and for Deep Freeze (Slow→Freeze), so a Meridian or Splitwood ally who deals in Slow feeds it directly. Snow weather at freeze x1.15 makes it solo-viable through gems alone. Brittle (x1.45) is the fallback when a bleeder gets there first. Cross-player detonation still pays the freezer the assist, so your partner is rewarded for setting you up.
- **Drawback:** ApplyFreezeOnHitChance is overridden to 0 and cannot be raised by any affix, gem or perk — the axe is structurally incapable of starting its own combo. Against a solo player with no freeze source it is a slow two-hander with a dead talent, and heavy attacks on Frozen targets doing zero direct damage means a mistimed swing on a nearly-dead frozen enemy is wasted entirely.
- **Status:** needs code

### Widowmaker's Tithe

*Pay first. The axe has never once extended credit.*

- **Slot:** Weapon — Axe (two-hand)
- **The Tithe:** Attacks cost no stamina. Every swing instead costs 2% of your CURRENT health, and cannot reduce you below 1 HP. You gain +1% OutgoingDamageMultiplier for every 1% of MaxHealth you are missing, capped at +60%. The self-damage is not preventable by Armor, shields or resistances — it is a cost, not a hit.
- **Also rolls:** Power +80, DamagePerHit +58, BonusAxeDamage +0.45, LifePerHit +14, LifePerKill +70, HealthRegenRate override 0, MaxHealth +200, ApplyBleedOnHitChance +0.35, Armor +50
- **Build:** The low-life berserker. You deliberately swing yourself down to a sliver and live there, because the bottom of your health bar is where the axe hits hardest. Stamina stops existing as a constraint entirely — you can swing forever, you just cannot afford to. Sustain must come from LifePerHit and LifePerKill, which means you have to keep killing to keep swinging.
- **Works with:** Vampiric turns the tithe into a closed loop. MaxShield/ShieldRegenRate builds are the clever tech — shields absorb incoming damage without refilling health, so you keep the missing-health bonus while being functionally tanky. Executioner and the +0.35 ApplyBleedOnHitChance pair for the finish. Blood Boil and Rupture both key off your bleed.
- **Drawback:** HealthRegenRate is overridden to 0 — no natural recovery, ever. Every swing is a payment, so whiffing costs real health for nothing, and the exponential nature of 2% of *current* health means you approach the danger zone fast and stay there. A single unavoidable boss AoE at 20% health is death.
- **Status:** needs code

### Thunderquell, the Rainmaker

*He was not welcome at harvest. He came anyway, and it rained.*

- **Slot:** Weapon — Axe (two-hand)
- **Calling the Storm:** Landing 10 hits during Rain summons a storm cell that follows you for 20s: all your hits gain +50 Stun buildup, and any enemy that dies while Stunned inside the cell arcs lightning to the nearest enemy for 40% of the killing blow's damage. Outside Rain, hits instead build Charge (1 per hit, max 100); at 100 Charge you may force local Rain for 30s, once per 3 minutes.
- **Also rolls:** Power +70, DamagePerHit +44, ApplyStunOnHitChance +0.30, BonusAxeDamage +0.32, ApplySlowOnHitChance -0.50, ApplyFreezeOnHitChance -0.50, StunResistance +0.40, MaxHealth +120, Resolve +14
- **Build:** The weather manipulator. You do not wait for the sky, you change it — and that decision is a group-wide event, not a personal buff. Forcing Rain doubles down on your own stun cell (Rain natively multiplies stun x1.25 and adds Slow) and simultaneously reshapes what every other player in the area is running.
- **Works with:** Rain's stun x1.25 stacks on the cell's +50 buildup for near-permanent lockdown; a Frostbite partner turns each guaranteed Stun into Shatter (x2.00). The lightning arc is a genuine co-op tool — you can hand a chained kill to a partner's cleave. Warbringer and Cleave harvest the stunned pack. Nova on E for the crowd reset.
- **Drawback:** Your own ApplySlowOnHitChance and ApplyFreezeOnHitChance are halved — you are a stun instrument and nothing else. Worse, forced Rain applies Rain's burn x0.75 and freeze x0.90 penalties to your entire party, so a Kindling or Hearthlight ally is actively harmed by your best button. In co-op this weapon starts arguments.
- **Status:** needs code

### Sunderoath

*The first oath was to the crown. The second was to whatever wears more than one curse.*

- **Slot:** Weapon — Axe (two-hand)
- **The Second Oath:** Against Elite, Champion and Boss enemies, every 25% of the target's max health you remove permanently strips one of its monster affixes for the remainder of that encounter (Molten, Frozen, Shielded, Vortex — stripped in the order they would next threaten you) and grants you a stacking +15% BonusDamageToSuperiorEnemies, max 4 stacks. Stripped affixes are removed for the whole party, not just you.
- **Also rolls:** Power +78, DamagePerHit +54, BonusDamageToSuperiorEnemies +0.50, BonusAxeDamage +0.38, CriticalHitDamage +0.60, Armor +80, MaxHealth +180, DecreasedDamageFromEnemiesUnderStatusEffects +0.20
- **Build:** The hunt specialist. Sunderoath makes a four-affix Champion get progressively less dangerous as the fight goes on instead of more, which inverts the usual attrition curve. It is the designated group answer to affix-stacked Elites — one player brings the axe and the encounter simplifies for everyone.
- **Works with:** GiantSlayer and Executioner both live on the same target class. Stripping Shielded lets a burst partner actually connect; stripping Frozen removes an enemy's freeze pressure, which protects a Quickstep or Widowmaker's Tithe ally. Warbringer and Block round out the long-fight profile. BonusDamageToSuperiorEnemies stacks natively with the talent's own ramp.
- **Drawback:** -50% damage against Normal and Superior enemies. Every trash pull, every add wave, every escort of ordinary bandits is fought at half power — and the talent grants nothing at all in those fights. It is a two-hander that is deliberately bad at 80% of the content you walk through to reach the fight it is for.
- **Status:** needs code

### Chillhusk

*They buried it in the drift and came back for it in spring. It had not thawed.*

- **Slot:** Weapon — Axe (two-hand)
- **Winterbound:** Chillhusk is a dedicated cold applicator that has given up everything else: ApplyFreezeOnHitChance +0.45 and ApplySlowOnHitChance +0.60 — the highest raw cold application on any item — with ApplyBurnOnHitChance and ApplyBleedOnHitChance both overridden to 0 and AttackSpeed -0.35.
- **Also rolls:** Power +66, DamagePerHit +48, ApplyFreezeOnHitChance +0.45, ApplySlowOnHitChance +0.60, ApplyBurnOnHitChance override 0, ApplyBleedOnHitChance override 0, AttackSpeed -0.35, FreezeResistance +0.50, SlowResistance +0.50, Armor +75, IncreasedDamageToEnemiesUnderStatusEffects +0.30
- **Build:** The Deep Freeze engine. Slow lands on almost every swing, Deep Freeze upgrades it to Frozen, and Frozen is the single most valuable status in the reaction table because it feeds both Shatter (x2.00) and Brittle (x1.45). You are not the damage dealer — you are the reason your group's damage dealer gets a x2.00 multiplier.
- **Works with:** The natural partner for Cairnbreaker, which cannot freeze anything and detonates everything. Frostbite compounds the apply chances; Snow weather (freeze x1.15, plus a free Slow rider) is its home. Ironhide and Bulwark cover the slow swing speed. Explicitly locked out of Rupture, Blood Boil and Toxic Bloom — you cannot burn or bleed, ever.
- **Drawback:** -35% AttackSpeed on an already-slow two-hander means genuinely poor personal DPS, and the two hard overrides to 0 remove half the reaction table from your kit permanently — no gem, affix or perk can restore burn or bleed. Solo, against freeze-resistant enemies, you have almost no offence at all.
- **Status:** ready

### Deadweight, the Executioner's Complaint

*Twice is vanity. Once is enough, if you mean it.*

- **Slot:** Weapon — Axe (two-hand)
- **Full Commitment:** Deadweight is the largest single-swing number in the game bought with the worst tempo in the game: DamagePerHit +180, Power +90, CriticalHitDamage +2.00, BonusAxeDamage +0.60 — against AttackSpeed -0.50, StaminaCostReduction -0.60, MaxStamina -40 and DodgeChance overridden to 0.
- **Also rolls:** Power +90, DamagePerHit +180, CriticalHitDamage +2.00, BonusAxeDamage +0.60, AttackSpeed -0.50, StaminaCostReduction -0.60, MaxStamina -40, DodgeChance override 0, Armor +90, MaxHealth +160
- **Build:** One swing per window. You do not trade blows; you wait for the enemy's committed animation, eat or block the opener, and answer once. With DodgeChance at zero and stamina scarce, Block is not a preference but the entire defensive layer. Every point of gear goes to making the single swing land, because there is no second one.
- **Works with:** Block on E is effectively mandatory. Executioner and Unbreakable fit the profile exactly. A partner or gem that lands Stun or Freeze buys you the swing window outright, so it plays beautifully behind Chillhusk or Tollingsong. Ironhide and Bulwark substitute for the dodge you no longer have.
- **Drawback:** Half attack speed, 60% higher stamina costs, 40 less stamina and literally zero dodge chance. A whiff is a full second of standing still with no escape option and no stamina to recover. Against fast multi-attack enemies or a Vortex-affix Elite you may never get a swing off at all.
- **Status:** ready

### Whisper of the Ninth Hour

*The ninth bell is for the dead. Nobody looks up at the ninth bell.*

- **Slot:** Weapon — Dagger (main-hand)
- **Unwitnessed:** Damage dealt from behind an enemy that has not yet detected you is multiplied x3.5 and deposits 100 Terrify buildup (a guaranteed Terrify). While at least one enemy within 20m is Terrified, other enemies path toward the terrified ally instead of toward you and cannot acquire you as a target. Each kill made from Unwitnessed refunds 4s from all ability cooldowns. Once any enemy successfully detects you, Unwitnessed cannot re-arm for 20s.
- **Also rolls:** Power +36, DamagePerHit +40, ApplyTerrifyOnHitChance +0.60, all other Apply*OnHitChance override 0, CriticalHitDamage +0.80, BonusDaggerDamage +0.45, DodgeChance +0.20, BonusSprintSpeed +0.20, CooldownReduction +0.15
- **Build:** The infiltrator. A camp is not a fight, it is a sequence: the first kill terrifies, the terrified body pulls every other enemy's attention, and you walk into the gap that creates and do it again. The cooldown refund means a clean chain gives you Evade or DashStrike back for every kill. It is the only build that clears an encounter without ever entering combat.
- **Works with:** Evade and DashStrike for repositioning between kills, both refunded by the talent. Opportunist pays out because Terrify is a status effect. Windrunner and the sprint roll close gaps. CooldownReduction stacks with the refund. Notably it cannot use TreasureHunter-style greed play — you will be seen.
- **Drawback:** Every Apply*OnHitChance other than Terrify is overridden to 0. In a reaction-driven game you have zero access to Rupture, Blood Boil, Shatter, Brittle, Toxic Bloom or Deep Freeze — no combination, ever. The moment a fight goes loud you are a low-Power dagger with a 20s dead talent and no reaction table, and in co-op a noisy partner disables your weapon.
- **Status:** needs code

### Kelphook

*She fished the same cove for forty years and never once ate what she caught.*

- **Slot:** Weapon — Dagger (main-hand)
- **Deepline:** Every fish caught while Kelphook is equipped stores 1 Line, max 30, persisting through death. Once every 3s an attack automatically spends 1 Line to throw a spectral hook: the target is dragged 5m toward you and takes 40 Slow buildup. In Rain, hooks are free and consume no Lines.
- **Also rolls:** Power +34, DamagePerHit +30, AttackSpeed +0.35, ApplySlowOnHitChance +0.30, BonusDaggerDamage +0.30, LifePerHit +8, StaminaRegenRate +12, ItemQuantityFind +0.15
- **Build:** The angler-assassin, and the best puller in co-op. A hook every 3s means you choose where the fight happens — you rip the ranged enemy out of the back line, drag the straggler into your partner's Nova, and stack a loose pack into one detonation-sized cluster. Fishing stops being downtime and becomes ammunition.
- **Works with:** Dragging enemies into a pile is what makes Blood Boil's AoE bleed and Toxic Bloom's AoE poison actually worth the reaction. The 40 Slow buildup per hook is Deep Freeze fuel for a Frostbite partner or Snow weather. Rain makes hooks free — deliberately the same weather that makes Thunderquell strong and Hearthlight weak, so the party's weather preference becomes a real conversation. Pairs with the Fishing proficiency track.
- **Drawback:** At 0 Lines, BonusDaggerDamage drops to -0.50 — half damage until you go fishing. Thirty Lines is 90 seconds of hooks for what may be a long fishing session, and outside Rain the resource is strictly consumed and never regenerates in combat.
- **Status:** needs code

### Two Coins for the Ferryman

*Two coins: one for the crossing, one for the company.*

- **Slot:** Weapon — Dagger (paired)
- **Fare Paid:** Whenever you damage an enemy, the ally who most recently damaged that enemy gains a Coin (max 2 held per ally). An ally's next attack automatically spends a Coin for +35% damage, and any status they apply with that attack credits YOU as the applier for reaction-assist purposes. Solo, Coins go to yourself but are worth only +12%.
- **Also rolls:** Power +30, DamagePerHit +18, AttackSpeed +0.40, ApplyBleedOnHitChance +0.25, ApplyPoisonOnHitChance +0.25, CriticalHitChance -0.25, BonusDaggerDamage +0.20, CooldownReduction +0.20, Resolve +16
- **Build:** The support assassin — a build that literally cannot exist alone. Your job is to tag everything your partner is about to hit, doubling their damage and quietly routing the reaction credit back to you so you are still earning while contributing almost no damage yourself. In a trio it is a party-wide +35% damage aura with a skill floor.
- **Works with:** Directly exploits the cross-player detonation assist rule: you feed the Coin, they light the Rupture or Toxic Bloom, and both of you get paid. Warbringer amplifies the whole group. High AttackSpeed with dual bleed/poison application means you can also self-prime a target for a Sanguinary or Cairnbreaker ally. Anti-synergistic with Duelist and Executioner, which want you to be the killer.
- **Drawback:** The lowest DamagePerHit of any Mythic — roughly Legendary tier — and CriticalHitChance -0.25 on top. Solo, the talent pays a third of its value and you are objectively holding a downgrade. It is the only Mythic in the category that is straightforwardly a bad solo item, on purpose.
- **Status:** needs code

### Rotwake

*The wound was small. It was the week afterward that killed him.*

- **Slot:** Weapon — Dagger (main-hand)
- **Miasma Trail:** Poison buildup you apply no longer decays at 6/sec — it decays at 1/sec instead, and its ceiling is raised from 100 to 200. Any enemy sitting at 100+ Poison buildup leaks a 3m gas cloud that deposits 10 Poison buildup per second on everything inside it, including other enemies, which lets poison propagate through a pack without you touching them.
- **Also rolls:** Power +38, DamagePerHit +26, ApplyPoisonOnHitChance +0.50, PoisonResistance +0.60, BonusDaggerDamage +0.28, IncreasedDamageToEnemiesUnderStatusEffects +0.45, AttackSpeed +0.22, HealthRegenRate +7
- **Build:** The plague spreader. You poison two enemies at the front of a pack, the clouds do the rest, and thirty seconds later every enemy in the room is above threshold and stays there because decay is effectively off. It is the only build where a status is a persistent environmental hazard rather than a per-target timer, and the 200 ceiling means the buildup survives a reaction consuming 100 of it.
- **Works with:** Venomancer stacks directly. Overcast weather multiplies poison x1.10. The real payoff is mass Toxic Bloom (Poison→Burn, x1.15 + AoE poison) — a Kindling partner burning into your saturated pack chains blooms that re-poison everything, which the raised ceiling and slowed decay then hold. Opportunist and the +0.45 IncreasedDamageToEnemiesUnderStatusEffects both key on a room where nothing is ever clean.
- **Drawback:** 40% of Rotwake's hit damage is dealt over 4 seconds instead of instantly. Burst is terrible, execution damage is unreliable, and anything that dies fast, teleports, or leaves the cloud eats a fraction of what you paid for. Against a single Boss with no pack to infect, the entire propagation half of the talent is inert.
- **Status:** needs code

### The Hourglass Fang

*Time is not free. It is merely cheap, and you are merely bleeding.*

- **Slot:** Weapon — Dagger (main-hand)
- **Borrowed Seconds:** You may activate a Q or E ability while it is still on cooldown. Doing so costs 3% of your MaxHealth per second of cooldown remaining (paid immediately, capped at 45% MaxHealth) and doubles the cooldown that results from the activation. There is no limit on how many times you can borrow, only on how much health you have.
- **Also rolls:** Power +40, DamagePerHit +28, BonusSkillDamage +0.55, MaxCooldownReduction override 0, BonusDaggerDamage +0.25, LifePerHit +10, MaxHealth +140, AttackSpeed +0.20, CriticalHitChance +0.15
- **Build:** The ability spammer who pays in blood. Nova, DashStrike or Cleave become resources you can always have, if you can afford them — which turns every fight into an explicit health-for-tempo exchange rather than a cooldown rotation. Chaining a borrowed Nova into a borrowed DashStrike to escape a wipe is a play no other item permits.
- **Works with:** Attuned and every BonusSkillDamage roll compound the borrowed casts. LifePerHit and Vampiric are the refund engine that makes the loop sustainable. Deliberately anti-synergistic with CooldownReduction stacking — see the drawback. Nova into a Rotwake-saturated pack, or DashStrike to reach a Cairnbreaker's frozen target, are the classic uses.
- **Drawback:** MaxCooldownReduction is overridden to 0 — no CooldownReduction from any source functions while equipped, so the only way to reduce a wait is to pay health for it. Doubling the resulting cooldown means the second borrow costs more than the first, and a panicked chain can put you at 10% health with every ability locked for twice as long.
- **Status:** needs code

### Nettlekiss

*Not one of them would have killed him. All of them did.*

- **Slot:** Weapon — Dagger (main-hand)
- **Thirty Small Cuts:** All Bleed buildup you apply is doubled. When a Bleed you applied is consumed by Rupture (Bleed→Burn, x1.60), Nettlekiss instantly reapplies 50 Bleed buildup to that target — meaning a single sustained burn source lets you re-Rupture the same enemy roughly every 2 seconds indefinitely.
- **Also rolls:** Power +36, DamagePerHit +24, AttackSpeed +0.42, ApplyBleedOnHitChance +0.55, CriticalHitChance override 0, CriticalHitDamage override 0, BonusDaggerDamage +0.32, IncreasedDamageToEnemiesUnderStatusEffects +0.40, LifePerHit +9
- **Build:** The reaction loop. You do zero crit damage and almost no hit damage — every point of your output comes from a x1.60 Rupture firing over and over on the same target. The build is not 'apply bleed and hope', it is a deliberate engine: secure a repeating burn source, then let the talent refill the bleed side automatically. It is the only item that closes a reaction into a cycle.
- **Works with:** Needs a burn feed: the Emberword runeword (Ruby+Ruby), a Kindling partner, or Clear weather's burn x1.15 with your own burn roll. Blood Boil (Burn→Bleed, x1.35 + AoE bleed) is the alternate ordering and the AoE bleed it drops re-primes nearby enemies for you. Brittle (Frozen→Bleed, x1.45) lets a Chillhusk ally start the loop instead. Opportunist and IncreasedDamageToEnemiesUnderStatusEffects both pay on a permanently afflicted target.
- **Drawback:** CriticalHitChance and CriticalHitDamage are both overridden to 0 and cannot be restored — every crit affix, gem and perk you own is dead weight. Against burn-immune enemies, or with no burn source available, the loop never starts and you are left with a fast dagger doing chip damage. Rain's burn x0.75 measurably slows the cycle.
- **Status:** needs code

### Lantern-Tooth

*Every road she walked, she owed a little less. She never finished paying.*

- **Slot:** Weapon — Dagger (off-hand)
- **Cartographer's Debt:** Each new location or fast-travel point you discover permanently grants +0.5% BonusDaggerDamage (cap +40%) and 3 Lantern charges. Spending a charge on an attack reveals every enemy, container and node within 30m for 6s and marks them; marked enemies take +20% damage from ALL sources, party-wide. Charges also regenerate at 1 per 5 minutes spent more than 200m from any discovered fast-travel point.
- **Also rolls:** Power +34, DamagePerHit +26, BonusDaggerDamage +0.20, ItemRarityFind -0.20, ItemQuantityFind +0.20, BonusSprintSpeed +0.30, DodgeChance +0.15, ProficiencyXPBonus +0.20, MaxStamina +55
- **Build:** The pathfinder. Map knowledge is literally a damage stat — a player who has walked the whole island hits 40% harder than one who fast-travels between three points. The party-wide +20% mark makes you the scout who opens every fight, and the charge regeneration rule means the correct play is always to be far from safety.
- **Works with:** Feeds directly off the fast-travel discovery system (travel is unlocked only to discovered points, so exploring is already the loop). TreasureHunter offsets the rarity penalty; Scholar and the ProficiencyXPBonus roll accelerate the tracks you level while wandering. Windrunner and BonusSprintSpeed serve the 200m rule. The mark stacks with Opportunist and any reaction multiplier, making it a clean opener for a Cairnbreaker or Deadweight ally.
- **Drawback:** ItemRarityFind -0.20 — the map pays you, the loot table does not. Charges regenerate only while you are deep in unfamiliar ground, so a player who fast-travels efficiently and fights near town regenerates nothing at all. It punishes exactly the convenience the rest of the game offers you.
- **Status:** needs code

### The Tallowman's Kindness

*The tallowman rendered everything. Nothing was ever wasted, least of all a man.*

- **Slot:** Weapon — Dagger (main-hand)
- **Rendered Fat:** An attrition knife with no burst at all: LifePerHit +22, LifePerKill +90, HealthRegenRate +14/s and AttackSpeed +0.45, paid for with CriticalHitChance and CriticalHitDamage both overridden to 0 and MaxHealth -0.30. Your extremely high swing rate converts LifePerHit into a continuous heal stream rather than an occasional proc.
- **Also rolls:** Power +32, DamagePerHit +20, AttackSpeed +0.45, LifePerHit +22, LifePerKill +90, HealthRegenRate +14, MaxHealth -0.30, CriticalHitChance override 0, CriticalHitDamage override 0, BonusDaggerDamage +0.30, ApplyBleedOnHitChance +0.30, Armor +45
- **Build:** The treadmill. You have a small health pool and you refill it faster than most things can empty it, purely by never stopping swinging. Fights are won by outlasting, not out-damaging — you stand in the Molten affix pool, in the poison cloud, in the boss's chip damage, and simply do not go down. It is the only build where AttackSpeed is a defensive stat.
- **Works with:** Vampiric and Unbreakable compound the sustain; Ironhide and Bulwark cover the 30% smaller health pool. High swing rate with +0.30 ApplyBleedOnHitChance makes it a reliable bleed applicator for a Rupture or Blood Boil partner even though it deals little damage itself. Directly anti-synergistic with Executioner, Duelist and every crit perk — all dead.
- **Drawback:** Zero crit, permanently, plus the lowest Power in the category and MaxHealth -0.30. Against burst damage the small pool kills you before the regen matters, and against anything with a hard enrage or DPS check you simply do not have the damage to finish it. It survives fights it cannot win.
- **Status:** ready


---

## Spears, Hammers and Sickles

### Longtooth, the Mile-Marker

*They asked the lancer how far it was to the next village. He looked at his spear and said 'two thrusts.'*

- **Slot:** Weapon — Spear (two-handed)
- **Measure of the Field:** The spear tracks ground covered. Every meter you have moved in the last 3.0s adds +3% damage to your next thrust, capped at +75% (25m). The counter is shown as a chalk mark on the haft. If you have moved less than 4m in the last 3.0s, the thrust instead deals -40% damage. Sprinting, Evade, and DashStrike all feed the meter; being knocked back does not.
- **Also rolls:** BonusSpearDamage 0.45, BonusSprintSpeed 0.20, AttackSpeed 0.10, MaxStamina 30, StaminaRegenRate 0.20, DodgeChance 0.06
- **Build:** The hit-and-run lancer. You are physically forbidden from standing and trading. Every engagement becomes an orbit: sprint a wide arc, thrust once at the apex for 150-175% damage, disengage before the 3s window drains. Solo it turns open terrain into your weapon and corridors into your grave.
- **Works with:** Windrunner and Quickened keep the meter fed between thrusts; DashStrike in a Q/E slot is the cheapest way to bank 8-10m instantly and is the standard opener. Evasive lets you refill the meter through a pack instead of around it. Anti-synergy with Block and Bulwark — bracing zeroes you out.
- **Drawback:** -40% damage when stationary, which means the entire Block/Bulwark/Ironhide stand-your-ground axis is dead to you. Cramped interiors, cave bosses and arena fights with no room to run cut your output roughly in half. Also: the meter resets on stagger, so a single Vortex affix pull can strip a fully charged thrust.
- **Status:** needs code

### Vaultspine

*The mountain has a path. Vaultspine has never been shown it.*

- **Slot:** Weapon — Spear (two-handed)
- **Pole of the Long Step:** Evade is replaced by Vault: a 9m directional leap that auto-mantles any ledge up to 3m without an animation stop. Cost 25 stamina, 0s cooldown on flat ground, 6s cooldown after a mantle. Landing on an enemy impales for 250% DamagePerHit and roots them for 2.0s.
- **Also rolls:** BonusSpearDamage 0.35, MaxStamina 40, StaminaRegenRate 0.25, StaminaCostReduction 0.15, BonusSprintSpeed 0.15, DodgeChance 0.05
- **Build:** The vertical explorer. Cliff routes, roof lines and quarry walls that are supposed to require a path become direct. In combat you fight from above: vault onto the pinned target, the 2.0s root is your ally's free reaction window, then vault out. This is the only build in the game where 'go over it' is a movement verb.
- **Works with:** Evasive partially restores the invulnerability the Vault removes (0.25s), which is the single most-wanted perk for this weapon. Windrunner and BonusSprintSpeed extend leap distance off a sprint. The 2.0s impale root is a perfect setup for an ally's Freeze into Shatter (x2.00) or a Cleave detonation. Discovery/fast-travel unlocks come far faster because unreachable overlooks stop being unreachable.
- **Drawback:** Evade loses all invulnerability frames — the Vault is a real body moving through real space, and archers, Molten auras and Vortex pulls will hit you mid-air. You also cannot Vault while over-encumbered, so this weapon and a full ore pack are mutually exclusive.
- **Status:** needs code

### Hollowreed, the Shared Breath

*A reed makes no sound until someone else breathes through it.*

- **Slot:** Weapon — Spear (two-handed)
- **Second Hand on the Haft:** Every status you apply is flagged Shared for its full duration. When any OTHER player detonates a Shared status, the reaction multiplier gains +0.25 (Rupture 1.60 to 1.85, Shatter 2.00 to 2.25, Brittle 1.45 to 1.70) and you are healed for 5% MaxHealth on top of the normal assist credit. Additionally, your on-hit status chances are multiplied by 1.5 against any enemy an ally has damaged in the last 4.0s.
- **Also rolls:** ApplyBleedOnHitChance 0.30, ApplyPoisonOnHitChance 0.25, ApplySlowOnHitChance 0.20, BonusSpearDamage 0.30, LifePerHit 6, Resolve 15, AttackSpeed 0.15
- **Build:** The dedicated setter. You do not kill things; you make things killable and you get paid for it. In a duo you become the applier half of every reaction pair, poking from spear range while your partner carries the payoff. The 1.5x multiplier on ally-tagged enemies means you deliberately hit what your partner is already hitting, which inverts the usual 'spread your damage' instinct.
- **Works with:** Explicitly built for Rupture, Blood Boil, Toxic Bloom, Brittle and Shatter across two players. A Kindling partner turns your Bleed into +85% Rupture; a Frostbite partner turns your Slow into Deep Freeze then Shatter at x2.25. Venomancer allies love the 0.25 Poison feed under Overcast (poison x1.10). Opportunist on your partner stacks on top of every status you hang.
- **Drawback:** Reactions YOU detonate on your OWN statuses are capped at x1.00 — no reaction bonus at all. Solo, Hollowreed is a mediocre applier spear with no payoff, and it is the only Mythic in the category that is strictly worse alone than a Legendary. It is a co-op weapon that admits it.
- **Status:** needs code

### Stormtithe, the Rainpike

*Tithe paid in thunder. The sky always collects.*

- **Slot:** Weapon — Spear (two-handed)
- **Conductor:** While the weather is Rain, Overcast or Snow, every 3rd thrust discharges an arc to up to 3 enemies within 6m for 120% DamagePerHit and 35 Stun buildup each. Rain's stun x1.25 applies to that buildup (43.75 effective), so two arcs under Rain cross the 100 threshold on three targets at once. The arc chains from the primary target, not from you.
- **Also rolls:** BonusSpearDamage 0.40, ApplyStunOnHitChance 0.20, ApplySlowOnHitChance 0.20, IncreasedDamageToEnemiesUnderStatusEffects 0.25, Resolve 20, MaxStamina 20
- **Build:** The weather-reader. You stop treating the sky as scenery and start planning fights around it — camping a fort until the front rolls in, or picking the coastal region because it rains there. Under Rain you are a three-target chain-stunner; under Clear you are a liability, and knowing which you are is the build.
- **Works with:** Rain (stun x1.25, free Slow on stunned targets) is the intended home. That free Slow feeds Deep Freeze if a Frostbite ally is present, which upgrades to Frozen, which your next arc's Stun converts into Shatter at x2.00 on three targets simultaneously — the biggest AoE burst in the category. Warbringer and Nova both scale off the mass-stun window. Snow (freeze x1.15) is the alternate line via Brittle.
- **Drawback:** OutgoingDamageMultiplier -0.20 in Clear weather, and the talent is entirely dormant there — no arc, no chain, no stun pressure. Roughly 40% of world-time you are carrying a below-average Legendary. Clear weather also carries burn x1.15, which you have no answer to.
- **Status:** needs code

### The Held Line

*Twenty came down the causeway. One went back.*

- **Slot:** Weapon — Spear (two-handed, braced)
- **Set Against the Charge:** Hold the block input to Brace: you root in place, gain +200 Armor, and any enemy that closes toward you takes 300% DamagePerHit on contact and is knocked back 5m. Bracing drains 8 stamina/sec. Releasing within 0.5s of a successful brace hit fires a free 360-degree sweep for 180% DamagePerHit that applies 50 Stun buildup to everything in 4m.
- **Also rolls:** Armor 180, BonusSpearDamage 0.35, MaxStamina 50, StaminaRegenRate 0.20, Resolve 25, IncomingDamageMultiplier -0.10, AttackSpeed -0.30
- **Build:** The chokepoint. You pick the doorway, the bridge, the cave mouth — and then the fight happens where you decided it happens. Enemy AI that charges you kills itself on the point. In co-op you are the anvil: you hold the line and eat the aggro while a Sunreturn or Hollowreed partner works the pinned mass from behind.
- **Works with:** Block in a Q/E slot, Bulwark, Ironhide and Unbreakable all compound the brace. The 50 Stun buildup on the release sweep is the party's Shatter trigger if anyone has Frozen the pack. Pairs naturally with Keepwright's Maul — one player raises the wall, the other holds the gap. Anti-synergy with Windrunner, Evasive and Longtooth-style mobility entirely.
- **Drawback:** You cannot move, dodge, or turn faster than 45 degrees/sec while braced, so anything that flanks, shoots, or refuses to close simply beats you — ranged packs and Vortex affix elites are hard counters. The permanent AttackSpeed -0.30 means your unbraced damage is the worst of any Mythic spear, and 8 stamina/sec caps a brace at roughly 9 seconds.
- **Status:** needs code

### Sunreturn

*Throw it at the horizon. It has always come back. So far.*

- **Slot:** Weapon — Spear (two-handed, throwable)
- **Cast and Call:** Heavy attack hurls the spear up to 30m; it pins the first enemy struck (rooted 3.0s) and sticks in them. You are weaponless until you recall (press again): the spear rips back to your hand through everything in the line for 220% DamagePerHit AND detonates every status on every enemy along that line as though you had applied it. 4s minimum before recall.
- **Also rolls:** BonusSpearDamage 0.50, CriticalHitChance 0.12, CriticalHitDamage 0.40, ApplyBleedOnHitChance 0.20, BonusDamageToSuperiorEnemies 0.20
- **Build:** The line-detonator. Positioning becomes a puzzle: you throw past the pack, then walk sideways until the recall path threads six enemies, then call it. This is the only weapon that turns a whole party's scattered status application into one simultaneous multi-target reaction, and the only one where the recall LINE, not the target, is what you aim.
- **Works with:** The recall detonation fires Rupture, Blood Boil, Shatter, Brittle and Toxic Bloom on every enemy it passes — so it is the natural finisher for a Hollowreed applier, a Rimewake hammer's Frozen pack (Shatter x2.00 down a whole line), or a Venomancer's Toxic Bloom cloud. Executioner and Opportunist both ride the recall damage. Cross-player detonation still pays the original applier their assist, so parties actively want to hand you their statuses.
- **Drawback:** While the spear is planted you fight with fists at -60% damage and cannot Block at all — a 4+ second window of near-total helplessness. If you take 15% MaxHealth of damage during that window the recall is interrupted and the spear stays planted an extra 5s. Throwing into a pack you cannot survive is how this weapon kills you.
- **Status:** needs code

### Waspspine

*No one is killed by a wasp. Everyone remembers the wasp.*

- **Slot:** Weapon — Spear (two-handed)
- **Ten Thousand Small Deaths:** Waspspine cannot land a killing blow that matters — its damage lives entirely in what it leaves behind. It rolls the highest combined status application of any spear in the game (Poison 0.60 / Weaken 0.45) at the cost of its own strike, converting a 'damage weapon' into a pure affliction engine that other sources cash out.
- **Also rolls:** ApplyPoisonOnHitChance 0.60, ApplyWeakenOnHitChance 0.45, IncreasedDamageToEnemiesUnderStatusEffects 0.35, BonusSpearDamage 0.30, LifePerHit 8, AttackSpeed 0.25, DamagePerHit -0.45, CriticalHitChance -0.15
- **Build:** Attrition. You never burst anything; you walk a fight and everything in it is dying of something. With 0.60 poison chance at +25% attack speed you cross the 100 buildup threshold on a target in roughly 3 pokes even against 6/sec decay, so you can keep four or five enemies permanently afflicted at once and then let IncreasedDamageToEnemiesUnderStatusEffects and Opportunist do the arithmetic.
- **Works with:** Venomancer is mandatory. Overcast weather (poison x1.10) is your season. Toxic Bloom (Poison then Burn, x1.15 + AoE poison) chains through packs with a Kindling partner and re-seeds itself. Opportunist adds +25% on top of your own +35% versus afflicted targets. Weaken 0.45 makes you a genuine defensive support in co-op without a single support stat.
- **Drawback:** DamagePerHit -0.45 and CriticalHitChance -0.15 mean this spear literally cannot kill anything on its own timetable — against Poison-resistant Champions and Bosses with high resistance you are contributing almost nothing. It also has no answer to a fight that ends in under 8 seconds; burst comps make your entire kit irrelevant.
- **Status:** ready

### Anvilfall, the Second Impact

*The first blow is the announcement. The second is the sentence.*

- **Slot:** Weapon — Hammer (two-handed)
- **Aftershock:** Every heavy landing plants a delayed shockwave at the impact point that erupts 1.2s later for 90% DamagePerHit in a 5m radius and applies 40 Stun buildup to everything caught. Aftershocks stack — three heavies in a corridor means three timed detonations, and the third erupting on an already-Frozen target crosses the Stun threshold for Shatter.
- **Also rolls:** BonusHammerDamage 0.45, ApplyStunOnHitChance 0.25, Armor 120, MaxHealth 150, Resolve 20, AttackSpeed -0.25
- **Build:** The mine-layer. You stop thinking in swings and start thinking in a 1.2 second future — slam where the enemy WILL be, then reposition so the pack walks into your own delayed field. In tight geometry you can carpet a room with three overlapping eruptions before the pack reaches you.
- **Works with:** Shatter is the entire payoff: any ally applying Freeze (or a Rimewake wielder) turns each 40-buildup aftershock into a x2.00 detonation on the whole radius. Rain's stun x1.25 raises each aftershock to 50 effective buildup, meaning two aftershocks alone stun without any on-hit roll. Warbringer and Nova both love the pre-stunned pack. Vaultspine's 2.0s impale root guarantees the target is still standing on your aftershock.
- **Drawback:** The heavy attack cannot be cancelled — a 1.4s full commitment with no dodge-out, and AttackSpeed -0.25 on top. You will eat telegraphed boss attacks you can see coming and cannot avoid. Aftershocks are also friendly-blind in the sense that they do not care where YOU are standing; the stagger cost of sloppy placement is yours.
- **Status:** needs code

### Deepdelve, the Ore-Eater

*He never sold the ore. He said it was already spent.*

- **Slot:** Weapon — Hammer (two-handed)
- **Vein Weight:** The hammer feeds on what you carry. Every 10 units of ore or stone in your inventory grants +2% BonusHammerDamage and +6 Armor, capped at +40% and +120 Armor at 200 units. Mining with Deepdelve equipped yields +1 guaranteed extra unit per node and has a 25% chance to expose an adjacent hidden vein within 8m.
- **Also rolls:** BonusHammerDamage 0.35, Armor 100, MaxHealth 200, ProficiencyXPBonus 0.25, ItemQuantityFind 0.20, StaminaCostReduction 0.15
- **Build:** The prospector-bruiser: the only build where your combat power lives in your cargo hold. You mine a deep run to load 200 units, then fight your way home at full strength and get progressively weaker as you sell or craft. It makes the trip OUT the dangerous half and the trip BACK the powerful one, which is backwards from every other weapon and completely changes route planning.
- **Works with:** Mining and Trading proficiency, obviously — but the real combo is with cargo/ambush events: heat drawn by a heavy load is exactly when you want to be loaded. Ironhide and Bulwark compound the +120 Armor. TreasureHunter and ItemQuantityFind make a full load arrive faster. Pairs with Keepwright's Maul in co-op — one carries, one walls.
- **Drawback:** That same load costs -0.4% BonusSprintSpeed per 10 units (up to -8%) and -1 StaminaRegenRate at full weight, and dying drops 50% of your carried ore at the death site as a recoverable pile. The weapon is at its strongest precisely when losing a fight costs the most, and at its weakest the moment you bank your haul.
- **Status:** needs code

### Wardsplitter

*Every ward is an argument. Wardsplitter does not debate.*

- **Slot:** Weapon — Hammer (two-handed)
- **Unmake the Ward:** Your first hit on any Elite, Champion or Boss strips one monster affix for 12s. Shielded: the shield is destroyed and converted into your own Shield, up to 300. Molten: the burn aura is extinguished. Frozen: the chill aura is extinguished. Vortex: the pull inverts into a 3s push. 25s cooldown per individual enemy; the strip is visible and audible to the whole party.
- **Also rolls:** BonusDamageToSuperiorEnemies 0.50, BonusHammerDamage 0.40, MaxShield 250, ShieldRegenRate 8, Armor 100, ApplyWeakenOnHitChance 0.25
- **Build:** The specialist executioner. You do not clear camps, you delete the thing the camp is built around. This weapon makes Elite-and-above content the intended difficulty curve rather than a wall — party comps can deliberately over-pull Champions because you can turn off the affix that makes them unfair.
- **Works with:** GiantSlayer and Executioner are the obvious pairing; the 0.50 BonusDamageToSuperiorEnemies stacks with both. In co-op the strip is party-wide value, so a Molten Champion becomes safe for a melee Redsheaf or Held Line partner who otherwise could not stand in the aura. Stripping Frozen also stops the aura from pre-applying Freeze to your own party, which normally sabotages Rupture and Blood Boil lines.
- **Drawback:** -50% damage to Normal-tier enemies. Trash waves genuinely beat you — you are the worst clear weapon in the game and every escort, horde and swarm event punishes you for showing up with it. The strip is also once per enemy per 25s, so a fight with three affixed elites forces you to choose which unfairness you are willing to live with.
- **Status:** needs code

### Cairnbreaker

*Ten seconds of nothing. Then the hill moved.*

- **Slot:** Weapon — Hammer (two-handed)
- **The Long Wind:** You bank 1 Weight stack per second while not attacking (2/sec while sprinting), to a maximum of 10. Your next hit spends every stack for +18% damage per stack, up to +180%, and at a full 10 stacks the hit is a guaranteed Stun regardless of resistance. Taking any damage resets stacks to 0.
- **Also rolls:** BonusHammerDamage 0.50, CriticalHitDamage 0.60, MaxHealth 200, DodgeChance 0.08, AttackSpeed -0.35, Armor 80
- **Build:** The one-swing patience build. Combat becomes stalking: circle at range for ten seconds, take zero hits, then land a single 280% strike with a guaranteed Stun attached. It rewards the player who can read a fight well enough to be untouched for ten straight seconds, and it is the only build where NOT attacking is the primary action.
- **Works with:** The guaranteed Stun at 10 stacks is a scripted Shatter trigger — pair with any Frostbite ally or a Rimewake wielder and the x2.00 lands on demand rather than on a dice roll. Evasive, Ironhide and Unbreakable exist to protect the bank. Rain's stun x1.25 extends the stun duration. Windrunner doubles bank rate through sprint. Anti-synergy with LifePerHit and Vampiric — you barely hit anything.
- **Drawback:** Any damage taken, from any source including a Molten aura tick or a status DoT, wipes the bank to zero. This means you cannot be burning, bleeding or poisoned at all, and AoE-heavy fights make the talent unusable. AttackSpeed -0.35 also means the fallback swing is dreadful, so a wipe is not a small loss — it is the whole weapon.
- **Status:** needs code

### Keepwright's Maul

*Give me twenty seconds and a flat stone and I will give you a country.*

- **Slot:** Weapon — Hammer (two-handed)
- **Raise the Palisade:** A ground slam plants a 4m stone wall at the impact point: 2500 HP, 20s duration, one wall at a time. Allies within 3m of your wall gain +150 Shield, refreshing every 2s. Building or repairing any player structure with the Maul equipped is 2x speed and refunds 20% of materials.
- **Also rolls:** BonusHammerDamage 0.30, Armor 150, MaxShield 200, ShieldRegenRate 6, MaxHealth 250, ProficiencyXPBonus 0.25, Resolve 25
- **Build:** The field engineer. You reshape the arena mid-fight: split a pack in half, cut a boss's charge lane, wall off a revive, or turn an open field into the chokepoint your Held Line partner needs. Out of combat you are the party's construction engine, which makes this the only Mythic that meaningfully accelerates base-building.
- **Works with:** Construction proficiency; Bulwark and Ironhide stack with the ally Shield aura. The natural pair is The Held Line — Maul raises the palisade, the pike holds the gap. In co-op the +150 Shield refresh keeps a squishy Waspspine or Moonwake gatherer alive inside a hot zone. Blocking abilities and Unbreakable turn the wall pocket into a genuine fortress.
- **Drawback:** The wall blocks you too — no friendly pass-through, so a badly placed slam traps you with the pack or cuts you off from a downed ally. While a wall stands your OutgoingDamageMultiplier is -0.20, so every second of defense is paid for in offense, and there is no way to dismiss a wall early.
- **Status:** needs code

### Rimewake

*Cold enough to hold still. Then a reason to.*

- **Slot:** Weapon — Hammer (two-handed)
- **Snowsworn:** Rimewake carries the only self-completing reaction chain in the game: its own on-hit rolls produce Slow, then Freeze (Deep Freeze upgrades the Slow to Frozen), then Stun (Shatter, x2.00). No other item rolls all three cold statuses at these values simultaneously — one wielder can run the entire chain solo without a partner.
- **Also rolls:** ApplySlowOnHitChance 0.40, ApplyFreezeOnHitChance 0.45, ApplyStunOnHitChance 0.30, BonusHammerDamage 0.35, IncreasedDamageToEnemiesUnderStatusEffects 0.30, FreezeResistance 0.30, DamagePerHit -0.20, BurnResistance -0.30
- **Build:** The solo reaction engine. Your damage does not come from the swing, it comes from the chain: Slow lands, Deep Freeze upgrades it to Frozen, the next Stun roll Shatters for x2.00 on top of your +30% versus afflicted. In Snow (freeze x1.15) the chain closes roughly a swing earlier, which is enough to change a losing fight.
- **Works with:** Frostbite is the natural perk; Opportunist adds +25% on top of the +30% IncreasedDamageToEnemiesUnderStatusEffects. In co-op you are the ideal front half for Sunreturn (line-wide Shatter), Anvilfall's aftershocks (each 40 Stun buildup landing on your Frozen targets) or a Cairnbreaker's guaranteed 10-stack Stun. Snow weather is home; Rain (freeze x0.90) is tolerable; Clear (burn x1.15) is hostile.
- **Drawback:** DamagePerHit -0.20 means the raw swing is genuinely poor — if the chain does not close, you did nothing. BurnResistance -0.30 makes you paper against Molten affix elites, fire hazards and Clear-weather burn x1.15, and Freeze-immune enemies (which the deep-cold regions are full of) reduce this Mythic to a below-average hammer.
- **Status:** ready

### Gravekeeper's Sledge

*He does not dig the graves. He waits beside them.*

- **Slot:** Weapon — Hammer (two-handed)
- **Weight of the Grave:** The Sledge is a parasite: it carries the highest status-conditional modifiers in the game on both sides of the ledger (+60% damage dealt to the afflicted, -35% damage taken from the afflicted) and pays for it with the worst swing speed of any Mythic. It has no way to apply a status itself. Something must be sick before this hammer means anything.
- **Also rolls:** IncreasedDamageToEnemiesUnderStatusEffects 0.60, DecreasedDamageFromEnemiesUnderStatusEffects 0.35, ApplyStunOnHitChance 0.35, BonusHammerDamage 0.45, Armor 140, MaxHealth 200, AttackSpeed -0.40, DodgeChance -0.10, StaminaCostReduction -0.20
- **Build:** The closer in a two-weapon party. Stacked with Opportunist (+25% vs afflicted) you sit at +85% against anything your partner has lit up, while simultaneously taking 35% less from those same enemies — so you can stand in the middle of a burning, bleeding, poisoned pack and simply not care. The build only exists if someone else is applying.
- **Works with:** Behind Hollowreed, Waspspine or Rimewake this is the single highest damage-per-swing weapon in the category. Opportunist is mandatory; Ironhide and Unbreakable cover the DodgeChance loss. The 0.35 Stun is your Shatter contribution once a partner freezes. In solo play it works only if you carry a Nova or DashStrike with a status attached, or run gem/runeword status application from sockets (Emberword).
- **Drawback:** AttackSpeed -0.40, DodgeChance -0.10 and StaminaCostReduction -0.20 — you swing slowly, dodge worse and run out of stamina faster than anything else in the game. Against clean, status-free enemies you have no conditional bonuses at all and are strictly worse than a Legendary hammer. Solo without an applier, this is the weakest Mythic listed here.
- **Status:** ready

### Tithe of the Ninth Row

*Nine rows for the lord, one for the crows, and this one for me.*

- **Slot:** Weapon — Sickle (one-handed)
- **Sheaf Charge:** Harvesting any crop, herb or plant grants 1 Sheaf (max 20; decays 1 per 60s while out of combat, never in combat). Each Sheaf grants +3% BonusSickleDamage, to +60%. At 20 Sheaves you may spend the whole bundle for The Reaping: an 8m sweep at 400% DamagePerHit that instantly applies 100 Bleed buildup (full threshold, no roll) to everything it touches.
- **Also rolls:** BonusSickleDamage 0.35, ApplyBleedOnHitChance 0.30, AttackSpeed 0.20, ProficiencyXPBonus 0.30, ItemQuantityFind 0.25, LifePerKill 15
- **Build:** Farm-then-fight. Your combat readiness is literally stored in your fields — you walk a harvest route before a raid and arrive at +60% with a nuke in your pocket. It is the only build where an hour of peaceful Farming is a mechanically correct combat preparation, and it makes crop timing, seasons and garden placement into raid logistics.
- **Works with:** Farming and Harvesting proficiency directly convert into damage. The Reaping's guaranteed 100 Bleed on a whole pack is the largest single reaction setup in the game: a Kindling ally immediately Ruptures all of them (x1.60), or you follow your own Burn source for Blood Boil (x1.35 + AoE bleed) which re-seeds the pack. Pairs beautifully with Wolfsbane Crescent on a partner, since you are both walking the same harvest route for different reasons.
- **Drawback:** Combat kills grant zero Sheaves — a long dungeon strips you down to nothing with no way to refuel inside it, and dying wipes the entire bundle instantly. You are strongest at the door and weakest at the boss, which is exactly backwards, and unplanned fights catch you at 0-3 Sheaves.
- **Status:** needs code

### Wolfsbane Crescent

*Ask what she cut this morning and you will know how you die tonight.*

- **Slot:** Weapon — Sickle (one-handed)
- **Last Cut:** The blade retains the sap of the last plant species you harvested and coats itself for 90s or 40 hits, whichever ends first. Nightshade: ApplyPoisonOnHitChance +0.50. Emberbloom: ApplyBurnOnHitChance +0.50. Frostmoss: ApplyFreezeOnHitChance +0.50. Bloodthistle: ApplyBleedOnHitChance +0.50. Dreamer's Cap: ApplyTerrifyOnHitChance +0.40. Marshcreep: ApplySlowOnHitChance +0.50. Only one coating at a time; a new cut wipes the old.
- **Also rolls:** BonusSickleDamage 0.40, AttackSpeed 0.25, IncreasedDamageToEnemiesUnderStatusEffects 0.30, ProficiencyXPBonus 0.25, LifePerHit 5, DodgeChance 0.06
- **Build:** The pharmacist. You choose your *status* per fight by choosing what to cut on the way in (there is no damage-type taxonomy in Mythic — the coating picks which status you apply, not which element you deal), and you plant gardens near the content you intend to farm so the right coating is always within 90 seconds. Against a Molten Champion you cut Frostmoss; against a Frozen one you cut Emberbloom; against a party running Kindling you cut Bloodthistle and let them Rupture. This is the single most theorycraftable item in the category — the build is 'a supply chain'.
- **Works with:** Every live reaction is reachable: Bloodthistle into a Kindling ally is Rupture x1.60; Emberbloom into a Venomancer ally is Blood Boil x1.35; Nightshade under Overcast (poison x1.10) into a fire source is Toxic Bloom; Frostmoss into an Anvilfall aftershock or Cairnbreaker's guaranteed stun is Shatter x2.00; Marshcreep into a Frostbite ally is Deep Freeze. Alchemy and Harvesting proficiency directly extend your options.
- **Drawback:** Uncoated, the Crescent has zero status application and OutgoingDamageMultiplier -0.25 — worse than a Legendary sickle. The 90s / 40-hit timer means long fights strip you mid-boss with no herb in reach, and the wrong coating (Frostmoss on a Frozen-immune elite) is a fully wasted weapon slot. You are permanently dependent on the world's flora, which weather and your own Culler-style ecological damage can remove.
- **Status:** needs code

### Redsheaf, the Bloodletter

*Bring it in while it is ripe. Nothing keeps.*

- **Slot:** Weapon — Sickle (one-handed)
- **Harvest the Wounded:** Enemies below 35% health register as harvest nodes. Killing one grants a Reaped stack (max 10, 12s, refreshed on each reap). Each stack: +5% AttackSpeed and +4 LifePerHit. At 10 stacks, your next kill spreads a full 100 Bleed buildup to every enemy within 8m — turning the pack into a fresh field of nodes.
- **Also rolls:** BonusSickleDamage 0.45, ApplyBleedOnHitChance 0.40, AttackSpeed 0.20, LifePerKill 20, LifePerHit 4, CriticalHitChance 0.10
- **Build:** The chain-reaper. At 10 stacks you are at +50% attack speed and +44 LifePerHit, functionally unkillable inside a crowd — but the whole engine only spins if bodies keep dropping, so you deliberately wound broadly first and execute in a rhythm rather than killing one target at a time. It is a build about kill ORDER, which nothing else in the category asks you to think about.
- **Works with:** Executioner and Vampiric are the intended perks. The 10-stack Bleed burst hands a Kindling ally an 8m Rupture (x1.60) or feeds your own Blood Boil if you carry any burn source. Cleave in a Q/E slot spreads the sub-35% window across the pack fast. In co-op, a Waspspine or Hollowreed partner softening everything into the reap window turns you into a perpetual-motion machine.
- **Drawback:** -35% damage to Boss-tier enemies — bosses never sit in a meaningful reap window, so the entire talent switches off in exactly the fights that matter most. Stacks decay in 12s, so any lull, any repositioning, any ranged phase drops you to baseline, and you cannot generate a single stack from an enemy above 35% health.
- **Status:** needs code

### Culler's Crook

*He kept a ledger of every animal in the valley. Half the pages are crossed out.*

- **Slot:** Weapon — Sickle (one-handed)
- **Thinning the Herd:** Each beast species you kill accrues a Cull mark (max 10, decays 1 per in-game day). Each mark: +8% damage against that species, to +80%. But the marks feed back into the ecology — that species' local regrowth slows 25% per mark, and at 10 marks it stops spawning in the region for 3 in-game days. Predators of a culled species migrate out; its prey overpopulates.
- **Also rolls:** BonusSickleDamage 0.40, ApplyBleedOnHitChance 0.35, BonusDamageToSuperiorEnemies 0.25, ProficiencyXPBonus 0.35, ItemQuantityFind 0.20, BonusSprintSpeed 0.10
- **Build:** Ecological warfare. You are not building a character, you are editing a region — cull the wolves and the deer explode, which crashes the herb fields but feeds the Cooking economy; cull the boars and the wolves leave, which makes the road safe and the pelt market collapse. Players will deliberately cull one species to summon a different one into the vacancy. The build is 'I decide what lives here.'
- **Works with:** Hunting proficiency and the ecology simulation are the whole item. Cooking and Trading feel the shockwave first — engineered scarcity moves stall prices, which makes this a genuine economy weapon in co-op. GiantSlayer covers the Superior+ variants of your marked species. Pairs with Moonwake Sickle on a partner, who profits from the flora rebound after a herbivore cull.
- **Drawback:** You are destroying your own supply. At 10 marks the culled species drops no crafting materials and grants zero Hunting XP, so maximum damage arrives exactly when the target is worthless to kill. Worse, the migrations are real and persistent — cull carelessly and the region you live in loses the resource loop you needed, for days, and your co-op partners feel it too.
- **Status:** needs code

### Moonwake Sickle

*Everything worth cutting grows at night. So does everything worth fearing.*

- **Slot:** Weapon — Sickle (one-handed)
- **Cut by Moonlight:** Between dusk and dawn: all gathering yields +2 additional items, with a 15% chance to upgrade one to a rare-tier herb, and every unharvested node within 40m is revealed as a drifting mote through terrain. In daylight the blade is dull: -50% gathering yield and no reveal.
- **Also rolls:** ItemQuantityFind 0.35, ItemRarityFind 0.25, ProficiencyXPBonus 0.30, BonusSickleDamage 0.25, BonusSprintSpeed 0.10, StaminaRegenRate 0.20, DodgeChance 0.08
- **Build:** The night-gatherer. Your entire play loop inverts: you sleep through the profitable-and-safe daylight and work the dark, running 40m reveal sweeps across fields nobody else can see. It is the fastest route to Harvesting, Alchemy and Farming mastery in the game, and it makes the day/night cycle a scheduling decision rather than lighting.
- **Works with:** TreasureHunter and Scholar compound the yield and XP. Windrunner and the +10% sprint make the reveal radius into a genuine route optimizer. Feeds Wolfsbane Crescent and Tithe of the Ninth Row directly — a Moonwake gatherer is the supply line for both of those builds in a co-op group. Discovery/fast-travel unlocks pile up fast because you cover so much ground at speed.
- **Drawback:** -30% MaxHealth while the talent is active. You are at your most valuable and most fragile at exactly the same time, in the dark, alone, in the open, where the world is hardest. Daylight halves your gathering, so there is no safe mode — and the mote reveal draws you off known paths into fights this sickle cannot win.
- **Status:** needs code

### Seedgiver

*Walk where she has walked. Something will be growing.*

- **Slot:** Weapon — Sickle (one-handed)
- **Every Death a Furrow:** Every enemy you kill leaves a Bloomsite where it fell — a harvestable node yielding one random herb plus a 20s buff drawn from: +15% AttackSpeed, +150 Shield, +0.20 CriticalHitChance, or full status cleanse. Bloomsites rot after 25s. You cannot harvest your own Bloomsites; only other players can.
- **Also rolls:** BonusSickleDamage 0.35, ApplyBleedOnHitChance 0.30, AttackSpeed 0.20, ProficiencyXPBonus 0.25, ItemQuantityFind 0.30, Resolve 20
- **Build:** The provider. You fight ahead of the group and leave a trail of buffs and reagents behind you, so the party's power is a function of how fast you clear and how well they follow. It creates a real spatial dance in co-op — you push, they sweep, and a fight fought in the wrong order wastes everything you planted. Also quietly the best reagent farm in the game, for everyone but you.
- **Works with:** The cleanse Bloomsite is a party answer to Molten and Frozen affix auras and to enemy Burn/Poison stacks — it is the only non-consumable cleanse in the category. The +150 Shield rolls pair with Bulwark and Keepwright's Maul; +0.20 CriticalHitChance turns a Gravekeeper's Sledge swing into a delete. Attuned and Vampiric partners benefit most. Feeds Wolfsbane Crescent partners with emergency coating herbs mid-fight.
- **Drawback:** Solo, this talent is entirely wasted — Bloomsites rot untouched in 25s and you may never harvest them, so a large fraction of your Mythic's power simply does not exist when you play alone. LifePerKill is also reduced by 15% because the life goes into the ground instead of into you.
- **Status:** needs code

### Chaffcutter

*Wheat does not fight back either. It just stands in rows.*

- **Slot:** Weapon — Sickle (one-handed)
- **Winnowing:** Chaffcutter treats a crowd the way a scythe treats a field: it carries the fastest swing and the highest Bleed application of any weapon in the game, sustained entirely by kill-feed lifesteal, and it is deliberately terrible at fighting anything that does not die quickly. It is the only Mythic whose stat line is tuned against single targets on purpose.
- **Also rolls:** AttackSpeed 0.55, ApplyBleedOnHitChance 0.55, BonusSickleDamage 0.40, LifePerKill 25, LifePerHit 3, DamagePerHit -0.35, BonusDamageToSuperiorEnemies -0.40
- **Build:** The horde build. At +55% attack speed and 0.55 Bleed per hit you hang full Bleed on six or seven Normal enemies inside a few seconds and then heal 25 per body as they fall, which makes you self-sufficient in exactly the swarm content that kills everyone else. Deliberately the mirror of Wardsplitter — bring both in a duo and nothing in the world is a bad matchup.
- **Works with:** Cleave in a Q/E slot is the standard pairing. Vampiric compounds the LifePerKill engine into genuine immortality inside a pack. Every bleeding body is a Rupture target for a Kindling ally (x1.60) or a Blood Boil chain (x1.35 + AoE bleed) that re-seeds the pack you just bled. Opportunist adds +25% to the whole afflicted crowd. Excellent escort and horde-event weapon.
- **Drawback:** BonusDamageToSuperiorEnemies -0.40 and DamagePerHit -0.35 — against a single Elite, Champion or Boss you are close to useless, and the LifePerKill engine that keeps you alive has nothing to feed on in a solo-target fight, so you are fragile in exactly the same fights you are weak in. Bring a partner or bring a second weapon.
- **Status:** ready

### Fallowmere's Edge

*It has never killed anything. The village it fed has outlived four lords.*

- **Slot:** Weapon — Sickle (one-handed)
- **Fat of the Land:** The most generous gathering instrument ever forged and an openly bad weapon. It carries the highest combined ItemQuantityFind / ItemRarityFind / ProficiencyXPBonus of any item in the game, plus a stamina pool built for a full day of swinging at plants, and it pays for all of it in raw combat capability. It is a Mythic that says out loud that it is not for fighting.
- **Also rolls:** ItemQuantityFind 0.60, ItemRarityFind 0.30, ProficiencyXPBonus 0.50, MaxStamina 60, StaminaRegenRate 0.30, StaminaCostReduction 0.30, Power -0.35, BonusSickleDamage -0.20, MaxHealth -200
- **Build:** The economist. This is the endgame weapon for someone whose character sheet is a ledger — Farming, Harvesting, Alchemy, Cooking, Crafting and Trading all accelerate roughly 50-60% and the rare-tier drop rate on every gathered node climbs sharply. In a co-op group it is the item the party's supplier equips between fights and swaps out before them, and the swap decision itself is the gameplay.
- **Works with:** TreasureHunter and Scholar stack directly on top of it. It is the upstream supply for Wolfsbane Crescent (coating herbs), Tithe of the Ninth Row (Sheaves) and every Alchemy consumable the party drinks. Pairs with a Deepdelve partner for the mineral half of the economy, and with Culler's Crook to exploit engineered scarcity in the stall markets.
- **Drawback:** Power -0.35, BonusSickleDamage -0.20 and MaxHealth -200 make you meaningfully weaker than an unarmed player with a Rare weapon. There is no combat talent, no status application and no defensive line — carrying Fallowmere's Edge into a fight is a decision to lose it. The real cost is the weapon slot: you are always one ambush away from regretting it.
- **Status:** ready


---

## Armour

### Emberhusk Crown

*They buried the last Ashkeeper in her own forge. She walked out at dawn.*

- **Slot:** head
- **Kiln-Mind:** Burn applied to YOU deals no Health damage. Instead every Burn tick on you grants 1 stack of Kiln (max 10, each stack lasts 8s and refreshes on the next tick). Each Kiln stack grants +0.04 OutgoingDamageMultiplier and adds +6 Burn buildup to every melee hit you land. At 10 stacks your next hit consumes all stacks and applies Burn instantly (sets target BurnBuildup to threshold regardless of their BurnResistance).
- **Also rolls:** Armor +120, MaxHealth +180, ApplyBurnOnHitChance +0.20, IncreasedDamageToEnemiesUnderStatusEffects +0.15, BurnResistance 0.00 (locked, cannot be raised by any source)
- **Build:** Self-immolation bruiser. You deliberately set yourself on fire and stay on fire — walking into Molten affix pools, standing in campfires, tanking Burn hazards — because Burn is your damage resource instead of a threat. Ramp to 10 Kiln, then hand a guaranteed Burn to the pack for a partner to detonate. The build only exists because this item inverts a damage-over-time into a build resource.
- **Works with:** Kindling perk (faster self-ignition); Clear weather (burn x1.15) makes the ramp visibly faster and is the forecast you plan runs around; Molten Elite/Champion affix becomes a free generator; you are the Burn half of Rupture (Bleed then Burn, x1.60) for a Bleed partner and of Blood Boil (x1.35 + AoE bleed) in the other order; Toxic Bloom (Poison then Burn, x1.15) with a Venomancer partner; IncreasedDamageToEnemiesUnderStatusEffects and Opportunist stay live because you keep the whole pack Burning.
- **Drawback:** BurnResistance is locked at 0 and cannot be raised by gear, gems, or perks, and Burn buildup accrues on you at x2.0. At 0 Kiln stacks you suffer IncomingDamageMultiplier +0.15 — you are only tough while burning, so every fight starts fragile. Rain weather (burn x0.75) starves the whole engine.
- **Status:** needs code

### Coldiron Sallet

- **Slot:** head
- **Rimeward Reprisal:** When you take damage from an enemy that is currently Frozen, you immediately apply Stun to it (100%, 4s internal cooldown per enemy). Because Frozen-then-Stun is Shatter, every blow an ice-locked enemy lands on you detonates a x2.00 Shatter on itself — and the Stun still lands afterward.
- **Also rolls:** Armor +130, MaxHealth +200, FreezeResistance +0.45, StunResistance +0.30, ApplyFreezeOnHitChance +0.20, IncomingDamageMultiplier +0.10 (worse)
- **Build:** Frost bait-tank. You freeze a target and then deliberately stand in its swing arc instead of dodging — your defensive play IS the party's biggest damage multiplier. Turns the classic 'don't get hit' rule inside out for exactly one enemy type, and makes Frozen Champion packs self-destructive.
- **Works with:** Shatter (Frozen then Stun, x2.00) is the entire item; Deep Freeze (Slow then Freeze) from a Slow partner or a Rimebound Cuirass ally feeds you Frozen targets you never had to freeze yourself; Frostbite perk; Snow weather (freeze x1.15) raises the freeze rate; the Frozen Elite affix makes enemies arrive pre-armed for you; Block (Q/E) lets you bait the hit safely; Brittle (Frozen then Bleed, x1.45) is the alternative a Bleed partner can steal from you.
- **Drawback:** Permanent IncomingDamageMultiplier +0.10 — you take 10% more from every source in the game, forever. The talent pays out only when the enemy is both Frozen AND actively hitting you, so it rewards standing still in melee, and the 4s per-enemy internal cooldown means fast multi-hit attackers give you exactly one Shatter per rotation.
- **Status:** ready

### Cairnwatch Circlet

- **Slot:** head
- **Watchstone Mark:** Every 6s, the enemy within 25m carrying the highest total status buildup is marked with a Cairn. The marked enemy is outlined through walls for ALL party members, and every reaction detonated on it resolves at +0.25 multiplier for everyone (Shatter 2.00 -> 2.25, Rupture 1.60 -> 1.85, Brittle 1.45 -> 1.70). You personally are excluded from the bonus.
- **Also rolls:** Armor +80, MaxHealth +150, Resolve +12, StunResistance +0.25, DecreasedDamageFromEnemiesUnderStatusEffects +0.20
- **Build:** The party caller. You hold the front, keep the pack afflicted, and the helm automatically paints whichever target is one hit from detonating — your partners stop guessing at invisible buildup bars and start playing a coordinated detonation game. A support-tank build that exists only because this item externalises hidden state.
- **Works with:** Cross-player detonation assists (your marks are how your partner gets paid); Shatter, Rupture, Blood Boil, Brittle, Toxic Bloom all inherit the +0.25; Opportunist (+25% vs status-afflicted) on the detonating partner; Frostbite / Kindling / Venomancer builders on the party feed the mark selection; pairs naturally with Warden's Twinned Manacles or Rimebound Cuirass on the same team.
- **Drawback:** You are explicitly cut out of your own Cairn bonus, and while a Cairn is active you suffer OutgoingDamageMultiplier -0.25. Solo, the wallhack is mild flavour and the item is a below-Legendary helm — this is a co-op piece that punishes you for playing alone.
- **Status:** needs code

### Mask of the Nine Silences

- **Slot:** head
- **Dread Tithe:** Passive 12m aura applies 12 Terrify buildup per second to hostiles. Each currently Terrified enemy grants you ShieldRegenRate +12 and IncomingDamageMultiplier -0.04 (caps at 5 enemies, -0.20). When a Terrified enemy dies your Shield refills to MaxShield instantly. Terrify is applied by presence only — no attack required.
- **Also rolls:** MaxShield +400, ShieldRegenRate +10, ApplyTerrifyOnHitChance +0.35, ApplyWeakenOnHitChance +0.20, Armor +60, MaxHealth -100
- **Build:** Crowd-fear tank: the bigger the mob, the tankier you become, so you actively pull extra packs instead of splitting them. Inverts the usual 'fight them a few at a time' rule — you want to be surrounded by nine terrified things, because that is your entire defensive stat budget. A horde-diving Nova/Cleave build that is unplayable on any other chest of stats.
- **Works with:** Warbringer and Executioner on the panicking pack; Opportunist (+25% vs status-afflicted) counts Terrify, so the aura is also a damage buff for the whole party; Nova and Cleave (Q/E) to convert the crowd into Shield refills; IncreasedDamageToEnemiesUnderStatusEffects rolls on your weapon; pairs badly-on-purpose with Cairnwatch (fleeing targets ruin a partner's detonation window).
- **Drawback:** Terrified enemies flee — they scatter your pack, break your own melee uptime, and routinely aggro adjacent groups you did not want. Against a single Boss-tier target (immune to Terrify) the talent gives you literally nothing and you are left wearing a helm with MaxHealth -100 and Epic-tier Armor. It is the best helm in the game in a mob and the worst in a boss arena.
- **Status:** needs code

### Carapace of the Second Heart

- **Slot:** chest
- **Ossuary Bloom:** Damage lands on Shield at IncomingDamageMultiplier x0.60; any damage that overflows past Shield onto Health lands at x1.60. The moment your Shield breaks you gain 1.5s of total damage immunity (20s internal cooldown), and after a 6s delay Shield refills at 3x ShieldRegenRate until full.
- **Also rolls:** MaxShield +900, ShieldRegenRate +25, Armor +100, Resolve +10, HealthRegenRate set to 0 (locked), all Health healing received x0.25
- **Build:** Shield-cycling brawler. You stop treating shield break as a failure and start scheduling it: bait the boss's telegraphed heavy, eat it on purpose, phase through the wind-up with the 1.5s immunity, and re-engage while the 3x refill runs. Your health bar becomes a hard failure state rather than a resource, which makes the whole build about timing one specific incoming hit per 20 seconds.
- **Works with:** Block (Q/E) to control exactly when the shield breaks; Bulwark, Unbreakable and Ironhide perks scale the shield pool rather than the corpse-run; the Shielded monster affix teaches the fight you are already playing; Evade/DashStrike to spend the immunity window aggressively; LifePerHit and Vampiric are deliberately dead stats, which forces you off the standard sustain build.
- **Drawback:** HealthRegenRate is forced to 0 and all Health healing is cut to 25% — potions, LifePerHit, LifePerKill and allied heals are nearly worthless on you. Once Shield is down you take x1.60 to Health with no way to recover for 6 full seconds, and if the immunity is on cooldown when the shield pops, that is usually the run.
- **Status:** needs code

### Rimebound Cuirass

- **Slot:** chest
- **Hoarfrost Covenant:** You are permanently immune to Freeze and Slow (FreezeResistance and SlowResistance locked to 1.00). In exchange, every hit you land pulses 30 Slow buildup to all hostiles within 7m (1s internal cooldown) — you Slow the entire pack simply by fighting, which is the Deep Freeze precondition for your whole party.
- **Also rolls:** FreezeResistance 1.00 (locked), SlowResistance 1.00 (locked), Armor +140, MaxHealth +250, ApplyFreezeOnHitChance +0.25, AttackSpeed -0.25 (locked), BurnResistance capped at 0.00
- **Build:** The walking winter. You are a mobile Slow field: you never lose control of your own character, and every enemy near you is permanently one Freeze away from Deep Freeze. This creates a genuine party role — the Slow applicator who cannot be counter-slowed — and lets a Frostbite partner run a pure Freeze weapon with no setup of their own.
- **Works with:** Deep Freeze (Slow then Freeze, upgrades Slow to Frozen) is what your aura exists to enable, which then feeds Shatter (x2.00) off a Stun partner or a Coldiron Sallet ally, or Brittle (x1.45) off a Bleed partner; Snow weather (freeze x1.15, +Slow) stacks with the pulse; Frostbite perk; Rain (freeze x0.90) is your bad forecast; the Frozen Elite affix cannot touch you at all.
- **Drawback:** AttackSpeed -0.25 is permanent and unremovable — a quarter of your DPS is simply gone, and the aura's 1s ICD means slow weapons apply it less often, so hammers punish you twice. BurnResistance is capped at 0.00 and all Burn sources hit you at x1.25: Clear weather and Molten affixes delete you, and you cannot fix it with any other slot.
- **Status:** ready

### Hollowvow Harness

- **Slot:** chest
- **The Hollow Vow:** You are immune to all six status effects — Burn, Bleed, Poison, Slow, Freeze and Stun — including friendly-fire and environmental sources. The price is total: every reaction you personally detonate resolves at x1.00 (Rupture, Blood Boil, Shatter, Brittle, Toxic Bloom and Deep Freeze all collapse to no multiplier for you), and IncreasedDamageToEnemiesUnderStatusEffects / DecreasedDamageFromEnemiesUnderStatusEffects / Opportunist grant you nothing.
- **Also rolls:** BurnResistance 1.00, BleedResistance 1.00, PoisonResistance 1.00, SlowResistance 1.00, FreezeResistance 1.00, StunResistance 1.00 (all locked), Armor +180, MaxHealth +300, OutgoingDamageMultiplier -0.10
- **Build:** The pure-stat brawler in a status-soaked game. Every point of your damage must come from Power, DamagePerHit, AttackSpeed, CriticalHitChance and CriticalHitDamage, because the entire reaction economy is closed to you. In co-op you become the one who stands in the poison swamp, the Molten pool and the Vortex to hold ground and body-block hazards nobody else can survive, while your partners do the detonating behind you.
- **Works with:** Ironhide, Unbreakable, GiantSlayer, Executioner and Duelist are all status-agnostic and are the only perks worth wearing with it; BonusDamageToSuperiorEnemies and flat crit rolls carry the build; hard-counters the Molten and Frozen Elite affixes and every weather amplification (Rain stun x1.25, Snow freeze x1.15, Clear burn x1.15, Overcast poison x1.10) simultaneously; pairs with a Cairnwatch or Warden's Manacles teammate who supplies the reaction damage you gave up.
- **Drawback:** You are locked out of the single largest damage system in Mythic. Half the perk list, most weapon affixes, both status-conditional defence and offence attributes, and every gem/runeword built around status become dead stats on you — and you eat OutgoingDamageMultiplier -0.10 on top for the privilege. Theorycrafting with this on is subtraction, not addition.
- **Status:** needs code

### Thornwake Cuirass

- **Slot:** chest
- **Answering Bramble:** Every time you take damage, all hostiles within 6m gain 55 Bleed buildup (100%, 3s internal cooldown). You do not need to hit anything, face anything, or survive the hit — being struck is the whole activation. At two hits taken you have the pack at threshold.
- **Also rolls:** Armor +150, MaxHealth +320, BleedResistance +0.40, DecreasedDamageFromEnemiesUnderStatusEffects +0.25, HealthRegenRate +10, DodgeChance -0.15
- **Build:** Retaliation aggro-tank. Your job is to be hit by as many things as possible at once, and your defensive stat (DecreasedDamageFromEnemiesUnderStatusEffects +0.25) is self-fulfilling — the Bleed you inflict by being punched is what makes the punches weaker. A pull-everything, dodge-nothing playstyle that no other armour rewards.
- **Works with:** You are the Bleed applicator for Rupture (Bleed then Burn, x1.60) — an Emberhusk Crown or Kindling partner detonates a whole pack you bled for free; Blood Boil (Burn then Bleed, x1.35 + AoE bleed) in the other order; Brittle (Frozen then Bleed, x1.45) off a Rimebound ally's Deep Freeze; Opportunist and IncreasedDamageToEnemiesUnderStatusEffects on your own weapon; Vampiric and Bulwark perks.
- **Drawback:** DodgeChance -0.15 — the item actively strips your ability to avoid damage, because avoiding damage turns it off. The 3s internal cooldown means a single hard-hitting Boss gives you one proc per rotation while a trash pack gives you full uptime, so it scales backwards against the content that matters most. Bleed-immune and ranged enemies leave you with nothing but flat armour.
- **Status:** ready

### The Auditor's Brigandine

- **Slot:** chest
- **Actuarial Plate:** Your armour is underwritten by your cargo: +1 Armor per 250 gold of sale value carried in your inventory (cap +400), and IncomingDamageMultiplier -0.02 per 10,000 gold carried (cap -0.20). Every item you sell issues a Warranty: 15% of the sale price is granted instantly as Shield, up to 500.
- **Also rolls:** Armor +60, MaxHealth +200, Resolve +8, ItemRarityFind +0.20, ItemQuantityFind +0.20
- **Build:** The loaded caravaneer. Trading proficiency becomes a defensive stat, so you run long deep expeditions fat with loot and get measurably tankier exactly when you have the most to lose. It inverts every player's instinct to bank early — and it lets a Trading/Crafting main survive the walk home without ever building for combat. In co-op you are the mule who can actually make it back.
- **Works with:** Trading proficiency track and stall/merchant systems (the Warranty makes selling a combat action); TreasureHunter perk stacks with the native ItemRarityFind/ItemQuantityFind; Ghostgait Sollerets on a partner who extracts loot you then carry; fast-travel discovery runs where the danger is the journey, not the fight.
- **Drawback:** Death or stashing your cargo strips the entire bonus instantly, so the safest possible play — offloading loot at the nearest chest — is what makes you fragile. It contributes nothing to damage, nothing to any reaction, and nothing to party setup, and in a fresh dungeon with empty pockets it is a Rare-tier chest piece.
- **Status:** needs code

### Gauntlets of the Held Breath

- **Slot:** hands
- **Reciprocal Guard:** A Block timed within 0.25s of the incoming hit absorbs 100% of the damage, converts it 1:1 into Shield (cap 300 per block), and reflects the attacker's own status buildup back at them at 150%. If they were applying Freeze you reflect Freeze; a Molten affix attack reflects Burn; a Rain-boosted stun reflects Stun.
- **Also rolls:** MaxShield +300, ShieldRegenRate +8, Armor +90, StunResistance +0.35, StaminaCostReduction +0.30
- **Build:** Parry-monk. You do not build resistance to enemy elements — you build a mirror, so the deadlier the enemy's kit, the more reaction fuel it hands you. The signature play is beating an Elite with its own affix: reflect the Frozen affix's Freeze, then Stun it yourself for a x2.00 Shatter that the enemy loaded the gun for.
- **Works with:** Block (Q/E) is mandatory; the Molten and Frozen Elite/Champion affixes become your generators; reflected Freeze into your own follow-up Stun is Shatter (x2.00), reflected Burn into a Bleed partner is Rupture (x1.60); Rain weather (stun x1.25) makes reflected Stun brutal; Unbreakable and Ironhide perks; StaminaCostReduction lets you block far more often than a normal build.
- **Drawback:** A non-perfect Block costs double Stamina and inflicts Broken Guard: IncomingDamageMultiplier +0.30 for 2s. The talent is entirely dead without Block slotted, so it permanently consumes one of your only two ability slots — you can never run Evade+Nova, Cleave+DashStrike, or any offensive pair again. Against enemies that apply no status at all, half the item does nothing.
- **Status:** needs code

### Grasp of the Thousand Cuts

- **Slot:** hands
- **Weightless Ledger:** Each successful Dodge grants 1 Feather (max 8, 10s duration). Each Feather grants DodgeChance +0.02 and Armor +15. At 8 Feathers your next attack expends all of them for a strike at OutgoingDamageMultiplier +1.00 that applies 60 Bleed buildup. Taking any damage removes 4 Feathers at once.
- **Also rolls:** DodgeChance +0.20, MaxStamina +50, StaminaRegenRate +6, AttackSpeed +0.10, Armor -50, MaxHealth -150
- **Build:** Untouchable duelist, where defence IS the damage ramp. A flawless eight-dodge chain is not just survival — it is a loaded burst window, so you learn boss patterns to farm dodges rather than to avoid them. It is the only build in the game where the correct move against a slow telegraph is to stand in it and dodge on frame instead of walking away.
- **Works with:** Evasive, Duelist and Quickened perks; Evade (Q/E) for guaranteed Feathers on demand; the Bleed payload sets up Rupture (x1.60) with any Burn partner or Blood Boil (x1.35) in reverse; Opportunist (+25% vs status-afflicted) on the follow-up; BonusDaggerDamage and CriticalHitDamage rolls; hard-countered by the Vortex affix, which strips your spacing.
- **Drawback:** Armor -50 and MaxHealth -150 baseline mean that the instant you are actually hit you are strictly worse than a Rare glove — and that same hit also eats 4 Feathers, halving your ramp. Feathers decay entirely out of combat, so every single engagement starts you at zero with negative stats.
- **Status:** needs code

### Rootbinder Wraps

- **Slot:** hands
- **Green Tithe:** Harvesting, Farming or Fishing actions grant a Verdant charge (max 5, persists 10 minutes, cannot be gained in combat). A charge is spent automatically to fully cleanse one incoming status effect on you or on an ally within 15m, and grants that target PoisonResistance +0.30 for 20s.
- **Also rolls:** PoisonResistance +0.40, HealthRegenRate +12, MaxStamina +30, Armor +50, ProficiencyXPBonus +0.30
- **Build:** The forager-medic. Time spent farming, fishing and harvesting between fights literally stocks the party's defensive consumables — non-combat play converts directly into co-op combat power with no crafting step. A player who never builds for damage can be the reason the party's Frozen tank walks out of a Champion pull.
- **Works with:** Harvesting, Farming, Fishing and Alchemy proficiency tracks; a Venomancer partner can flood the ground with Poison because you and your cleansed allies shrug it off; Overcast weather (poison x1.10) is your best forecast; Attuned and Scholar perks; saves a Carapace of the Second Heart ally from a Freeze during their shield-refill window.
- **Drawback:** Charges only regenerate outside combat by gathering, so a long dungeon with no flora leaves you wearing a plain glove for the entire run. The auto-cleanse fires on the first status it sees regardless of severity — a harmless Slow will burn the charge you were saving for a Stun — so the item constantly wastes itself unless you fight in a controlled order.
- **Status:** needs code

### Warden's Twinned Manacles

- **Slot:** hands
- **Shared Iron:** Bind to one party member within 40m. 35% of all damage they take is rerouted to you after your own mitigation, and 100% of status buildup applied to them lands on you instead. In return they inherit your DodgeChance, and you gain IncomingDamageMultiplier -0.02 per 10% Health they are missing (cap -0.20).
- **Also rolls:** Armor +160, MaxHealth +350, DecreasedDamageFromEnemiesUnderStatusEffects +0.25, BurnResistance +0.20, BleedResistance +0.20, FreezeResistance +0.20, StunResistance +0.20
- **Build:** The true guardian. Your partner can run a build that is otherwise unplayable — full glass crit, zero resistances, no defensive perks — because they physically cannot be frozen, stunned or burned while bound to you. It creates a two-player archetype: one player carries all the defence for both, and the other spends every stat on the reaction chain.
- **Works with:** Bulwark, Ironhide and Unbreakable to make the rerouted damage survivable; a bound Duelist/Executioner/Opportunist partner never loses a combo to a mid-animation Freeze; a Hollowvow Harness partner is a degenerate case worth discovering; the transferred status makes YOU the reaction target, which a Cairnwatch caller can turn to the party's advantage; stacks conceptually with Grasp of the Thousand Cuts on the bound partner, since they get your DodgeChance too.
- **Drawback:** Solo it is completely inert — no bind target, no talent, and the base statline alone is Legendary-grade at best. The transferred status buildup does not check your resistances on transfer (only for the resulting threshold), so a Poison-heavy or Overcast fight drowns you personally while your partner strolls through it, and the -0.20 only unlocks when your partner is already nearly dead.
- **Status:** needs code

### Grave-Tender's Mitts

- **Slot:** hands
- **Last Rites:** Every enemy you kill exhales: all hostiles within 8m gain 45 Poison buildup. No internal cooldown, no chance roll, no positional requirement — the corpse does the work.
- **Also rolls:** LifePerKill +90, ApplyPoisonOnHitChance +0.30, PoisonResistance +0.35, Armor +100, MaxHealth +180, HealthRegenRate -6
- **Build:** Attrition chain-killer. All of your sustain arrives on kill, and each kill poisons the next wave, so you deliberately execute the weakest enemy in a pack first to open the chain rather than focusing the dangerous one. Two kills in a pack leaves everything left standing afflicted, which keeps DecreasedDamageFromEnemiesUnderStatusEffects and Opportunist live for the whole party at no cost.
- **Works with:** Toxic Bloom (Poison then Burn, x1.15 + AoE poison) — a Kindling or Emberhusk partner detonates your corpse-clouds into a second poison wave; Venomancer and Vampiric perks; Overcast weather (poison x1.10); Cleave and Nova (Q/E) to reach the kill threshold on several targets at once; Executioner for the opening execution.
- **Drawback:** HealthRegenRate -6 makes you net-negative out of combat and there is no LifePerHit anywhere on the item — against a single large enemy with no adds you have literally zero sustain and are wearing a strictly worse glove. Poison-immune families and Boss-tier fights turn the talent off entirely, and it never fires until something is already dying.
- **Status:** ready

### Greaves of the Unmoved Stone

- **Slot:** legs
- **Rooted Bastion:** Standing with no movement input for 1.5s Roots you: IncomingDamageMultiplier -0.45, full immunity to displacement (Vortex pulls, knockback, charges), and immunity to Stun and Freeze. While Rooted your melee reach is increased 25%. Moving or dodging breaks Root and applies a 4s lockout before it can be re-established.
- **Also rolls:** Armor +200, MaxHealth +300, StunResistance +0.30, FreezeResistance +0.30, BonusSprintSpeed -0.30
- **Build:** The anvil. You choose ground and refuse to leave it, and the 25% reach turns spears and hammers into a genuine spacing weapon — you make the boss come to you rather than chasing it. It is the only build in the game where the optimal answer to a charge is to stop moving entirely.
- **Works with:** BonusSpearDamage and BonusHammerDamage rolls to exploit the reach; Block and Cleave (Q/E), since Evade is actively harmful; Ironhide, Unbreakable and Bulwark; hard-counters the Vortex affix, which is otherwise the worst thing that can happen to a melee player; a Rimebound or Thornwake ally can hold the pack in your reach bubble.
- **Drawback:** BonusSprintSpeed -0.30 permanently, and the 4s lockout means a single panic dodge costs you your entire defensive identity for the most dangerous four seconds of the fight. Any mechanic that forces movement — fire pools, Molten affix trails, ground telegraphs, kiting bosses — makes this the worst legs slot in the game, and you cannot chase a fleeing Terrified pack at all.
- **Status:** needs code

### Tidewritten Tassets

- **Slot:** legs
- **Barometer:** Your armour reads the sky. Every hit you land applies 35 extra buildup of whichever status the current weather amplifies: Rain -> Stun, Snow -> Freeze, Clear -> Burn, Overcast -> Poison. Exactly one is ever active, it changes when the sky changes, and indoors or underground none of them are.
- **Also rolls:** Armor +120, MaxHealth +240, Resolve +10, StaminaRegenRate +5, DecreasedDamageFromEnemiesUnderStatusEffects +0.30
- **Build:** The weather-reader. Your defence (DecreasedDamageFromEnemiesUnderStatusEffects +0.30) only pays out because you personally keep everything afflicted — so survival is bought with offence, and the offence is dictated by the forecast. You plan expedition timing around the sky and swap your Q/E and your partner's builder to match it, which makes weather a build decision instead of a filter.
- **Works with:** Rain (stun x1.25, +Slow) stacks your Stun and hands a Slow to a Deep Freeze partner; Snow (freeze x1.15) makes you the Freeze half of Shatter (x2.00) or Brittle (x1.45); Clear (burn x1.15) makes you the Burn half of Rupture (x1.60) or Blood Boil (x1.35); Overcast (poison x1.10) sets up Toxic Bloom; Kindling, Frostbite and Venomancer rotate in and out of relevance with the sky; Opportunist stays permanently live.
- **Drawback:** Zero effect indoors, in caves, in dungeons, or in any weather-suppressed boss arena — a very large share of the game's hardest content. You never choose which status you apply; the sky does, and a mid-fight weather flip can silently break the reaction your partner set up three seconds ago.
- **Status:** ready

### Faultline Cuisses

- **Slot:** legs
- **Concussive Settling:** Any single blow that removes 10% or more of your MaxHealth emits a 6m shockwave applying 40 Stun buildup to everything in it, and grants a Fracture stack (max 5). Each Fracture grants OutgoingDamageMultiplier +0.06 and reduces your Armor's effectiveness by 4%. Fractures clear after 12s without being hit.
- **Also rolls:** MaxHealth +450, Armor +150, StunResistance +0.20, HealthRegenRate +10, DodgeChance -0.10
- **Build:** Masochist bruiser. You get paid for eating the big telegraphed hit rather than dodging it, and the payment is Stun buildup you can immediately Shatter. The ramp is a live gamble: five Fractures is +0.30 damage and 20% less effective armour, so the build accelerates toward its own death and the skill is knowing when to disengage for 12s.
- **Works with:** Shatter (Frozen then Stun, x2.00) — a Rimebound Cuirass or Frostbite partner freezes the pack, your face-tank shockwave stuns it; Rain weather (stun x1.25) makes a single shockwave threshold the whole pack; GiantSlayer and Warbringer; BonusDamageToSuperiorEnemies rolls; Carapace of the Second Heart's shield break is a reliable way to trigger the 10% threshold on purpose.
- **Drawback:** DodgeChance -0.10 and the talent only pays out on hits that take a tenth of your bar, so the item wants you low and hit hard. At 5 Fractures a fifth of your armour has stopped working precisely when you are taking the most damage — the ramp and the death spiral are the same mechanic. Chip-damage fights give you nothing at all.
- **Status:** needs code

### Sabatons of the Long March

- **Slot:** feet
- **Ground Gained:** Every 100m travelled on foot without taking damage banks 1 League (max 25). On entering combat, all banked Leagues convert for that fight — each grants MaxShield +12 and StaminaCostReduction +0.01 (cap +300 Shield, +0.25) — and are then spent. Fast travel banks nothing.
- **Also rolls:** BonusSprintSpeed +0.35, MaxStamina +60, StaminaRegenRate +8, Armor +70, MaxShield +100
- **Build:** The overlander. Walking the world instead of teleporting through it is mechanically paid for: you arrive at the dungeon door already carrying a full expedition shield and a quarter off every stamina cost. Exploration becomes a pre-buff rather than downtime, and the route you take between objectives is now a build decision.
- **Works with:** Windrunner and Quickened perks; Evade and DashStrike (Q/E) benefit directly from the banked StaminaCostReduction; the fast-travel-unlock system stays intact (discovering nodes still pays, using them does not); the shield front-loads exactly the long attrition boss fights that Carapace or Hollowvow builds want; a partner running Ghostgait Sollerets can scout the route damage-free alongside you.
- **Drawback:** A single point of damage on the road — one wandering hostile, one fall, one hazard tick — zeroes every League you banked. Fast travel banks nothing at all, so the item taxes the game's main convenience system, and in a back-to-back dungeon with no travel between pulls it is a plain +70 Armor boot for the entire run.
- **Status:** needs code

### Ashwake Treads

- **Slot:** feet
- **Cinder Wake:** You leave a 2m-wide burning wake behind you for 6s. The wake deals NO damage; enemies standing in it gain 25 Burn buildup per second. Any ally who applies Bleed to an enemy standing in your wake triggers Rupture (x1.60) immediately, without that enemy ever needing to reach the Burn threshold.
- **Also rolls:** ApplyBurnOnHitChance +0.25, BurnResistance +0.50, BonusSprintSpeed +0.20, MaxStamina +40, Armor +60
- **Build:** Kiting arsonist. Your movement is your status application, so the correct play is to never stop and never fight where you stand — you draw the pack across ground you have already lit. It is defensive by geometry rather than mitigation: the safest place in the arena is behind you, and the enemy has to walk through fire to reach it.
- **Works with:** Rupture (Bleed then Burn, x1.60) is written into the talent — you hand free Burn to any Thornwake Cuirass or Bleed-weapon partner; Blood Boil (x1.35 + AoE bleed) in the other order; Kindling perk; Clear weather (burn x1.15) thickens the wake; Toxic Bloom (Poison then Burn) with a Venomancer or Grave-Tender ally; Emberword runeword; Evade and DashStrike to lay wake on demand.
- **Drawback:** The wake burns your party too — allies in it accrue 15 Burn buildup per second, so it actively sabotages a melee partner's positioning. Rain (burn x0.75) and any water crossing extinguish it entirely, and if you stand still your own trail catches up and puts 5 Burn buildup per second on you. This boot cannot be worn by a player who likes holding ground.
- **Status:** needs code

### Ghostgait Sollerets

- **Slot:** feet
- **Unwitnessed:** After 4s without dealing or taking damage you become Unwitnessed: enemy detection range against you is reduced 70%, and you gain ItemRarityFind +0.40 and ItemQuantityFind +0.30. Looting, gathering and opening chests do not break it. The first attack you make from Unwitnessed cannot be dodged and applies 100 buildup of whatever status your weapon rolls — then ends the state for 60s.
- **Also rolls:** DodgeChance +0.15, BonusSprintSpeed +0.15, MaxStamina +45, Armor +55, ItemRarityFind +0.15
- **Build:** The ghost-looter. You run zones far above your combat power, extract their loot without fighting, and when you do choose to fight you open with a guaranteed threshold-level status application for a partner to detonate. Defence through never being seen instead of mitigation — the only build where the correct response to a Champion pack is to walk through it.
- **Works with:** TreasureHunter, Evasive and Windrunner perks; the opener feeds whichever reaction your weapon is built for — Freeze into a Stun partner is Shatter (x2.00), Bleed into a Burn partner is Rupture (x1.60), Slow into Freeze is Deep Freeze; cross-player detonation assists pay you for the setup; the Cairnwatch Circlet caller can mark your opened target instantly; supports fast-travel discovery runs deep into hostile territory.
- **Drawback:** A 60s lockout follows the opener and the state needs 4 full seconds of total passivity to enter, so it can never be re-established mid-fight — you get exactly one good moment per minute. All of your defensive value evaporates the instant you are detected, and the raw statline underneath is Epic-tier at best, so a fight that goes wrong is a fight you lose.
- **Status:** needs code


---

## Rings, Amulets, Necklaces and Bracelets

### Sablewrit Coil

*The scribe wrote the ledger backwards so the debts could be collected before they were owed.*

- **Slot:** Ring
- **Widdershins:** Reaction ordering is ignored for statuses YOU applied. Any Bleed+Burn pair on a target resolves as Rupture (x1.60) regardless of which landed first, and any Frozen+Bleed pair resolves as Brittle (x1.45) in either order. Both source statuses are still consumed as normal. Your pairs are checked BEFORE the standard reaction table, so Blood Boil (x1.35) and Toxic Bloom (x1.15) can never fire from your hits — they are always upgraded into their higher-multiplier mirrors.
- **Also rolls:** ApplyBurnOnHitChance +0.15, ApplyBleedOnHitChance +0.15, BurnResistance +0.20, BleedResistance +0.20, IncreasedDamageToEnemiesUnderStatusEffects +0.20
- **Build:** The order-free elementalist. Today a Rupture build has to sequence Bleed first and Burn second, which means one weapon does the setup and one does the payoff and you eat a bad multiplier every time you get the order wrong in a mob. Widdershins deletes the sequencing problem, so you can run two identical dual-status weapons, roll Bleed and Burn affixes on everything, and swing without thinking — every pair that lands is x1.60. It is the only build where you WANT random status application instead of controlled application.
- **Works with:** Rupture, Brittle, Blood Boil and Toxic Bloom (the last two are consumed and upgraded), Kindling and Frostbite perks, Emberword runeword (Ruby+Ruby), Clear weather (burn x1.15) for the Burn half. In co-op it is enormous on the DETONATOR seat: you no longer have to ask a partner which status they applied first.
- **Drawback:** Every reaction you trigger reflects 40 buildup of each CONSUMED status back onto you. One Rupture puts 40 Bleed and 40 Burn on your own bar. Three reactions inside the 6/sec decay window crosses the 100 threshold on both and you are burning and bleeding in the middle of the pack. Your own BurnResistance/BleedResistance are the only brake, and stacking them costs you the offense budget the ring exists to spend.
- **Status:** needs code

### The Patient Ledger

*Nothing is forgiven. Only filed.*

- **Slot:** Amulet
- **Ledger of Wounds:** Status buildup you apply decays at 0.5/sec instead of the standard 6/sec, but you apply only 50% buildup per hit. Buildup you personally applied is tracked on your HUD for every enemy within 40m, through walls and out of line of sight.
- **Also rolls:** ApplyPoisonOnHitChance +0.20, ApplySlowOnHitChance +0.20, IncreasedDamageToEnemiesUnderStatusEffects +0.25, PoisonResistance +0.15, Resolve +12
- **Build:** Siege priming. Normal status play is a 16-second window: hit hard, cross 100, detonate before decay eats it. This amulet turns it into a 3-minute window, so the build becomes 'tag the entire camp, then walk in and set it all off at once.' You spend the first minute of an encounter poking six enemies to 60-80 buildup with Poison and Slow, then make one Freeze pass and every one of them Deep Freezes simultaneously. A build that plays like a stealth game and pays off like an artillery strike, and it only exists because decay stopped mattering.
- **Works with:** Deep Freeze (Slow then Freeze) as the mass payoff, Toxic Bloom for the AoE poison spread, Venomancer and Frostbite perks, Opportunist (+25% vs status-afflicted) which is live on the whole primed camp at once, Overcast weather (poison x1.10). Co-op: a partner walking into your primed camp with any Burn source detonates six Toxic Blooms and every one pays you a cross-player assist.
- **Drawback:** Halved buildup per hit means you cannot burst a single target to threshold — a Champion or Boss Shatter setup takes roughly twice as long, and against a boss that phases out of status entirely you have no plan B. Worse, incoming buildup ON you also decays at 0.5/sec: a Molten Elite's Burn sticks to you for nearly two minutes, and there is no outrunning it.
- **Status:** needs code

### Stormglass Torc

*He was buried under his own snow, in a country that had never seen any.*

- **Slot:** Necklace
- **Private Sky:** Bind one weather type (Rain, Snow, Clear, Overcast) at any campfire. While equipped you project a 12m sphere of that weather centered on yourself. Inside the sphere, the bound weather's multipliers replace the world's for you AND everyone else standing in it. Rebinding requires a full rest.
- **Also rolls:** ApplyFreezeOnHitChance +0.12, FreezeResistance +0.25, Armor +80, MaxStamina +30, Resolve +10
- **Build:** The weather-locked specialist, finally playable. Right now a Frostbite/Deep Freeze build is at the mercy of the forecast — freeze x1.15 in Snow, x0.90 in Rain — so nobody commits to it. Bind Snow and you carry your own front: freeze x1.15 and a free Slow rider at high noon in a desert, permanently. The whole build is 'pick one weather multiplier and construct your entire kit around always having it,' which is not a decision the game currently lets you make.
- **Works with:** Snow bind: Frostbite, Deep Freeze, Shatter (x2.00). Clear bind: Kindling, Rupture, Emberword. Overcast bind: Venomancer, Toxic Bloom. Rain bind: mass stun and the Raincutter Ring's Downpour Conduit, which is otherwise inert three quarters of the day. In co-op the sphere buffs your whole party, so one Torc wearer defines the group's element.
- **Drawback:** It projects weather, not a buff — enemies inside get the same multipliers. Your Snow bubble makes a Frozen-affix Elite's freezes 15% stronger against you and your own Burn 15% weaker. Because the sphere follows you, kiting drags your party's weakness across the fight with you, and a Molten Champion chasing you into your own Clear bubble is 15% more fire than you signed up for.
- **Status:** needs code

### Marrowdrinker's Clasp

*He drank, and never once swallowed.*

- **Slot:** Bracelet
- **Blood Tithe:** You heal nothing from LifePerHit or LifePerKill. Every 100 points of healing you forfeit becomes one stack of Tithe: +1% OutgoingDamageMultiplier, maximum 30 stacks, no duration. Any damage that reaches your Health (Shield does not count) burns 10 stacks.
- **Also rolls:** LifePerHit +55, LifePerKill +120, AttackSpeed +0.10, DodgeChance +0.08, MaxShield +200
- **Build:** The dry vampire. This inverts an entire affix category: LifePerHit and LifePerKill stop being sustain stats and become the game's best damage-scaling stats, and the Vampiric perk becomes an offensive perk. Because you cannot heal, your defense must be Shield and Dodge only — so you build MaxShield/ShieldRegenRate/DodgeChance for survival and lifesteal for damage, which is the exact opposite of how every other build allocates. A high AttackSpeed dagger with LifePerHit generates stacks absurdly fast; the skill is keeping 30 stacks alive by never letting anything touch your Health.
- **Works with:** Vampiric perk (its heal is pure Tithe fuel), Evasive and Evade for the untouched requirement, MaxShield/ShieldRegenRate as the real health bar, The Hollow Chalice amulet if you want to go all-in on Shield-only survival, AttackSpeed and BonusDaggerDamage rolls to maximize hits per second.
- **Drawback:** Zero healing from lifesteal, permanently — every potion and HealthRegenRate source is your only recovery, and one hit through your Shield costs you 10% damage. Playing at 30 stacks means playing at the edge of a cliff for the entire fight; DoTs are brutal because Burn and Bleed tick your Health directly and shred stacks over time with no way to out-heal them.
- **Status:** needs code

### Coward's Compass

*The brave die where they stand. The rest die tired.*

- **Slot:** Ring
- **Terror Economy:** Enemies you Terrify are Marked for Flight. Killing one while it is still fleeing rolls its loot table twice and refunds 3.0s from BOTH ability cooldowns. Terrified enemies flee 25% faster and further, and will not break line of sight from you.
- **Also rolls:** ApplyTerrifyOnHitChance +0.25, ItemQuantityFind +0.30, BonusDaggerDamage +0.20, CriticalHitDamage +0.40, BonusSprintSpeed +0.15
- **Build:** The hunter. Terrify is currently a defensive status — you scare something off so it stops hitting you. This ring makes it a farming verb: you deliberately break enemies, chase them down, and execute them mid-flight for double loot and a cooldown refund that pays for the chase. The build is Terrify application plus mobility plus burst, and it plays like a hunting game inside the combat game. Nothing else in the itemization rewards you for making an enemy run away.
- **Works with:** Executioner and Opportunist perks (a fleeing enemy is status-afflicted and turned around), Windrunner and Evade for the chase, DashStrike as the closer with its own cooldown paid back by the kill, TreasureHunter stacking with ItemQuantityFind, and Terrify buildup from a partner in co-op so you can chase what they broke.
- **Drawback:** -40% damage to any enemy currently FACING you. Every fight starts at a 40% deficit and stays there until Terrify lands, which is a coin flip on the opening exchange. Bosses cannot be Terrified at all, so this ring is dead weight — actively negative — in every boss encounter in the game, and in tight interiors there is nowhere for anything to flee to.
- **Status:** needs code

### The Unspent Hour

*Time is the only currency, and he had spent all of it in advance.*

- **Slot:** Amulet
- **Bank the Cooldown:** Your Q and E abilities have NO cooldown. Instead each activation costs 30% of your CURRENT Health (it floors at 1 HP and can never kill you). All of your CooldownReduction is converted 1:1 into BonusSkillDamage, with MaxCooldownReduction acting as the conversion cap.
- **Also rolls:** CooldownReduction +0.45, MaxCooldownReduction +0.25, BonusSkillDamage +0.20, MaxHealth +350, HealthRegenRate +30
- **Build:** Health-as-mana casting. This is the only build in the game where MaxHealth, HealthRegenRate and LifePerHit are OFFENSIVE stats — they are your cast resource — and where CooldownReduction affixes are damage affixes you can stack past the point of usefulness. You spam Nova or DashStrike continuously and your entire skill expression becomes resource management: 30% of current health is a decaying cost, so casts 1-3 are cheap and casts 4-6 are nearly free but leave you at 17% health in a mob. The tension between 'cast again' and 'live' is the whole build.
- **Works with:** BonusSkillDamage and Attuned, Nova and DashStrike as the spam targets, Vampiric and LifePerHit to refund the cast cost, Unbreakable and Ironhide for the low-health floor, and Marrowdrinker's Clasp is an explicit ANTI-synergy (it deletes your refuel) — a real theorycrafting fork.
- **Drawback:** The cost compounds: three casts leaves you at 34% of max, four at 24%. HealthRegenRate is fully suppressed for 4.0s after every activation, so you cannot chain-cast and regen in the same breath. If Block is your E, raising a guard now costs blood. And at 1 HP you are alive but any Burn or Bleed tick, or any enemy that is not the one you are fighting, ends you.
- **Status:** needs code

### Quartermaster's Signet

*He was never robbed. It was simply never worth anyone's while to try.*

- **Slot:** Ring
- **Levy:** Every 1,000 gold carried on your person grants +1% OutgoingDamageMultiplier and +0.5% ItemRarityFind, capped at 25,000 gold (+25% damage, +12.5% rarity). Gold in a bank, stash or shared party pool does not count — only what you are carrying.
- **Also rolls:** ItemRarityFind +0.20, ProficiencyXPBonus +0.30, Power +30, Resolve +10
- **Build:** The miser. Trading proficiency becomes a combat stat and the shop screen becomes a build decision — buying a 20,000g upgrade costs you 20% damage until you re-earn it, so every purchase is a real trade between the gear and the ring. The build is 'never spend, sell everything, fight rich,' and it pairs a hoarding economy loop with the combat loop in a way nothing else does. Merchants, trade routes and vendor arbitrage are suddenly your damage rotation.
- **Works with:** TreasureHunter and Scholar perks, ItemQuantityFind/ItemRarityFind stacking, the Trading proficiency track, Pilgrim's Plait as the deliberate opposite (find-everything, deal-nothing) for a two-loadout economy player, and in co-op it makes the party's designated seller into the party's damage dealer.
- **Drawback:** Spending disarms you, exactly when you most want to spend. Death drops 10% of carried gold on the ground where anyone — including a co-op partner — can take it. And vendors charge you +15% while it is worn, because they can see the ring; the ring that makes gold powerful also makes gold more expensive to keep.
- **Status:** needs code

### Reaper's Sickle-Ring

*The same edge takes the wheat and the men who grew it.*

- **Slot:** Ring
- **Second Harvest:** Every Harvesting or Farming node you gather yields a second full roll of its loot table. Each gather also grants a stack of Reap for 60s (max 3): +0.10 BonusSickleDamage and +5% AttackSpeed per stack, refreshed to full duration on each new gather.
- **Also rolls:** BonusSickleDamage +0.25, ProficiencyXPBonus +0.35, ItemQuantityFind +0.20, MaxStamina +25, StaminaCostReduction +0.15
- **Build:** The farmer-killer. This is the only item that makes gathering a COMBAT preparation instead of a break from combat: you route through a wheatfield or an herb patch on your way to an encounter and arrive at 3 stacks — +0.30 BonusSickleDamage and +15% AttackSpeed — with double the alchemy reagents in your bag. The build is a sickle main-hand, Harvesting proficiency, and a mental map of which fights have vegetation near them. Overworld camp clearing becomes a route-planning problem.
- **Works with:** BonusSickleDamage rolls and sickle affix tiers, the Harvesting/Farming/Alchemy proficiency chain (double reagents feed potion crafting), ProficiencyXPBonus and the Scholar perk, ApplyBleedOnHitChance on the sickle into Rupture, and Widow's Tally for turning a farmed field's worth of trash mobs into a chain detonation.
- **Drawback:** -25% damage with every weapon type that is not a Sickle — this ring hard-locks your weapon class. And the buff only exists where there is something worth cutting: a dungeon interior, a cave, a stone fortress or a boss arena has no nodes, so the ring turns off entirely and leaves you a 25% penalty with nothing to show for it.
- **Status:** needs code

### Cairnwarden's Band

*The stones mark where men stopped walking. Keep going.*

- **Slot:** Bracelet
- **Farsight Tribute:** +1% OutgoingDamageMultiplier and +1% ItemRarityFind per 100m of straight-line distance from the NEAREST fast-travel point you have unlocked. Caps at +40% / +40% at 4km. Undiscovered travel points do not count against you.
- **Also rolls:** BonusSprintSpeed +0.20, MaxStamina +40, StaminaRegenRate +8, ItemRarityFind +0.15, Resolve +10
- **Build:** The deep-field explorer, and the most agency-heavy item in the category, because it makes UNLOCKING a fast-travel point a cost. Every discovery you make permanently shrinks your own bonus in that region forever. So the build is a genuine strategic choice: do you unlock the shrine at the edge of the northern waste for convenience, or leave it dark so the whole waste stays a +40% zone you walk into on foot? Players will maintain deliberate 'dark regions' and argue about it. Nothing else in the game asks you to refuse a convenience.
- **Works with:** Windrunner and BonusSprintSpeed for the long walk, MaxStamina/StaminaRegenRate as travel stats, TreasureHunter stacking with the rarity half, Lodestone Fetter (whose Ore-Blooded stacks are also wiped by fast travel — the two form a coherent anti-travel loadout), and Brinekeeper's Pearl to keep a food buff alive across a multi-hour trek.
- **Drawback:** Within 150m of any unlocked travel point you take IncomingDamageMultiplier +0.30. Every town, every hub, every quest turn-in is a danger zone, and any ambush near civilization hits 30% harder. Combined with the discovery penalty, a completionist who unlocks the whole map has turned this bracelet into a pure liability across the entire world.
- **Status:** needs code

### The Shared Wound

*Two bodies, one bleeding. It was never clear which.*

- **Slot:** Necklace
- **Sympathetic Thread:** Statuses you apply are co-credited to the nearest ally within 30m. When they detonate one, it counts as a cross-player detonation for BOTH of you — you each get the bonus AoE status pulse and the assist credit. Every thread detonation also grants you and that ally +20% OutgoingDamageMultiplier for 6.0s. Solo, you are your own thread partner at half value: +10% for 6s, no second pulse.
- **Also rolls:** ApplyBleedOnHitChance +0.18, ApplyFreezeOnHitChance +0.12, MaxShield +150, ShieldRegenRate +8, Resolve +12
- **Build:** The primer. In co-op this makes a full support-applier seat viable for the first time: you never detonate anything, you just paint Bleed and Freeze onto everything and let your partner cash it, and the doubled cross-player credit means you are paid for it in both damage and Combat XP. Your partner does not have to build around you at all — they just swing — so it is help without a tax. Solo it degrades gracefully into a modest self-detonation loop, which is the point: you can wear it alone without feeling punished, you just feel a partner-shaped hole.
- **Works with:** Cross-player detonation and AssistBonus on the reaction table, Rupture and Shatter as the big partner payoffs, Deep Freeze from a Slow-heavy partner, Warden's Vow on the same character for a full support accessory suite, and Sablewrit Coil on the PARTNER (their order-free Rupture cashes your paint regardless of sequence).
- **Drawback:** The thread runs both ways: you take 15% of all damage your threaded ally takes, and it bypasses Armor and DodgeChance entirely. You cannot choose who you are threaded to — it is whoever is nearest — so a reckless partner diving a Champion will kill you from across the room, and the only counterplay is physically moving away, which also breaks the 30m range your talent needs.
- **Status:** needs code

### Warden's Vow

*Hold it for me, he said, and never came back for it.*

- **Slot:** Bracelet
- **Held in Trust:** 60% of your MaxShield is projected as a separate shield onto the lowest-Health-percentage ally within 25m, retargeting every 2.0s. It regenerates from YOUR ShieldRegenRate. Solo, that 60% instead becomes a personal overshield that only regenerates while your stamina is full.
- **Also rolls:** MaxShield +450, ShieldRegenRate +18, Armor +140, Resolve +18, IncomingDamageMultiplier -0.05
- **Build:** The dedicated protector. MaxShield and ShieldRegenRate stop being personal survival stats and become party throughput stats — you build a 1,200 shield pool knowing 720 of it will always be on someone else, and the auto-retarget means you protect by POSITIONING rather than by aiming an ability. The build is Armor, Shield, Resolve, and standing in the right place; it is the only way to play a healer in a game with no healing. The solo mode is deliberately awkward (regen only at full stamina) so it works alone without competing with real solo defensive gear.
- **Works with:** Bulwark, Ironhide and Unbreakable perks, Block as your E, ShieldRegenRate rolls and MaxShield affix tiers, The Shared Wound on the same build for a full support accessory set, and The Hollow Chalice on a PARTNER (their halved health pool makes your projected shield most of their effective HP).
- **Drawback:** You keep only 40% of your own MaxShield. Worse, your personal Shield does not regenerate AT ALL while any ally is below 50% Health — which is precisely the moment the fight has gone bad and you are also being hit. The item's protection scales inversely with your own; a party wipe usually starts with the warden.
- **Status:** needs code

### Emberchoke Loop

*Pinch out the flame and the smoke has nowhere to go but down your throat.*

- **Slot:** Ring
- **Smother:** You cannot apply Burn. All Burn buildup you would apply is converted to Poison buildup at 150%, and that converted Poison inherits Overcast's poison x1.10 scaling rather than Clear's burn x1.15.
- **Also rolls:** ApplyBurnOnHitChance +0.35, ApplyPoisonOnHitChance +0.10, PoisonResistance +0.25, IncreasedDamageToEnemiesUnderStatusEffects +0.25
- **Build:** The fire-gear Venomancer, and a genuine loot-economy inversion: every Burn affix, every Ruby, every Emberword runeword and every ApplyBurnOnHitChance roll you have hoarded now feeds Poison at a 150% rate. Suddenly the wrong drops are the right drops. The ring's own +0.35 ApplyBurnOnHitChance is itself converted, so the base stat is the fuel and the talent is the engine. The build is a fire-shaped character that produces nothing but venom, and it makes the Overcast forecast your damage window.
- **Works with:** Venomancer, Overcast weather (poison x1.10), Opportunist, Ruby gems and the Emberword runeword repurposed as poison sources, and — critically — Toxic Bloom, which requires a Burn you cannot supply. You must BORROW fire: from a co-op partner, from a Molten-affix Elite's own attacks, or from an environmental hazard. That makes this ring quietly the most co-op-flavored conversion in the set without being co-op-locked.
- **Drawback:** Rupture and Blood Boil can never fire from your hits — half the reaction table is closed to you permanently. Kindling is a completely dead perk. And your best reaction, Toxic Bloom, is dependent on a fire source you do not own, so solo against non-fire enemies in a fireless region you are a pure single-status character with no detonation at all.
- **Status:** needs code

### Glasscutter's Bangle

*One cut. He had never needed a second, and now he would never have one.*

- **Slot:** Bracelet
- **No Second Chances:** CriticalHitChance is OVERRIDDEN to 1.00 — every hit you land is a critical hit. CriticalHitDamage is OVERRIDDEN to 1.25 and can no longer be raised by any source. AttackSpeed is overridden to 0.65x of base.
- **Also rolls:** Power +45, DamagePerHit +30, DodgeChance +0.10, StaminaCostReduction +0.20
- **Build:** The deterministic swordsman. Every CriticalHitChance and CriticalHitDamage roll in your entire inventory becomes dead weight the moment you equip this, which frees 100% of your affix budget for Power, DamagePerHit, status application and defense — you effectively play with two extra gear slots' worth of useful stats. And because your damage number is now fixed and identical on every swing, you can compute exact one-shot breakpoints, exact buildup-per-hit, and exact reaction damage. This is the theorycrafter's item: it trades variance for arithmetic, and it is the only build where 'how much damage do I do' has a single answer.
- **Works with:** Power and DamagePerHit affix tiers, Warbringer and GiantSlayer (flat multipliers that stack cleanly on a fixed number), all Bonus[Weapon]Damage rolls, IncreasedDamageToEnemiesUnderStatusEffects with Opportunist, and every reaction multiplier — Shatter x2.00 on a known number is a computable kill.
- **Drawback:** CriticalHitDamage is hard-capped at 1.25, so Duelist, Executioner and every high-tier crit affix in the game do nothing for you — your ceiling is welded shut. AttackSpeed at 0.65x means fewer swings, which means less status buildup per second and slower reaction setup, and it makes you far easier to interrupt. You gain a floor and surrender the top end entirely.
- **Status:** ready

### The Hollow Chalice

*Empty is the only shape that holds anything.*

- **Slot:** Amulet
- **Vessel:** Half of your MaxHealth is removed and re-added as MaxShield at 200% conversion (lose 500 Health, gain 500 Shield). All healing — HealthRegenRate, LifePerHit, LifePerKill and potions — restores Shield at 50% efficiency instead of Health.
- **Also rolls:** MaxHealth +400, MaxShield +300, ShieldRegenRate +25, IncomingDamageMultiplier -0.10, BleedResistance +0.20
- **Build:** Shield-only survival. Your defense collapses onto a single stat — ShieldRegenRate — and the gameplay becomes disengage-and-recharge rather than heal-through-it. Because Shield regenerates for free and Health effectively does not, you play in bursts: commit, spend the shield, break contact for the 8s lockout, come back topped up. It is a completely different combat rhythm from every health-pool build, and it makes 'the fight has a natural pause structure' a thing you construct rather than accept.
- **Works with:** ShieldRegenRate and MaxShield affix tiers, Bulwark, Evade and Windrunner for the disengage, Warden's Vow on a PARTNER (their projected shield is now most of your effective HP), Marrowdrinker's Clasp (your unhealable Health pool makes forfeited lifesteal cost you nothing), and Evasive to avoid the DoTs that bypass the whole system.
- **Drawback:** Your Health pool is permanently halved and effectively unhealable. Shield does not regenerate for 8.0s after ANY damage, so sustained pressure locks you out entirely. And every damage-over-time — Burn, Bleed, Poison — ticks straight through Shield into that halved Health pool. A single Rupture or a Molten Elite is lethal to you in a way it is to nobody else in the game.
- **Status:** needs code

### Truant's Knot

*He never learned which hand was which, so he simply used both.*

- **Slot:** Necklace
- **Both Hands:** Q and E fire SIMULTANEOUSLY from either input — you can no longer activate one alone. Each resolves at 60% damage. The pair enters the LONGER of the two cooldowns and costs the SUM of both stamina costs.
- **Also rolls:** BonusSkillDamage +0.35, CooldownReduction +0.15, StaminaCostReduction +0.20, MaxStamina +35, Resolve +10
- **Build:** Combo-only casting. The entire build is choosing two abilities that are better fired together than separately, which is a design space the game currently cannot express. DashStrike + Nova means you dash INTO your own detonation and land in the middle of it. Cleave + Nova is a single button that clears a pack. Block + Evade is a defensive that parries and repositions in one input. Two abilities that do not combo make this necklace strictly worse than not wearing it — so the item is a pure theorycrafting puzzle with a right answer and many wrong ones.
- **Works with:** DashStrike + Nova as the flagship pairing, Cleave + Nova for AoE, Block + Evade as a defensive knot, Attuned and BonusSkillDamage, CooldownReduction to shorten the shared longer cooldown, and StaminaCostReduction/MaxStamina which are mandatory rather than optional here.
- **Drawback:** You can never cast one ability alone, ever. Blocking dashes you out of position. Evading fires your Nova into empty air. The 60% damage split means single-target output drops hard if your two abilities do not actually combine, and the summed stamina cost can leave you unable to dodge immediately after casting — which is exactly when a boss punishes you.
- **Status:** needs code

### Fivefold Oath

*Four oaths a man may choose. The fifth chooses him.*

- **Slot:** Ring
- **The Fifth Seat:** Grants a FIFTH Perk slot. At every in-world dawn, the perk occupying that slot is replaced at random with a different perk you have unlocked. You cannot choose it, cannot reroll it, and cannot leave it empty.
- **NEEDS REVIEW (2026-08-20):** this whole entry is built on the retired Perk system and on a fixed four-slot loadout. The slots now belong to [[Rune|Runes]], and per `Docs/Design/VERIFIED_STATE.md` the rune design is four sockets of which **only two are currently reachable** — so "a fifth seat" has no floor to stand on. Whether the item survives as "a fifth *rune* slot with a daily reroll" is a design call nobody has made.
- **Also rolls:** Resolve +20, ProficiencyXPBonus +0.20, MaxHealth +200, Armor +100, CooldownReduction +0.10
- **Build:** The gambler's chassis. Because you get a random fifth perk every single day, the correct build is one that is ROBUST rather than optimal — you deliberately choose four perks that are strong on their own and construct a kit where no single fifth perk is wasted. That inverts normal perk theorycrafting, which is all about narrow stacking. It also creates the game's only daily-variance loop: some mornings you wake up as a burn build, some mornings as an executioner, and the day plays differently. Unlocking MORE perks makes the roll less predictable, so 'should I unlock that perk' becomes a real question.
- **Works with:** Every perk in the game by definition — Kindling, Frostbite, Venomancer, Opportunist, GiantSlayer, Executioner, Duelist, Warbringer, Ironhide, Bulwark, Vampiric, Unbreakable, Evasive, Windrunner, Quickened, TreasureHunter, Scholar, Attuned. In co-op, two Oath wearers can cover each other's bad mornings by splitting roles reactively.
- **Drawback:** Your other FOUR perks are locked while the ring is worn — no respec until you take it off, which resets nothing about the fifth. So you commit a fixed four and then accept a coin flip on top, every day. Roll Kindling into a freeze build and you carry a genuinely dead perk for a full in-world day, and there is nothing you can do about it except play worse until dawn.
- **Status:** needs code

### Lodestone Fetter

*Iron in the blood, iron in the boots, iron in the ground he refused to leave.*

- **Slot:** Bracelet
- **Ore-Blooded:** Each ore vein you mine grants a stack of Ore-Blooded (max 10). Each stack: +15 Armor and +0.02 ApplyStunOnHitChance. At 10 stacks, all your hits additionally count as Hammer hits for the purposes of BonusHammerDamage. Stacks survive death but are wiped completely by any fast travel.
- **Also rolls:** Armor +150, BonusHammerDamage +0.20, ProficiencyXPBonus +0.30, StunResistance +0.25, MaxStamina +30
- **Build:** The miner-juggernaut. Mining stops being a gathering chore and becomes a pre-fight ritual — you clear a vein cluster to reach 10 stacks (+150 Armor, +0.20 ApplyStunOnHitChance) and then walk, heavy and slow, into the fight. The 10-stack Hammer conversion means a dagger or a spear can suddenly benefit from your BonusHammerDamage rolls, so the whole gear set is built around a threshold you have to earn every session. It is the only build where the correct opening move is 'go mine something.'
- **Works with:** Mining proficiency, Shatter (x2.00) via the stacked ApplyStunOnHitChance, Rain weather (stun x1.25 plus a free Slow rider), Ironhide and Bulwark with the stacked Armor, BonusHammerDamage rolls made live on any weapon, and Cairnwarden's Band — both items punish fast travel, so together they form a coherent walk-everywhere loadout.
- **Drawback:** Each stack adds +4% to sprint and dodge stamina cost; at 10 stacks BonusSprintSpeed is halved and you are genuinely slow and expensive to move. And every stack is erased the instant you fast travel, so the build is structurally incompatible with travel-node play — you walk to the fight, every time, at reduced speed, or you arrive with nothing.
- **Status:** needs code

### Widow's Tally

*She counted them all. The counting is what killed them.*

- **Slot:** Amulet
- **Contagion:** When an enemy afflicted by any status dies, EVERY status on it jumps to the 2 nearest enemies within 12m at 70 buildup each. Jumps chain freely, but any individual enemy can only be infected once per 5.0s.
- **Also rolls:** ApplyPoisonOnHitChance +0.15, ApplySlowOnHitChance +0.15, IncreasedDamageToEnemiesUnderStatusEffects +0.30, DecreasedDamageFromEnemiesUnderStatusEffects +0.20, MaxHealth +250
- **Build:** The chain-detonation engine. Because 70 buildup is close to the 100 threshold, one infected enemy needs only a single hit to cross — so you kill one primed target and the entire pack is one swing away from reacting. Slow spreads into Deep Freeze into Shatter across a whole camp; Poison spreads and one Burn source Toxic Blooms the field. The build is pack-shaped: you deliberately fight in crowds, you kill the RIGHT enemy first (the one with the most statuses on it), and target priority becomes the core skill instead of an afterthought.
- **Works with:** Deep Freeze into Shatter (x2.00) as the flagship chain, Toxic Bloom and Blood Boil for their native AoE riders, Opportunist and IncreasedDamageToEnemiesUnderStatusEffects live on the entire pack at once, The Patient Ledger to pre-prime the field before the first kill, Reaper's Sickle-Ring for the trash-mob density, and in co-op a partner's cross-player detonation on any infected enemy pays assists across the chain.
- **Drawback:** Each jump costs you 3% of MaxHealth — a four-jump chain is 12% of your health bar, and a big pack can chain far more than that. LifePerKill is set to 0 while worn, so the kills that drive the chain never give anything back. Clearing a large camp efficiently means arriving at the end of it nearly dead, with no sustain and a Champion still standing.
- **Status:** needs code

### The Unarmoured Truth

*Armour is a lie you tell yourself about the next blow.*

- **Slot:** Necklace
- **Naked Steel:** Armor is OVERRIDDEN to 0. BurnResistance, BleedResistance, PoisonResistance, SlowResistance, FreezeResistance and StunResistance are all OVERRIDDEN to 0.00 and cannot be raised by any source. In exchange the necklace grants the largest evasion and mobility package in the game.
- **Also rolls:** DodgeChance +0.35, IncomingDamageMultiplier -0.25, AttackSpeed +0.20, BonusSprintSpeed +0.30, MaxStamina +50, StaminaRegenRate +15
- **Build:** Pure evasion, with no safety net behind it. Every Armor and resistance roll in your inventory becomes worthless, so your entire affix budget goes to DodgeChance, stamina and offense — you become the fastest, hardest-to-touch character in the game with literally zero mitigation on the hits that land. The build is Evade on Q, Evasive and Windrunner perks, and a stamina economy tuned so you can always afford the next dodge. It reframes stamina as your health bar, which no other item does.
- **Works with:** Evasive, Windrunner and Quickened perks, Evade as your ability, DodgeChance affix tiers, MaxStamina and StaminaRegenRate as survival stats, AttackSpeed for a high-frequency status applier, and Glasscutter's Bangle as a hard anti-synergy (its AttackSpeed override guts your DPS window).
- **Drawback:** Zero resistance means every status lands at full rate and full duration, with no buildup mitigation whatsoever. Snow weather (freeze x1.15 plus a Slow rider) into a single Deep Freeze is a death sentence — you get Frozen, you cannot dodge while Frozen, and you have 0 Armor when the follow-up lands. A Frozen-affix Elite, a Molten Champion, or any DoT you cannot dodge simply kills you. There is no mitigation behind the dodge; there is only the dodge.
- **Status:** ready

### Thornstitch Bracelet

*Cut me and I am armoured. Leave me be and I am meat.*

- **Slot:** Bracelet
- **Reciprocity:** IncomingDamageMultiplier +0.60 baseline, paired with DecreasedDamageFromEnemiesUnderStatusEffects +0.75. Net effect: you take 60% MORE damage from any enemy carrying no status, and roughly 60% LESS from any enemy you have afflicted.
- **Also rolls:** IncomingDamageMultiplier +0.60, DecreasedDamageFromEnemiesUnderStatusEffects +0.75, ApplyBleedOnHitChance +0.25, ApplyWeakenOnHitChance +0.20, Armor +120, MaxHealth +300
- **Build:** The conditional fortress. Your defense is entirely downstream of your offense landing, which makes status APPLICATION a tanking stat — ApplyBleedOnHitChance and ApplyWeakenOnHitChance are now defensive rolls. The build plays like a duelist's opening: the first three seconds of every fight are terrifying and every second after that is trivial, so you optimize hard for application speed and for surviving the opening window. It makes AttackSpeed a survival stat and turns the pull itself into the hardest part of every encounter.
- **Works with:** Kindling, Frostbite and Venomancer as defensive perks, Ironhide and Bulwark to survive the pre-application window, Opportunist for the offensive mirror of the same condition, Widow's Tally to spread the condition across a whole pack at once (afflicting everything = tanking everything), and The Patient Ledger to walk into a fight with the condition already satisfied.
- **Drawback:** Against anything you have not yet afflicted you take 60% more damage — and that means every pull's first enemy, every ranged attacker you cannot reach, every add that spawns behind you mid-fight, and every boss phase with status immunity. Fights where you cannot apply status at all (status-immune enemies, long ranged phases) turn the bracelet into a 60% damage-taken penalty with no upside at all.
- **Status:** ready

### Ashenveil Band

*He walked out of the kiln unburnt, and was never cool again.*

- **Slot:** Ring
- **Kiln-Kissed:** BurnResistance and BurnBuildup are both OVERRIDDEN to 0.00 — you have no fire defense of any kind and cannot acquire any. In exchange the ring carries the highest Burn application and status-conditional package in the set.
- **Also rolls:** ApplyBurnOnHitChance +0.45, IncreasedDamageToEnemiesUnderStatusEffects +0.35, DecreasedDamageFromEnemiesUnderStatusEffects +0.30, HealthRegenRate +25, BonusAxeDamage +0.20
- **Build:** The committed burner who plays the forecast. +0.45 ApplyBurnOnHitChance means essentially everything you touch ignites, so Rupture and Blood Boil are always available and Opportunist is always live. But with zero fire defense, the weather table becomes a survival schedule rather than a damage table: Clear (burn x1.15) is your damage window and also your most dangerous hour, and Rain (burn x0.75) is when you take on Molten Elites. The build is 'read the sky before you pick the fight,' which nothing else forces.
- **Works with:** Kindling, Opportunist, Rupture and Blood Boil, Ruby gems and the Emberword runeword, Clear weather (burn x1.15), BonusAxeDamage rolls, and Stormglass Torc bound to Rain as the explicit insurance policy — at the cost of a second accessory slot.
- **Drawback:** Zero fire defense, permanently and unfixably. A Molten-affix Elite, a Toxic Bloom cloud you are standing in, a partner's Emberword AoE, or a simple environmental fire ignites you instantly at full buildup rate and burns to completion. In Clear weather that incoming Burn is 15% worse too — the exact conditions that make you strongest also make the thing that kills you strongest.
- **Status:** ready

### Raincutter Ring

*Every drop is a small knife. Enough of them is weather.*

- **Slot:** Ring
- **Downpour Conduit:** While the local weather is Rain: any Slow you apply upgrades ITSELF to Frozen after 2.0s with no second application required (a free Deep Freeze), and Stun buildup you apply also splashes to every enemy within 6m of the target at 50% value.
- **Also rolls:** ApplySlowOnHitChance +0.25, ApplyStunOnHitChance +0.15, FreezeResistance +0.20, MaxShield +150, Resolve +12
- **Build:** The rain-window controller. Deep Freeze normally costs you two separate status applications and precise timing; here Slow alone does the whole job, which means a single cheap status affix produces mass Frozen. Stack that on Rain's native stun x1.25 and its free Slow rider and you become a crowd-control engine that Frozen-then-Stuns entire packs into Shatter at x2.00. The build is built around roughly a quarter of the day's uptime, so you plan your dungeon runs and world-boss attempts around the forecast — an actual scheduling layer on top of combat.
- **Works with:** Deep Freeze (automated), Shatter (x2.00) via the splashed Stun, Brittle (x1.45) if you add Bleed, Frostbite perk, Rain weather's native stun x1.25 and Slow rider, Lodestone Fetter's stacked ApplyStunOnHitChance feeding the 6m splash, and Stormglass Torc bound to Rain to make the whole thing permanent — which costs you your amulet slot.
- **Drawback:** In Clear weather your ApplySlowOnHitChance and ApplyStunOnHitChance are HALVED and the talent is entirely inert — you are a control build with no control for most of the day. Snow gives you freeze x1.15 but no auto-upgrade, and Overcast does nothing for you at all. You are the most weather-dependent build in the game and the only permanent fix costs you a second Mythic accessory slot.
- **Status:** needs code

### Brinekeeper's Pearl

*The tide brings what it brings. A good cook argues with it anyway.*

- **Slot:** Necklace
- **Tidecalled:** Cooked dishes you consume last 200% duration and simultaneously apply a 50%-strength copy to every ally within 20m. While it is raining, your active food buff does not tick down at all.
- **Also rolls:** ProficiencyXPBonus +0.40, HealthRegenRate +20, MaxHealth +200, ItemQuantityFind +0.15, Resolve +15
- **Build:** The chef, and the game's only non-combat support role. Fishing and Farming feed Cooking, Cooking feeds the party, and a single player wearing this raises everyone's stat floor for the whole session — so in co-op somebody genuinely wants to be the one who fishes. Rain making buffs permanent turns weather into a meal-planning system: you cook the expensive dish when the sky turns, and it lasts the whole storm. Solo it is a long-expedition item that makes a four-hour trek into the deep field sustainable.
- **Works with:** Fishing, Farming, Cooking and Alchemy proficiency tracks, Scholar and ProficiencyXPBonus, Rain weather for the duration lock, Cairnwarden's Band (deep-field expeditions need food that lasts), Reaper's Sickle-Ring supplying doubled ingredients, and any co-op party where the 50% copy quietly upgrades three other builds at once.
- **Drawback:** You may hold only ONE food buff at a time instead of the usual stack, so the breadth of cooking is traded for the depth of one dish. And while you have NO active food buff you take IncomingDamageMultiplier +0.20 — you are only as strong as your last meal. Between meals, mid-dungeon, out of ingredients, you are a support character who is worse than naked.
- **Status:** needs code

### Pilgrim's Plait

*He carried nothing worth taking, and so took everything.*

- **Slot:** Bracelet
- **Weightless Purse:** OutgoingDamageMultiplier is OVERRIDDEN to 0.50 — you deal half damage, unconditionally and permanently, with no way to raise it while worn. In exchange it carries the largest find and mobility package in the game.
- **Also rolls:** ItemRarityFind +0.60, ItemQuantityFind +0.50, ProficiencyXPBonus +0.60, BonusSprintSpeed +0.35, MaxStamina +60, StaminaCostReduction +0.30, StaminaRegenRate +12
- **Build:** The finder. This is a deliberate LOADOUT-SWAP item rather than a build item: you wear it while gathering, exploring, running trade routes and looting a cleared boss arena, then swap it off before the next fight. That makes 'which bracelet is on right now' a live decision you make dozens of times a session, and it makes swapping mid-dungeon a real risk. In co-op it enables a designated finder seat — one player runs Plait for the whole run and the party's drop quality rises for everyone while three others carry the damage.
- **Works with:** TreasureHunter and Scholar perks, ItemRarityFind/ItemQuantityFind stacking, every proficiency track at once, Windrunner and the stamina package for long overland routes, Quartermaster's Signet as the deliberate opposite half of an economy player's two-loadout kit, and Cairnwarden's Band whose distance bonus also pays in ItemRarityFind.
- **Drawback:** Half damage, unconditionally. Nothing raises it, no perk works around it, no reaction multiplier makes up for it. Solo, anything Superior or above becomes a grinding slog and anything Elite+ is genuinely dangerous. Forgetting to swap it off before a boss pull is a wipe, and swapping it on mid-dungeon to loot a chest means being caught at half power if something respawns.
- **Status:** ready


---

## Artifacts and Tools

### Fallowmourn, the Kindly Vein

*Take the third stroke back. The stone remembers who was gentle.*

- **Slot:** MainHand
- **Fallow Tithe:** Every completed gather pushes only 0.25x the normal Pressure.Harvest onto the cell-cluster, and every 3rd completed gather instead PULLS 3.0 pressure off it (an accelerated fallow-decay tick that benefits every player harvesting that region, not just you). While a cell's Pressure.Harvest sits below 25% of its RespawnGateThreshold, your gathers roll +1 yield-quality tier (Common->Fine->Pristine, never above Pristine). Fallowmourn REFUSES to strike any node in a cell above 60% of the gate - the swing plays, no damage lands.
- **Also rolls:** ProficiencyXPBonus +0.20, ItemRarityFind +0.15, StaminaCostReduction +0.15, MaxStamina +25, MaxHealth +150, ItemQuantityFind -0.20
- **Build:** Grove Warden. You claim 3-4 regions and farm them forever at low pressure, minting Pristine ore/wood/herbs instead of volume. Your income is quality-priced goods and top-tier crafting inputs, not tonnage - and your regions stay usable for everyone on the server.
- **Works with:** Feeds Stonepatience (Pristine inputs -> Pristine+ output), Weeping Ewer produce and cooking potency multipliers; stacks with Scholar (proficiency XP) and TreasureHunter (rarity). Direct designed rival to Ravenshank: a duo can run one of each and split the map into farmed and stripped halves. Yield-quality tiers feed the scarcity pricing the Auctioneer's Bell exploits.
- **Drawback:** Your own base yield is x0.70 per node - always, even at zero pressure. You physically cannot gather in an over-pressured cell, so a partner (or a stranger) strip-mining your region locks you out of it until it lies fallow.
- **Status:** needs code

### Ravenshank, the Strip-Adze

*There is no second harvest. There was barely a first.*

- **Slot:** MainHand
- **Strip the Bones:** Your gathers ignore the harvest-pressure depletion multiplier entirely (yield reads 1.0 however hammered the cell is, bypassing even the 0.35 floor) and add +1 flat yield roll per node. Each swing pushes 4.0 Pressure.Harvest instead of 1.0. When a cell crosses its RespawnGateThreshold while you hold Ravenshank, you collect the Ruin Tithe: 5x the node's base drop, once per cell per 24 real hours.
- **Also rolls:** ItemQuantityFind +0.35, MaxStamina +40, StaminaRegenRate +0.20, Armor +80, ProficiencyXPBonus +0.10, ItemRarityFind -0.10
- **Build:** Nomad industrialist. You are a moving front - burn a region to the ground in twenty minutes, take the Ruin Tithe, ride to the next one and never come back. Your output is bulk raw goods, which means cargo runs, stalls and pack animals, not a homestead.
- **Works with:** Feeds Drover's Whistle hauls and the Auctioneer's Bell's stall throughput; bulk value raises cargo heat, which weights EncounterDirector ambushes, so a Ravenshank hauler manufactures the combat content their escort wants. Direct rival to Fallowmourn - the two Mythics fight over the same commons.
- **Drawback:** Ruined cells are ruined for EVERYONE, including your own party: yields, quality tier and regrowth all tank until the region lies fallow for real hours. Failed/partial swings still push 2.0 pressure. Expect to be uninvited from shared claims - the drawback is social as much as mechanical.
- **Status:** needs code

### Ghostline, the Shared Rod

*One line, four hands, and a fish that never learned to count.*

- **Slot:** MainHand
- **Many Hands on the Line:** During the FIGHT phase the cast's seeded surge timeline is broadcast as a shared cue to every party member within 30m: their Hook/Pull GameplayEvents score as YOURS, and each additional puller reduces PullsToLand by 1 (floor 1). A catch landed with at least one assist also mints a duplicate fish for the assisting player, one quality tier lower (never below Common).
- **Also rolls:** ProficiencyXPBonus +0.25, Resolve +12, MaxStamina +20, StaminaRegenRate +0.15, ItemRarityFind +0.10, CriticalHitChance -0.10
- **Build:** Trawler crew. Three players on one spot land deep-water Pristine catches in a third of the casts, everyone walks away stocked, and the fish stock drains far slower per fish landed than three solo rods would. It is the only reason to fish shoulder-to-shoulder instead of spreading out.
- **Works with:** Everember Kettle keeps the whole crew Rested for Fishing XP between casts; Chum Censer supplies the family-matched bait every catch entry gates on; Drowned Bell crews chase rain together. The trash auto-resolve valve means masters skip boots and only ever play the shared minigame for real fish.
- **Drawback:** The bite window shrinks 0.9s -> 0.45s and WAIT is 50% longer. Solo, Ghostline is strictly worse than a Legendary rod - fewer casts per hour and a window most players miss. It is a party instrument that punishes the lone fisher.
- **Status:** needs code

### The Drowned Bell

*Rung once for the drowned, twice for the drowning, thrice for what comes when it rains.*

- **Slot:** OffHand
- **Rainfed Waters:** While it is RAINING: fishing spots within 40m regenerate one stock unit every 120s instead of 300s, your catches push 0 Pressure.Fish, and an exhausted spot does not degrade to the trash-only table for you. While the weather is CLEAR: your catch table degrades to trash-only regardless of the spot's stock. Overcast and Snow are neutral.
- **Also rolls:** ProficiencyXPBonus +0.20, ItemQuantityFind +0.20, MaxShield +120, ShieldRegenRate +0.10, FreezeResistance +0.25, BurnResistance -0.15
- **Build:** Storm-chaser. You read the weather as a shift schedule: rain is your work day, clear weather is when you craft, cook and haul. You can farm a single legendary spot indefinitely because you never over-fish it, so you become the reliable supplier of a fish that everyone else exhausts in a week.
- **Works with:** Rain also runs burn x0.75 and stun x1.25 +Slow, so your fishing weather is a fighter's bad weather - your escort should be a Frostbite/stun build, not Kindling. Rain halves spoor lifetime, so rain hunters are useless while you thrive (pair with a Hollowlight Lantern partner who is immune to that). Rain gives free farm-plot moisture, so Weeping Ewer farmers idle when you work.
- **Drawback:** Clear weather turns your Mythic into a boot-catcher until the sky changes - you do not choose your own downtime. The bell also rings: hostile camp-event and ambush chance in your cell is +25% while raining, and rain is exactly when your burn-based defenses are worst.
- **Status:** needs code

### The Chum Censer

*Nothing is wasted. That is the horror of it.*

- **Slot:** Legs
- **Rendering:** The censer is a portable rendering station (a placeable conversion station carried on the belt, deployable anywhere, no campfire required) that unlocks recipes no station in the world holds: 1 Ragged-tier pelt/meat/offal -> 3 bait items stamped with that creature family's Bait.* tags + 1 Fine-tier tallow, in 20 seconds. Ragged is hunting's botched-kill floor, so the censer turns your worst kills into the only input a gated catch entry's RequiredBait will accept.
- **Also rolls:** ProficiencyXPBonus +0.15, PoisonResistance +0.30, PoisonBuildupResistance +0.25, MaxHealth +200, Armor +60, DodgeChance -0.05
- **Build:** Butcher-fisher pipeline. You stop caring about clean kills entirely - burn, poison and overkill everything, because Ragged is now the raw material you want - then render at the water's edge and fish gated Pristine entries all day on bait nobody else can make. It converts sloppy combat into the deepest fishing table in the game.
- **Works with:** Kindling, Venomancer and the Blood Boil / Toxic Bloom reactions guarantee botched carcasses (burn and poison kills rule pelts Ragged FLAT - normally a disaster, here it is the recipe). Feeds Ghostline crews and Drowned Bell rain shifts. Hard anti-synergy with Mercyedge, which exists to prevent the exact outcome you are farming.
- **Drawback:** It reeks. You are visibly, permanently marked as carrion: expect to be avoided at settlements, and the tallow/bait bulk eats inventory fast (3 bait per Ragged item stacks up brutally on a long haul). Wearing it as your Legs piece costs you real Armor and DodgeChance, and it does nothing at all for a hunter who kills cleanly.
- **Status:** ready

### Mercyedge, the Unblooded Knife

*It has never once been used in anger. That is why it still cuts true.*

- **Slot:** MainHand
- **The Unspoiled Cut:** Corpses you skin ignore the decomposition-stage penalty entirely - a Rotting carcass resolves its quality as if Fresh - and the bleed-kill Ragged clause is downgraded to a Common base instead of ruling the pelt Ragged flat. Burn and poison kills still botch; blood alone no longer does.
- **Also rolls:** ProficiencyXPBonus +0.30, ItemQuantityFind +0.15, StaminaCostReduction +0.20, BonusDaggerDamage +0.00, DamagePerHit +4, CriticalHitChance 0.00
- **Build:** Long-route hunter. You clear an entire valley first and skin it afterward at your own pace - traps, falls, drowning, a partner's messy AoE, anything kills for you. Hunting stops being a timed panic about decomp and becomes a logistics route you plan on a map.
- **Works with:** Perfect co-op split: your partner runs Executioner/Opportunist/Duelist crit and kills however they like, you follow with Mercyedge and take Common+ hides off every body. Bleed builds (ApplyBleedOnHitChance, Rupture) are normally hide-ruining and become safe. Anti-synergy with Kindling and Venomancer, whose burn/poison kills still botch flat.
- **Drawback:** Your CriticalHitChance is SET to 0 while it is equipped - you can never land the critical killing blow that bases a pelt at Fine, so your ceiling is the mastery roll, not the clean kill. You trade the top tier for time-immunity. It is also a genuinely bad weapon: no dagger bonus, token damage.
- **Status:** needs code

### The Hollowlight Lantern

*Hold it low. What it shows you, it also shows them.*

- **Slot:** Helmet
- **Trail Amber:** Spoor nodes you read stop decaying for 300 seconds (freshness frozen at the value you read it at), rain's lifetime multiplier is ignored on any trail you have read, and every node you read is revealed to your entire party as a shared world marker. Once per trail you may re-light one STALE node, restoring it to 0.5 freshness so a cold trail can be picked back up.
- **Also rolls:** ProficiencyXPBonus +0.25, Resolve +10, BonusSprintSpeed +0.10, StaminaRegenRate +0.15, FreezeResistance +0.20, Armor +0
- **Build:** Party tracker. One player carries the lantern and does nothing but read - the other three never see a cold trail and never split up guessing. It is the only way to run apex hunts in rain, when trail lifetime is halved and everyone else's tracking simply stops working.
- **Works with:** Directly counters Rain's spoor washing, so it pairs with a Drowned Bell partner who WANTS rain. Windrunner/Quickened close the extra distance the lantern's noise costs you. Hard anti-synergy with ApplyTerrifyOnHitChance builds: terrified quarry relocates, and so does yours.
- **Drawback:** You are a light in the dark. Every creature within 35m detects you roughly 50% further out, and apex quarry within 60m has a 25% chance per read to bolt to a new anchor, lengthening the hunt you just shortened. As a helmet it grants zero Armor.
- **Status:** needs code

### The Weeping Ewer

*It has wept since before the river had a name, and it will not be consoled.*

- **Slot:** OffHand
- **The Ewer Never Empties:** Every farm plot within 30m samples moisture coverage as 1.0 at every sample point (plant, tend, stage advance, harvest, save, raid): wet-uptime resolves at 1.0 for the crop's whole life and plots can NEVER wither, through any drought, any season, with zero tending.
- **Also rolls:** ProficiencyXPBonus +0.20, MaxHealth +250, HealthRegenRate +2.0, BurnResistance +0.30, SlowResistance +0.20, MaxStamina -15
- **Build:** Quality farmer. You give up throughput for a guaranteed maximum quality input on every single harvest - Pristine crops, max-potency dishes, top-band produce prices - and you never log in to a field of dead plants. Your farm is small, slow and perfect.
- **Works with:** Pristine crops multiply cooking potency and feed Stonepatience's tier promotion for Pristine dishes; Diadem of the Nine Hives wants the diverse plots you can now keep alive year-round; Rain already gives free coverage, so ewer farmers deliberately plant in the DRY season and let rain-dependent farmers idle. WellFed survival status becomes trivially maintainable.
- **Drawback:** Waterlogged: crops under the ewer advance growth stages 40% slower, so your plot count per real hour is roughly half everyone else's. Your own Hydration decays 3x faster while carrying it - go a long haul without drinking and you take the Dehydrated status and its penalties.
- **Status:** needs code

### Diadem of the Nine Hives

*Nine queens agreed on one thing only: this crown, and whoever is fool enough to wear it.*

- **Slot:** Helmet
- **Diversity Resonance:** Hives within 60m count +2 additional distinct crop types when resolving honey variety, they keep producing through SNOW at a 0.5 production multiplier instead of pausing outright, and honey minted under the diadem resolves at Fine or better.
- **Also rolls:** ProficiencyXPBonus +0.20, ItemRarityFind +0.20, PoisonResistance +0.40, PoisonBuildupResistance +0.30, MaxHealth +100, IncomingDamageMultiplier 1.15
- **Build:** Apiarist. You plant for VARIETY rather than volume and you are the only producer whose hives run in winter - when every other apiary has paused and honey/mead prices spike. A whole seasonal economy exists because one player can work the cold months.
- **Works with:** Snow already runs freeze x1.15 and burn x0.85, so burn builds are weak in your working season anyway - lean Frostbite/Deep Freeze if you must fight. Weeping Ewer keeps your diversity plots alive to feed the resonance count. Auctioneer's Bell sells winter honey into a thin market at up to 3x fair price.
- **Drawback:** You wear a swarm: zero Armor from the helmet slot and a flat +15% IncomingDamageMultiplier. Worse, any AoE burn - yours, an ally's Kindling proc, a Toxic Bloom or Blood Boil detonation - within 15m of one of your hives kills the swarm and pauses that hive for 10 real minutes. Your own party's fire build is your biggest production risk.
- **Status:** needs code

### The Shepherd's Tally-Stick

*Notch for the good, cut for the culled. The stick has more cuts than notches.*

- **Slot:** OffHand
- **Culling Ledger:** Reveals every penned animal's exact genome trait values as numbers instead of vague descriptors, and lets you re-roll one breeding's mutation, keeping the better Quality-trait outcome - once per pen per real day.
- **Also rolls:** ProficiencyXPBonus +0.25, ItemRarityFind +0.10, Resolve +8, MaxStamina +20, HealthRegenRate +1.5, Armor +40
- **Build:** Prize breeder. A ten-generation selective-breeding project aimed at the +2 produce-tier genome, played like a spreadsheet with hooves. Because your stock cannot be dumped on NPC vendors, the endgame is a player-to-player market in named bloodlines - you become a supplier other homesteaders depend on.
- **Works with:** Bred stock feeds Diadem-adjacent produce and Weeping Ewer quality chains; the vendor penalty forces you onto a player stall, which is exactly where the Auctioneer's Bell doubles throughput and lifts the price ceiling. Trading proficiency XP comes from the sales your own drawback forces.
- **Drawback:** Every re-roll permanently subtracts 0.05 from that offspring's ProductionRate trait - you buy quality with yield, forever, in that bloodline. And ledger-marked animals sell to NPC vendors for 30% less: you cannot liquidate to the world, only to other players.
- **Status:** needs code

### The Everember Kettle

*Twelve hundred meals and it has never once been washed.*

- **Slot:** OffHand
- **Long Fire:** Your campfire counts +2 comfort tiers on the camp scale, its Rested effect is granted to EVERY party member within 40m when any one of you rests (the best-multiplier rule still applies, so it never downgrades a better Rested), and Rested duration is doubled. Away from a fire it emits a 12m warmth aura that prevents the Cold status for everyone inside it.
- **Also rolls:** ProficiencyXPBonus +0.00, MaxHealth +300, HealthRegenRate +3.0, FreezeResistance +0.35, FreezeBuildupResistance +0.30, MaxStamina +30
- **Build:** Camp quartermaster. A dedicated support player whose entire contribution is that the party's Mining, Fishing, Hunting and Crafting XP runs at a Rested multiplier for hours instead of minutes. Solo it is a snow-expedition survival tool, not an XP item - so it never becomes mandatory for solo players.
- **Works with:** Multiplies with Scholar on every party member; Rested is read on the single proficiency-XP mint, so it boosts every non-combat track at once. Keeps Ghostline crews Rested between casts and Sandals pilgrims camping instead of fast-travelling. Homestead beds feed the same comfort fold, so your claim and your camp stack conceptually.
- **Drawback:** The cook never sits: while the kettle is in YOUR inventory your own Rested XP multiplier is a flat 1.0 - you hand out a buff you can never receive. It also burns 1 fuel per 2 minutes whether or not anyone is resting, so long sessions are a supply line.
- **Status:** needs code

### The Farseer's Ledger

*Every price in it is a lie by degrees. None of them lie about which way to walk.*

- **Slot:** OffHand
- **Rumor Refined:** Price samples for settlements you have never entered decay on a 4x longer staleness half-life and quantize one band finer, so distant rumor prices stay actionable for hours instead of minutes. You can plan and execute a full arbitrage route across settlements you have never physically visited. The ledger stays honest - it is vaguer than a visit, never wrong-signed.
- **Also rolls:** ProficiencyXPBonus +0.25, ItemRarityFind +0.15, Resolve +14, BonusSprintSpeed +0.15, StaminaRegenRate +0.20, Armor -40
- **Build:** Merchant-cartographer. You never fight; you route. Buy the deficit axis in a town you have only heard of, sell into the spike three settlements away, live off differentials. The build is a map, a purse and someone else's sword.
- **Works with:** Cargo heat feeds the EncounterDirector's ambush weighting, so your drawback is literally the escort's content - a genuine, non-mandatory co-op contract. Drover's Whistle hides the cargo the ledger's heat penalty inflates. Ravenshank supplies bulk; Auctioneer's Bell tells you which town you already crashed and must skip this circuit.
- **Drawback:** Word travels. While carried, cargo heat is computed as if your cargo were worth +60% more AND the minimum danger tier gate drops from 2 to 1 - even quiet, low-danger roads can now roll ambushes on you. You are the mark, permanently, and the ledger gives you no armor to answer with.
- **Status:** needs code

### The Auctioneer's Bell

*Sold! - to the only man in the square still listening.*

- **Slot:** OffHand
- **Cry the Wares:** Your player stall runs its sale drain passes at half the normal interval (2x sale rate, including offline catch-up passes) and its over-price ceiling ratio rises from 2.0 to 3.0 - you can list at up to three times the fair scarcity price and still find buyers.
- **Also rolls:** ProficiencyXPBonus +0.30, ItemQuantityFind +0.15, Resolve +10, MaxHealth +150, CooldownReduction +0.10, DodgeChance -0.05
- **Build:** Circuit trader. A rotation of four or five settlements, each one left to recover while you fleece the next. You play the map as a cooldown wheel: prices are your resource, and the bell is how fast you can drain one town before you must move.
- **Works with:** The Shepherd's Tally-Stick's vendor-penalized livestock has nowhere to go but your stall; Ravenshank bulk and Fallowmourn Pristine goods price into totally different bands; the Farseer's Ledger tells you which settlement has recovered from your last visit. Yield-quality tiers set the fair price your 3x ceiling multiplies.
- **Drawback:** You crash your own market: every unit sold pushes that settlement's fair price for that axis down 3%, cumulative to -40%, recovering only over real days. Camp one town and your Mythic slowly turns itself off. It also does absolutely nothing while you are away from a stall.
- **Status:** needs code

### Sandals of the Long Walk

*He was offered a horse at every gate, and he thanked them all, and he walked.*

- **Slot:** Feet
- **The Unhurried Eye:** While you have not fast-travelled in the last 15 minutes: undiscovered landmarks within 800m ping their direction and rough distance every 30 seconds, and landmark discovery radii are read at 2x (you unlock them from twice as far). Every 3rd landmark discovered this way also reveals the nearest unfound secret trigger within 200m.
- **Also rolls:** BonusSprintSpeed +0.30, MaxStamina +45, StaminaRegenRate +0.30, StaminaCostReduction +0.25, ProficiencyXPBonus +0.15, Armor +0
- **Build:** Pilgrim. A deliberate no-fast-travel explorer. Landmark discovery unlocks travel nodes for the whole server, and secret reveals write story tags that gate OTHER secrets - so you are the only player who can walk a full shrine-chain ritual to its end, because the chain requires finding shrine N-1 first.
- **Works with:** Revealed secrets feed the narrative story-tag ledger, the codex glossary and achievement thresholds; the Everember Kettle is what you camp with instead of teleporting; the Gravebound Spade digs what your third-landmark secret pings reveal. Windrunner/Evasive make the walk survivable without armor.
- **Drawback:** Fast travel is now a punishment: using it suppresses the entire talent for 15 minutes AND applies -25% ProficiencyXPBonus for those 15 minutes. The sandals grant zero Armor - the pilgrim walks everywhere, unarmored, through whatever is between here and there.
- **Status:** needs code

### The Gravebound Spade

*The first turning is for the gold. The second is for whoever is under it.*

- **Slot:** MainHand
- **Second Turning:** A buried find within 60m pulses audibly, the cadence tightening as you close. Any dig you complete rolls its reward table a SECOND time at 50% value. Treasure-map sites you complete stay marked and legible for your whole party instead of being consumed silently.
- **Also rolls:** ItemRarityFind +0.30, ItemQuantityFind +0.20, MaxStamina +35, Armor +100, StunResistance +0.20, MaxHealth +200
- **Build:** Grave-robber. A pure treasure loop that manufactures its own combat: you dig, the dead answer, you either run or you have brought someone who wants them. The party-visible map marks turn treasure hunting into a shared route instead of a solo secret.
- **Works with:** Raised dead use the existing raise-dead rules and count for Codex bestiary credit, so a digger levels Knowledge without hunting. TreasureHunter stacks on the doubled table; a Bulwark/Ironhide partner turns the drawback into free kills; ApplyTerrifyOnHitChance is near-useless against what you raise. Sandals of the Long Walk find the sites the spade drains.
- **Drawback:** Disturbed ground answers: 35% chance per completed dig to raise 1-2 hostile undead at the site (worse at night), and if any party member is in combat within 100m while you dig, they rise at 100%. Buried finds remain permanently consumed - the second roll is your only extra, there is no re-digging.
- **Status:** needs code

### The Reliquary Nail

*Twenty nails, twenty debts repaid. He never asked for coin.*

- **Slot:** OffHand
- **Wall of Deeds:** Every DISTINCT trophy mounted on a trophy wall on your claim grants each player standing on that claim +0.5% ItemRarityFind and +1% ProficiencyXPBonus, capped at 20 trophies (+10% / +20%). Mounting a trophy also grants everyone currently on the claim a one-time codex bestiary credit for that creature.
- **Also rolls:** ProficiencyXPBonus +0.15, ItemRarityFind +0.10, MaxHealth +250, Armor +120, HealthRegenRate +2.0, MaxStamina -20
- **Build:** Homesteader host. Your base becomes the place people stop at before a big run - hunters bring you trophies for the wall, everyone leaves buffed, and you never swing a sword. It is a build made entirely of other players' kills.
- **Works with:** Stacks on top of TreasureHunter and Scholar; the Everember Kettle's party Rested runs in the same claim; the Shepherd's pen, a stall and the wall all sit on one plot so a visitor buys, rests and buffs in one stop. Mercyedge hunters supply intact trophies; Chum Censer hunters supply nothing but Ragged scraps.
- **Drawback:** Nailed is nailed: a mounted trophy can never be removed, sold or relocated - you are permanently converting sellable goods into a fixed buff. The buff exists ONLY on your claim; step off and it is gone. And the nail is a lump of iron in your off hand: -20% MaxStamina everywhere you go.
- **Status:** needs code

### Stonepatience, the Ceaseless Gauntlets

*Ask him how long it takes. He will tell you, and he will be right, and you will wait.*

- **Slot:** Hands
- **Slow Work:** Conversion and crafting recipes you run take 3x longer and in exchange inherit their input quality ONE TIER HIGHER (Common inputs craft as Fine, Fine as Pristine; Pristine is the ceiling) and refund 25% of consumed inputs, rounded down.
- **Also rolls:** ProficiencyXPBonus +0.30, ItemRarityFind +0.15, MaxHealth +200, Armor +90, StaminaRegenRate +0.10, StaminaCostReduction -0.20
- **Build:** Master artisan. You are the reason your gathering partners can run VOLUME instead of chasing perfect nodes - they hand you Common ore and you hand back Fine goods. Supply-limited, time-limited, quality-maximal: one great item per session, not ten mediocre ones.
- **Works with:** Fallowmourn's Pristine ore and the Weeping Ewer's Pristine crops hit the ceiling immediately, so pairing with them wastes the promotion - the gauntlets are BEST paired with a Ravenshank bulk supplier, which is a genuinely surprising build fork. Quality tiers drive cooking potency and price bands, so Auctioneer's Bell traders want your output.
- **Drawback:** The 3x craft time is real and cannot be skipped, rushed or bought off - a long recipe is a coffee break. You are slow in every other sense too (negative StaminaCostReduction), and the gauntlets refuse to work a station while any hostile is within 80m, so contested or raided bases simply cannot craft.
- **Status:** needs code

### The Glutton's Girdle

*Loosened nine times. Never once tightened.*

- **Slot:** Legs
- **Feast or Famine:** Purely conditional on the survival statuses the world already applies. While Status.WellFed: ProficiencyXPBonus +0.35, ItemQuantityFind +0.25, MaxStamina +40, StaminaRegenRate +0.25, HealthRegenRate +4.0. While Status.Starving: OutgoingDamageMultiplier 0.60, MaxStamina -40, StaminaRegenRate -0.30, ProficiencyXPBonus -0.20. Neutral in between - the girdle only ever speaks at the extremes.
- **Also rolls:** MaxHealth +200, Armor +70, MaxStamina +10, PoisonResistance +0.20, BurnResistance +0.10, DodgeChance -0.05
- **Build:** Cook-first everything. Keeping Nourishment above the WellFed threshold stops being flavor and becomes your primary buff source, so Cooking, Farming and Hunting become mandatory upkeep for a gatherer who wants top-tier XP and quantity. You plan expeditions around meals, and quality tiers matter because potency decides how long WellFed lasts.
- **Works with:** Yield quality -> cooking potency -> WellFed uptime is now a full build loop; the Weeping Ewer supplies Pristine ingredients, Mercyedge supplies un-botched meat, the Everember Kettle covers the Cold status the girdle ignores. Scholar and the Rested multiplier stack on the +0.35 ProficiencyXPBonus for absurd gathering XP.
- **Drawback:** The famine half is not optional. A long dungeon or a supply mistake drops you to Starving and the girdle actively sabotages you at 0.60 OutgoingDamageMultiplier with a gutted stamina pool - the worst possible time to be weak. It also gives up DodgeChance to sit in the Legs slot.
- **Status:** ready

### The Coward's Compass

*The needle does not point north. It points away.*

- **Slot:** OffHand
- **Flight Over Fight:** An extreme, purely-attribute pact: BonusSprintSpeed +0.60, StaminaRegenRate +0.50, StaminaCostReduction +0.40, DodgeChance +0.30, MaxStamina +60, IncomingDamageMultiplier 0.75 - and OutgoingDamageMultiplier 0.25. You are four times harder to catch and four times less able to kill anything.
- **Also rolls:** BonusSprintSpeed +0.60, StaminaRegenRate +0.50, StaminaCostReduction +0.40, DodgeChance +0.30, MaxStamina +60, IncomingDamageMultiplier 0.75, OutgoingDamageMultiplier 0.25
- **Build:** The pacifist prospector. You farm Extreme-danger cells that no fighter can work efficiently, because you never fight anything there - you outrun ambushes, outrun apex predators, and gather the highest-danger-tier nodes solo. Cargo runs that would kill a merchant become a jog.
- **Works with:** Directly answers the cargo-heat ambush weighting the Farseer's Ledger inflates - the two together are a merchant who cannot be robbed but also cannot defend a partner. Windrunner/Evasive/Quickened perks and the Evade ability compound it; Slow and Freeze from a partner (Deep Freeze) let you disengage cleanly. Utterly incompatible with any Duelist/Executioner damage build.
- **Drawback:** 0.25 OutgoingDamageMultiplier means you cannot finish anything - not a wounded predator, not a low-health elite, not a boss. You cannot contribute to a party fight, you cannot defend a farm raid, and you cannot clear an obstacle that must be killed. Every problem must have a running answer or you are stuck.
- **Status:** ready


## Related

[[Build Systems]] · [[Talent]] · [[Affixes]] · [[Rune]] · [[Ability]] · [[Item]]
