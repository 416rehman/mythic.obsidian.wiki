#gameplay/stats 
The player attributes system involves many values and equations that play a part in how the gameplay feels.

## The five attribute sets

**There are no main attributes.** Strength, Dexterity and Vitality do not exist and never shipped —
nothing in the project defines them, and nothing trickles down into anything else. Every stat is a flat
attribute on one of five sets, moved directly by [[Item|items]], [[Affixes|affixes]] and
[[Talent|talents]].

| Set | What lives there |
|---|---|
| `UMythicAttributeSet_Life` | MaxHealth, Health, plus the two meta attributes Damage and Healing |
| `UMythicAttributeSet_Offense` | Power, DamagePerHit, AttackSpeed, CriticalHitChance, CriticalHitDamage, OutgoingDamageMultiplier, BonusSkillDamage, the six per-weapon-class bonuses (Sword, Axe, Dagger, Hammer, Sickle, Spear), BonusDamageToSuperiorEnemies, IncreasedDamageToEnemiesUnderStatusEffects, and the eight `Apply*OnHitChance` rolls |
| `UMythicAttributeSet_Defense` | Armor, DodgeChance, IncomingDamageMultiplier, DecreasedDamageFromEnemiesUnderStatusEffects, HealthRegenRate, MaxShield / Shield / ShieldRegenRate, LifePerHit, LifePerKill, six `*Resistance` and six `*Buildup` |
| `UMythicAttributeSet_Utility` | Resolve, MaxStamina, CurrentStamina, StaminaRegenRate, StaminaCostReduction, CooldownReduction, MaxCooldownReduction, ProficiencyXPBonus, BonusSprintSpeed, ItemRarityFind, ItemQuantityFind |
| `UMythicAttributeSet_Proficiencies` | Current + Max for each of the 12 [[Proficiencies\|proficiency]] tracks, plus OverallXp / OverallXpMax |

Names to stop using, and what they actually are:

| Old name in this note | Reality |
|---|---|
| Strength / Dexterity / Vitality | Do not exist. Damage is `Power × DamagePerHit`; Armor is a flat attribute; health is MaxHealth |
| PhysicalResistance, ColdResistance, FireResistance, LightningResistance, BlackMagicResistance | Do not exist. **There is no damage-type taxonomy at all** — `GAS.DamageType` and `Damage` are both empty tag roots, so "+X% Fire damage" cannot be written. The six real resistances are per-**status**: Burn, Bleed, Poison, Slow, Freeze, Stun |
| StunReduction / SlowReduction / FreezeReduction | `StunResistance` / `SlowResistance` / `FreezeResistance`, and they raise a status **buildup threshold**, they do not reduce damage |
| BonusDamageToElites, EliteDmgReduction | `BonusDamageToSuperiorEnemies`. The tier ladder is Normal / Superior / Elite / Champion / Boss — see [[Enemies]] |
| BonusDmgUsingBow | No bow. Weapon-class bonuses are Sword, Axe, Dagger, Hammer, Sickle, Spear |
| BonusAbilityDmg / BonusWeaponDmg | `BonusSkillDamage` |
| MaximumLife | `MaxHealth` |
| LifeOnHit / LifeOnKill / LifeRegen | `LifePerHit` / `LifePerKill` / `HealthRegenRate` |
| The Tools block (PickaxeUseSpeed, ScytheYieldBonus, …) | None of these exist. Gathering speed and yield come from proficiency milestones |
| [[Talent\|Talents]] / Battlecrys as attribute sources | Talents are real. **"Battlecry" is the retired *name*, not a cut system** — it is now [[Incantations]], which is build system 7. The word appears nowhere in `Source/Mythic`; search for Witchcraft instead. The [[Build Systems]] list is the canonical seven |

Diminishing returns are real but they are **built into the Armor mitigation curve**, not a global rule
applied to every attribute. See the Armor section below.

## Calculations 
Hidden calculations, not visible to the player, that are result of an equation involving Base attributes. Used for gameplay purposes. Some examples include

> **Superseded pseudocode.** The block below scales damage off Strength, which does not exist. The real
> pipeline is the GAS damage execution (`MythicDamageApplication`): `Power × DamagePerHit`, then the
> weapon-class and skill bonuses, then crit, then the status and weather multipliers, then Armor
> mitigation (capped at 85%) and `MinChipDamage`. Kept for the shape of the intent — read the execution
> for the truth.

