#gameplay 

> **Superseded — the original sketch below is kept as history, not as design.**
> Replaced by "The 16 built" further down this note. What changed:
> - **Nothing unlocks at a level.** Player level unlocks nothing at all — see [[Level]] and
>   [[Build Systems]]. Abilities come from quests, tomes and [[Proficiencies|proficiency]] milestones.
> - **Abilities have no levels and no gold upgrades.** There is no 1-to-5 ability rank and no Warrior
>   upgrade vendor. A skill is one fixed data-only CDO variant of an archetype.
> - **You equip them in the Abilities tab of the game menu**, not in the inventory.
> - Bubble, Dash and Impale were never built. The shipped set is the sixteen listed below.

## Original sketch (superseded)

The Abilities feature in our game allows players to access powerful moves that can be used to gain an advantage in combat. This feature is unlocked at level 3, and is unlocked through a quest given by a Warrior [[NPC]].

Players can use abilities by equipping them in the abilities section of their inventory, and activating them by pressing either Q or E. These abilities have a cooldown before they can be used again.

Examples of abilities include:

-   "**Bubble**": Cast a protection bubble around yourself reducing incoming damage by<u> 60%</u> and knocks back enemies, <u>cooldown 15s</u>, <u>duration 5s</u>.
-   "**Dash**": a quick movement ability that allows the player to evade incoming attacks, <u>cooldown 3s</u>, instant.
-   "**Impale**": deal <u>150% damage</u> to a target, no cooldown, instant.

Players can earn ability scrolls through various means, such as looting them from enemies, buying them from vendors, or completing quests given by Warriors. After reading the ability fragment, a random unique level 1, ability is unlocked. All the abilities have levels (1 to 5), each level gives better stats (underlined above). They can be upgraded by Warriors, and all the upgrades in the game cost gold

---

## Full catalogue

Abilities are Q/E actives with cooldowns. Only 2 equipped, so each is an identity pick.

**41 designs. 20 can be authored with the systems that exist today; 21 need new code.** "Needs code" means a plain attribute modifier cannot express it — usually a trigger, a stacking counter, or a conditional.

> **Read the "Works with" column with two corrections.**
> 1. **Every name it calls a "perk" is retired.** Bulwark, Ironhide, Vampiric, Executioner, Windrunner,
>    Evasive, Duelist, Opportunist, TreasureHunter, Scholar, Quickened, Attuned, GiantSlayer, Warbringer,
>    Kindling, Frostbite, Venomancer and Unbreakable are the eighteen old `GE_Perk_*` stat-booster assets.
>    Perks are not a system — see [[Build Systems]] — and stat-booster runes were cut on 2026-08-20. None of
>    these names appears in the current 210-rune design or in the 80 `DA_Rune_*` assets.
>    **NEEDS REVIEW:** which current [[Rune|rune]] (if any) fills each of those roles is not established
>    anywhere. Do not assume a rename happened.
> 2. **Weaken and Terrify are mapping-only.** `StatusEffects.WeakenEffect` and `StatusEffects.TerrifyEffect`
>    are real fields on the damage container, but they have no buildup attribute and there is no
>    `Status.Type.Weaken` or `Status.Type.Terrify`. They land as the readable tags `GAS.Debuff.Weakened`
>    and `GAS.Debuff.Terrified` and take part in no reaction row. See
>    [[Reactions and Status Combos]] for the two status vocabularies.

