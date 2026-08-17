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
how many you can keep active at once. Resolve comes from levelling and from [[Rune|Runes]] — the
`Attuned` rune grants +3.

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

## Where words come from

- **Ancient Tomes** and **Shrines**.
- Loot and NPC drops.
- Word fragments are **targeted** — a given word only drops from a specific source, so hunting a
  word is a real goal.

Words are unlocked **permanently** once read.

---

## Example word tables

These are the current draft, not the full list. The full exhaustive set is in design.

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

- All incantations share a **5 second cooldown**.
- A nonsense combination still resolves to something. It is never a no-op, because a no-op teaches
  the player nothing.

---

## How it connects

- **[[Reactions and Status Combos|Reactions]]** — an effect word that applies a status turns an
  incantation into a combo opener.
- **[[Rune|Runes]]** — `Attuned` buys Resolve, which buys spell capacity. A rune slot spent on
  Resolve is a real trade against a combat rune.
- **[[Proficiencies]]** — Resolve capacity is a natural milestone reward.
- **Co-op** — a modifier that targets an ally makes incantations a support tool.

## Still to build

Everything. There is a `Resolve` attribute and nothing else. No word assets, no grammar
resolution, no UI. The full word lists are being designed now.

## Related

[[Build Systems]] · [[Rune]] · [[Ability]] · [[Proficiencies]] · [[Reactions and Status Combos]]
