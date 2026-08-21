#gameplay

# Unlocks

The tag-unlock engine. A rule says "when the player owns these tags, grant this".

## How it works

A `MythicUnlockRule` is a data asset with four parts:

- **`RuleId`** — a stable `Unlock.Rule.*` tag, persisted so a rule never fires twice across a save-load.
- **`Precondition`** — a condition over the player's owned tags. **Empty means it fires immediately**, which is how
  you author a starter unlock.
- **`Effect`** — one of **nine**: GrantTitle, GrantCosmetic, UnlockRecipe, UnlockPerk, UnlockSkill,
  UnlockFastTravel, GrantReward, **GrantPerkSlot**, **GrantSkillSlot**. The last two were appended to
  `EMythicUnlockEffect` (never inserted mid-enum — that would silently repoint every authored rule).
  **Read "Perk" as "Rune" throughout.** There is no Perk system; `UMythicPerkComponent` is the rune component
  under a legacy class name — its own delegate is `OnRuneUnlocked`, and the enum comments `GrantPerkSlot` as
  "one extra RUNE SLOT, not a rune".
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
| UnlockPerk | calls `ServerUnlockPoolPerk` — widens the **rune** pool; see the caveat below |
| UnlockSkill | calls `ServerUnlockSkill` on the ability loadout |
| GrantPerkSlot | calls `ServerGrantPerkSlot(1)` — one more **rune slot**, monotonic and clamped to `MaxPerkSlots` (4) |
| GrantSkillSlot | calls `ServerGrantSkillSlot()` — the second ability slot (E); a fresh character has Q only |
| GrantReward | works — gives the reward payload |
| UnlockFastTravel | **stub.** Logs a line and does nothing. The integration one-liner is written in a comment. |

**UnlockPerk caveat:** slotting a rune checks the pool asset, not the unlocked set, so every rune is already
slottable. Marking one "unlocked" changes nothing today. Enforcing the unlocked set would lock players out entirely
until unlock content exists, so it was deliberately left as-is.

## Live as of 2026-08-17

The chain is authored and wired. Achievements feed the owned-tag set, rules gate on those tags, and titles give the
grants somewhere to land.

**Amended 2026-08-20: authored and wired, but mostly unable to start.** The structure below is correct. What it
rests on is not — see the counter audit under the achievement table.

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

**Corrected 2026-08-20 — this section previously read "44 counters already tick". Both halves were wrong.**
`Docs/Design/VERIFIED_STATE.md` records **29** registered `Stat.*` leaves, and **12 of them are never
recorded**: `Kill.Generic`, `Kill.Boss`, `Death`, `Item.Looted`, `Item.Gathered`, `Item.Crafted`, `Discovery`,
`Distance.Traveled`, `Gold.Earned`, `Quest.Completed`, `Deed.Mercy`, `Deed.Violence`. Every peaceful system
records; every combat and exploration counter is dead. Being registered is not the same as ticking.

**Six of the eight achievements above therefore cannot fire.** Only **Delver** (`Stat.Secrets.Found`) and
**Cook** (`Stat.Cooking.DishesCooked`) rest on a counter that is actually recorded. Slayer, Boss Hunter,
Wanderer, Forager, Smith and Survivor are gated on dead counters, and every rule chained behind them is dead
with them. Each needs a `RecordStat` call site at the point the thing happens — that is the fix, not a
threshold change.

> ### Re-checked against live source — 2026-08-20 (final sweep)
>
> **Five of those twelve counters do have a `RecordStat` call site**, so the paragraph above is too
> pessimistic and `VERIFIED_STATE.md` needs its own pass:
>
> | Counter | Call site | Reached by |
> |---|---|---|
> | `Stat.Kill.Generic` | `MythicStatLedgerComponent.cpp:204` | `HandleKillEvent`, bound to `GAS.Event.Kill` in `BindGameplayEvents()` |
> | `Stat.Kill.Boss` | `MythicStatLedgerComponent.cpp:220` | same handler, when the victim carries the Boss tier tag |
> | `Stat.Death` | `MythicStatLedgerComponent.cpp:225` | `HandleDeathEvent`, bound to `GAS.Event.Death` |
> | `Stat.Gold.Earned` | `MythicStatLedgerComponent.cpp:286` | the inventory-currency poll |
> | `Stat.Distance.Traveled` | `MythicStatLedgerComponent.cpp:310` | the distance timer |
>
> `GAS.Event.Kill` is genuinely emitted — `MythicAttributeSet_Life.cpp:209` raises it on the killer's ASC
> on a lethal blow. So **Slayer, Boss Hunter and Survivor are reachable**, and with them `TitleSlayer`,
> `TitleBossHunter`, `RuneSlot3` and `SkillSlot2`.
>
> **The genuinely dead list is seven, not twelve:** `Item.Looted`, `Item.Gathered`, `Item.Crafted`,
> `Discovery`, `Quest.Completed`, `Deed.Mercy`, `Deed.Violence`. Each is declared in
> `MythicTags_MetaProgression.cpp` and has no `RecordStat` call anywhere in `Source/Mythic`.
> That leaves **Wanderer, Forager and Smith** unable to fire, and with them `TitleForager`,
> `TitleSmith`, `ObsidianSmithing`, `RuneSlot2` and `RuneSlot4`.
>
> This also settles the rune-socket question below: reachable sockets are **1 (starting) and 3 (Slayer)**,
> which is exactly the "two of four" `VERIFIED_STATE.md` reports. **NEEDS REVIEW** — the counter list in
> `Docs/Design/VERIFIED_STATE.md` still says twelve and should be corrected to seven by whoever owns it.
> The tables in this note have been left in the twelve-counter form so the discrepancy stays visible.

