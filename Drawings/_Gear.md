---

excalidraw-plugin: parsed
tags: [excalidraw]

---

![[_Gear.svg]]

==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Text Elements
GearFactory DataStructure ^cdasY8qp

Name ^JDX13R2U

Type ^bBLhvTvM

Desc ^AKdGT7Ma

Rarity ^ipcX61Yr

affixPool ^SqDo5SPt

talentPool ^rPEp3sMa

Icon ^EXMJ0g0z

Mesh ^LmysuAKJ

BaseAttribute ^SlLiOgsX

BaseAttribute

DMG / LIFE: Min - Max
AttackSpeed: Min - Max
AttackRange: Min - Max ^B4WoVNOt

Talent - Per/item unique perks

A single talent from pre-existing pooled abilities ^aLVZWnV2

Affixes[] - Passive Perks

A non-modifiable array of pre-existing pooled affixes ^0iRMsXPS

PowerValue ^XuxqFUIu

Talents - Powerful affixes, with custom per-ability game changing logic ^IucmXme7

OnTrigger() ^FYPk1jja

Trigger() ^NdR8PbvG

Modifiers[]
{"name": {Min, Max}} ^rv5ZNx2H

MinSellValue ^kCvONpJE

MaxSellValue ^lLoyPbSy

Exposed modifier variables used by the ability.

I.e "Summon lightning and chain upto {num} enemies". Ability should expose the {num} modifier. ^4A57e8TP

A power is the sum of all the modifiers of the baseAttribute, Affixes, and Talent.


Example:
Affix.MinMod = 3
Affix.MaxMod = 10
Affix.CurrMod = 5
Affix.Pot = MapRangeClamped(CurrMod, MinMod, MaxMod, 0, 1) ^c8vjLY6K

SellValue ^RZEzrLab

Sum of the calculated SellValue of each affix and ability. ^GtFPxp4C

CalculatedValues ^19e6fX5B

Player ATTRIBUTE Sets
Defence:
 - Strength (0): Primary attribute. Each point increases Life by 2.
 - Life (100): Base HP of the character (equipment stats)
 - Life Regen(5): Regen this much hp per second
 - Life on Kill(0): After killing an enemy, heal by this much.
 - Thorns(0): Damage to deal enemy when they hit the player

Offense:
 - Ferocity (0): Primary attribute. Each point increases damage by 2.
 - Damage(sum of damage of all equipped items * (ferocity * 0.2))
 - Ranged Damage %(0): Additional damage on ranged items
 - Melee Damage %(0): Additional damage on melee items
 - Attack Speed(maximum attack speed from equipped items)
 - Attack Range(maximum attack range from equipped items)
 - Critical Hit Chance(0)
 - Critical Damage%(0)
 - Bleed Damage %(0)
 - Bleed Duration (10)
 - Bleed on hit chance(0) - Bleeds the enemy for the damage dealt (+*{bleedDamage}) every 1 second for {Bleed Duration} seconds or until dead.
 
Movement:
 - Movement Speed (600, cap: +25%)
 - Movement Speed % on Kill(0)


  ^MnazFmtJ

7 DMG Received:  ^ZdZtyWFm

100% ^GU1OXeTt

 chance to increase ^yJV4WvCX

Defense ^fs3Lzm28

by + ^KRco7XWt

20 ^HCtLoUKy

% ^nLSLSJbN

 for  ^hXKJMVoQ

5 ^MMZ6eBbo

s ^ABxr1UWV

On ^npltJ8in

Survival Instinct ^VprKhYec

SurvivalInstinct GameplayEffect ^FQZucgbS

Defense ^ZzJn7hPA

Duration ^AH3Ok8ca

Activation Condition ^BwzSYNbU

Activation Chance ^ppkD4OZ9

magnitude ^pwkdqLxp

Duration ^LA9rW54f

30 second cooldown ^6aEB2vb6

Cooldown ^9GQJnuHH

Cooldown ^18sGd5nI

SurvivalInstinct GameplayAbility ^J1CthLtq

SurvivalInstinctCooldown GameplayEffect ^DoPNGvG4

set SurvivalInstinct.Duration
set SurvivalInstinct.Defense
Apply SurvivalInstinct Effect ^0yPX9MNh

Owner received 7 dmg and chance
to activate successful?. ^PyPknFiV

ActivationCondition ^DnXTEnKn

ActivationChance ^rcBddSAR

Magnitude ^25DssUV4

Duration ^qD2diBwb

Cooldown ^AYTqs8AV

AffixVariables ^QXwXsQIW

AffixName ^3a9IkrEW

DamageReceived, DamageDealt, EnemyKilled, Healed, None ^Syeh6Dvm

GAbility ^79UVKW3t

Affix ^lO5fV3tp

AffixAssets ^Wx3N7AeV

When player equips an item, tag like player.equipped.gear.boots.shoesOfJoeMama
When the item has an affix, tag like player.equipped.affix.SurvivalInstinct.{dmg, chance, magnitude, duration, cooldown}.
Which are then used by the affix ability to provide dynamic values to the affix effects. ^sPXNvMVw

{min, max, curr} ^9fOT2UgL

{min, max, curr} ^sPef02Aa

{min, max, curr} ^1I8o8pt0

{min, max, curr} ^WqnvDd3W

