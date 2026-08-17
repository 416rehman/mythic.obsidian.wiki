#gameplay 
Any NPC in the game is killable. However, to avoid disrupting the narrative of the game, some NPCs can be marked as important, usually the ones involved in quests, shopkeepers, etc. If a player kills an important NPC, a grave will be generated for them in the town's graveyard. When the time comes for the player to do a quest involving that killed NPC, the player will have to revive that NPC first by doing black-magic at the gravesite.

NPCs are created using an `NPCDefinition` Data Asset, where the designer can specify:
 - Name: of the [[NPC]]
 - Visuals: AnimBP, Mesh, Dialogue, etc.
 - 

## Game Changer Quests
Game Changer quests introduce a new gameplay system to the player. We use this to gradually introduce the player to new systems without overwhelming them at the beginning.

#### Game Changer NPCs
To unlock new game changing features, a quest is given by a game changer NPC. They can either be Wizards (Battlecry), Warriors (Abilities), and Archaelogists(Perks).

#### Warriors - [[Ability]] 
These NPCs give quests related to the **Abilities** feature, where the player can learn new abilities to use in combat. The player unlocks the Abilities feature by completing a quest given by a warrior. Upon completion, the player is rewarded with a beginner ability scroll to use. Subsequent abilities can be unlocked by leveling up or by completing more quests given by other warriors.

#### Archaeologists - [[Rune]] 
These NPCs give quests related to the **Runes** feature, where the player can learn new perks to enhance their gameplay. The player unlocks the Perks feature by completing a quest given by an archaeologist. Upon completion, the player is rewarded with a beginner perk to use. Subsequent perks can be unlocked by leveling up or by completing more quests given by other archaeologists.

#### Wizards - [[Battlecry]] 
These NPCs give quests related to the **Battlecry** feature, where the player can learn new spell words to use for their battle cry. The player unlocks the Battlecry feature by completing a quest given by a wizard. Upon completion, the player is rewarded with a beginner set of spell words to use for their battle cry. Subsequent spell words can be unlocked by leveling up or by completing more quests given by other wizards.

### Summary
In summary, the game changer quests are given by NPCs known as Wizards, Warriors, and Archaeologists. These quests are major quests that change the gameplay by providing new features to the player, such as the Battlecry, Abilities and Perks systems respectively. The player unlocks these features by completing a quest given by the corresponding NPC. Upon completion, the player is rewarded with a beginner item to use and they can unlock subsequent items by leveling up or by completing more quests from the same type of NPC.

All NPCs can be killed. Important NPCs get a grave on death, and can be revived by the player.



---

## NPC Identity: Kind / Tier / Bestiary — IMPLEMENTED (2026-08-16)

Every NPC publishes its identity onto its own ASC as **loose gameplay tags** at combat init
(`AMythicNPCCharacter::PublishIdentityTags`). Loose tags are server-local, so this costs **zero replication
bandwidth** — every consumer reads them server-side on death. They are stripped on pool return and re-published on
the next spawn, so pooled reuse never leaks identity between lives.

Three designer-facing fields on the NPC Blueprint drive it:

| Field | Category | Default | Effect |
|---|---|---|---|
| `CreatureKind` | `AI.Kind.*` | `AI.Kind.Humanoid` | `Creature` ⇒ corpse is **skinnable**, feeds pelt quality + hunt pressure. `Humanoid` ⇒ not skinnable. |
| `EnemyTier` | `AI.Tier.*` | `AI.Tier.Normal` | Normal / Superior / Elite / Champion / Boss. Scales health, damage and kill-XP; keys **loot** drop count, rarity and boss floors; drives corpse decay rate and boss CC-immunity config. |
| `CodexBestiaryKey` | `Codex.Bestiary.*` | *(empty)* | **Optional override.** When empty the kill hook derives the key from `NPC.Type.X` → `Codex.Bestiary.Humanoid.X`, falling back to the coarse `AI.Kind.*` generic. Only set it to pin a specific species entry. |

**This single stamp activates five systems** that were previously built but dormant: skinning, the bestiary/codex,
enemy-tier loot scaling, corpse tier-decay, and pelt-quality / hunt-pressure / apex-hunt kill credit.

### Difficulty scaling
Enemy stats are multiplied once per life at combat init by a single infinite multiplicative GE combining:
- **party size** (each extra co-op member adds a health/damage fraction),
- **world tier**, and
- **enemy tier**.

Solo at world tier 0 against a Normal enemy is exactly ×1 — the baseline is untouched. The GE grants a cleanup tag
so it is stripped on pool return and can never accumulate across reuse.

### Bestiary credit
Codex intel is **killer-only** by design — unlike XP and objective credit, which are shared across the party by
proximity. Studying a creature is earned by the player who lands the killing blow.

---

## Elite Affixes — IMPLEMENTED (2026-08-16)

Above Normal tier, enemies roll **elite affixes** — modifiers that change how a fight is *fought*, not just how big
the numbers are (Molten, Shielded, Frozen, Vortex, …).

### Budget
Affixes are bought from a budget, so a monster is a package rather than a pile:

| Tier | Base budget |
|---|---|
| Normal / Superior | **0** — trash is never affixed |
| Elite | 2 |
| Champion | 4 |
| Boss | 6 |

**Region danger adds +1 per tier step** (Safe → Extreme). The same Champion is meaningfully scarier out on the
frontier than one standing beside a capital — the world's danger map and its monsters are the same system.

### Selection rules
- Only affixes meeting **both** a `MinTierInt` and a `MinDanger` gate are eligible.
- Picks are shuffled with a seeded stream, then taken greedily while they fit the budget.
- **Incompatible pairs are never co-selected** (symmetric — either direction blocks the pair), and no affix repeats.
- The summed cost never exceeds the budget.

The roll is **deterministic per spawn** (seeded from identity + spawn location + tier + danger), so a nasty roll is
reproducible and debuggable — but it still varies across reuses of a pooled enemy, so you don't fight the same
Molten wolf all session.

### Content
An authored `UMonsterAffixPool` can override the set, but the **code-default pool works with zero content** — elites
are live out of the box.

> **Implementation note:** granted affixes are stripped by handle on pool return. Cancelling abilities is not enough —
> the granted *specs* must be cleared, or a recycled enemy accumulates affixes every reuse.

See also: [[Affixes]] (item affixes are a separate system), [[Regions]] for danger tiers.
