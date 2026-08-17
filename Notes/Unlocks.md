#gameplay

# Unlocks

The tag-unlock engine. A rule says "when the player owns these tags, grant this".

## How it works

A `MythicUnlockRule` is a data asset with four parts:

- **`RuleId`** — a stable `Unlock.Rule.*` tag, persisted so a rule never fires twice across a save-load.
- **`Precondition`** — a condition over the player's owned tags. **Empty means it fires immediately**, which is how
  you author a starter unlock.
- **`Effect`** — one of: GrantTitle, GrantCosmetic, UnlockRecipe, UnlockPerk, UnlockSkill, UnlockFastTravel,
  GrantReward.
- **`EffectPayloadTag`** — what the effect operates on.

A `MythicUnlockRuleSet` groups them. The project default comes from `DefaultUnlockRuleSet`.

## What feeds a precondition

This is the part that decides whether a rule can ever fire. Owned tags are:

1. narrative **story tags**,
2. **unlocked achievements**,
3. tags **already granted by other unlock rules**.

That third one is the useful one — rules can chain. Rule A grants a tag, rule B requires it.

**Proficiency milestones do not feed this.** They grant rewards directly and emit no tags, so you cannot currently
write "at Woodcutting 10, unlock X" as an unlock rule. That connection does not exist yet.

## What each effect actually does

| Effect | Status |
|---|---|
| GrantTitle / GrantCosmetic | works — adds the tag to the replicated granted set |
| UnlockRecipe | works — `ServerLearnRecipe`, persisted and asserted on the schematics ASC |
| UnlockPerk | calls `ServerUnlockPoolPerk` — but see the caveat below |
| UnlockSkill | calls `ServerUnlockSkill` on the ability loadout |
| GrantReward | works — gives the reward payload |
| UnlockFastTravel | **stub.** Logs a line and does nothing. The integration one-liner is written in a comment. |

**UnlockPerk caveat:** slotting a rune checks the pool asset, not the unlocked set, so every rune is already
slottable. Marking one "unlocked" changes nothing today. Enforcing the unlocked set would lock players out entirely
until unlock content exists, so it was deliberately left as-is.

## Live as of 2026-08-17

The chain is authored and wired. Achievements feed the owned-tag set, rules gate on those tags, and titles give the
grants somewhere to land.

**Achievements** (`DA_AchievementSet_Default`) — every one carries a real stat clause, because an all-empty
condition passes *immediately*:

| Achievement | Requires | Title |
|---|---|---|
| Slayer | `Stat.Kill.Generic` ≥ 100 | the Slayer |
| Boss Hunter | `Stat.Kill.Boss` ≥ 1 | the Boss Hunter |
| Wanderer | `Stat.Discovery` ≥ 10 | — (grants a recipe) |
| Forager | `Stat.Item.Gathered` ≥ 250 | the Forager |
| Smith | `Stat.Item.Crafted` ≥ 50 | the Smith |
| Delver | `Stat.Secrets.Found` ≥ 5 | — |
| Survivor | `Stat.Death` ≥ 10 | — |
| Cook | `Stat.Cooking.DishesCooked` ≥ 25 | — |

Every `Stat.*` counter is native, so none of this needed new plumbing — 44 counters already tick, from
`Stat.Kill.Boss` to `Stat.Trade.ContrabandSold`.

**Rules** (`DA_UnlockRuleSet_Default`) — each has a real precondition, because an empty one fires once immediately:

| Rule | Needs | Grants |
|---|---|---|
| TitleSlayer | Achievement.Slayer | Title **the Slayer** |
| TitleBossHunter | Achievement.BossHunter | Title **the Boss Hunter** |
| TitleForager | Achievement.Forager | Title **the Forager** |
| TitleSmith | Achievement.Smith | Title **the Smith** |
| ObsidianSmithing | Achievement.Wanderer | the Obsidian Blade recipe |

**Titles** (`DA_TitleRegistry_Default`) — the Slayer, the Boss Hunter, the Exalted, the Forager, the Smith, each
with flavour.

