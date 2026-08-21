#gameplay

# Incantations

Previously called Battlecry. Same system, current name.

Incantations are **player-authored spells**. You combine three words into one custom effect that
nobody designed for you. This is the most emergent system in the game and the biggest source of
player agency.

---

## The grammar

Three words make a spell:

| Word | Answers | Example |
|---|---|---|
| **Event** | When does it fire? | on kill |
| **Modifier** | Who, how long, how much? | you gain, for 3s |
| **Effect** | What happens? | +10% Armor |

*Fus Roh Da* = **Fus** (on kill) + **Roh** (you gain, 3s) + **Da** (+10% Armor).

Every word costs **Resolve**. Your Resolve pool is limited, so the total cost of a spell decides
how many you can keep active at once. Resolve comes from levelling and from [[Rune|Runes]] — two rune assets
touch the attribute, `DA_Rune_ResoluteChannel` and `DA_Rune_HollowVessel`.

**Corrected 2026-08-20 — this used to read "the `Attuned` rune grants +3".** `Attuned` is a `DA_Perk_*` /
`GE_Perk_Attuned` asset from the retired Perk system, not a rune. There are no Perks — see [[Build Systems]].

---

## What ships today

Everything below this line is live in the build. The longer spec further down is the fuller design
and is **not** what the code does yet.

35 words: **5 Event x 13 Modifier x 17 Effect = 1,105 spells.** Nothing enumerates them. The word set
is the whole design surface.

A weave composes into exactly one `FMythicTriggerSpec` — the same struct an item's rule uses — so a
player-authored spell runs on the proc engine that already carries every weapon in the game. There is
no second execution path.

### Event words (5) — when it wakes

`Fus` on a kill · `Vaan` on hit · `Kaal` when you are hit · `Sul` when you heal someone ·
`Mor` on your death

### Modifier words (13) — the gates, and WHO it lands on

Nine shape the numbers: `Roh` plain, `Zaam` ×1.2, `Nahkriin` ×1.4, `Vok` ×1.5, `Zul` ×2 at half odds,
`Grah` ×2.5 on a long leash, `Nir` ×3 but only on a critical, `Gol` ×0.7, `Vulon` ×0.6.

Four decide who it lands on. These are the ones that change what a spell *is*:

| Word | Aims at |
|---|---|
| `Nol` | You |
| `Aan` | Everyone at your side, you included |
| `Ru` | Every hostile close by |
| `Laas` | The nearest living thing. **It does not check whose side they are on.** |

### Effect words (17) — what happens

Statuses: `Yol` burn · `Iiz` freeze · `Krii` bleed · `Ven` slow · `Rii` stun · `Zun` poison in an area

Damage: `Dun` flat · `Aus` a share of the blow that woke it · `Qeth` leaps between three bodies

Boons — these help whoever they land on: `Ahrk` armour · `Tiid` attack speed · `Miin` critical chance ·
`Diiv` speed · `Hah` mends · `Lok` loosens cooldowns

Force: `Bex` drags bodies to you · `Fah` throws them away

### Which verbs read the aim, and which ignore it

This is the one thing you must know before authoring an Effect word, because getting it wrong means
describing a spell the engine will not cast.

| Verb | Lands on |
|---|---|
| `SelfAttributeBuff`, `RefundCooldown`, `DashToTarget` | **Always you.** The aim is ignored entirely. |
| `ChainDamage`, `AoEPulse` | **Always hostiles** around the target. The aim is ignored. |
| `LifeSteal` | You, unless a modifier aims it somewhere — then it mends whoever it points at. |
| Everything else | Whoever the modifier aims at. |

So `Ahrk`, `Tiid`, `Miin`, `Diiv` and `Lok` help you no matter what modifier you pair them with. They
cannot backfire. `Hah` can, because it reads the aim.

### The spell you did not mean to make

Nothing in the pipeline corrects the sign. Ever. A harmful word aimed at your own side really does land
on your own side, and that is the only reason a weave can be a bad weave:

| Weave | What you get |
|---|---|
| `Fus` + `Roh` + `Ahrk` | On a kill you gain armour. The aim does not matter — a self buff is a self buff. |
| `Fus` + `Nol` + `Yol` | On a kill, **you catch fire**. |
| `Vaan` + `Aan` + `Krii` | On hit, **everyone at your side starts bleeding**. |
| `Fus` + `Ru` + `Hah` | On a kill, **mend every enemy near you**. |
| `Sul` + `Roh` + `Krii` | When you heal an ally, **you make them bleed**. |
| `Fus` + `Laas` + `Yol` | On a kill, set fire to whoever is nearest. Sometimes that is your friend. |

`FMythicWitchcraftRules::ClassifyWeave` works this out from the three words — Beneficial, Offensive,
Backfires, or Unpredictable — and it checks the verb's aim first, because a verb that ignores the
modifier decides the answer on its own. It is worked out, never authored per combination, because 1,105
combinations cannot be hand-written.

### The page, at rest (round-4 item 10)

The Witchcraft tab opens calm, not in an error state. "Pick one word of each kind." is guidance in Subtle ink —
the Weave button is disabled until a weave is complete, so the player can never have tried and failed at it;
the red is kept for a real refusal (not enough Resolve, a duplicate, no free slot), which only exists after a
choice. Resolve is a gauge in the header right — the kit bar (`WBP_MythicBar`, 200×8) filled by what is SPENT
beside "Resolve  0 / 10", so a full bar means nothing left to weave with. Each column header carries a "Cost"
sub-label and the numbers sit in the kit's value ink, not amber. The woven list has a heading ("Your weavings")
and the kit empty-state block (ring sigil, "Nothing woven yet", the one-line hint) instead of a grey sentence
over a void; `FMythicUIStyle::ShowEmptyState` shows and hides it.

### What the reveal actually says

Until a weave has fired once, the row reads **"Not yet spoken."** and nothing else. No hint, no warning,
not even that it is bad.

After it fires, the screen composes the very spec the engine runs and reads the real, modifier-scaled
numbers off it:

