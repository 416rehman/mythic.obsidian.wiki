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