### The third rule is the interesting one

Two title rules are self-contained: kill things, get called a name. The third crosses systems. Exploring ten places
teaches you to forge the Obsidian Blade — an exploration goal paying out into the [[Crafting]] chain.

It also uses `UnlockRecipe` deliberately. Of the non-title effects, that is the one verified to actually do
something (`ServerLearnRecipe`). `UnlockPerk` would have been the obvious choice for a "build option" reward, but
rune slotting does not check the unlocked set, so it would have been a reward that changes nothing.

## Known gaps

- 36 of the 44 stat counters are still unused — trade, husbandry, farming, beekeeping, construction, mounts and
  quests all tick and nothing reads them. Each is a one-asset achievement.
- `Stat.Distance.Traveled` was skipped on purpose: its unit is undocumented, so any threshold would be a guess.
- `UnlockFastTravel` is a stub — needs the fast-travel subsystem call wiring in. Note the project rule that fast
  travel only goes to discovered points.
- Proficiency milestones emit no tags, so they still cannot gate unlocks.
- No achievement has an icon.

## Related

[[Crafting]] · [[Proficiencies]] · [[Rune]] · [[Ability]]

---

## Gating a recipe behind an unlock

The ObsidianSmithing rule is the one that crosses systems, and it only means something because the recipe is
gated on the other side.

`ServerLearnRecipe` asserts the payload tag on the player's ASC. A `ConversionRecipe` reads that through
`Requirements.InstigatorTagQuery`. So `Recipe_ObsidianBlade` now requires `Itemization.Recipe.ObsidianBlade`, and
the only thing that grants it is finding ten places.

### Careful: tag queries are compiled bytes

`FGameplayTagQuery` does not store a tag list. It stores a **compiled token stream**, and the property setter will
accept whatever bytes you give it without complaining.

The format, from `EmitTokens` in the engine source:

```
QueryTokenStream = [ExprType, NumTags, TagIndex0, TagIndex1, ...]
ExprType: 1 = AnyTagsMatch, 2 = AllTagsMatch, 3 = NoTagsMatch
TokenStreamVersion = 0
```

"Requires this one tag" is `[2, 1, 0]` with that tag as the only dictionary entry.

Get this wrong and you do not get an error — you get a recipe nobody can ever craft. Derive the bytes from
`EmitTokens`; never write them from memory.

---

## Renown — what achievements pay out

Achievements do not just hand you a title. Each one also grants **renown**, which moves you up a reputation ladder
that vendors read.

The ladder ships with sensible defaults in code — no asset needed:

| Standing | From | Vendor discount |
|---|---|---|
| Hated | −6000 | — |
| Hostile | −3000 | — |
| Unfriendly | 0 | — |
| Neutral | — | — |
| **Friendly** | **3000** | **5%** |
| Honored | 9000 | 10% |
| Revered | 21000 | 15% |
| Exalted | 42000 | 20% |

The ladder never moved before, not because the table was missing, but because **nothing granted renown**.

| Achievement | Renown |
|---|---|
| Boss Hunter | +1500 |
| Slayer, Wanderer, Delver | +500 each |
| Forager, Smith, Cook, Survivor | +250 each |

Completing all eight grants **4000** — which crosses Friendly and switches on the 5% vendor discount. That number
is deliberate: the first pass totalled 1650, which stalls in Neutral and never reaches a tier, so the reward would
have been invisible. Sizing it against the real thresholds is the difference between "renown goes up" and "renown
does something".

All of it uses `Renown.Scope.Global` — world reputation rather than any one faction. Faction-scoped renown needs
its own 8 `Renown.<Faction>.*` mirror tags registered first, or the component warns and drops the mirror silently.

### Watch out: faction tag casing is inconsistent

`Faction.AzrianRepublic` is PascalCase, but `faction.blackrosecompany` and `faction.Freehands` are
lowercase-rooted. Tag matching is case-sensitive, so a query on `Faction.*` will miss two of the three factions.
Left alone — renaming tags rewrites every referencing asset.