> **On a kill, 50% of the time: Inflict Burn on yourself.**

written in red, because the outcome came back `Backfires`. The colour is the point — you should be able
to see the mistake before you have finished reading it. Reciting the effect word's flavour text
("Sets things alight") would have told the player nothing about who it landed on.

### Starting words

A new character knows seven: `Fus`, `Kaal`, `Roh`, `Zul`, `Yol`, `Ven`, `Nol`.

`Nol` is in there on purpose. Without it every starting weave is free upside, and the first thing
witchcraft would teach is that weaving carries no risk — a bad lesson to learn right before you find
`Laas` and gamble with a friend standing next to you. With `Nol`, setting yourself on fire is available
from the first minute, and it is entirely your own doing.

### Where words come from

Ancient Tomes carry a pool of 29. Ten shrines stand in the world with eight or nine words each, and the four
targeting words sit on four **different** shrines. No single shrine hands you a finished idea, and
finding a second one always changes what you can build.

### Rules for adding words

- **Give boons and harms to the same slots.** The moment every Effect word is harmful, every weave is
  strictly good and discovery collapses into a delayed reward. This is exactly what happened: for a
  long while all seven Effect words were harmful and `bBoonToTarget` was never true anywhere.
- **A Modifier word that only changes a multiplier is barely a word.** Seven of the original nine were
  the same word with a different number on it. The interesting ones change who, when, or whether.
- **Never add a faction check.** Not to a word, not to a verb, not anywhere. It reads like a bug fix
  and it deletes the whole premise.

---

## The two rules that make it interesting

**1. A new incantation's effect is hidden until you use it.** You can see the words. You cannot
see what they do together until you cast it. Discovery is the mechanic.

**2. Some combinations are bad on purpose.** A configuration can turn out to be
*"when you get hurt, the enemy gains +10% Armor for 10s"*. You had no way to know. That is the
risk that makes discovery mean something.

Without rule 2, rule 1 is just a delayed reward. With it, experimenting is a real decision.

---

## Potency — spend more, get more

Each word has a Resolve cost **range**, not a fixed price. When you socket it you choose how hard
to strain it.

An effect word reading `+X% damage {min 5, max 15}` costs 5 Resolve at minimum potency and 15 at
maximum. Same word, different price, different power.

So two players with the same three words can build different spells. That is the point.

---

## Where words come from (older draft)

> **Superseded 2026-08-20 by "Where words come from" under *What ships today*.** Kept for the record. What is
> actually built: an Ancient Tome teaches one *random* unknown word from a 29-word pool, so word fragments are not
> targeted; there are no NPC drops beyond the general vendor stocking the tome. Only the last line below still holds.

- **Ancient Tomes** and **Shrines**.
- Loot and NPC drops.
- Word fragments are **targeted** — a given word only drops from a specific source, so hunting a
  word is a real goal.

Words are unlocked **permanently** once read.

---

## Example word tables (superseded draft)

> **Superseded 2026-08-20.** This used to read "These are the current draft". It is not: none of these words exists.
> The shipped word set is the 35 words listed under *What ships today*, and the fuller proposal is the *Full
> catalogue* below. Kept as the record of an early pass at the grammar.

### Event words

| Word | Resolve | Fires when |
|---|---|---|
| On Hit | 12 | you are hit |
| On Kill | 7 | you kill something |
| On Health Under X% | 5–10 | your health drops below X (10–50%) |
| On Critical Hit | 5 | you crit |
| On Time | 5–10 | every X seconds (10–30s) |
| On Taking Healing | 8 | you are healed |
| On Using an [[Ability]] | 15 | you use Q or E |
| On Entering Combat | 2 | combat starts |

### Effect words

| Word | Resolve | Effect | Range |
|---|---|---|---|
| Regenerate | 1–10 | X% health per second | 1–10 |
| Empower | 5–20 | +X% damage | 5–25 |
| Hasten | 5–15 | −Xs ability cooldowns | 2–5 |
| Swiften | 5–15 | +X% movement speed | 5–20 |
| Sharpen | 5–15 | +X% critical chance | 5–20 |
| Ruin | 5–15 | +X% critical damage | 5–45 |
| Quicken | 5–15 | +X% attack speed | 5–20 |

### Modifier words

Modifiers set the target and the duration. Duration runs 1–15s. A modifier can also point the
effect at **the enemy instead of you** — which is how a combination becomes a trap.

---

## Rules

- All incantations share a **5 second cooldown**. **NEEDS REVIEW** — unverified. There is no shared cooldown in
  code; the only throttle is per-weave (`FMythicIncantationPayload::InternalCooldownSeconds`, default 0), set by
  the modifier word.
- A nonsense combination still resolves to something. It is never a no-op, because a no-op teaches
  the player nothing.

---

## How it connects

- **[[Reactions and Status Combos|Reactions]]** — an effect word that applies a status turns an
  incantation into a combo opener.
- **[[Rune|Runes]]** — a Resolve rune buys spell capacity (`DA_Rune_ResoluteChannel`, `DA_Rune_HollowVessel`). A
  rune slot spent on Resolve is a real trade against a combat rune. *(Corrected 2026-08-20: this used to credit the
  `Attuned` **perk**, which is not a rune and not part of any current system.)*
- **[[Proficiencies]]** — Resolve capacity is a natural milestone reward.
- **Co-op** — a modifier that targets an ally makes incantations a support tool.

## Build status

*Was: "Everything. There is a `Resolve` attribute and nothing else." That is out of date.*

### Working

- **35 word assets** (`INC_*`) in `/Game/Mythic/Witchcraft/Words/`, listed in `DA_IncantationLibrary`, with a
  matching flat `Witchcraft.Word.<Name>` tag each. *(Was "21 word assets" — the set grew to 35.)*
- **Grammar resolution.** Three words compose into one `FMythicTriggerSpec` and run on the same proc engine as item
  affixes — no parallel execution path.
