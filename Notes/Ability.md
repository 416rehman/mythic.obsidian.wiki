# Ability

System 1 of the seven in [[Build Systems]]. The actions a player presses a key for.

Two slots, Q and E. An ability is earned once and kept — quests, tomes and proficiency milestones grant
them, the same permanent tag-gated shape [[Rune|Runes]] use. What separates an ability from a rune is who
decides when it happens: an ability is pressed, a rune fires on a rule.

## One class, sixteen rows

There is no ability-per-class hierarchy. `UMythicGA_Skill` is a single C++ base and each ability is a
Blueprint child of it carrying nothing but authored numbers. That is the same shape `UMythicGA_Triggered`
already uses to carry 24 talents and 12 runes, and it is why adding an ability is authoring a row rather
than writing a graph.

The geometry lives in `FMythicSkillTargeting`, a plain struct with no world and no actors, so what an
ability reaches can be tested without running the game.

## The shape vocabulary

| Shape | What it takes |
|---|---|
| **Sphere** | Everything inside the radius, in every direction. |
| **Arc** | A yaw-only slice. Height is ignored, so a swing still reaches a target up a slope. |
| **Cone** | A true 3D cone. Reads the vertical, unlike an arc. |
| **Single** | The nearest one only. |

`Radius` is centimetres. `AngleDegrees` is the **full** width, not the half-angle — 360 takes everything.
`ForwardOffset` moves the origin ahead of the caster, which is how an ability lands in front of you rather
than on you. `MaxTargets` of 0 means uncapped.

## The sixteen

| Ability | Shape | Reach | Cap | Status | Moves |
|---|---|---|---|---|---|
| Cleave | Arc 120° | 260 | 3 | — | — |
| Wide Swing | Arc 180° | 300 | 5 | — | — |
| Whirlwind | Sphere | 340 | ∞ | — | — |
| Maelstrom | Sphere | 460 | ∞ | Slow | — |
| Nova | Sphere | 500 | ∞ | Burn | — |
| Ground Slam | Sphere | 400 | ∞ | Stun | — |
| Shockwave | Cone 60° | 750 | ∞ | — | — |
| Meteor | Sphere +650 ahead | 340 | ∞ | Burn | — |
| Bull Rush | Arc 90° | 220 | 3 | Stun | Dash 620 |
| Dash Strike | Single | 240 | 1 | — | Dash 520 |
| Phase Lunge | Arc 90° | 260 | 2 | — | Teleport 700 |
| Shadowstep | Single | 220 | 1 | Weaken | Teleport 600 |
| Evade | — | — | — | — | Dash 480 |
| Block | — | — | — | — | grants Shield |
| Precise Thrust | Single | 260 | 1 | Bleed | — |
| Riposte Slash | Arc 90° | 230 | 2 | Bleed | — |

They separate by shape, reach, cap and status rather than by damage number, so a build that specialises
into radius, target count or a status family finds different abilities answering it.

## Modifiers

Each ability carries its own modifiers — authored rows that change what it does, not how much. Using an
ability levels it; a level grants a point; a point unlocks one modifier. **A skill's ceiling is its own
modifier count**, so five modifiers means five levels and there is never a level with nothing to spend it on.

**One modifier is active at a time.** Talents, runes and artifacts widen that, through the same
`Unlock.Rule.*` counting the rune sockets use. Deactivating refunds the point, so a build is re-shaped rather
than spent once.

Levels come from *practice*, never from asking. The ability records its own use server-side through the stat
ledger and crossing an authored threshold grants the level. Granting sits beside `GrantSlot` as plain
server-side code for a reason: the moment a client can request a level, the point economy mints itself.

A modifier moves the same quantifiers gear moves, so the two stack rather than one replacing the other:

| Delta | Only does anything when |
|---|---|
| `RadiusDelta` | the shape has a radius |
| `TargetCountDelta` | `MaxTargets` is already capped — an uncapped ability has nothing to add to "everyone" |
| `DurationDelta` | the ability applies a self effect |
| `MovementDistanceDelta` | the ability moves you |
| `StatusOverride` / `StatusChanceDelta` | the ability reaches something |

That table is the trap. A delta on the wrong field passes every validity check and still charges a point, so
`Mythic.Progression.SkillModifierContent` checks each delta against the ability it sits on.

**Evade and Block have two modifiers each, not four**, because each has exactly one usable lever — the
modifier vocabulary has no defensive verb. Filler would have hidden that; a defensive delta is the obvious
next addition.

## Quantifiers scale through attributes

Every number an ability authors is meant to move with gear. Three do today:

| Attribute | Unit | Moves |
|---|---|---|
| `SkillRadiusBonus` | centimetres | the shape's radius |
| `SkillTargetCountBonus` | count | the cap; an uncapped ability stays uncapped |
| `SkillDurationBonus` | seconds | how long a self effect lasts |

**Damage is deliberately not one of them.** `BonusSkillDamage` already exists and is applied inside the
damage execution to any hit tagged `GAS.Ability.Type.Skill`, which these abilities mark their own damage
with. A second skill-damage stat would pay the stat twice.

Angle, forward offset, status chance and movement distance are authored-only for now. Each needs its own
attribute before gear can move it; the fix is adding one beside the three above, never borrowing a
neighbour's.

## Classification tags

`Skill.Kind.AoE`, `.Defensive`, `.Movement`, `.Projectile`, `.Ranged`, `.Summon`. Runes, talents and
affixes key off these — that is how "your movement abilities also weaken" becomes authorable without
naming sixteen abilities.

## Where things live

| | |
|---|---|
| Base class | `Source/Mythic/GAS/Abilities/MythicGA_Skill.{h,cpp}` |
| Definition | `Source/Mythic/Progression/Skills/MythicSkillDefinition.h` |
| Component | `Source/Mythic/Progression/Skills/MythicSkillComponent.{h,cpp}` |
| Ability assets | `/Game/Mythic/GAS/Skills/GA_Skill_*` |
| Definitions | `/Game/Mythic/Progression/Skills/DA_Skill_*` |
| Icons | `/Game/Mythic/UI/Icons/Skill/T_Skill_*` |

`Mythic.Progression.SkillContent` guards the set: an ability that reaches nobody, moves nobody and
changes nobody fails the suite.

---

[[Build Systems]] · [[Rune]] · [[Talent]] · [[Affixes]] · [[Proficiencies]] · [[Attribute]]