%%
# Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.0.20",
	"elements": [
		{
			"type": "text",
			"version": 605,
			"versionNonce": 1832747410,
			"isDeleted": false,
			"id": "cdasY8qp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -138.73993692320857,
			"y": -403.32572576600694,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 416.98828125,
			"height": 43.199999999999996,
			"seed": 1770082226,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230034,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "GearFactory DataStructure",
			"rawText": "GearFactory DataStructure",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "GearFactory DataStructure",
			"lineHeight": 1.2,
			"baseline": 36
		},
		{
			"type": "rectangle",
			"version": 1657,
			"versionNonce": 1094108226,
			"isDeleted": false,
			"id": "VEGjiH_KzJtd_abMv7pJv",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 356.52045554139,
			"y": -301.7243345590009,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 306,
			"height": 153,
			"seed": 1825391794,
			"groupIds": [
				"1kPseGFRIg9mFmq4KgOWv"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "wve-6F55No8V8q-soTOnS",
					"type": "arrow"
				},
				{
					"type": "text",
					"id": "B4WoVNOt"
				}
			],
			"updated": 1717944090797,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 750,
			"versionNonce": 705106322,
			"isDeleted": false,
			"id": "B4WoVNOt",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 361.52045554139,
			"y": -273.2243345590009,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 169.15625,
			"height": 96,
			"seed": 2078662258,
			"groupIds": [
				"1kPseGFRIg9mFmq4KgOWv"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229948,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "BaseAttribute\n\nDMG / LIFE: Min - Max\nAttackSpeed: Min - Max\nAttackRange: Min - Max",
			"rawText": "BaseAttribute\n\nDMG / LIFE: Min - Max\nAttackSpeed: Min - Max\nAttackRange: Min - Max",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VEGjiH_KzJtd_abMv7pJv",
			"originalText": "BaseAttribute\n\nDMG / LIFE: Min - Max\nAttackSpeed: Min - Max\nAttackRange: Min - Max",
			"lineHeight": 1.2,
			"baseline": 93
		},
		{
			"type": "arrow",
			"version": 1945,
			"versionNonce": 1706606226,
			"isDeleted": false,
			"id": "wve-6F55No8V8q-soTOnS",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 90,
			"angle": 0,
			"x": 103.08553773978241,
			"y": -160.39857060319895,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 251.8060529449296,
			"height": 101.70096631628547,
			"seed": 759901486,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "T-NPtPmLWelA4VysjhQRu",
				"gap": 1.8621256962255757,
				"focus": 0.378859710281672
			},
			"endBinding": {
				"elementId": "VEGjiH_KzJtd_abMv7pJv",
				"gap": 1.62886485667795,
				"focus": 0.7182324617327694
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					251.8060529449296,
					-101.70096631628547
				]
			]
		},
		{
			"type": "rectangle",
			"version": 1814,
			"versionNonce": 141579751,
			"isDeleted": false,
			"id": "S6A_0VLoF6xu1u8uWQe30",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -512.9217881476212,
			"y": -181.67070387305404,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 306,
			"height": 105,
			"seed": 1765615730,
			"groupIds": [
				"UnpX2Hf7YZ6sYDiP9dYmv"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "0iRMsXPS"
				},
				{
					"id": "SxEtW94FXtq3_9EmiPG5D",
					"type": "arrow"
				},
				{
					"id": "LAEWWqvJ66AnDONQ_5AV3",
					"type": "arrow"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 919,
			"versionNonce": 9484434,
			"isDeleted": false,
			"id": "0iRMsXPS",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -507.9217881476212,
			"y": -167.57070387305404,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 281.25,
			"height": 76.8,
			"seed": 1881360946,
			"groupIds": [
				"UnpX2Hf7YZ6sYDiP9dYmv"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229949,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Affixes[] - Passive Perks\n\nA non-modifiable array of pre-\nexisting pooled affixes",
			"rawText": "Affixes[] - Passive Perks\n\nA non-modifiable array of pre-existing pooled affixes",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "S6A_0VLoF6xu1u8uWQe30",
			"originalText": "Affixes[] - Passive Perks\n\nA non-modifiable array of pre-existing pooled affixes",
			"lineHeight": 1.2,
			"baseline": 73
		},
		{
			"type": "arrow",
			"version": 863,
			"versionNonce": 641974802,
			"isDeleted": false,
			"id": "LAEWWqvJ66AnDONQ_5AV3",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -53.759334976306675,
			"y": -116.03211043825263,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 145.28746115402237,
			"height": 2.7470794352870485,
			"seed": 1944746482,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "T-NPtPmLWelA4VysjhQRu",
				"gap": 11.749147749929875,
				"focus": -1.4108363522825564
			},
			"endBinding": {
				"elementId": "S6A_0VLoF6xu1u8uWQe30",
				"gap": 7.874992017292129,
				"focus": 0.34169500330812336
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-145.28746115402237,
					2.7470794352870485
				]
			]
		},
		{
			"type": "arrow",
			"version": 4752,
			"versionNonce": 236130130,
			"isDeleted": false,
			"id": "SxEtW94FXtq3_9EmiPG5D",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -294.06244670194565,
			"y": -187.64110690300265,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 252.24301736172325,
			"height": 1097.7967500809552,
			"seed": 1129500402,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229948,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "S6A_0VLoF6xu1u8uWQe30",
				"gap": 5.9704030299486135,
				"focus": 0.43219730721432925
			},
			"endBinding": {
				"elementId": "0jYJF70ZzeUf9dHfXcLWT",
				"focus": 0.2971905225171288,
				"gap": 1
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-8.187337080585849,
					-1097.7967500809552
				],
				[
					244.0556802811374,
					-1097.4806695119237
				]
			]
		},
		{
			"type": "arrow",
			"version": 625,
			"versionNonce": 1883238546,
			"isDeleted": false,
			"id": "aTy7GjmLCACXJumdVaySq",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 107.52890778977053,
			"y": -56.2745218682615,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 236.5336147539099,
			"height": 0.47774000539251205,
			"seed": 546517490,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Xp01Hkxrkl5JxBS5GyzT9",
				"gap": 7.169649715360606,
				"focus": 0.2729369384966316
			},
			"endBinding": {
				"elementId": "Qe0v5ZCxLAAnIeR_sW6cj",
				"gap": 13.054796592751472,
				"focus": 0.03370428636550465
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					236.5336147539099,
					-0.47774000539251205
				]
			]
		},
		{
			"type": "rectangle",
			"version": 1638,
			"versionNonce": 1808921033,
			"isDeleted": false,
			"id": "Qe0v5ZCxLAAnIeR_sW6cj",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 357.1173191364319,
			"y": -107.8077614987721,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 306,
			"height": 105,
			"seed": 880422386,
			"groupIds": [
				"301f6y1WGwaUbuL8m1aGP"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "aLVZWnV2"
				},
				{
					"id": "LAEWWqvJ66AnDONQ_5AV3",
					"type": "arrow"
				},
				{
					"id": "SxEtW94FXtq3_9EmiPG5D",
					"type": "arrow"
				},
				{
					"id": "aTy7GjmLCACXJumdVaySq",
					"type": "arrow"
				},
				{
					"id": "kuBs8_pl0sohMhCo_A3vn",
					"type": "arrow"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 856,
			"versionNonce": 2071010642,
			"isDeleted": false,
			"id": "aLVZWnV2",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 362.1173191364319,
			"y": -93.7077614987721,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 281.25,
			"height": 76.8,
			"seed": 167600686,
			"groupIds": [
				"301f6y1WGwaUbuL8m1aGP"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229950,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Talent - Per/item unique perks\n\nA single talent from pre-\nexisting pooled abilities",
			"rawText": "Talent - Per/item unique perks\n\nA single talent from pre-existing pooled abilities",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Qe0v5ZCxLAAnIeR_sW6cj",
			"originalText": "Talent - Per/item unique perks\n\nA single talent from pre-existing pooled abilities",
			"lineHeight": 1.2,
			"baseline": 73
		},
		{
			"type": "arrow",
			"version": 624,
			"versionNonce": 300461458,
			"isDeleted": false,
			"id": "kuBs8_pl0sohMhCo_A3vn",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 669.194046385242,
			"y": -27.79305041789661,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 206.3245832294757,
			"height": 1.0316986939894477,
			"seed": 1727493362,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229951,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Qe0v5ZCxLAAnIeR_sW6cj",
				"gap": 6.07672724881013,
				"focus": 0.5016284770806682
			},
			"endBinding": {
				"elementId": "OEWtRNTro75vk-tDw0XdZ",
				"gap": 15.60099921932607,
				"focus": 2.0410084373576565
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					206.3245832294757,
					1.0316986939894477
				]
			]
		},
		{
			"type": "rectangle",
			"version": 319,
			"versionNonce": 1521396327,
			"isDeleted": false,
			"id": "NypBeFr9QhT1KiruXtVbE",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 873.6124554597056,
			"y": -152.77743218490832,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 207.08166689924354,
			"height": 197.48601127473464,
			"seed": 90758386,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1674956208272,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 299,
			"versionNonce": 813865102,
			"isDeleted": false,
			"id": "IucmXme7",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 875.3599800748891,
			"y": -181.12644064433493,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 618.974609375,
			"height": 24,
			"seed": 1738364270,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230034,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Talents - Powerful affixes, with custom per-ability game changing logic",
			"rawText": "Talents - Powerful affixes, with custom per-ability game changing logic",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Talents - Powerful affixes, with custom per-ability game changing logic",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 298,
			"versionNonce": 73057671,
			"isDeleted": false,
			"id": "oNmxNAJ871yjgcS0wZ9r3",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 876.750496509834,
			"y": -150.15614526213312,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 203,
			"height": 34,
			"seed": 1872110254,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "FYPk1jja"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 252,
			"versionNonce": 96838418,
			"isDeleted": false,
			"id": "FYPk1jja",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 881.750496509834,
			"y": -142.75614526213312,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 79.9765625,
			"height": 19.2,
			"seed": 791777326,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229950,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "OnTrigger()",
			"rawText": "OnTrigger()",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "oNmxNAJ871yjgcS0wZ9r3",
			"originalText": "OnTrigger()",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "rectangle",
			"version": 326,
			"versionNonce": 1410759847,
			"isDeleted": false,
			"id": "awd0taEXWAZScYjMeP1gJ",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 876.4980211250174,
			"y": -114.39690287404312,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 203,
			"height": 34,
			"seed": 476718578,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "NdR8PbvG"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 289,
			"versionNonce": 1728278738,
			"isDeleted": false,
			"id": "NdR8PbvG",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 881.4980211250174,
			"y": -106.99690287404312,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 58.859375,
			"height": 19.2,
			"seed": 2144638898,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229951,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Trigger()",
			"rawText": "Trigger()",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "awd0taEXWAZScYjMeP1gJ",
			"originalText": "Trigger()",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "rectangle",
			"version": 385,
			"versionNonce": 495865799,
			"isDeleted": false,
			"id": "pnXySF_Cjv6ii3JiZDOyw",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 875.4639323707149,
			"y": -78.73985012361794,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 203,
			"height": 67,
			"seed": 481395246,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "rv5ZNx2H"
				},
				{
					"id": "n3VlnYy717WJ3oV6ReGnv",
					"type": "arrow"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 396,
			"versionNonce": 498764306,
			"isDeleted": false,
			"id": "rv5ZNx2H",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 880.4639323707149,
			"y": -64.43985012361794,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 143.2421875,
			"height": 38.4,
			"seed": 1138560110,
			"groupIds": [
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229951,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Modifiers[]\n{\"name\": {Min, Max}}",
			"rawText": "Modifiers[]\n{\"name\": {Min, Max}}",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pnXySF_Cjv6ii3JiZDOyw",
			"originalText": "Modifiers[]\n{\"name\": {Min, Max}}",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "rectangle",
			"version": 780,
			"versionNonce": 182370023,
			"isDeleted": false,
			"id": "OEWtRNTro75vk-tDw0XdZ",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 875.8006804972697,
			"y": -11.16290231567865,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 203,
			"height": 27,
			"seed": 1715181998,
			"groupIds": [
				"2W80_pCkHub4auVKcDOkS",
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "kCvONpJE"
				},
				{
					"id": "kuBs8_pl0sohMhCo_A3vn",
					"type": "arrow"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 871,
			"versionNonce": 1063332690,
			"isDeleted": false,
			"id": "kCvONpJE",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 880.8006804972697,
			"y": -6.150702144769829,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 79.66172790527344,
			"height": 16.975599658182357,
			"seed": 1613144114,
			"groupIds": [
				"2W80_pCkHub4auVKcDOkS",
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229951,
			"link": null,
			"locked": false,
			"fontSize": 14.146333048485298,
			"fontFamily": 3,
			"text": "MinSellValue",
			"rawText": "MinSellValue",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "OEWtRNTro75vk-tDw0XdZ",
			"originalText": "MinSellValue",
			"lineHeight": 1.2,
			"baseline": 13
		},
		{
			"type": "rectangle",
			"version": 818,
			"versionNonce": 1318341127,
			"isDeleted": false,
			"id": "VUaKpkgoY-r9m4GBx6cF1",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 875.8006804972697,
			"y": 16.541794215216726,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 203,
			"height": 27,
			"seed": 322450414,
			"groupIds": [
				"2W80_pCkHub4auVKcDOkS",
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "lLoyPbSy"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 919,
			"versionNonce": 746844434,
			"isDeleted": false,
			"id": "lLoyPbSy",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 880.8006804972697,
			"y": 21.553994386125545,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 81.91943359375,
			"height": 16.975599658182357,
			"seed": 42453490,
			"groupIds": [
				"2W80_pCkHub4auVKcDOkS",
				"q-zAjisicm9rzhekcyOo3"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229951,
			"link": null,
			"locked": false,
			"fontSize": 14.146333048485298,
			"fontFamily": 3,
			"text": "MaxSellValue",
			"rawText": "MaxSellValue",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VUaKpkgoY-r9m4GBx6cF1",
			"originalText": "MaxSellValue",
			"lineHeight": 1.2,
			"baseline": 13
		},
		{
			"type": "arrow",
			"version": 487,
			"versionNonce": 1287935122,
			"isDeleted": false,
			"id": "n3VlnYy717WJ3oV6ReGnv",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 1079.463932370715,
			"y": -43.21474709124897,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 133.34199965155585,
			"height": 2.9921299926472145,
			"seed": 1942635886,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229952,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "pnXySF_Cjv6ii3JiZDOyw",
				"gap": 1,
				"focus": -0.007674662804656255
			},
			"endBinding": {
				"elementId": "Loep0N9zO-Ry6JfDhoxxu",
				"gap": 1,
				"focus": -0.052078933075853
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					133.34199965155585,
					2.9921299926472145
				]
			]
		},
		{
			"type": "rectangle",
			"version": 495,
			"versionNonce": 144556558,
			"isDeleted": false,
			"id": "Loep0N9zO-Ry6JfDhoxxu",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 1213.8059320222708,
			"y": -102.12061784209254,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 410,
			"height": 126,
			"seed": 1995242802,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "4A57e8TP"
				},
				{
					"id": "n3VlnYy717WJ3oV6ReGnv",
					"type": "arrow"
				}
			],
			"updated": 1710009083425,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 364,
			"versionNonce": 238023250,
			"isDeleted": false,
			"id": "4A57e8TP",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 1218.8059320222708,
			"y": -96.72061784209254,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 393.75,
			"height": 115.19999999999999,
			"seed": 42741810,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229953,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Exposed modifier variables used by the\nability.\n\nI.e \"Summon lightning and chain upto {num}\nenemies\". Ability should expose the {num}\nmodifier.",
			"rawText": "Exposed modifier variables used by the ability.\n\nI.e \"Summon lightning and chain upto {num} enemies\". Ability should expose the {num} modifier.",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Loep0N9zO-Ry6JfDhoxxu",
			"originalText": "Exposed modifier variables used by the ability.\n\nI.e \"Summon lightning and chain upto {num} enemies\". Ability should expose the {num} modifier.",
			"lineHeight": 1.2,
			"baseline": 111
		},
		{
			"type": "arrow",
			"version": 447,
			"versionNonce": 1789995282,
			"isDeleted": false,
			"id": "tOmC04FxgSkXdrw7AKZSh",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 113.54765276374894,
			"y": 74.98177503037795,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 241.7002652945664,
			"height": 3.665447663978867,
			"seed": 264337586,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Et5wsH2sSlp3LlHaY5beC",
				"gap": 9.232431237275364,
				"focus": 0.21794024101469509
			},
			"endBinding": {
				"elementId": "W-BQH0ghmo-CJi7wGtA01",
				"gap": 3.884114037507146,
				"focus": -0.06294616683808671
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					241.7002652945664,
					-3.665447663978867
				]
			]
		},
		{
			"type": "rectangle",
			"version": 270,
			"versionNonce": 840995687,
			"isDeleted": false,
			"id": "W-BQH0ghmo-CJi7wGtA01",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 359.1320320958225,
			"y": 36.926880527787944,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 303,
			"height": 60,
			"seed": 1106801070,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "GtFPxp4C"
				},
				{
					"id": "tOmC04FxgSkXdrw7AKZSh",
					"type": "arrow"
				}
			],
			"updated": 1674956208272,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 298,
			"versionNonce": 1964276626,
			"isDeleted": false,
			"id": "GtFPxp4C",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 364.1320320958225,
			"y": 47.72688052778794,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 290.625,
			"height": 38.4,
			"seed": 295308270,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Sum of the calculated SellValue\nof each affix and ability.",
			"rawText": "Sum of the calculated SellValue of each affix and ability.",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "W-BQH0ghmo-CJi7wGtA01",
			"originalText": "Sum of the calculated SellValue of each affix and ability.",
			"lineHeight": 1.2,
			"baseline": 34
		},
		{
			"type": "rectangle",
			"version": 1351,
			"versionNonce": 2001813840,
			"isDeleted": false,
			"id": "WNW_5OUJhDoLqSBJpzPNR",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -61.187587798921356,
			"y": -340.83912943282405,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 168.17772756629589,
			"height": 394.19258614990406,
			"seed": 868105902,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1675910729613,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 382,
			"versionNonce": 1381645232,
			"isDeleted": false,
			"id": "QFXR3s3WUuQ9NMgWB4HQA",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -53.432366703068,
			"y": -333.58979965984486,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 155,
			"height": 38,
			"seed": 441059570,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "JDX13R2U"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 371,
			"versionNonce": 362037010,
			"isDeleted": false,
			"id": "JDX13R2U",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -2.3434995155679985,
			"y": -326.58979965984486,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 52.822265625,
			"height": 24,
			"seed": 499129010,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Name",
			"rawText": "Name",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "QFXR3s3WUuQ9NMgWB4HQA",
			"originalText": "Name",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 554,
			"versionNonce": 485967280,
			"isDeleted": false,
			"id": "LTe7rFrmHKc_0pWIhdk1G",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -56.11980386928485,
			"y": -292.3824297778531,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 156,
			"height": 38,
			"seed": 1241641838,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "bBLhvTvM"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 547,
			"versionNonce": 1821975186,
			"isDeleted": false,
			"id": "bBLhvTvM",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1.2454305057151487,
			"y": -285.3824297778531,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 41.26953125,
			"height": 24,
			"seed": 1754092974,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Type",
			"rawText": "Type",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "LTe7rFrmHKc_0pWIhdk1G",
			"originalText": "Type",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 569,
			"versionNonce": 1667436464,
			"isDeleted": false,
			"id": "5ZytzxioWaW6jkCMqOu8X",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -57.01561625802378,
			"y": -250.2792475071223,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 157,
			"height": 38,
			"seed": 529703150,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "AKdGT7Ma"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 566,
			"versionNonce": 861611538,
			"isDeleted": false,
			"id": "AKdGT7Ma",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 0.3808681169762167,
			"y": -243.2792475071223,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 42.20703125,
			"height": 24,
			"seed": 1923896110,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Desc",
			"rawText": "Desc",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5ZytzxioWaW6jkCMqOu8X",
			"originalText": "Desc",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 897,
			"versionNonce": 1036360112,
			"isDeleted": false,
			"id": "fICKjmR5d7VfEbBI4U0yI",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -54.744929536850975,
			"y": -37.971711375990594,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 155,
			"height": 38,
			"seed": 1670885362,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "LmysuAKJ"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 910,
			"versionNonce": 890390930,
			"isDeleted": false,
			"id": "LmysuAKJ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1.3562576618509752,
			"y": -30.971711375990594,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 48.22265625,
			"height": 24,
			"seed": 1556144562,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Mesh",
			"rawText": "Mesh",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "fICKjmR5d7VfEbBI4U0yI",
			"originalText": "Mesh",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 1078,
			"versionNonce": 2135352240,
			"isDeleted": false,
			"id": "8DYS0daGVcwI0T9vusT89",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -52.59786047244927,
			"y": -124.86551308366893,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 154,
			"height": 39,
			"seed": 1462335598,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "SqDo5SPt"
				},
				{
					"id": "LAEWWqvJ66AnDONQ_5AV3",
					"type": "arrow"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 1108,
			"versionNonce": 1324780818,
			"isDeleted": false,
			"id": "SqDo5SPt",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -13.32735265994927,
			"y": -117.36551308366893,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 75.458984375,
			"height": 24,
			"seed": 1350318766,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "affixPool",
			"rawText": "affixPool",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8DYS0daGVcwI0T9vusT89",
			"originalText": "affixPool",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 1109,
			"versionNonce": 1443818928,
			"isDeleted": false,
			"id": "Xp01Hkxrkl5JxBS5GyzT9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -51.64074192559008,
			"y": -80.97070603546024,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 152,
			"height": 39,
			"seed": 619429038,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "rPEp3sMa"
				},
				{
					"id": "aTy7GjmLCACXJumdVaySq",
					"type": "arrow"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 1158,
			"versionNonce": 438727698,
			"isDeleted": false,
			"id": "rPEp3sMa",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -20.186640363090078,
			"y": -73.47070603546024,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 89.091796875,
			"height": 24,
			"seed": 1844180718,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "talentPool",
			"rawText": "talentPool",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Xp01Hkxrkl5JxBS5GyzT9",
			"originalText": "talentPool",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 910,
			"versionNonce": 51593648,
			"isDeleted": false,
			"id": "MA8b90zsD3M4wMuIkOslG",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -56.11980386928491,
			"y": -213.55093956882524,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 156,
			"height": 43,
			"seed": 1248846638,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "ipcX61Yr"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 919,
			"versionNonce": 1608652690,
			"isDeleted": false,
			"id": "ipcX61Yr",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -3.315116369284908,
			"y": -204.05093956882524,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 50.390625,
			"height": 24,
			"seed": 1294421358,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229954,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Rarity",
			"rawText": "Rarity",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "MA8b90zsD3M4wMuIkOslG",
			"originalText": "Rarity",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 982,
			"versionNonce": 480218032,
			"isDeleted": false,
			"id": "SnlEfc1rW0HYypc1sRP4i",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -55.849117148111986,
			"y": 3.5010339231499756,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 156,
			"height": 38,
			"seed": 958199278,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "EXMJ0g0z"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 1000,
			"versionNonce": 1722473234,
			"isDeleted": false,
			"id": "EXMJ0g0z",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 3.3520547268880136,
			"y": 10.501033923149976,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 37.59765625,
			"height": 24,
			"seed": 1914964014,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Icon",
			"rawText": "Icon",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SnlEfc1rW0HYypc1sRP4i",
			"originalText": "Icon",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 455,
			"versionNonce": 303207856,
			"isDeleted": false,
			"id": "T-NPtPmLWelA4VysjhQRu",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 90,
			"angle": 0,
			"x": -53.776587956443166,
			"y": -167.7812581881825,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 155,
			"height": 40,
			"seed": 994453746,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "SlLiOgsX"
				},
				{
					"id": "wve-6F55No8V8q-soTOnS",
					"type": "arrow"
				},
				{
					"id": "LAEWWqvJ66AnDONQ_5AV3",
					"type": "arrow"
				}
			],
			"updated": 1675910729613,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 451,
			"versionNonce": 58975634,
			"isDeleted": false,
			"id": "SlLiOgsX",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 90,
			"angle": 0,
			"x": -23.768775456443166,
			"y": -157.3812581881825,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 94.984375,
			"height": 19.2,
			"seed": 775499758,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "BaseAttribute",
			"rawText": "BaseAttribute",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "T-NPtPmLWelA4VysjhQRu",
			"originalText": "BaseAttribute",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "rectangle",
			"version": 333,
			"versionNonce": 342111152,
			"isDeleted": false,
			"id": "Et5wsH2sSlp3LlHaY5beC",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -59.68477847352642,
			"y": 57.216245051054045,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 164,
			"height": 31,
			"seed": 1286314866,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "RZEzrLab"
				},
				{
					"id": "rlgL95R1qu05BZmiY8KcH",
					"type": "arrow"
				},
				{
					"id": "tOmC04FxgSkXdrw7AKZSh",
					"type": "arrow"
				}
			],
			"updated": 1675910729614,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 158,
			"versionNonce": 1526959250,
			"isDeleted": false,
			"id": "RZEzrLab",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -9.106653473526421,
			"y": 63.116245051054044,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 62.84375,
			"height": 19.2,
			"seed": 1665883442,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229955,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "SellValue",
			"rawText": "SellValue",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Et5wsH2sSlp3LlHaY5beC",
			"originalText": "SellValue",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "rectangle",
			"version": 367,
			"versionNonce": 894371760,
			"isDeleted": false,
			"id": "zjNvbYxemY0jgRfCkfb19",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -59.68477847352642,
			"y": 95.15414338188856,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 164,
			"height": 31,
			"seed": 989627566,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "XuxqFUIu"
				},
				{
					"id": "tOmC04FxgSkXdrw7AKZSh",
					"type": "arrow"
				},
				{
					"id": "ghbM3EbETM8Br-8TSkcj3",
					"type": "arrow"
				},
				{
					"id": "FvX9jnx5go6mfnCoD3q8W",
					"type": "arrow"
				},
				{
					"id": "rlgL95R1qu05BZmiY8KcH",
					"type": "arrow"
				}
			],
			"updated": 1675910729614,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 218,
			"versionNonce": 1579178642,
			"isDeleted": false,
			"id": "XuxqFUIu",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -18.37618472352642,
			"y": 101.05414338188857,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 81.3828125,
			"height": 19.2,
			"seed": 1908982194,
			"groupIds": [
				"MueaIDPZEpEPlMqHNJjtW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229956,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "PowerValue",
			"rawText": "PowerValue",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zjNvbYxemY0jgRfCkfb19",
			"originalText": "PowerValue",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "rectangle",
			"version": 981,
			"versionNonce": 1771630791,
			"isDeleted": false,
			"id": "8YCs4qFdxHSFzOHyHdo9H",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 1093.1530827219815,
			"y": 47.17352137562773,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 583,
			"height": 219,
			"seed": 1370569262,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"type": "text",
					"id": "c8vjLY6K"
				},
				{
					"id": "tOmC04FxgSkXdrw7AKZSh",
					"type": "arrow"
				},
				{
					"id": "ghbM3EbETM8Br-8TSkcj3",
					"type": "arrow"
				}
			],
			"updated": 1674956555364,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 1359,
			"versionNonce": 1478675410,
			"isDeleted": false,
			"id": "c8vjLY6K",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 1098.1530827219815,
			"y": 70.27352137562774,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 571.875,
			"height": 172.79999999999998,
			"seed": 356984690,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229957,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "A power is the sum of all the modifiers of the baseAttribute,\nAffixes, and Talent.\n\n\nExample:\nAffix.MinMod = 3\nAffix.MaxMod = 10\nAffix.CurrMod = 5\nAffix.Pot = MapRangeClamped(CurrMod, MinMod, MaxMod, 0, 1)",
			"rawText": "A power is the sum of all the modifiers of the baseAttribute, Affixes, and Talent.\n\n\nExample:\nAffix.MinMod = 3\nAffix.MaxMod = 10\nAffix.CurrMod = 5\nAffix.Pot = MapRangeClamped(CurrMod, MinMod, MaxMod, 0, 1)",
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8YCs4qFdxHSFzOHyHdo9H",
			"originalText": "A power is the sum of all the modifiers of the baseAttribute, Affixes, and Talent.\n\n\nExample:\nAffix.MinMod = 3\nAffix.MaxMod = 10\nAffix.CurrMod = 5\nAffix.Pot = MapRangeClamped(CurrMod, MinMod, MaxMod, 0, 1)",
			"lineHeight": 1.2,
			"baseline": 169
		},
		{
			"type": "arrow",
			"version": 1672,
			"versionNonce": 1718902290,
			"isDeleted": false,
			"id": "ghbM3EbETM8Br-8TSkcj3",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": 107.51800622313613,
			"y": 108.35695399841381,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 983.0916395266051,
			"height": 81.92720356335897,
			"seed": 2116520498,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229956,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "zjNvbYxemY0jgRfCkfb19",
				"gap": 3.2027846966625475,
				"focus": -0.4207867616023121
			},
			"endBinding": {
				"elementId": "8YCs4qFdxHSFzOHyHdo9H",
				"gap": 2.5434369722402153,
				"focus": -0.43436748574706685
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					983.0916395266051,
					81.92720356335897
				]
			]
		},
		{
			"type": "arrow",
			"version": 354,
			"versionNonce": 1762227986,
			"isDeleted": false,
			"id": "rlgL95R1qu05BZmiY8KcH",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 50,
			"angle": 0,
			"x": -111.13476809450043,
			"y": 85.42884046572884,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 88.13916647314028,
			"height": 8.4860280785784,
			"seed": 161584686,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229956,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "zjNvbYxemY0jgRfCkfb19",
				"gap": 14.969482883279852,
				"focus": 1.6274388978167562
			},
			"endBinding": {
				"elementId": "19e6fX5B",
				"gap": 5.469985506725607,
				"focus": 0.35483328835400013
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-88.13916647314028,
					8.4860280785784
				]
			]
		},
		{
			"type": "text",
			"version": 212,
			"versionNonce": 16482130,
			"isDeleted": false,
			"id": "19e6fX5B",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 50,
			"angle": 0,
			"x": -323.2282950743663,
			"y": 85.11504007789983,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 118.484375,
			"height": 19.2,
			"seed": 1898333870,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "rlgL95R1qu05BZmiY8KcH",
					"type": "arrow"
				},
				{
					"id": "FvX9jnx5go6mfnCoD3q8W",
					"type": "arrow"
				}
			],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "CalculatedValues",
			"rawText": "CalculatedValues",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "CalculatedValues",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "arrow",
			"version": 312,
			"versionNonce": 771208082,
			"isDeleted": false,
			"id": "FvX9jnx5go6mfnCoD3q8W",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 50,
			"angle": 0,
			"x": -65.61334311731362,
			"y": 116.01865096269967,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 134.6385288597442,
			"height": 14.502496587284043,
			"seed": 553099122,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586229956,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "zjNvbYxemY0jgRfCkfb19",
				"gap": 5.928564643787183,
				"focus": -0.6238328172421969
			},
			"endBinding": {
				"elementId": "19e6fX5B",
				"gap": 4.492048097308498,
				"focus": -0.004003138288423077
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-134.6385288597442,
					-14.502496587284043
				]
			]
		},
		{
			"type": "text",
			"version": 2433,
			"versionNonce": 1039947470,
			"isDeleted": false,
			"id": "MnazFmtJ",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1279.4060213078862,
			"y": -858.1772206165647,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1018.53125,
			"height": 518.4,
			"seed": 177713454,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Player ATTRIBUTE Sets\nDefence:\n - Strength (0): Primary attribute. Each point increases Life by 2.\n - Life (100): Base HP of the character (equipment stats)\n - Life Regen(5): Regen this much hp per second\n - Life on Kill(0): After killing an enemy, heal by this much.\n - Thorns(0): Damage to deal enemy when they hit the player\n\nOffense:\n - Ferocity (0): Primary attribute. Each point increases damage by 2.\n - Damage(sum of damage of all equipped items * (ferocity * 0.2))\n - Ranged Damage %(0): Additional damage on ranged items\n - Melee Damage %(0): Additional damage on melee items\n - Attack Speed(maximum attack speed from equipped items)\n - Attack Range(maximum attack range from equipped items)\n - Critical Hit Chance(0)\n - Critical Damage%(0)\n - Bleed Damage %(0)\n - Bleed Duration (10)\n - Bleed on hit chance(0) - Bleeds the enemy for the damage dealt (+*{bleedDamage}) every 1 second for {Bleed Duration} seconds or until dead.\n \nMovement:\n - Movement Speed (600, cap: +25%)\n - Movement Speed % on Kill(0)\n\n\n ",
			"rawText": "Player ATTRIBUTE Sets\nDefence:\n - Strength (0): Primary attribute. Each point increases Life by 2.\n - Life (100): Base HP of the character (equipment stats)\n - Life Regen(5): Regen this much hp per second\n - Life on Kill(0): After killing an enemy, heal by this much.\n - Thorns(0): Damage to deal enemy when they hit the player\n\nOffense:\n - Ferocity (0): Primary attribute. Each point increases damage by 2.\n - Damage(sum of damage of all equipped items * (ferocity * 0.2))\n - Ranged Damage %(0): Additional damage on ranged items\n - Melee Damage %(0): Additional damage on melee items\n - Attack Speed(maximum attack speed from equipped items)\n - Attack Range(maximum attack range from equipped items)\n - Critical Hit Chance(0)\n - Critical Damage%(0)\n - Bleed Damage %(0)\n - Bleed Duration (10)\n - Bleed on hit chance(0) - Bleeds the enemy for the damage dealt (+*{bleedDamage}) every 1 second for {Bleed Duration} seconds or until dead.\n \nMovement:\n - Movement Speed (600, cap: +25%)\n - Movement Speed % on Kill(0)\n\n\n ",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Player ATTRIBUTE Sets\nDefence:\n - Strength (0): Primary attribute. Each point increases Life by 2.\n - Life (100): Base HP of the character (equipment stats)\n - Life Regen(5): Regen this much hp per second\n - Life on Kill(0): After killing an enemy, heal by this much.\n - Thorns(0): Damage to deal enemy when they hit the player\n\nOffense:\n - Ferocity (0): Primary attribute. Each point increases damage by 2.\n - Damage(sum of damage of all equipped items * (ferocity * 0.2))\n - Ranged Damage %(0): Additional damage on ranged items\n - Melee Damage %(0): Additional damage on melee items\n - Attack Speed(maximum attack speed from equipped items)\n - Attack Range(maximum attack range from equipped items)\n - Critical Hit Chance(0)\n - Critical Damage%(0)\n - Bleed Damage %(0)\n - Bleed Duration (10)\n - Bleed on hit chance(0) - Bleeds the enemy for the damage dealt (+*{bleedDamage}) every 1 second for {Bleed Duration} seconds or until dead.\n \nMovement:\n - Movement Speed (600, cap: +25%)\n - Movement Speed % on Kill(0)\n\n\n ",
			"lineHeight": 1.2,
			"baseline": 515
		},
		{
			"type": "text",
			"version": 1618,
			"versionNonce": 1874052370,
			"isDeleted": false,
			"id": "ZdZtyWFm",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 40.22746012875572,
			"y": -1560.924931949682,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 124.2890625,
			"height": 19.2,
			"seed": 1405252128,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "IXV7HKvuDQbMOybhWTZAi",
					"type": "arrow"
				}
			],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "7 DMG Received: ",
			"rawText": "7 DMG Received: ",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "7 DMG Received: ",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 1679,
			"versionNonce": 1780763918,
			"isDeleted": false,
			"id": "GU1OXeTt",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 184.33152479709895,
			"y": -1560.5654358152156,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 38.96875,
			"height": 19.2,
			"seed": 359481312,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "DdgklAUmZkIaQvogmURvU",
					"type": "arrow"
				}
			],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "100%",
			"rawText": "100%",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "100%",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 1841,
			"versionNonce": 1927107282,
			"isDeleted": false,
			"id": "yJV4WvCX",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 219.76546364708827,
			"y": -1560.5654358152156,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 134.5546875,
			"height": 19.2,
			"seed": 854535712,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": " chance to increase",
			"rawText": " chance to increase",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": " chance to increase",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 1879,
			"versionNonce": 846429006,
			"isDeleted": false,
			"id": "fs3Lzm28",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 404.6434323876076,
			"y": -1560.5019527952986,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 57.171875,
			"height": 19.2,
			"seed": 427443168,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Defense",
			"rawText": "Defense",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Defense",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 1933,
			"versionNonce": 2098145426,
			"isDeleted": false,
			"id": "KRco7XWt",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 477.9637403953609,
			"y": -1559.967516710195,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 32.4765625,
			"height": 19.2,
			"seed": 86272544,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "by +",
			"rawText": "by +",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "by +",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 2060,
			"versionNonce": 2101535118,
			"isDeleted": false,
			"id": "HCtLoUKy",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 516.6459025582948,
			"y": -1559.9675167101955,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 17.25,
			"height": 19.2,
			"seed": 491177952,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "4SYGqMk3y1djUuW6JIdNU",
					"type": "arrow"
				}
			],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "20",
			"rawText": "20",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "20",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 2214,
			"versionNonce": 369116754,
			"isDeleted": false,
			"id": "nLSLSJbN",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 536.8489951797958,
			"y": -1560.3013507430296,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 13.09375,
			"height": 19.2,
			"seed": 1431447072,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "%",
			"rawText": "%",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "%",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 2373,
			"versionNonce": 2110488526,
			"isDeleted": false,
			"id": "hXKJMVoQ",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 546.5207573112248,
			"y": -1559.9907641437294,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 28.7109375,
			"height": 19.2,
			"seed": 2095238112,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230035,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": " for ",
			"rawText": " for ",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": " for ",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 2459,
			"versionNonce": 914861074,
			"isDeleted": false,
			"id": "MMZ6eBbo",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 594.498372353828,
			"y": -1559.9675167101955,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 8.625,
			"height": 19.2,
			"seed": 1349018144,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "5",
			"rawText": "5",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "5",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 2548,
			"versionNonce": 405165582,
			"isDeleted": false,
			"id": "ABxr1UWV",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 603.5071479953785,
			"y": -1560.0908739997876,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 6.7890625,
			"height": 19.2,
			"seed": 308170720,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "lav5tWIm7gwG95NXuGh4l",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "s",
			"rawText": "s",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "s",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 970,
			"versionNonce": 614226386,
			"isDeleted": false,
			"id": "npltJ8in",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 16.321197920675644,
			"y": -1561.5418229927104,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 21.1171875,
			"height": 19.2,
			"seed": 89595424,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 16,
			"fontFamily": 3,
			"text": "On",
			"rawText": "On",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "On",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 860,
			"versionNonce": 1162634318,
			"isDeleted": false,
			"id": "VprKhYec",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -12.679323318906114,
			"y": -1591.1758165628466,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 137.919921875,
			"height": 24,
			"seed": 1976128480,
			"groupIds": [
				"GgJmQBu35RRrTFsExJslU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Survival Instinct",
			"rawText": "Survival Instinct",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Survival Instinct",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 727,
			"versionNonce": 199967207,
			"isDeleted": false,
			"id": "3DoEL6JmVCfdc21wryF4z",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 10.47571931693605,
			"y": -618.4972698281574,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 392.3420606527672,
			"height": 90.35756548366754,
			"seed": 621697568,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 605,
			"versionNonce": 1330990994,
			"isDeleted": false,
			"id": "FQZucgbS",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 19.987041999427532,
			"y": -651.0866611990743,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 275.068359375,
			"height": 24,
			"seed": 1026807776,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "3Qcku7e5OGYJRhwxG11It",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "SurvivalInstinct GameplayEffect",
			"rawText": "SurvivalInstinct GameplayEffect",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SurvivalInstinct GameplayEffect",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 626,
			"versionNonce": 1997974158,
			"isDeleted": false,
			"id": "ZzJn7hPA",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 37.82077202909872,
			"y": -572.1182490685212,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 71.46484375,
			"height": 24,
			"seed": 1115559456,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Defense",
			"rawText": "Defense",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Defense",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 618,
			"versionNonce": 719949138,
			"isDeleted": false,
			"id": "AH3Ok8ca",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 36.6318566937874,
			"y": -603.0300477866178,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 77.12890625,
			"height": 24,
			"seed": 1018026976,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Duration",
			"rawText": "Duration",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Duration",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1351,
			"versionNonce": 1773351975,
			"isDeleted": false,
			"id": "IXV7HKvuDQbMOybhWTZAi",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 91.57008509513602,
			"y": -1475.7141011528533,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 1.8986931593710779,
			"height": 58.25685143025942,
			"seed": 311841312,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "BwzSYNbU",
				"focus": -0.05038877130359987,
				"gap": 5.9558993590480895
			},
			"endBinding": {
				"elementId": "ZdZtyWFm",
				"focus": 0.3512077155446339,
				"gap": 7.953979366569456
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-1.8986931593710779,
					-58.25685143025942
				]
			]
		},
		{
			"type": "text",
			"version": 633,
			"versionNonce": 2084448462,
			"isDeleted": false,
			"id": "BwzSYNbU",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -19.404312860535043,
			"y": -1469.7582017938053,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 179.990234375,
			"height": 24,
			"seed": 1179082720,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "IXV7HKvuDQbMOybhWTZAi",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Activation Condition",
			"rawText": "Activation Condition",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Activation Condition",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1343,
			"versionNonce": 1571297095,
			"isDeleted": false,
			"id": "DdgklAUmZkIaQvogmURvU",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 252.38144666638198,
			"y": -1455.3023024347567,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 52.095829636279404,
			"height": 79.8575654836676,
			"seed": 742854176,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "ppkD4OZ9",
				"focus": -0.5664874160978262,
				"gap": 1
			},
			"endBinding": {
				"elementId": "GU1OXeTt",
				"focus": 0.5417686703085063,
				"gap": 6.405567896791126
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-52.095829636279404,
					-79.8575654836676
				]
			]
		},
		{
			"type": "text",
			"version": 702,
			"versionNonce": 212865810,
			"isDeleted": false,
			"id": "ppkD4OZ9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 221.94550020768236,
			"y": -1454.3023024347567,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 158.18359375,
			"height": 24,
			"seed": 1779459040,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "DdgklAUmZkIaQvogmURvU",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Activation Chance",
			"rawText": "Activation Chance",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Activation Chance",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 959,
			"versionNonce": 1129551463,
			"isDeleted": false,
			"id": "4SYGqMk3y1djUuW6JIdNU",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 519.1743340355362,
			"y": -1472.1473551469194,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 0,
			"height": 58.25685143025936,
			"seed": 1216367136,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "HCtLoUKy",
				"focus": 0.7471568522758616,
				"gap": 10.563310133016785
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					0,
					-58.25685143025936
				]
			]
		},
		{
			"type": "text",
			"version": 520,
			"versionNonce": 1683742478,
			"isDeleted": false,
			"id": "pwkdqLxp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 473.9955512937024,
			"y": -1478.080609140985,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 95.673828125,
			"height": 24,
			"seed": 907601888,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "magnitude",
			"rawText": "magnitude",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "magnitude",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1514,
			"versionNonce": 1635922311,
			"isDeleted": false,
			"id": "lav5tWIm7gwG95NXuGh4l",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 598.6290884858684,
			"y": -1440.046641093511,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 2.1083161817990685,
			"height": 95.02512330973795,
			"seed": 36832800,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "LA9rW54f",
				"focus": 0.10760695603147838,
				"gap": 11.900476035605607
			},
			"endBinding": {
				"elementId": "ABxr1UWV",
				"focus": 2.3663840950133928,
				"gap": 6.986375691309263
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-2.1083161817990685,
					-95.02512330973795
				]
			]
		},
		{
			"type": "text",
			"version": 556,
			"versionNonce": 119529682,
			"isDeleted": false,
			"id": "LA9rW54f",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 546.5193867476987,
			"y": -1428.1461650579054,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 77.12890625,
			"height": 24,
			"seed": 1987111904,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "lav5tWIm7gwG95NXuGh4l",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Duration",
			"rawText": "Duration",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Duration",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "line",
			"version": 558,
			"versionNonce": 1903192231,
			"isDeleted": false,
			"id": "byRG2iSqhuBxobFZvVNUA",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 621.4210528723179,
			"y": -1549.4268519421612,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 24.9672220415398,
			"height": 0,
			"seed": 374096416,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					24.9672220415398,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 540,
			"versionNonce": 1676201294,
			"isDeleted": false,
			"id": "6aEB2vb6",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 649.9550209197919,
			"y": -1562.4935979480956,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 182.3046875,
			"height": 24,
			"seed": 1965584352,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ybSRElVt24UkLecTj5Q6w",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "30 second cooldown",
			"rawText": "30 second cooldown",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "30 second cooldown",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1356,
			"versionNonce": 1355463623,
			"isDeleted": false,
			"id": "ybSRElVt24UkLecTj5Q6w",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 751.0128244212622,
			"y": -1377.034128322006,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 4.7556613412455135,
			"height": 149.8033322492384,
			"seed": 599719456,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "9GQJnuHH",
				"focus": -0.1335315965632306,
				"gap": 9.522645364982509
			},
			"endBinding": {
				"elementId": "6aEB2vb6",
				"focus": 0.09822102635922716,
				"gap": 11.656137376851348
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-4.7556613412455135,
					-149.8033322492384
				]
			]
		},
		{
			"type": "text",
			"version": 543,
			"versionNonce": 1171256978,
			"isDeleted": false,
			"id": "9GQJnuHH",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 710.589703020674,
			"y": -1367.5114829570234,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 89.931640625,
			"height": 24,
			"seed": 978285536,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ybSRElVt24UkLecTj5Q6w",
					"type": "arrow"
				}
			],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Cooldown",
			"rawText": "Cooldown",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Cooldown",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 1082,
			"versionNonce": 943584142,
			"isDeleted": false,
			"id": "18sGd5nI",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 437.4083614296338,
			"y": -723.232665982448,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 89.931640625,
			"height": 24,
			"seed": 1803172384,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Cooldown",
			"rawText": "Cooldown",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Cooldown",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 883,
			"versionNonce": 662969097,
			"isDeleted": false,
			"id": "4mQcVCOxrbVYlhXGYBd0i",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -28.804404816853236,
			"y": -991.2072436941089,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 395.1156929628176,
			"height": 188.2444246186309,
			"seed": 1274410976,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "3Qcku7e5OGYJRhwxG11It",
					"type": "arrow"
				},
				{
					"id": "ZmaZZO4Rw4S5Dwm8gYlFT",
					"type": "arrow"
				}
			],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 676,
			"versionNonce": 1769428050,
			"isDeleted": false,
			"id": "J1CthLtq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -37.22276586138574,
			"y": -1031.741211741583,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 281.6015625,
			"height": 24,
			"seed": 275641888,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "SurvivalInstinct GameplayAbility",
			"rawText": "SurvivalInstinct GameplayAbility",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SurvivalInstinct GameplayAbility",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 882,
			"versionNonce": 1480446441,
			"isDeleted": false,
			"id": "HrmZ9-gJehZ8PDmuRVn_3",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 417.08476399344124,
			"y": -742.7389223682007,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 392.3420606527672,
			"height": 60.63468210088217,
			"seed": 1848376288,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "ZmaZZO4Rw4S5Dwm8gYlFT",
					"type": "arrow"
				}
			],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 746,
			"versionNonce": 194269646,
			"isDeleted": false,
			"id": "DoPNGvG4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 418.17772563139874,
			"y": -780.300602077396,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 365,
			"height": 24,
			"seed": 1468674592,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230037,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "SurvivalInstinctCooldown GameplayEffect",
			"rawText": "SurvivalInstinctCooldown GameplayEffect",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SurvivalInstinctCooldown GameplayEffect",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1117,
			"versionNonce": 2052959433,
			"isDeleted": false,
			"id": "3Qcku7e5OGYJRhwxG11It",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 93.9814179524827,
			"y": -785.2039110925884,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 2.831624531467469,
			"height": 125.96773648380841,
			"seed": 1661042656,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "4mQcVCOxrbVYlhXGYBd0i",
				"focus": 0.3618758101652245,
				"gap": 17.758907982889525
			},
			"endBinding": {
				"elementId": "FQZucgbS",
				"focus": -0.6105795958037722,
				"gap": 8.149513409705719
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-2.831624531467469,
					125.96773648380841
				]
			]
		},
		{
			"type": "arrow",
			"version": 1579,
			"versionNonce": 624369735,
			"isDeleted": false,
			"id": "ZmaZZO4Rw4S5Dwm8gYlFT",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 374.17404923048144,
			"y": -896.8106052251055,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 315.33056256605664,
			"height": 141.62913161068647,
			"seed": 1740566048,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "4mQcVCOxrbVYlhXGYBd0i",
				"focus": 0.011491692204388707,
				"gap": 7.862761084517103
			},
			"endBinding": {
				"elementId": "HrmZ9-gJehZ8PDmuRVn_3",
				"focus": 0.38759791668766697,
				"gap": 13.695485390336898
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					315.33056256605664,
					-1.2529341441186546
				],
				[
					315.1774951349041,
					140.37619746656782
				]
			]
		},
		{
			"type": "text",
			"version": 669,
			"versionNonce": 1676474898,
			"isDeleted": false,
			"id": "0yPX9MNh",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -2.3902200061112637,
			"y": -895.4842488790093,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 245.107421875,
			"height": 72,
			"seed": 713458656,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "set SurvivalInstinct.Duration\nset SurvivalInstinct.Defense\nApply SurvivalInstinct Effect",
			"rawText": "set SurvivalInstinct.Duration\nset SurvivalInstinct.Defense\nApply SurvivalInstinct Effect",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "set SurvivalInstinct.Duration\nset SurvivalInstinct.Defense\nApply SurvivalInstinct Effect",
			"lineHeight": 1.2,
			"baseline": 68
		},
		{
			"type": "rectangle",
			"version": 451,
			"versionNonce": 907640679,
			"isDeleted": false,
			"id": "JtiS61bwlR6XhsQaOvq-n",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -64.3629909569128,
			"y": -1614.931446944523,
			"strokeColor": "#364fc7",
			"backgroundColor": "transparent",
			"width": 985.3816458255305,
			"height": 1095.3508162847675,
			"seed": 167520800,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1674956208274,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 250,
			"versionNonce": 1493493774,
			"isDeleted": false,
			"id": "PyPknFiV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": -3.5905546504911,
			"y": -968.335975675644,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 305.625,
			"height": 48,
			"seed": 1120602080,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Owner received 7 dmg and chance\nto activate successful?.",
			"rawText": "Owner received 7 dmg and chance\nto activate successful?.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Owner received 7 dmg and chance\nto activate successful?.",
			"lineHeight": 1.2,
			"baseline": 44
		},
		{
			"type": "text",
			"version": 1192,
			"versionNonce": 1411901394,
			"isDeleted": false,
			"id": "DnXTEnKn",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 103.84160299200525,
			"y": -1248.9039763119122,
			"strokeColor": "#ff0000",
			"backgroundColor": "transparent",
			"width": 139.609375,
			"height": 19.2,
			"seed": 1764877856,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ut2DdVN1FySTeSXP2tKLq",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "ActivationCondition",
			"rawText": "ActivationCondition",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ActivationCondition",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 1195,
			"versionNonce": 1351136846,
			"isDeleted": false,
			"id": "rcBddSAR",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 103.84160299200525,
			"y": -1219.9647209279024,
			"strokeColor": "#ff0000",
			"backgroundColor": "transparent",
			"width": 122.1640625,
			"height": 19.2,
			"seed": 1742670816,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ceD1J26dHb0_r9pF0338L",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "ActivationChance",
			"rawText": "ActivationChance",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ActivationChance",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 835,
			"versionNonce": 1648303506,
			"isDeleted": false,
			"id": "25DssUV4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 105.28856576120538,
			"y": -1191.0254655438926,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 77.125,
			"height": 19.2,
			"seed": 1380983328,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "PxzhswgoAgFaCTwic4zbh",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Magnitude",
			"rawText": "Magnitude",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Magnitude",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 838,
			"versionNonce": 989379726,
			"isDeleted": false,
			"id": "qD2diBwb",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 105.28856576120492,
			"y": -1160.6392473906824,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 61.703125,
			"height": 19.200000000000003,
			"seed": 1406308320,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "SqJhmiaLgtOvRYPZlg6--",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Duration",
			"rawText": "Duration",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Duration",
			"lineHeight": 1.2000000000000002,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 831,
			"versionNonce": 459905874,
			"isDeleted": false,
			"id": "AYTqs8AV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 40,
			"angle": 0,
			"x": 106.73552853040596,
			"y": -1130.2530292374722,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 71.9453125,
			"height": 19.200000000000003,
			"seed": 1950801440,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "4MclqUkiEMxbbrfe93Czi",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "Cooldown",
			"rawText": "Cooldown",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Cooldown",
			"lineHeight": 1.2000000000000002,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 876,
			"versionNonce": 1577974478,
			"isDeleted": false,
			"id": "QXwXsQIW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 100.94767745360681,
			"y": -1291.9189338495262,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 118.125,
			"height": 24,
			"seed": 2125829088,
			"groupIds": [
				"F4KMXt3sC4gAYWNsATbBW"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "AffixVariables",
			"rawText": "AffixVariables",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "AffixVariables",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 286,
			"versionNonce": 1308516626,
			"isDeleted": false,
			"id": "3a9IkrEW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -35.42373557291208,
			"y": -1289.8799338229503,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 92.265625,
			"height": 24,
			"seed": 537270816,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "AffixName",
			"rawText": "AffixName",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "AffixName",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 1941,
			"versionNonce": 1650459409,
			"isDeleted": false,
			"id": "ut2DdVN1FySTeSXP2tKLq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 292.90275612388825,
			"y": -1236.4405743860104,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 67.10022684292187,
			"height": 0.9386184908889845,
			"seed": 499337329,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1675705646168,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "DnXTEnKn",
				"focus": 0.4051444077940685,
				"gap": 10.06115313188296
			},
			"endBinding": {
				"elementId": "Syeh6Dvm",
				"focus": 0.1313846660218164,
				"gap": 9.263819252562797
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					67.10022684292187,
					-0.9386184908889845
				]
			]
		},
		{
			"type": "text",
			"version": 795,
			"versionNonce": 1616998670,
			"isDeleted": false,
			"id": "Syeh6Dvm",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": 369.2668022193729,
			"y": -1248.8407645091154,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 423.0859375,
			"height": 19.2,
			"seed": 142464544,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ut2DdVN1FySTeSXP2tKLq",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 16,
			"fontFamily": 3,
			"text": "DamageReceived, DamageDealt, EnemyKilled, Healed, None",
			"rawText": "DamageReceived, DamageDealt, EnemyKilled, Healed, None",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DamageReceived, DamageDealt, EnemyKilled, Healed, None",
			"lineHeight": 1.2,
			"baseline": 16
		},
		{
			"type": "text",
			"version": 559,
			"versionNonce": 1702129362,
			"isDeleted": false,
			"id": "79UVKW3t",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 302.9095977604219,
			"y": -1289.8799338229503,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 69.365234375,
			"height": 24,
			"seed": 663362528,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "GAbility",
			"rawText": "GAbility",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "GAbility",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "rectangle",
			"version": 323,
			"versionNonce": 171083303,
			"isDeleted": false,
			"id": "0jYJF70ZzeUf9dHfXcLWT",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": -49.323509069469,
			"y": -1299.3753775887585,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 476.6666666666665,
			"height": 41.66666666666674,
			"seed": 43913760,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "SxEtW94FXtq3_9EmiPG5D",
					"type": "arrow"
				}
			],
			"updated": 1674956208275,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 252,
			"versionNonce": 762060622,
			"isDeleted": false,
			"id": "lO5fV3tp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": -44.323509069469,
			"y": -1336.042044255425,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 39.443359375,
			"height": 24,
			"seed": 194748384,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Affix",
			"rawText": "Affix",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Affix",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "line",
			"version": 423,
			"versionNonce": 376252743,
			"isDeleted": false,
			"id": "XShGlaA5VxdlQi5UdYx3o",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": -64.32350906947036,
			"y": -1344.3753775887585,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 986.6666666666665,
			"height": 3.3333333333332575,
			"seed": 1163316768,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1674956208275,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					986.6666666666665,
					3.3333333333332575
				]
			]
		},
		{
			"type": "line",
			"version": 358,
			"versionNonce": 826946217,
			"isDeleted": false,
			"id": "BN-67LBwj1T0yBADcf-fp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": -64.32350906947036,
			"y": -1076.042044255425,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 990,
			"height": 0,
			"seed": 2061280224,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1674956208275,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					990,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 241,
			"versionNonce": 1180877970,
			"isDeleted": false,
			"id": "Wx3N7AeV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 60,
			"angle": 0,
			"x": -39.32350906946991,
			"y": -1068.8753775887585,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 95.0390625,
			"height": 24,
			"seed": 697829920,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "AffixAssets",
			"rawText": "AffixAssets",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "AffixAssets",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 936,
			"versionNonce": 1502021006,
			"isDeleted": false,
			"id": "sPXNvMVw",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 0,
			"opacity": 60,
			"angle": 0,
			"x": -1736.1134201461691,
			"y": -390.7560388021411,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1052.55859375,
			"height": 72,
			"seed": 1751536160,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "When player equips an item, tag like player.equipped.gear.boots.shoesOfJoeMama\nWhen the item has an affix, tag like player.equipped.affix.SurvivalInstinct.{dmg, chance, magnitude, duration, cooldown}.\nWhich are then used by the affix ability to provide dynamic values to the affix effects.",
			"rawText": "When player equips an item, tag like player.equipped.gear.boots.shoesOfJoeMama\nWhen the item has an affix, tag like player.equipped.affix.SurvivalInstinct.{dmg, chance, magnitude, duration, cooldown}.\nWhich are then used by the affix ability to provide dynamic values to the affix effects.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "When player equips an item, tag like player.equipped.gear.boots.shoesOfJoeMama\nWhen the item has an affix, tag like player.equipped.affix.SurvivalInstinct.{dmg, chance, magnitude, duration, cooldown}.\nWhich are then used by the affix ability to provide dynamic values to the affix effects.",
			"lineHeight": 1.2,
			"baseline": 68
		},
		{
			"type": "arrow",
			"version": 206,
			"versionNonce": 1372031441,
			"isDeleted": false,
			"id": "ceD1J26dHb0_r9pF0338L",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 265.18695010578926,
			"y": -1210.9345724759037,
			"strokeColor": "#ff0000",
			"backgroundColor": "transparent",
			"width": 87.68656467195814,
			"height": 1.8644632167556665,
			"seed": 951699423,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1675705653272,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "rcBddSAR",
				"focus": 0.12205496540868971,
				"gap": 10.345347113784015
			},
			"endBinding": {
				"elementId": "9fOT2UgL",
				"focus": 0.2960272666172127,
				"gap": 9.798379015456732
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					87.68656467195814,
					-1.8644632167556665
				]
			]
		},
		{
			"type": "text",
			"version": 63,
			"versionNonce": 713056850,
			"isDeleted": false,
			"id": "9fOT2UgL",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 362.6718937932041,
			"y": -1222.869567394399,
			"strokeColor": "#ff0000",
			"backgroundColor": "transparent",
			"width": 136.1328125,
			"height": 24,
			"seed": 2120909233,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "ut2DdVN1FySTeSXP2tKLq",
					"type": "arrow"
				},
				{
					"id": "ceD1J26dHb0_r9pF0338L",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "{min, max, curr}",
			"rawText": "{min, max, curr}",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "{min, max, curr}",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "text",
			"version": 67,
			"versionNonce": 99296206,
			"isDeleted": false,
			"id": "sPef02Aa",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 355.15376467217953,
			"y": -1191.5775460329178,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 136.1328125,
			"height": 24,
			"seed": 1610885087,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "PxzhswgoAgFaCTwic4zbh",
					"type": "arrow"
				}
			],
			"updated": 1718586230038,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "{min, max, curr}",
			"rawText": "{min, max, curr}",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "{min, max, curr}",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 68,
			"versionNonce": 600304369,
			"isDeleted": false,
			"id": "PxzhswgoAgFaCTwic4zbh",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 199.129047063266,
			"y": -1179.5775460329176,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 150.51287382037498,
			"height": 2.3040202357694852,
			"seed": 798624145,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1675705691099,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "25DssUV4",
				"focus": 0.09039918661280219,
				"gap": 8.840481302060624
			},
			"endBinding": {
				"elementId": "sPef02Aa",
				"focus": -0.285201081379068,
				"gap": 5.511843788538528
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					150.51287382037498,
					2.3040202357694852
				]
			]
		},
		{
			"type": "text",
			"version": 120,
			"versionNonce": 2091141138,
			"isDeleted": false,
			"id": "1I8o8pt0",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 354.16354839704553,
			"y": -1156.919976403226,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 136.1328125,
			"height": 24,
			"seed": 1636606641,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "SqJhmiaLgtOvRYPZlg6--",
					"type": "arrow"
				}
			],
			"updated": 1718586230039,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "{min, max, curr}",
			"rawText": "{min, max, curr}",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "{min, max, curr}",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 56,
			"versionNonce": 335412689,
			"isDeleted": false,
			"id": "SqJhmiaLgtOvRYPZlg6--",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 189.22688431192557,
			"y": -1150.8612740540302,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 158.43460402144729,
			"height": 3.9608651005360116,
			"seed": 1805816145,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1675705702463,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "qD2diBwb",
				"focus": -0.08329996431730179,
				"gap": 7.938318550720652
			},
			"endBinding": {
				"elementId": "1I8o8pt0",
				"focus": -0.037919509230529516,
				"gap": 6.502060063672701
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					158.43460402144729,
					3.9608651005360116
				]
			]
		},
		{
			"type": "text",
			"version": 157,
			"versionNonce": 1152481806,
			"isDeleted": false,
			"id": "WqnvDd3W",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 354.16354839704553,
			"y": -1124.2428393238024,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 136.1328125,
			"height": 24,
			"seed": 96697745,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "4MclqUkiEMxbbrfe93Czi",
					"type": "arrow"
				}
			],
			"updated": 1718586230039,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 3,
			"text": "{min, max, curr}",
			"rawText": "{min, max, curr}",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "{min, max, curr}",
			"lineHeight": 1.2,
			"baseline": 20
		},
		{
			"type": "arrow",
			"version": 62,
			"versionNonce": 1744848721,
			"isDeleted": false,
			"id": "4MclqUkiEMxbbrfe93Czi",
			"fillStyle": "cross-hatch",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": 191.20731686219364,
			"y": -1116.2037044243386,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 155.46395519604522,
			"height": 2.9706488254021224,
			"seed": 136001841,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1675705716430,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "AYTqs8AV",
				"focus": 0.3580371414927499,
				"gap": 8.471788331787678
			},
			"endBinding": {
				"elementId": "WqnvDd3W",
				"focus": -0.06944077223546133,
				"gap": 7.492276338806704
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					155.46395519604522,
					2.9706488254021224
				]
			]
		}
	],
	"appState": {
		"theme": "dark",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#000000",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "cross-hatch",
		"currentItemStrokeWidth": 0.5,
		"currentItemStrokeStyle": "solid",
		"currentItemRoughness": 0,
		"currentItemOpacity": 40,
		"currentItemFontFamily": 3,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"scrollX": 2082.6595029905698,
		"scrollY": 2036.544141355876,
		"zoom": {
			"value": 0.35000000000000003
		},
		"currentItemRoundness": "round",
		"gridSize": null,
		"gridColor": {
			"Bold": "#C9C9C9FF",
			"Regular": "#EDEDEDFF"
		},
		"colorPalette": {},
		"currentStrokeOptions": null,
		"previousGridSize": null,
		"frameRendering": {
			"enabled": true,
			"clip": true,
			"name": true,
			"outline": true
		}
	},
	"files": {}
}
```
%%