- **`UMythicWitchcraftComponent`** on the player state: known words, woven spells, Resolve budget, server RPCs,
  replicated owner-only, no tick.
- **Resolve is a real budget.** `GE_PlayerDefaults` grants 10; every active weave holds its cost. It never drains to
  zero — raising Resolve lets you hold more spells at once.
- **Hidden until cast.** A weave stores `bDiscovered = false` and only reveals itself when it actually fires.
- **Negative weaves are possible.** Modifier words carry a target mode, and composition never corrects your sign. Aim a
  burn at yourself with `Nol` and you burn. Aim anything with `Laas` and it hits the nearest actor of *any*
  faction — ally, enemy or bystander. This is the rule that makes discovery a risk instead of a delayed reward.
  *(Corrected 2026-08-20: this bullet used to name `Zaam` and `Nahkriin` as the targeting words. In the shipped set
  those two are magnitude modifiers; the four targeting words are `Nol`, `Aan`, `Ru` and `Laas`.)*
- **Word sources.** An **Ancient Tome** item teaches a random word you do not know (Epic, value 350, consumed only
  if it taught something). It comes from four places, each with a different feel:
  **village chests 12%**, **world loot 4%**, and **stocked by the general vendor at 30%** — plus the shrines below.
  The vendor entry matters: ten shrines teach one word each and you start knowing seven, which caps a playthrough at
  17 of 35. A player who never gets lucky can pay for the rest instead of hoping. Exploring and paying are both
  real strategies. A **Shrine** (`BP_IncantationShrine`) teaches one word per player — not
  consumed by the first arrival, so it is worth visiting together and no worse alone.
- **The weaving screen exists**: the **Witchcraft** tab of the game menu (V, or Tab then cycle). It shows the three
  word columns, refuses illegal combinations with a reason, and lists your weaves. An undiscovered weave shows its
  three words and "Not yet spoken." — never what it does.
- **Console access** remains for testing: `Witchcraft_List`, `Witchcraft_Weave`, `Witchcraft_Unweave`,
  `Witchcraft_Learn`. These run on the client through the server RPCs, so they exercise the real replicated path.

- **Ten shrines are placed** across the island as `BP_IncantationShrine` actors in `IslandMap_WP`: West Summit, West
  Ridge, South Marsh, East Highland, East Coast, North Vale, Northwest Wood, Southeast Shore, Far East Point,
  Northeast Cape. Each carries a
  themed word pool of eight or nine words rather than the full list, so where you are decides what you can learn. All
  35 words are taught by at least one shrine, but **eight sit on a single shrine each** — `Aan`, `Aus`, `Bex`,
  `Diiv`, `Fah`, `Laas`, `Lok`, `Ru`. Those eight are all in the Ancient Tome pool, so they are still reachable
  another way, but a player who never finds that one shrine depends on the tome. The three
  nearest the village each favour a different kind — South Marsh leans Event, West Summit Effect, East Highland Modifier
  — so a player who finds those three can weave for the first time.

### Not built

- **Potency is not implemented.** The spec above says each word has a Resolve cost *range* and the player chooses how
  hard to strain it. Words currently have a single fixed cost.
- **The two-stage resolution in the full catalogue below is not built.** What exists collapses Event → Modifier →
  Effect into one trigger spec. The spec's `FIncantationPulse` / `FIncantationResolution` split, `EventMagnitude`
  scaling, the harmony discount and the G5–G9 nonsense rules are all still design.

**Superseded 2026-08-20 — two entries came off this list, kept here as the record:**

- *Was: "**No UI.** There is no weaving screen. The console commands are the only way in."* The Witchcraft page
  ships — see "The weaving screen exists" above and "The page, at rest".
- *Was: "**Players start knowing nothing.** `StartingWords` on the witchcraft component is empty and is never set in
  code."* It is empty in the C++ header, but `BP_PSMythic` authors seven: `Fus`, `Kaal`, `Nol`, `Roh`, `Ven`, `Yol`,
  `Zul`. A new character can weave immediately.


---

## Full catalogue
**121 entries.** The word lists below combine into thousands of spells. That is the point.

> **Design, not build — and the names collide.** Nothing in this catalogue is implemented; the shipped system is the
> 35 words under *What ships today*. Worse, this catalogue reuses word names that now mean something else. Eleven
> change **word class** outright: `YOL`, `ZUN`, `QETH` and `LOK` are Events here and Effects in the shipped set;
> `SUL` is a Modifier here and an Event there; `TIID`, `VEN` and `RII` are Modifiers here and Effects there;
> `GRAH`, `NIR` and `ZAAM` are Effects here and Modifiers there. Others keep their class and change meaning —
> `LAAS`, `ROH`, `AAN`, `GOL`, `VULON`, `NAHKRIIN`, `AHRK`, `HAH`, `IIZ`, `BEX`. Do not read a word name across the
> two sections. If this catalogue is ever built, the names have to be reconciled first.

### Grammar resolution rules