```python
# Can be used when hitting an enemy to determine the damage.
CalculateHitDamage(Item, target):
	BaseHitDamage = RandomInRange(item.dmg.min, item.dmg.max) # items have a dmgMin and dmgMax
	ScaledHitDamage = ScaleToStrength(BaseHitDamage)
	FinalHitDamage = HandleExtraDmg(ScaledHitDamage, Item.type, target)
	return TryApplyCriticalDamage(ScaledHitDamage)

# Scales the dmg to the strength of the character.
ScaleToStrength(Dmg):
	return Dmg + (Strength * (Dmg * DmgIncreasePerStrength))

# Applies extra damage
HandleExtraDmg(Dmg, Target, Using):
	Switch Target:
		Case monster:
			Dmg += ExtraDmgToMonster
		Case ghost:
			# more

	Switch Using:
		Bow:
			Dmg += ExtraDmgUsingBow
		Axe:
			# more

# Applies CritDmg based on CritChance
TryApplyCriticalDamage(Dmg):
	bApplyCrit = getRandomBoolWeight(CriticalHitChance)
	if bApplyCrit:
		return Dmg * (1 + CriticalHitDamage)
	else:
		return Dmg
```

## Summarized Values

> **NEEDS REVIEW — never built.** Nothing in the project defines Toughness, Recovery, a DPS interface or
> any "summarized value". This section is an undated proposal that reads as settled design; treat it as a
> wishlist item, not a description of the game. `MythicStatDisplay` is what actually decides how a stat is
> named and how its number reads, and it has no such rollups.

Summarized Values use Calculations to show a quick summary of player's most important stats condensed into single values. These cannot be directly modified as these are the results calculations. Includes:
1. Damage
2. Toughness
3. Recovery

### 1. Damage
Uses the CalculatedAttribute Damage along with the BaseAttributes Critical Hit Chance/Damage, AttackSpeed, All [[Ability]] / [[Rune|Runes]] damage effects. 

***DPS** is the a summarizedValue specific available on every ability, weapon, and rune, through the DPS interface, and is a calcuation of *`(damage * attack speed) / cooldown?`.*

```python
AverageOverallDPS = {Ability,Weapon,Battlecry,Rune}.DPS  / {Ability,Weapon,Battlecry,Rune}.size()
AverageOverallDPSScaled = ScaleToStrength(AverageDPS);
return (AverageDPSScaled * (1 + CriticalHitDamage)) * CriticalHitChance
```

### 2. Toughness
Summarized value that represents how much damage a player can withstand before dying. It takes into account the player's health, armor, resistances, and dodge chance.

```python
Toughness = (MaximumHealth * (1 + ArmorDamageReduction)) * (1 + Resistances) * (1 - DodgeChance)
```

-   `MaximumHealth` is the maximum amount of health the player has.
-   `ArmorDamageReduction` is the percentage of damage reduced by the player's armor.
-   `Resistances` is the percentage of damage reduced by the player's resistances.
-   `DodgeChance` is the chance of dodging an attack. It is represented as a percentage between 0 and 1.

### 3. Recovery

Recovery is a summarized value that represents how quickly the player can recover health during combat. It takes into account the player's life on hit, life on kill, and health regeneration.

```python
Recovery = (LifeOnHit * HitChance) + (LifeOnKill * KillChance) + HealthRegen
```

-   `LifeOnHit` is the amount of health the player regains with each successful hit on an enemy.
-   `LifeOnKill` is the amount of health the player regains upon killing an enemy.
-   `HealthRegen` is the amount of health the player regains per second.


# Keep in mind
## Lack of Damage
There is a Damage attribute, but it is calculated at runtime per attack.

Overall Damage can be increased by raising **Power** — the multiplier on
`UMythicAttributeSet_Offense` — or by raising the extra-damage attributes
(`BonusDamageToSuperiorEnemies`, the per-weapon-class bonuses, `BonusSkillDamage`, and so on).

*Corrected 2026-08-20 — this used to read "by increasing the Strength mainAttribute". There is no
Strength attribute and no main attributes at all; see the top of this note.*

---

## Armor now actually reduces damage — FIXED (2026-08-17)