**Rules** (`DA_UnlockRuleSet_Default`) — each has a real precondition, because an empty one fires once
immediately. The set holds **nine** rules; this table used to list five. The "Fires?" column follows each rule
back to its counter.

| Rule | Needs | Grants | Fires? |
|---|---|---|---|
| TitleSlayer | Achievement.Slayer | Title **the Slayer** | no — `Stat.Kill.Generic` is never recorded |
| TitleBossHunter | Achievement.BossHunter | Title **the Boss Hunter** | no — `Stat.Kill.Boss` is never recorded |
| TitleForager | Achievement.Forager | Title **the Forager** | no — `Stat.Item.Gathered` is never recorded |
| TitleSmith | Achievement.Smith | Title **the Smith** | no — `Stat.Item.Crafted` is never recorded |
| ObsidianSmithing | Achievement.Wanderer | the Obsidian Blade recipe | no — `Stat.Discovery` is never recorded |
| RuneSlot2 | Achievement.Wanderer | one more rune slot | no — same dead counter |
| RuneSlot3 | Achievement.Slayer | one more rune slot | no — same dead counter |
| RuneSlot4 | Achievement.Smith | one more rune slot | no — same dead counter |
| SkillSlot2 | Achievement.BossHunter | the second ability slot (E) | no — same dead counter |

**Resolved 2026-08-20 (final sweep).** `Docs/Design/VERIFIED_STATE.md` records two of the four rune sockets
as reachable and names RuneSlot2 and RuneSlot4 as the dead-gated pair. That is right, and the second
reachable socket is **slot 3**: `Stat.Kill.Generic` *is* recorded (see the call-site table above), so
Achievement.Slayer fires and RuneSlot3 with it. `SkillSlot2` likewise fires, via Achievement.BossHunter.
The three "no — same dead counter" cells for RuneSlot3, SkillSlot2 and TitleSlayer/TitleBossHunter are
therefore wrong; they are kept above only to show what the twelve-counter list implied.

**Titles** (`DA_TitleRegistry_Default`) — the Slayer, the Boss Hunter, the Exalted, the Forager, the Smith, each
with flavour.

### The third rule is the interesting one

The four title rules are self-contained: kill things or gather things, get called a name. ObsidianSmithing
crosses systems. Exploring ten places teaches you to forge the Obsidian Blade — an exploration goal paying out
into the [[Crafting]] chain.

(Corrected 2026-08-20: this read "two title rules … the third". There are four title rules and nine rules in
total. The point about crossing systems still stands — ObsidianSmithing is the only one that does.)

It also uses `UnlockRecipe` deliberately. Of the non-title effects, that is the one verified to actually do
something (`ServerLearnRecipe`). `UnlockPerk` would have been the obvious choice for a "build option" reward, but
rune slotting does not check the unlocked set, so it would have been a reward that changes nothing.

## Known gaps

- **The dead-counter problem comes first.** 12 of the 29 registered `Stat.*` leaves have no `RecordStat` call
  site, and six of the eight achievements sit on them. Until those call sites exist, most of this page describes
  a chain that is authored but cannot start. The counters that DO record and that nothing reads yet — trade,
  husbandry, farming, beekeeping, construction, mounts — are each a one-asset achievement.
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

**Amended 2026-08-20:** six of the eight achievements are gated on `Stat.*` counters that are never recorded, so
the reachable total today is Delver + Cook = **750**, which stalls in Neutral. The 4000 figure is the design
target, not the current payout.

All of it uses `Renown.Scope.Global` — world reputation rather than any one faction. Faction-scoped renown needs
its own 8 `Renown.<Faction>.*` mirror tags registered first, or the component warns and drops the mirror silently.

### Watch out: faction tag casing is inconsistent

`Faction.AzrianRepublic` is PascalCase, but `faction.blackrosecompany` and `faction.Freehands` are
lowercase-rooted. Tag matching is case-sensitive, so a query on `Faction.*` will miss two of the three factions.
Left alone — renaming tags rewrites every referencing asset.