| Name                      | Effect                                                                                                                                                                               | Build                                              | Works with                                                                                                                                             | Status     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| **Aegis Ward**            | Self shield ability, no damage container. 10s duration, 22s cooldown.                                                                                                                | Shield tank                                        | Bulwark and Ironhide perks; ShieldRegenRate +12.0 means the ward refills mid-fight rather than being a one-shot buffer, so it holds through a Champion | ready      |
| **Bone Vanguard**         | UMythicGA_RaiseDead CDO variant. RaiseRadius 700cm, minion cap 2, lifespan 45s, MinionPowerEffect (UMythicGE_CombatScaling) driven to 0.55x of the source enemy's tier stats via the | Necromancer / body-blocking summoner               | Rides the live corpse pipeline: minions body-block for an Ironhide/Bulwark tank, and a minion raised from a Superior or Elite corpse inherits real num | ready      |
| **Chillbrand Toss**       | UGA_AreaNova CDO variant. Origin = Impact, MaxCastDistance 1600, Radius 420, MaxTargets 0 (uncapped), 0.35x weapon damage, StatusEffects.FreezeEffect = UMythicGE_Freeze (+80 Freeze | Ranged freeze opener — Shatter setter              | The only LONG-RANGE mass Freeze in the set. Give it to one player and Seismic Fall or Shatterpoint to the other and every pull opens with Shatter x2.0 | ready      |
| **Cinderburst**           | UGA_AreaNova CDO variant. Origin = Target, Radius 450, MaxTargets 0 (uncapped), 0.55x weapon damage, StatusEffects.BurnEffect mapped at +100 Burn buildup (instant threshold). 13s c | Mass Rupture detonator                             | Burn landing on already-Bleeding targets fires Rupture (x1.60) on EVERY target in the radius at once — the payoff button for a partner running Rend Ca | ready      |
| **Emberwake Sweep**       | UGA_MeleeCleave CDO variant. 140-degree arc, 320cm reach, MaxTargets 6, 0.90x weapon damage per target, DamageContainer.StatusEffects.BurnEffect = UMythicGE_Burn (+50 Burn buildup  | Ignition opener — sword pyromancer                 | Applying Burn ONTO already-Bleeding targets DETONATES Rupture (x1.60, both statuses consumed). It is the payoff half of any Bleed setup — your own Ren | ready      |
| **Frenzy**                | Self-buff ability, no damage container. 10s duration, 24s cooldown. Offensive gains are paid for with real defensive loss.                                                           | Berserker — glass-cannon damage window             | Multiplies every on-hit status ROLL by attacking more often, so it converts a Serrated Flurry or Gravebite Reap into a buildup firehose that outruns t | ready      |
| **Gravebite Reap**        | UGA_MeleeCleave CDO variant. 170-degree arc, 260cm reach, MaxTargets 7, 0.70x weapon damage, StatusEffects.PoisonEffect = UMythicGE_Poison (+60 Poison buildup per target). 9s coold | Plaguebearer sustain — sickle                      | ENABLES Toxic Bloom (Poisoned + incoming Burning -> x1.15 + Poison in 300cm), the crowd-clear engine — arm the pack here, let a Cinderburst or Emberho | ready      |
| **Hunter's Focus**        | Self-buff ability, no damage container. 15s duration, 30s cooldown.                                                                                                                  | Elite/Boss hunter — single-target specialist       | BonusDamageToSuperiorEnemies +0.35 and CriticalHitDamage +0.50 point directly at the Superior/Elite/Champion/Boss tier ladder alongside GiantSlayer an | ready      |
| **Impaling Charge**       | UGA_DashStrike CDO variant. DashDistance 750, DashLaunchSpeed 1700, HitRadius 160, MaxTargets 2, 1.25x weapon damage, StatusEffects.SlowEffect = UMythicGE_Slow (+70 Slow buildup).  | Control lancer — spear, Deep Freeze setter         | Slow is the Deep Freeze precondition: a partner's Freeze on a Slowed target converts Slow -> Frozen, which then arms Shatter (x2.00) for a Seismic Fal | ready      |
| **Ironshod Charge**       | UGA_DashStrike CDO variant with IFrameEffect explicitly NULL. DashDistance 1100, DashLaunchSpeed 2100, HitRadius 220, MaxTargets 0 (uncapped), 0.60x weapon damage, StatusEffects.St | Engage bruiser — gap-closer                        | The long line and wide radius seed cheap Stun buildup across an entire rank so a follow-up Seismic Fall or Shatterpoint reaches the 100 threshold inst | ready      |
| **Marked for Death**      | UGA_MeleeCleave CDO variant used as a long thin pointer: 30-degree arc, 900cm reach, MaxTargets 1, 0.20x weapon damage, StatusEffects.WeakenEffect and StatusEffects.TerrifyEffect b | Focus-fire caller (co-op) / Elite hunter (solo)    | Terrify increases incoming damage from EVERY player, so it is a shared multiplier the partner pays nothing for — the cheapest way to make a co-op burs | ready      |
| **Reaper's Tithe**        | UMythicGA_ConsumeCorpse CDO variant. ConsumeRadius 800cm, consumes the nearest corpse, tier-scaled heal (Base 90 + 45 per tier above 1) via UMythicGE_ConsumeCorpseHeal, plus a 6s a | Attrition sickle — snowball bruiser                | Turns the bodies a Gravebite Reap / Toxic Bloom clear leaves behind into sustain, so clear speed literally becomes your healing rate. Vampiric perk an | ready      |
| **Rend Cascade**          | UGA_MeleeCleave CDO variant. 100-degree arc, 280cm reach, MaxTargets 4, 1.10x weapon damage, StatusEffects.BleedEffect = UMythicGE_Bleed (+55 Bleed buildup per target). 10s cooldow | Hemorrhage bruiser — axe                           | Bleed landing on Burning targets DETONATES Blood Boil (x1.35 + Bleed applied in 250cm) — one burning Elite becomes a bleeding pack. ENABLES Rupture an | ready      |
| **Second Wind**           | Instant self-heal plus DoT cleanse (GE removes effects granting GAS.Debuff.Burning / Bleeding / Poisoned), followed by an 8s resistance window. 30s cooldown.                        | Solo survivability / attrition                     | Cleansing your own DoTs matters most in Clear weather (burn x1.15) and against the Molten monster affix on Elite+ packs; the resistance window lets yo | ready      |
| **Seismic Fall**          | UGA_AreaNova CDO variant. Origin = Impact, MaxCastDistance 1200, Radius 520, MaxTargets 0 (uncapped), 1.00x weapon damage, StatusEffects.StunEffect = UMythicGE_Stun (+75 Stun build | Shatter artillery — hammer lockdown                | DETONATES Shatter (Frozen + incoming Stunned -> x2.00, Frozen spent, the stun still lands) and is the only WIDE-AREA stun applier, so one cast can Sha | ready      |
| **Serpent's Coil**        | UGA_DashStrike CDO variant aimed BEHIND the caster (aim direction inverted in the CDO). DashDistance 650, DashLaunchSpeed 1500, HitRadius 200, MaxTargets 3, 0.55x weapon damage to  | Kiting spear / poison skirmisher                   | A disengage that still ARMS Toxic Bloom on the pack you are leaving — pairs with Venom Cloud and Carrion Swarm for a no-contact attrition build. The i | ready      |
| **Serrated Flurry**       | UGA_MeleeCleave CDO variant with NO cooldown GE: 60-degree arc, 190cm reach, MaxTargets 2, 0.45x weapon damage. MaxCharges 3, RechargeSeconds 4.0, CooldownCategoryTag set so it sha | Crit assassin — dagger                             | Three SEPARATE hit events mean three independent on-hit status rolls, the fastest legal way to cross the 100 buildup threshold before the 6/sec decay  | ready      |
| **Shatterpoint**          | UGA_MeleeCleave CDO variant. 90-degree arc, 300cm reach, MaxTargets 3, 1.15x weapon damage, StatusEffects.StunEffect mapped at +100 Stun buildup (instant threshold on hit). 16s coo | Dedicated Shatter detonator                        | Exists to be the second half of the apex combo: Frozen + incoming Stunned -> x2.00, Frozen spent, the stun STILL lands, so it detonates and locks down | ready      |
| **Terror Howl**           | UGA_AreaNova CDO variant. Origin = Self, Radius 600, MaxTargets 0 (uncapped), 0.0x damage (pure debuff), StatusEffects.TerrifyEffect = UMythicGE_Terrify and StatusEffects.WeakenEff | Debuff commander — support bruiser                 | Terrify raises damage the wearer TAKES and Weaken cuts the damage it DEALS — a shared, party-wide force multiplier that costs a partner nothing. Every | ready      |
| **Windrunner's Gale**     | Self-buff ability, no damage container. 12s duration, 20s cooldown.                                                                                                                  | Traversal / kiter                                  | Windrunner and Evasive perks; StaminaCostReduction +0.40 makes Evade nearly free, so an i-frame-heavy Duelist can dodge-cancel through a Champion's wh | ready      |
| **Aftershock Brand**      | Marks one hostile for 6.0s. EVERY reaction that fires on the marked target (Rupture, Blood Boil, Shatter, Brittle, Toxic Bloom, Deep Freeze) additionally deals 0.50x weapon damage  | Reaction-engine enabler — combo theorycrafter      | The only ability that scales with the reaction MATRIX itself rather than one row — a co-op pair chaining Deep Freeze -> Shatter -> Brittle triggers it | needs code |
| **Bloodletter's Verdict** | Single target. Consumes EVERY status the target currently owns and deals 0.90x weapon damage per status consumed (5 statuses = 4.50x), plus bonus damage equal to 15% of the target' | Status-stacking single-target nuke — Boss killer   | The natural finisher on a target loaded by Venom Cloud + Emberwake Sweep + Rend Cascade + Chillbrand Toss. Executioner (missing health) and IncreasedD | needs code |
| **Bloodpact Transfusion** | Sacrifice 15% of your CURRENT health to heal the lowest-health ally within 1200cm for 200% of that amount, and grant them a 6s offensive buff. No valid ally = the ability cannot be | Co-op martyr support                               | A tank running Aegis Ward and Ironhide pumps health into a glass-cannon Frenzy partner indefinitely at a 2:1 exchange rate. LifePerHit, LifePerKill an | needs code |
| **Carrion Swarm**         | Releases 6 carrion birds that orbit you for 12s and dive at hostiles within 900cm; each dive deals 0.15x weapon damage and +12 Poison buildup, and consumes that bird. 35s cooldown. | Attrition summoner / plaguebearer hybrid           | Six INDEPENDENT poison applications spread across a scattered pack reach the 100 threshold faster than any cleave can, arming Toxic Bloom's 300cm spre | needs code |
| **Comet Vault**           | Leap along a vertical arc up to 900cm forward with ~1.1s of airtime (i-frames for the whole airborne portion), landing for 1.40x weapon damage in a 450cm radius with +65 Stun build | Mobile hammer initiator                            | The airborne i-frames dodge a Boss slam and the landing Stun DETONATES Shatter (x2.00) on anything a partner froze WHILE you were in the air — the cle | needs code |
| **Deathward Oath**        | 6s: incoming damage is halved and the prevented amount is BANKED. When the buff expires you take 40% of the banked total as unavoidable damage that cannot kill you (floors at 1 HP) | High-risk burst-window tank                        | IncomingDamageMultiplier 0.50 for 6s is the single best window to finish a Sicklestorm channel or stand inside a Boss damage phase. A Vampiric / LifeP | needs code |
| **Emberhound**            | Summons a fire hound for 30s (NO corpse required) that independently seeks the nearest hostile within 1500cm, attacking every ~1.5s for 0.40x your weapon damage and applying +30 Bu | Pet pyromancer — solo reaction engine              | A persistent, AUTOMATIC Burn source is the single best way for a solo player to run both halves of a reaction without spending both slots: the hound i | needs code |
| **Frostbind Chain**       | Tethers two hostiles that are within 800cm of each other for 8.0s. Any status applied to one is MIRRORED to the other at 60% buildup value, and while either end is Frozen the tethe | Combo multiplier — controller                      | Mirroring doubles every setup you own: one Chillbrand Toss freezes both ends, one Shatterpoint detonates x2.00 on both, and cross-player detonation as | needs code |
| **Frostward Bulwark**     | A held guard (Block-family). While held it grants Fortify as normal AND every attacker that strikes the guard takes +45 Freeze buildup and 0.30x reflected damage. Drains 6 stamina/ | Frost tank — Shatter enabler                       | The guard itself becomes the freeze source, so YOU are the Shatter setup: a partner's Seismic Fall or your own Shatterpoint detonates x2.00 without yo | needs code |
| **Guillotine**            | Single hostile within 250cm. Deals 1.60x weapon damage; if the target is below an execute threshold (35% MaxHealth on Normal, 25% on Superior, 20% on Elite/Champion, DISABLED on Bo | Execute-loop duelist — sword finisher              | Executioner perk (low-health damage) and LifePerKill/Vampiric turn each execution into a heal; the cooldown refund makes it chainable straight through | needs code |
| **Hearthlight**           | Plants a campfire ward for 10s. Allies within 600cm gain the listed regeneration and resistances; hostiles ENTERING the radius take +40 Burn buildup on entry. 75s cooldown.         | Co-op field medic — expedition support             | The resistance profile is the direct counter to the Molten and Frozen monster affixes rolled by Elite+ packs in high-danger regions, and StunResistanc | needs code |
| **Kindled Banner**        | Plants a banner actor for 15s. Allies within 800cm gain the listed buff; the banner also pulses +15 Burn buildup/sec to hostiles within 300cm of itself. 45s cooldown.               | Co-op ignition support                             | Turns a Bleed-focused partner into a Rupture machine — their own hits now roll Burn onto their own Bleeds for x1.60 without them spending a slot on ig | needs code |
| **Oathbound Warcry**      | 700cm ally-targeted aura for 10s. All allies inside (including the caster) gain the listed buff; the aura re-checks membership every 0.5s so allies who leave lose it. 30s cooldown. | Co-op commander                                    | Multiplies whatever the partner is already doing — a Bloodletter's Verdict, Cinderburst or Comet Vault detonation fired inside the aura is the single  | needs code |
| **Prospector's Sense**    | 25s: highlights ore veins, herb nodes, corpses, containers and diggable spots within 3000cm THROUGH geometry, and applies the listed find buff. 90s cooldown.                        | Gatherer / loot farmer                             | TreasureHunter and Scholar perks; ProficiencyXPBonus feeds the gathering and hunting proficiencies directly. The corpse highlight is a real combat cro | needs code |
| **Rime Cascade**          | Two-stage cast. Immediate 500cm pulse applying Slow (+90 buildup); 1.2s later a second 500cm pulse applying Freeze (+90 buildup) — GUARANTEEING Deep Freeze (Slowed -> Frozen) on ev | Deterministic control — guaranteed-Shatter enabler | It MANUFACTURES the Shatter precondition instead of hoping a freeze roll lands: Deep Freeze converts the Slow to Frozen, then Seismic Fall, Shatterpoi | needs code |
| **Riposte Stance**        | Opens a 0.6s parry window. A melee hit landing inside the window is fully negated, staggers the attacker for 1.2s, and reflects 180% of the prevented damage back with a guaranteed  | Counter-attack duelist                             | The reflected Bleed is a free Rupture setup — parry, then Emberwake Sweep for x1.60. The stagger registers as Stunned, so parrying a Frozen enemy DETO | needs code |
| **Shadowstep**            | Blink up to 600cm to the far side of a targeted hostile, arriving behind it. Your next melee hit within 3.0s is a GUARANTEED critical and applies Bleed at full buildup regardless o | Assassin opener — dagger/sword                     | The guaranteed crit pairs with CriticalHitDamage stacking, Opportunist and Duelist; the forced Bleed ENABLES Rupture (x1.60) for a partner's Burn or y | needs code |
| **Sicklestorm**           | Channel up to 3.0s. Every 0.4s (7 ticks) deal 0.35x weapon damage to all hostiles within 280cm and apply +18 Poison buildup. Movement speed -40% while channeling; the channel BREAK | Sustained AoE plaguebearer — sickle                | Seven ticks at 18 buildup each vastly outruns the 6/sec decay — the only reliable way to hold an entire pack pinned at 100 Poison while a partner line | needs code |
| **Splitting Haft**        | An arc cleave (110 degrees, 300cm, 1.05x damage) that RICOCHETS: if any struck target dies within 2.0s of the hit, the cleave re-fires automatically from that corpse's location at  | Chain-clear axe — pack shredder                    | A Toxic Bloom clear (Poison spread in 300cm) or a Blood Boil spread (Bleed in 250cm) leaves exactly the dense, simultaneously-dying cluster the chain  | needs code |
| **Tempest Call**          | For 30s, forces local weather to a chosen state (Rain, Snow or Clear) within a 4000cm radius, then reverts. 120s cooldown. The choice is made at cast time.                          | Weather theorycrafter — party enabler              | The META-ability of the weather system. A Frostbite/Chillbrand party calls Snow (freeze x1.15, plus free Slow on freeze which arms Deep Freeze). A Kin | needs code |
| **Venom Cloud**           | Places a persistent 400cm gas volume at the aim point (max cast 1400cm) for 8.0s. Hostiles inside gain +20 Poison buildup/sec and take 0.10x weapon damage/sec. 22s cooldown.        | Zoning plaguebearer                                | 20/sec beats the 6/sec decay by more than triple, so the entire volume sits pinned at 100 Poison waiting for a partner to DETONATE Toxic Bloom (x1.15  | needs code |

---

## The 16 built

Abilities are Q/E actives. **Only 2 equipped at a time**, so each one has to be an identity pick,
not a small upgrade. Earned from quests, tomes and [[Proficiencies|proficiency]] milestones — never
from a level. See [[Level]].

> **Shipped now (2026-08-18).** You start with **Evade and Cleave unlocked**, and **Evade is equipped to
> Q automatically** on a new character — before this, both slots were empty and pressing Q or E did
> nothing, which made the whole system read as broken.
>
> **The E slot is earned**, not given: the `Achievement.BossHunter` unlock rule grants it. Until then
> Cleave sits unlocked and waiting. Nothing had ever called `ServerGrantSkillSlot`, so E was previously
> impossible to unlock at all.
>
> **The Abilities tab** of the game menu is where you change them: two slots on the left, the skills you
> have learned on the right. Pick a slot, then a skill; clicking a filled slot empties it. The E slot
> reads "not yet earned" until you have it, and a skill already on the other slot is marked "(on Q)"
> rather than hidden — the same skill cannot sit in both.

All of them carry a full status mapping, so whatever your on-hit rolls produce actually lands and
can feed a [[Reactions and Status Combos|reaction]].

### Three archetypes are the whole vocabulary

The fourteen `GA_Skill_*` Blueprints are **data-only CDO variants with empty graphs**. Every one of them
is one of three C++ archetypes, and there are no others:

| Archetype | Class | Section below |
|---|---|---|
| Arc sweep | `UGA_MeleeCleave` | Sweeps |
| Radial blast | `UGA_AreaNova` | Blasts |
| Dash | `UGA_DashStrike` | Dashes |

Evade and Block are their own C++ abilities (`GA_Evade`, `GA_Block`), which is why they need no content.
That is 14 + 2 = the sixteen.

A skill is also described by five taxonomy tag axes, all registered and applied:
`GAS.Ability.Shape.{Cone,Radial,Path,None}`, `GAS.Ability.Focus.{Single,Area}`,
`GAS.Ability.Reach.{Self,Remote}`, `GAS.Ability.Motion.{Static,Traversal}` and
`GAS.Ability.Guard.{None,Evasive,Fortify}`. The older `GAS.Ability.Type.Skill` predates all of them and
still just means "skill, not basic attack".

### Sweeps — arc in front of you

| Ability | Targets | Reach | Arc | For |
|---|---|---|---|---|
| Cleave | 5 | 250 | 120° | the default |
| Wide Swing | 8 | 300 | 200° | crowds in front |
| Whirlwind | 10 | 275 | 360° | surrounded |
| Precise Thrust | 1 | 420 | 30° | one target, long reach |
| Riposte Slash | 3 | 200 | 90° | 3 charges, 4s recharge — spam |

Riposte Slash is the odd one: small and weak, but it has **charges**. That makes it the ability
for a status build, because three cheap hits roll your on-hit chances three times.

**Whirlwind is in this table but is not a cone.** It is a `UGA_MeleeCleave` with `ArcDegrees=360`, and at
360 the facing test never rejects anything — mechanically it is a radial, and it carries
`GAS.Ability.Shape.Radial`. It sits here because it is built on the sweep archetype, not because it
sweeps in front of you.

### Blasts — radial

| Ability | Radius | Centred on | For |
|---|---|---|---|
| Ground Slam | 350 | you | tight, safe |
| Nova | 400 | you | the default |
| Shockwave | 700 | you | big, no target cap |
| Maelstrom | 600 | your target | reach out 12m |
| Meteor | 500 | where you aim | ranged, 20m |

**Meteor is the only ability that resolves where the player is not.** Its `Origin` is `Impact` with
`MaxCastDistance=2000`, so it lands on a free world point 20m away whether or not anything is standing
there. Maelstrom's `Origin` is `Target`: it still reaches out, but it centres on an enemy the game picks
for you, so it needs something to aim at. Everything else in the set is anchored on you.

### Dashes — mobility that hurts

| Ability | Distance | Hit radius | Targets | For |
|---|---|---|---|---|
| Bull Rush | 450 | 260 | uncapped | short, wide, plough through a group |
| Dash Strike | 600 | 175 | uncapped | the default |
| Shadowstep | 950 | 120 | 2 | 2 charges — reposition twice |
| Phase Lunge | 1250 | 100 | 1 | cross the field, hit one thing |

The trade is always the same: the further you go, the less you hit on the way.

### Defensive

Evade and Block. Both are self-contained and need no content.

## Cooldowns

Reach and area are paid for in seconds. The bigger the swing, the longer the wait.

| Cooldown | Abilities |
|---|---|
| 5s | Precise Thrust |
| 6s | Cleave |
| 7s | Ground Slam |
| 8s | Dash Strike |
| 9s | Wide Swing, Bull Rush |
| 10s | Nova |
| 11s | Phase Lunge |
| 12s | Whirlwind |
| 13s | Maelstrom |
| 14s | Meteor |
| 16s | Shockwave |

**Riposte Slash and Shadowstep have no cooldown effect on purpose.** They use *charges* instead —
3 and 2 respectively, refilling on a timer. That is a different feel: burst then dry, rather than
steady drip. Charges are what make Riposte Slash the status-build pick, because three quick hits
roll your on-hit chances three times in a row.

Each cooldown is its own effect granting its own tag, so abilities never share a cooldown by
accident. The engine already supports a shared group block through `CooldownCategoryTag` if we
ever want a family to share one.

## Stamina costs

Out of a 100 stamina pool. Reach and area cost more, same as cooldowns.

| Cost | Abilities |
|---|---|
| 10 | Riposte Slash |
| 12 | Precise Thrust |
| 15 | Cleave |
| 16 | Shadowstep |
| 18 | Ground Slam |
| 20 | Dash Strike |
| 22 | Wide Swing, Bull Rush |
| 25 | Nova |
| 26 | Phase Lunge |
| 28 | Whirlwind |
| 30 | Maelstrom |
| 32 | Meteor |
| 35 | Shockwave |

**Two limits, not one.** The cooldown says how often you may use an ability. Stamina says how
many you can use *in a row*, across both slots. So a big-and-big loadout (Shockwave + Meteor,
67 stamina) drains you in two casts, while a cheap pair can keep going. That is the real reason
to think about your two picks together instead of separately.

Costs go through the project's own stamina cost object, which means **`StaminaCostReduction`
applies**. Anything that moves that stat is a genuine build enabler rather than a small number — enough
cost reduction moves you a whole extra cast per bar.

**NEEDS REVIEW:** this used to credit "the `Windrunner` rune (+20% cost reduction)". Windrunner is one of
the retired `GE_Perk_*` stat-boosters, not a rune, and no current rune is known to grant
`StaminaCostReduction`. Which source of it survives is unverified.

Running out shows the standard cost-failure notify, so the player gets told why nothing happened.

## Crowd control now stops casting (2026-08-17)

Being stunned or frozen used to stop you **walking** and nothing else. You could still cast all 16 skills while
hard crowd-controlled. Every stun and freeze in the game was doing half its job.

### Why nothing could stop them

Every skill had **completely empty tag containers**. No identity tag, no blocked-activation tags, nothing.

That is worse than it sounds. A skill with no tags cannot be referred to by anything: no other ability can cancel
it, nothing can block it, and the ability-tag relationship mapping has nothing to match against. The skills were
invisible to the rest of the ability system.

### The fix

Every skill now carries its own `Skill.*` tag, taken from the skill registry so the two can never drift apart.

Then one rule, in `DA_AbilityTagRelationships`: anything tagged `Skill` cannot activate while the caster has
`GAS.Debuff.Stunned` or `GAS.Debuff.Frozen`. Tag matching is hierarchical, so that single line covers all sixteen
skills and any skill added later.

**Terrified is not on that list.** It means "takes more damage", not "cannot act". It reads like a crowd control
but it is not one.

### Where to add more rules

`DA_AbilityTagRelationships` is the one place to express "this ability blocks / cancels that one" without editing
either ability. Movement skills cancelling each other is the obvious next entry — but that needs playtesting to
decide, not reading.

## Still missing

- **Icons exist but are not wired.** All sixteen are drawn — `Content/Mythic/UI/Icons/Skill/T_Skill_*` —
  but `DA_SkillRegistry_Default` references no texture at all, so every entry's `Icon` is still unset.
  The job is wiring, not art.
- ~~No ability selection UI.~~ Done — the menu's Abilities tab (`MythicSkillsPageWidget`) is the
  selection screen, described in the 2026-08-18 block above.

## Related