**Armor did nothing at all before this.** Every point of Armor, every armour affix, and every piece
of gear was inert.

`AMythicGameState::ArmorMitigationCurveRowHandle` was unset. The code even logged its own warning
on startup:

```
MythicGameState: ArmorMitigationCurveRowHandle is unset - Armor will provide no mitigation.
```

With no curve, `MitigationFraction` stayed 0 and `FinalDamage *= (1.0 - 0)` left damage untouched.

### The curve

`Curve_ArmorMitigation` now holds the row, and the handle points at it. Input is the Armor value,
output is the fraction of damage removed:

`mitigation = Armor / (Armor + 300)`

| Armor | Damage reduced |
|---|---|
| 25 | 7.7% |
| 50 | 14.3% |
| 100 | 25% |
| 150 | 33.3% |
| 200 | 40% |
| 300 | 50% |
| 400 | 57.1% |
| 800 | 72.7% |
| 2000 | 85% (hard cap) |

The damage execution clamps the result to **0.85**, so nothing can ever remove more than 85% of a
hit. On top of that, every landed hit still deals at least `MinChipDamage`. You cannot become
immune by stacking armour.

### Why these numbers

Armour affixes roll 11–17 at item level 1, 24–36 at 25, and 42–62 at 50, with 0.35 scaling per
item level. Across four gear slots that means roughly:

- Early game: ~50 Armor → about 14% reduction
- Mid game: ~150 Armor → about 33%
- Late game: ~350 Armor → about 54%

So armour matters from the first piece and keeps mattering, but never trivialises damage. The curve
has diminishing returns by construction, so stacking Armor alone is always worse than spreading
into resistances and health.

### Do not use CurveTableTools on `Curve_GameplayBaseline`

The row was originally going to live there. `Curve_GameplayBaseline` is a **RichCurves** table, and
`CurveTableTools.add_row` routes to `AddSimpleCurveToTable`, which asserts and **kills the editor
instantly**:

```
Assertion failed: CurveTableMode != ECurveTableMode::RichCurves
```

`Curve_XPLevels` is SimpleCurve and is safe. New curve data belongs in a new table.

---

## Starting attributes were half-dead (fixed 2026-08-17)

`GE_PlayerDefaults` is the effect that gives a new player their starting stats. **Four of its seven lines did
nothing.**

| Line | What was wrong |
|---|---|
| Level | There is no `Level` attribute. Level is worked out from XP, not stored. The line could never do anything. |
| Health | Set "from another attribute" — but the other attribute was blank |
| Power | same |
| Armor | same |

Rebuilt as six working lines: MaxHealth 500, Health = MaxHealth, Power 1, Armor 0, AttackSpeed 1, Crit damage 0.5.
The Level line is gone — you cannot set a stat that does not exist.

Health was fine in practice because the life component fills it on spawn, but the effect should be right on its
own rather than leaning on that.

### The log lies about instant effects

Every spawn printed:

> Failed to apply default gameplay effect GE_PlayerDefaults_C

**It was applying fine.** An instant effect changes base values and never becomes an ongoing effect, so the "did it
apply" handle is always empty. The code read that as failure. Anyone debugging missing stats would have started in
exactly the wrong place. Fixed.

### Power is a multiplier, and it starts at 1

Damage is `Power x DamagePerHit`. Power is not a bonus, it is the multiplier.

That matters because everything that grants Power grants it in whole numbers — an [[Affixes|affix]] gives +10, a
runeword +15, a perfect ruby +20. Against a baseline of 1, **one +10 roll is eleven times damage**.

(The version of this line that read "standing with three allies +18" is dead twice over: perks are retired,
and `PerAllyBonus` ships at **0** in `DefaultGame.ini` with the config's own comment saying ally count must
not feed raw stats. Solo play is never diminished — see [[Build Systems]].)

Either the intended baseline is much higher (making those into sensible percentages) or the grants should be
fractions. Nothing has been changed — it needs playing, not reading. Flagged here so the next person sizing a
Power number knows what they are working against.

### One more stale "Exotic"

`GE_WorldAttributes` still set `ExoticDropRateMultiplier` — a leftover from the retired rarity. That attribute is
gone, so the line was dead. Replaced with the Mythic drop multiplier, which the loot code already reads but had no
starting value.

See [[Mythic Items]] for the rest of the Exotic cleanup.