| Name | Resolve | What it does |
|---|---|---|
| **G1 — The three-slot sentence** | n/a | Every incantation is exactly EVENT + MODIFIER + EFFECT, in that order, spoken as three syllables. The EVENT decides WHEN and produces an FIncantationPulse. The MODIFIER consumes the Pulse and produces an FIncantationResolution (wh |
| **G2 — What an EVENT passes (FIncantationPulse)** | n/a | Instigator (always the caster's ASC), EventTarget (AActor*, MAY BE NULL), EventLocation (FVector), EventMagnitude (float, normalized so 1.0 = the baseline case for that event), EventTags (FGameplayTagContainer — weapon family, sta |
| **G3 — What a MODIFIER passes (FIncantationResolution)** | n/a | Targets (TArray<TWeakObjectPtr<UAbilitySystemComponent>>), DurationSeconds (0 = instant), MagnitudeScalar (float), MaxStacks + StackPolicy, InternalCooldownSeconds, bInverseOnEventTarget. The effect's final number is always: BaseM |
| **G4 — Resolve cost formula** | n/a | TotalResolve = EventCost + ModifierCost + EffectCost − HarmonyDiscount, with a floor of 3. HarmonyDiscount = 1 if all three words share at least one ThemeTag (Fire, Frost, Blood, Beast, Sky, Toil, Bond, Void), else 0. Cost is a RE |
| **G5 — Nonsense rule: empty target set** | n/a | If the modifier resolves ZERO targets, its authored EmptySetFallback fires: Silent (nothing happens, Resolve stays reserved), Caster (redirect to self), or NearestActor (redirect to the closest non-caster actor, ALLY OR ENEMY, no  |
| **G6 — Nonsense rule: duration coercion** | n/a | Instant payloads (heal, damage, detonate, cleanse, drain, buildup) given a DURATION modifier become a periodic GE pulsing every 1.0s, with per-pulse magnitude divided by ceil(Duration) so TOTAL output is conserved. Duration payloa |
| **G7 — Nonsense rule: domain mismatch = Discordant** | n/a | Each effect word declares a TargetDomain (PlayerOnly / AnyASC / SelfOnly). Targets that don't accept the payload are SKIPPED, not converted. If every target is skipped on first fire, the incantation is permanently flagged DISCORDA |
| **G8 — Nonsense rule: the system never corrects your sign** | n/a | A buff payload resolved onto an enemy target set BUFFS THE ENEMY. A debuff resolved onto allies DEBUFFS ALLIES. There is no faction sanity pass anywhere in the pipeline. The grammar is literal, always. |
| **G9 — Recursion, ICD and stacking guards** | n/a | An incantation can never re-trigger itself. Cross-incantation chain depth is capped at 2 per frame. Every incantation carries a hard 0.25s internal cooldown floor regardless of words. Two bound spells applying the SAME effect word |
| **G10 — Discovery and word sources** | n/a | On acquiring a word the player sees: its NAME, its CLASS (Event/Modifier/Effect), its Resolve cost, and its ThemeTag Whisper (one word: Blood, Frost, Bond, Void...). HIDDEN: its actual mechanic. A word's own text is revealed perma |

### Event words

| Name | Resolve | What it does |
|---|---|---|
| **FUS** | 1 Resolve | Fires on kill. EventTarget = null (victim is gone); EventLocation = victim's death location; EventMagnitude by tier: Normal 1.0, Superior 1.5, Elite 2.0, Champion 3.0, Boss 5.0. EventTags carry the victim's family and tier. |
| **KRAHN** | 2 Resolve | Fires on landing a CRITICAL hit. EventTarget = the struck enemy; EventMagnitude = crit damage ÷ your average non-crit hit (typically 1.5–3.0). |
| **VOTH** | 1 Resolve | Fires when you take damage. EventTarget = the attacker; EventMagnitude = damage taken ÷ your MaxHealth (so a big hit is a big number). |
| **SEK** | 3 Resolve | Fires when your Health crosses below 35% of MaxHealth. 30s internal cooldown. EventTarget = the actor that dealt the crossing blow; EventMagnitude = 2.0 flat. |
| **DRUN** | 1 Resolve | Fires on landing a hit with a SWORD. EventTarget = the struck enemy; EventMagnitude = 1.0. |
| **GAAR** | 1 Resolve | Fires on landing a hit with an AXE or HAMMER (heavy family). EventTarget = the struck enemy; EventMagnitude = 1.0, or 1.6 if the hit was a heavy/charged attack. |
| **NIIS** | 1 Resolve | Fires on landing a hit with a DAGGER or SICKLE (light family). EventTarget = the struck enemy; EventMagnitude = 0.6 (light hits are individually small). |
| **THAAL** | 1 Resolve | Fires on landing a hit with a SPEAR. EventTarget = the struck enemy; EventMagnitude = 1.0, or 1.5 if the target was more than 3m away when hit. |
| **ZUN** | 2 Resolve | Fires when YOU apply a status effect (any Status.Type.*) that lands buildup on a target. EventTarget = the afflicted enemy; EventMagnitude = buildup applied ÷ 100; EventTags carry the status type. |
| **RAAK** | 3 Resolve | Fires when YOU trigger a REACTION. EventTarget = the reacting enemy; EventMagnitude = the reaction's own multiplier (Toxic Bloom 1.15, Blood Boil 1.35, Brittle 1.45, Rupture 1.60, Shatter 2.00, Deep Freeze 1.20); EventTags carry t |
| **OSS** | 2 Resolve | Fires when you successfully avoid a hit — a DodgeChance proc or a dodge-roll i-frame negation. EventTarget = the attacker whose blow you avoided; EventMagnitude = 1.0. |
| **HRUN** | 2 Resolve | Fires on a successful block or parry. EventTarget = the blocked attacker; EventMagnitude = 1.0, or 2.0 on a parry (perfect-timing block). |
| **MAAL** | 1 Resolve | Fires when you activate a Skill in the Q or E slot. EventTarget = the skill's primary target if it has one, else null; EventMagnitude = the skill's cooldown ÷ 10s (long-cooldown skills carry more weight). |
| **YOL** | 2 Resolve | Fires each time a BURN tick lands on an enemy YOU afflicted. EventTarget = the burning enemy; EventMagnitude = 0.5 (ticks are small and frequent). |
| **QETH** | 2 Resolve | Fires when an enemy dies within 8m that YOU did not kill — an ally's kill, an environmental death, or a monster infighting death. EventTarget = null; EventLocation = the death location; EventMagnitude by the victim's tier as with  |
| **VAHL** | 3 Resolve | Fires when an ALLY within 20m drops below 50% Health. 8s per-ally internal cooldown. EventTarget = the wounded ally; EventMagnitude = 1.0 + (their missing health fraction). |
| **BOR** | 2 Resolve | Fires when an ally lands a killing blow on an enemy you had contributed to — a combo-assist credit. EventTarget = null; EventLocation = the ally; EventMagnitude = 1.0, doubled to 2.0 if the kill came from a REACTION you set up. |
| **TUUR** | 2 Resolve | Fires on entering combat — first hostile contact after 10s of peace. EventTarget = the nearest hostile; EventMagnitude = 1.0, or 2.0 if the nearest hostile is Elite or better. |
| **LOK** | 1 Resolve | Fires on leaving combat — 10s with no hostile action given or received. EventTarget = null; EventMagnitude = 1.0. |
| **SHUL** | 2 Resolve | Fires when the weather CHANGES TO an authored state — the word is bound to one of Rain / Snow / Clear / Overcast at the moment you first learn it, and cannot be rebound. EventTarget = null; EventMagnitude = 1.0. |
| **NAHT** | 1 Resolve | Fires at nightfall or at daybreak — authored to one of the two when learned. EventTarget = null; EventMagnitude = 1.0. |
| **GRAV** | 1 Resolve | Fires on harvesting a resource node — Mining, Woodcutting, or Harvesting. EventTarget = null; EventLocation = the node; EventMagnitude = the node's quality tier (1.0 common ore/wood, up to 3.0 for rare veins). |
| **WEN** | 1 Resolve | Fires when you land a fish. EventTarget = null; EventMagnitude = the catch's rarity (1.0 common → 4.0 legendary catch). |
| **KAAL** | 1 Resolve | Fires on completing a craft, a cook, or an alchemy batch. EventTarget = null; EventMagnitude = the output item's rarity (Common 1.0 → Mythic 5.0). |
| **ZAHKRII** | 1 Resolve | Fires on equipping or swapping a weapon. 5s internal cooldown. EventTarget = null; EventMagnitude = the equipped weapon's rarity (Common 1.0 → Mythic 5.0). |
| **UND** | 2 Resolve | Fires the moment your Stamina reaches 0. 6s internal cooldown. EventTarget = null; EventMagnitude = 1.5. |
| **PAAZ** | 2 Resolve | Fires on acquiring an item of Epic rarity or better. EventTarget = null; EventMagnitude = Epic 1.0, Legendary 2.0, Mythic 4.0. |
| **MORO** | 3 Resolve | Fires when a Superior-or-better enemy comes within 15m. Once per enemy per combat. EventTarget = that enemy; EventMagnitude = Superior 1.0, Elite 1.5, Champion 2.0, Boss 3.0. |

### Modifier words

| Name | Resolve | What it does |
|---|---|---|
| **ROH** | 1 Resolve | Targets SELF. Duration 3s. MagnitudeScalar 1.0. No gates. EmptySetFallback: n/a (self always resolves). |
| **VAAK** | 2 Resolve | Targets SELF. Duration 10s. MagnitudeScalar 0.6. |
| **DIIN** | 3 Resolve | Targets SELF. Duration: until you take ANY damage, capped at 30s. MagnitudeScalar 1.4. |
| **KEST** | 1 Resolve | Targets SELF. Duration 0 (instant — one application, coerced to 1.0s for attribute payloads per rule G6). MagnitudeScalar 2.5. |
| **HAAS** | 4 Resolve | Targets SELF. Duration 6s per stack, refreshed on re-fire. Stacks to 5. MagnitudeScalar 0.35 per stack (1.75 at full stacks). |
| **TIID** | 4 Resolve | Targets SELF. Duration 3s, but the remaining duration DOUBLES each time the incantation re-fires within its own window, capped at 12s. MagnitudeScalar 0.8. |
| **SUL** | 2 Resolve | Targets THE EVENT TARGET. Duration 5s. MagnitudeScalar 1.0. EmptySetFallback: SILENT. |
| **MEY** | 1 Resolve | Targets THE EVENT TARGET. Duration 0 (instant). MagnitudeScalar 2.0. EmptySetFallback: SILENT. |
| **AAN** | 3 Resolve | Targets ALL ENEMIES within 6m of EventLocation. Duration 5s. MagnitudeScalar 0.5. EmptySetFallback: SILENT. |
| **VULON** | 4 Resolve | Targets ALL ENEMIES within 12m of EventLocation. Duration 8s. MagnitudeScalar 0.3. EmptySetFallback: SILENT. |
| **NAHKRIIN** | 2 Resolve | Targets THE NEAREST OTHER ACTOR — ally or enemy, whichever is physically closest, WITH NO FACTION CHECK. Duration 10s. MagnitudeScalar 1.2. EmptySetFallback: SILENT. |
| **QAHNAARIN** | 3 Resolve | Targets THE HIGHEST-TIER ENEMY within 20m (ties broken by current health). Duration 6s. MagnitudeScalar 1.1. EmptySetFallback: SILENT. |
| **GOL** | 4 Resolve | Targets ALL ALLIES within 15m, INCLUDING YOURSELF. Duration 6s. MagnitudeScalar 0.7. EmptySetFallback: n/a (you are always in the set). |
| **VIING** | 3 Resolve | Targets ALL ALLIES within 15m, EXCLUDING YOURSELF. Duration 8s. MagnitudeScalar 1.3. EmptySetFallback: SILENT. |
| **FEIM** | 3 Resolve | Targets SELF for 4s at MagnitudeScalar 1.0, AND applies the arithmetic INVERSE of the same payload to the EVENT TARGET for 4s. Sets bInverseOnEventTarget. EmptySetFallback for the inverse half: SILENT (the self half still lands). |
| **ZII** | 5 Resolve | Targets SELF. Duration: PERMANENT until you die, zone out, or unbind the incantation. Hard cap of ONE stack — re-firing does nothing. MagnitudeScalar 0.25. |
| **LAAS** | 3 Resolve | Targets SELF. Duration 5s. MagnitudeScalar scales inversely with your health: 0.5 at full HP, 1.0 at 60%, 2.0 at 20% or below. |
| **KRIID** | 3 Resolve | Targets SELF. Duration 5s. MagnitudeScalar scales with your CURRENT health: 2.0 at full HP, 1.0 at 60%, 0.5 at 20%. |
| **VEN** | 2 Resolve | Targets SELF. Duration 6s. MagnitudeScalar ×1.5 when the live weather matches this word's authored weather tag (Rain/Snow/Clear/Overcast, fixed at learn time), ×0.5 otherwise. |
| **SOS** | 2 Resolve | Targets SELF. Duration 8s. MagnitudeScalar ×2.0 at night, ×0.5 during the day. |
| **MID** | 3 Resolve | Targets SELF. Duration 5s. MagnitudeScalar = (number of DISTINCT status effects currently on the EVENT TARGET) × 1.0, capped at 4.0. If the event has no target, scalar is 0. |
| **NUS** | 2 Resolve | Targets SELF. Duration 5s. MagnitudeScalar 2.2. Hard 10s internal cooldown on the whole incantation. |
| **RII** | 4 Resolve | Targets SELF. Duration 20s. MagnitudeScalar 0.4. Additionally the payload RE-APPLIES as a pulse every 2s for the duration (10 pulses). |
| **DAAR** | 1 Resolve | Targets SELF. Duration 5s. MagnitudeScalar 1.0. Gate: only a 40% chance to resolve at all on any given fire. |
| **KAAZ** | 2 Resolve | Targets YOUR SUMMONED, RAISED, or TAMED creature (raised undead, tamed mount) if one exists. Duration 10s. MagnitudeScalar 1.5. EmptySetFallback: SILENT. |
| **ONIK** | 3 Resolve | Targets SELF. Duration 6s. MagnitudeScalar = (hostiles within 10m) × 0.35, capped at 5 hostiles (1.75). |
| **WULD** | 2 Resolve | Targets SELF. Duration 2s. MagnitudeScalar 3.0. |
| **PRUZAH** | 3 Resolve | Targets THE EVENT TARGET if it is an ALLY; otherwise targets SELF. Duration 8s. MagnitudeScalar 0.9. EmptySetFallback: CASTER. |

### Effect words

| Name | Resolve | What it does |
|---|---|---|
| **DA** | 1 Resolve | +10% Armor (multiplied by the resolution scalar) for the resolved duration. TargetDomain: AnyASC. |
| **KRO** | 2 Resolve | +12% Power. TargetDomain: AnyASC. |
| **HAH** | 3 Resolve | +15% AttackSpeed. TargetDomain: AnyASC. |
| **ZIIL** | 3 Resolve | +0.08 CriticalHitChance (a flat +8 percentage points on the [0,1] fraction). TargetDomain: AnyASC. |
| **RUTH** | 3 Resolve | +25% CriticalHitDamage. TargetDomain: AnyASC. |
| **MUL** | 4 Resolve | +10% OutgoingDamageMultiplier. TargetDomain: AnyASC. |
| **NAAL** | 4 Resolve | −8% IncomingDamageMultiplier. TargetDomain: AnyASC. |
| **AHRK** | 3 Resolve | +20% MaxShield AND instantly refills Shield to the new maximum. TargetDomain: AnyASC. |
| **GEIN** | 2 Resolve | +200% ShieldRegenRate. TargetDomain: AnyASC. |
| **QO** | 2 Resolve | +0.15 ApplyBurnOnHitChance. TargetDomain: AnyASC. |
| **SLEN** | 2 Resolve | +0.15 ApplyBleedOnHitChance. TargetDomain: AnyASC. |
| **VOKUL** | 2 Resolve | +0.15 ApplyPoisonOnHitChance. TargetDomain: AnyASC. |
| **IIZ** | 2 Resolve | +0.15 ApplyFreezeOnHitChance. TargetDomain: AnyASC. |
| **STRUN** | 2 Resolve | +0.15 ApplyStunOnHitChance. TargetDomain: AnyASC. |
| **VUR** | 1 Resolve | +0.15 ApplySlowOnHitChance. TargetDomain: AnyASC. |
| **FAAS** | 2 Resolve | +0.15 ApplyTerrifyOnHitChance. TargetDomain: AnyASC. |
| **AAV** | 2 Resolve | +0.20 ApplyWeakenOnHitChance. TargetDomain: AnyASC. |
| **GRAH** | 3 Resolve | +25% IncreasedDamageToEnemiesUnderStatusEffects. TargetDomain: AnyASC. |
| **HIN** | 2 Resolve | +20% DecreasedDamageFromEnemiesUnderStatusEffects. TargetDomain: AnyASC. |
| **HEIM** | 3 Resolve | Instantly heal 6% of MaxHealth. Built-in 1.0s internal cooldown per source. TargetDomain: AnyASC. |
| **VOKUN** | 2 Resolve | +HealthRegenRate equal to 1.5% of MaxHealth per second. TargetDomain: AnyASC. |
| **SAHLO** | 3 Resolve | +30% LifePerHit and +100% LifePerKill. TargetDomain: AnyASC. |
| **TAHROD** | 4 Resolve | +0.20 DodgeChance. TargetDomain: AnyASC. |
| **SHAAN** | 2 Resolve | +40% StaminaRegenRate and +25% StaminaCostReduction. TargetDomain: PlayerOnly. |
| **BEX** | 4 Resolve | +15% CooldownReduction, respecting the MaxCooldownReduction cap. TargetDomain: PlayerOnly. |
| **FEN** | 2 Resolve | +25% BonusSkillDamage. TargetDomain: PlayerOnly. |
| **LOT** | 3 Resolve | +20% to the bonus-damage attribute matching your CURRENTLY EQUIPPED weapon family — BonusSwordDamage, BonusAxeDamage, BonusDaggerDamage, BonusSickleDamage, BonusSpearDamage, or BonusHammerDamage. TargetDomain: PlayerOnly. |
| **TOOR** | 3 Resolve | DETONATE: instantly add 40 buildup of a status the target ALREADY carries (highest current buildup chosen). Does NOT apply a new status. TargetDomain: AnyASC. |
| **SIL** | 2 Resolve | Instantly apply 35 Frost buildup (Slow). TargetDomain: AnyASC. |
| **YOR** | 5 Resolve | Deal damage equal to 8% of the target's CURRENT health as unmitigated fire (ignores Armor and resistances). Does not apply Burn. TargetDomain: AnyASC. |
| **NIR** | 2 Resolve | +25% BonusDamageToSuperiorEnemies. TargetDomain: PlayerOnly. |
| **ZOK** | 1 Resolve | +12% BonusSprintSpeed. TargetDomain: PlayerOnly. |
| **GAAN** | 3 Resolve | DRAIN: remove 15 Stamina from the target and grant the same amount to the caster. If the target has no stamina pool, deal 5% of the caster's MaxHealth as damage to it instead. TargetDomain: AnyASC. |
| **DREM** | 3 Resolve | CLEANSE: remove one status effect from the target (lowest remaining duration first) and grant +25 to the matching *Resistance for the duration. TargetDomain: AnyASC. |
| **UNSLAAD** | 4 Resolve | +8% MaxHealth AND immediately heal for the added amount, so the new health is real. TargetDomain: AnyASC. |
| **RAAN** | 2 Resolve | TAUNT: forces the target's aggro onto the caster for the duration, and grants the CASTER +15% Armor while it holds. TargetDomain: AnyASC (enemy-intended). |
| **ZAAM** | 3 Resolve | MARK: while it holds, ALL ALLIES (including you) deal +10% OutgoingDamageMultiplier against the marked target. TargetDomain: AnyASC (enemy-intended). |
| **SOVN** | 4 Resolve | While this effect is active, REFUND 2 Resolve to your free pool (raising your reservation headroom). TargetDomain: SelfOnly. |
| **VOKRII** | 2 Resolve | Doubles the status buildup DECAY rate on the target, from 6/sec to 12/sec. TargetDomain: AnyASC. |
| **HOKORON** | 3 Resolve | +20% ItemRarityFind and +15% ItemQuantityFind. TargetDomain: PlayerOnly. |
| **KEIZAAL** | 2 Resolve | +25% ProficiencyXPBonus. TargetDomain: PlayerOnly. |

**NEEDS REVIEW — `FAAS` and `AAV` cannot pay out.** They raise `ApplyTerrifyOnHitChance` and
`ApplyWeakenOnHitChance`, and those two attributes do exist, but there is no `Status.Type.Terrify` and no
`Status.Type.Weaken` to apply — the appliable set is exactly Bleed, Burn, Freeze, Poison, Slow, Stun.
`GAS.Debuff.Terrified` and `GAS.Debuff.Weakened` are readable tags with no applier. The worked spell
**TUUR GOL FAAS — "Rout"** below inherits the same gap. Either the statuses get added or these two words need
different payloads.

**NEEDS REVIEW — `YOR` names a damage type.** "unmitigated fire" has nothing behind it: `GAS.DamageType` and
`Damage` are both empty tag roots, so no damage-type taxonomy exists to write against.

### Worked spells

| Name                                            | Resolve                           | What it does                                                                                                                                                                                                                           |
| ----------------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FUS ROH DA — "Kill, then Stand"**             | 3 Resolve (1+1+1)                 | On kill (FUS) → self for 3s (ROH, ×1.0) → +10% Armor (DA), multiplied by the victim's tier magnitude: +10% off a Normal, +50% off a Boss. The tutorial incantation; the one the game teaches you.                                      |
| **RAAK VAAK MUL — "Reaction Tithe"**            | 9 Resolve (3+2+4)                 | On triggering a reaction (RAAK, EventMagnitude = the reaction multiplier) → self for 10s (VAAK, ×0.6) → +10% OutgoingDamageMultiplier. Final: +10% × 0.6 × reaction multiplier — roughly +7% off a Toxic Bloom, +10% off a Rupture, +1 |
| **ZUN MID GRAH — "The Compounding"**            | 8 Resolve (2+3+3)                 | On applying a status (ZUN) → self for 5s, scalar = the number of DISTINCT statuses on that target, capped at 4.0 (MID) → +25% IncreasedDamageToEnemiesUnderStatusEffects. At four statuses: +100%. At one status: +25%. Against a clea |
| **YOL KEST HEIM — "Ember's Mercy"**             | 6 Resolve (2+1+3)                 | On each Burn tick you caused (YOL, EventMagnitude 0.5) → self, instant (KEST, ×2.5) → heal 6% MaxHealth. Final: 6% × 2.5 × 0.5 = 7.5% MaxHealth per fire, throttled by HEIM's 1s internal cooldown, so up to ~7.5% MaxHealth per secon |
| **VOTH NAHKRIIN DA — "The Gift" (TRAP)**        | 4 Resolve (1+2+1)                 | On taking damage (VOTH, EventTarget = your attacker) → the nearest other actor, ally OR enemy, for 10s at ×1.2 (NAHKRIIN, no faction check) → +10% Armor. RESULT IN SOLO PLAY: when you get hurt, the enemy hitting you gains +12% Arm |
| **VAHL VIING SAHLO — "The Empty Vow" (TRAP)**   | 9 Resolve (3+3+3)                 | On an ally within 20m dropping below 50% health (VAHL) → all allies within 15m EXCLUDING you, 8s, ×1.3 (VIING) → +30% LifePerHit and +100% LifePerKill. RESULT IN SOLO PLAY: the event never fires, and even if it did the target set  |
| **MORO VULON QO — "Warding the Pack" (TRAP)**   | 9 Resolve (3+4+2)                 | When a Superior-or-better enemy comes within 15m (MORO, EventTarget = that enemy, magnitude up to 3.0) → ALL ENEMIES within 12m for 8s at ×0.3 (VULON) → +0.15 ApplyBurnOnHitChance. RESULT: every enemy in a 12-metre sphere gains a  |
| **TUUR GOL FAAS — "Rout" (SOFT TRAP)**          | 8 Resolve (2+4+2)                 | On entering combat (TUUR, ×2.0 if the nearest hostile is Elite+) → all allies within 15m including you, 6s, ×0.7 (GOL) → +0.15 ApplyTerrifyOnHitChance, so ~+10.5% (or +21% against an Elite opener). The effect works exactly as desc |
| **KRAHN NUS TOOR — "Fracture"**                 | 7 Resolve (2+2+3)                 | On a critical hit (KRAHN, EventMagnitude = crit ÷ average hit, typically 1.5–3.0) → self, 5s window, ×2.2, 10s incantation cooldown (NUS) → detonate: add 40 buildup to the target's highest existing status. Final: roughly 88–130 bu |
| **QETH GOL AHRK — "Kinship"**                   | 9 Resolve (2+4+3)                 | When an enemy dies within 8m that YOU did not kill (QETH, tier magnitude 1.0–5.0) → all allies within 15m including you, 6s, ×0.7 (GOL) → +20% MaxShield and instant refill. Final: +14% MaxShield to the whole party off a Normal kil |
| **GRAV KEST HOKORON — "The Prospector's Word"** | 5 Resolve (1+1+3)                 | On harvesting a resource node (GRAV, EventMagnitude = node quality 1.0–3.0) → self, instant (KEST, ×2.5) → +20% ItemRarityFind and +15% ItemQuantityFind, coerced to a 1.0s window by rule G6 — which is precisely the window in which |
| **WEN VAAK KEIZAAL — "The Angler's Patience"**  | 5 Resolve (1+2+2)                 | On landing a fish (WEN, EventMagnitude = catch rarity 1.0–4.0) → self for 10s (VAAK, ×0.6) → +25% ProficiencyXPBonus. Final: +15% for 10s off a common catch, +60% for 10s off a legendary one. Chain-casting keeps it near-permanent. |
| **SHUL VEN QO — "Sunwake" (HARMONY)**           | 5 Resolve (2+2+2 = 6, −1 Harmony) | When the weather turns CLEAR (SHUL, authored to Clear) → self for 6s, ×1.5 because the weather matches (VEN, authored to Clear) → +0.15 ApplyBurnOnHitChance. Final: +0.225 burn chance for 6s, on top of Clear weather's own burn ×1. |
| **UND WULD SHAAN — "Second Wind"**              | 6 Resolve (2+2+2)                 | The instant your Stamina hits 0 (UND, EventMagnitude 1.5, 6s ICD) → self for 2s, ×3.0 (WULD) → +40% StaminaRegenRate and +25% StaminaCostReduction. Final: +180% regen and +112% cost reduction for two seconds, every time you bottom |

### Data model

MINIMAL DATA MODEL (three new DataAssets, one component, two POD structs, one pure resolver — deliberately mirroring the existing FMythicTriggerSpec/FMythicTriggerGate and FMythicReactionResolver split so the same authoring model covers gear procs and player spells).

CONVENTION FOR needs_new_code IN THIS DOC: false = the word is PURE DATA once the core system below exists (it binds to an existing GAS_EVENT_* tag or an existing attribute in MythicAttributeSet_*). true = the word additionally needs a NEW broadcast/hook or a NEW payload verb. The core system itself is of course all new.

1) UMythicIncantationWord : UDataAsset — one word.
   - FGameplayTag WordTag (Witchcraft.Word.Event.Fus / .Modifier.Roh / .Effect.Da) — stable identity, save key.
   - EMythicWordClass WordClass { Event, Modifier, Effect } — VISIBLE to the player pre-discovery.
   - FText DisplayName; TSoftObjectPtr<UTexture2D> Icon; FText HiddenDescription (revealed on first fire).
   - int32 ResolveCost; FGameplayTagContainer ThemeTags (Witchcraft.Theme.Fire/Frost/Blood/Beast/Sky/Toil/Bond/Void) — ThemeTags drive the Whisper hint AND the Harmony discount.
   - FText WhisperHint (one word, shown pre-discovery).
   - Union-by-class payload structs below; only the one matching WordClass is authored.

2) FMythicIncantEventSpec (on Event words)
   - FGameplayTag TriggerEvent — an existing GAS_EVENT_* where possible (KILL, DMG_DELIVERED, DMG_RECEIVED, ITEM_EQUIPPED, ITEM_ACQUIRED, HEAL_*), else a NEW Witchcraft.Event.* tag broadcast by the systems listed under "new broadcasts" below.
   - FGameplayTagQuery EventGateQuery (weapon family, crit, status type, reaction identity, enemy tier) — reuse FMythicTriggerGate::ShouldFire verbatim for gating.
   - EMythicEventTargetSource { None, DamageTarget, Attacker, DeathLocation, NearestHostile, WoundedAlly } — how EventTarget is filled.
   - EMythicMagnitudeSource { Fixed, EnemyTier, DamageFraction, CritRatio, ItemRarity, NodeQuality, ReactionMultiplier, BuildupFraction, SkillCooldown } + float FixedMagnitude.
   - float InternalCooldownSeconds; FGameplayTag AuthoredVariantTag (for SHUL/NAHT/VEN, fixed at learn time).

3) FMythicIncantModifierSpec (on Modifier words)
   - EMythicIncantTargetSet { Self, EventTarget, AlliesInclSelf, AlliesExclSelf, EnemiesInRadius, NearestActorNoFaction, HighestTierEnemy, OwnedCreature } + float Radius.
   - float DurationSeconds (0 = instant); EMythicDurationMode { Fixed, UntilDamaged, Permanent, DoublingOnRefire }.
   -

**NEEDS REVIEW — the text stops here.** Item 3 breaks off mid-list and items 4 onward were never written. Nothing
in the wiki carries the rest.

**Tag shape is wrong.** This proposes `Witchcraft.Word.Event.Fus` / `.Modifier.Roh` / `.Effect.Da`. The registered
tags are **flat** — `Witchcraft.Word.<Name>`, 35 of them in `DefaultGameplayTags.ini`, with the word class held on
the `INC_*` asset rather than in the tag. A gate written against `Witchcraft.Word.Event.*` matches nothing.

## Related

[[Build Systems]] · [[Rune]] · [[Ability]] · [[Proficiencies]] · [[Reactions and Status Combos]]
