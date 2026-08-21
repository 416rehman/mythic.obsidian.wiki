#world

# Regions

## The rule: no level-gated regions

The old design had 15 regions with level bands (1–10, 11–20, …), regions upscaling to the
player, and a region going quiet once you cleared its dungeon. That is scrapped. It was
MMO-brained, it made the map a corridor, and it does not even work any more — there is no
generic XP to gate on (see [[Level]]).

What we want instead is what Crimson Desert and RDR2 do: **the world is open from minute one,
and danger is a property of the place, not of you.** You can walk into the worst country in
the game on your first day. It will kill you. Nothing stops you trying.

A region is dangerous because of what lives there and who holds it. Not because of a number
attached to your character.

---

## Danger is emergent, not authored

Every cell in the world earns a danger tier from two live signals:

1. **How far it is from the safe civilisation core.** Danger rises with distance from the
   capital. Capitals and player safe zones are always Safe.
2. **How strongly a hostile faction holds it.** A contested or enemy-held cell gets more
   dangerous the stronger that presence is.

Five tiers: **Safe · Low · Moderate · High · Extreme**.

Because both inputs are live, **the danger map moves**. Push a faction back and the country
behind you gets safer. Lose a settlement and the roads near it get worse. The map is a
readout of the war, not a set of labels.

This is the part that makes the world feel like a place rather than a difficulty select.

### What danger actually changes

- **Elite affix budget.** Enemies buy their affixes from a budget that widens one step per
  danger tier. The same Champion is genuinely nastier on the frontier than beside a capital.
- **Encounter mix and frequency.**
- **A warning when you cross into worse country** — a per-player cue fires on a tier rise, so
  you feel the border without a loading screen or a level label.

---

## Three difficulty axes, none of them your level

| Axis | Set by | What it means |
|---|---|---|
| **Where you are** | the world | Frontier is deadly on day one and still deadly at max proficiency. |
| **What you have done** | you | Reputation, vendettas, crime notoriety, and the value of the cargo you are hauling all raise the heat on you specifically. |
| **World Tier** | the host, opt-in | A global multiplier on enemy health and damage, paired with better drop rates. |

**World Tier is the Diablo 4 knob and it is a choice.** The world never quietly upscales
behind your back. When the game gets easy you choose to make it harder, and you get paid more
for it. That keeps the "am I strong now?" question answerable — if the frontier stopped
killing you, you actually got stronger, and that means something.

Ambient danger already combines: **who you are** (reputation and vendetta), **what you are
carrying** (cargo heat), and **what you just survived** (the pacing director, below).

---

## Co-op: whose progression do we scale to?

**Nobody's.** That is the whole answer, and it falls out of the rule above.

Nothing in the world scales to any player's proficiency or level. So the question "do we use
the host's level or the average?" never comes up. A brand-new player can join a veteran's game
and the world does not shift under either of them.

What *does* scale for co-op:

- **Party size.** Enemy health and damage rise per extra member, so four people do not trivialise
  a fight built for one. This is about headcount, not power.
- **World Tier**, which is a session setting the host picks.

The new player is weaker than the veteran, and that is fine and correct — they are weaker
because they have fewer proficiencies, worse gear and fewer runes, not because the game
labelled them. They contribute by doing things a weaker character can do: setting up statuses
for the veteran to detonate (see [[Reactions and Status Combos]]), gathering, carrying,
scouting. The co-op combo assist exists exactly so a lower-power player has a real job in a
fight.

---

## Regions are not "cleared"

Killing a boss should not switch a region off. An empty region is a dead region, and it turns
the map into a checklist.

Instead a region **changes hands**. Territory is held by factions, and control moves. Taking a
region means:

- patrols in those cells become friendly instead of hostile,
- the danger tier drops because hostile control strength drops,
- prices, contracts and safe travel improve,
- and you can build there.

It can be taken back. That is the difference between clearing a level and holding ground.

Dungeons stay as authored set-pieces with a one-time first-clear reward and repeatable runs
afterward, rather than being the off-switch for a whole region.

---

## What a region is made of

Author these per region. None of them is a level.

- **Identity** — climate, biome, terrain, palette.
- **Who holds it** — the controlling faction, which feeds danger and patrols.
- **Ecology** — which species live there, predators and prey, what can be hunted or harvested.
- **Resources** — what you can only get here. This is the real reason to go somewhere dangerous.
- **Landmarks** — dungeons, ruins, shrines, POIs, secrets.
- **Settlements** — the safe anchors, and the things worth defending.

The pull to a dangerous region should always be **a resource or a story you cannot get
elsewhere**, never "you are level 40 now, go to the level 40 zone".

---

## Reading danger without a number

Players need to know they are somewhere bad before it kills them. The signals should be
diegetic:

- terrain and weather turning hostile,
- corpses, wrecked carts, abandoned camps,
- the ambient tier-rise cue when you cross a border,
- NPCs warning you, or refusing to travel with you,
- more elite affixes visible on the enemies you can see from a distance.

No level labels on enemies, and no zone-level text on the map.

---

## The pacing director — the world breathes

The world does not spawn at a flat rate. A server-side director tracks party tension and moves
through **BuildUp → Peak → SustainPeak → Relax → Rest**, publishing one spawn-intensity
multiplier.

Two systems use it:

- **Ambient population** — the spawner scales its per-tick budget by it.
- **Encounters** — the encounter director multiplies each template's spawn probability by it,
  applied last so it modulates everything else.

Peak crowds the world. Rest thins it, so a party that just survived something gets room to
breathe instead of being immediately re-engaged. The multiplier is clamped, and the spawn
budget is floored at 1, so the world never fully empties.

---

## Still to do

- The 15 named regions have no home. They are not in [[Governments]] — that note holds three
  *design-only* governments and no region list at all. Wherever they end up, they need describing
  by identity, ecology and resources instead of level bands.
- The three governments in [[Governments]] are **not** the three factions the build actually runs.
  Live is Azrian Republic, Blackrose Company and Freehands (`DA_FactionDatabaseSettings`); only
  `Faction.AzrianRepublic` is a registered tag. Faction-held territory — the input this whole
  danger model reads — resolves against those, not against Aurelia / Vale / Tarsis.
- Only one settlement is currently live; a second exists but has an invalid faction tag and
  never populates.
- Region-unique resources are the main missing pull. Without them, danger has no reward and
  players will simply stay in safe country.

## Related

[[Level]] · [[NPC]] · [[Enemies]] · [[Governments]] · [[Crime and Reputation]] ·
[[Reactions and Status Combos]] · [[Weather and Combat]] · [[Death]]

## The territory grid must match the world — fixed 2026-08-18

`DA_TerritoryGridSettings` drives the world map, the faction territory simulation, and the HUD compass (via
`MythicWarMap::NormalizedToWorld`). All three read the same grid.

| | value |
|---|---|
| GridWidth / GridHeight | 128 x 128 |
| WorldOrigin | (-63700, -63690) — the island's minimum corner |
| CellWorldSize | **1000** (was 5000) |

At 5000 the grid covered **640,000** units while IslandMap spans only about **127,500**, so the world sat in the
first fifth of the grid and every map marker and territory region bunched into the bottom-left corner. At 1000 the
grid spans -63,700 → +64,300 and matches the island.

**Cell count is unchanged**, so the territory sim costs the same — the cells simply stop covering empty space.

**If the island is ever resized, this asset must be resized with it.** `WorldOrigin` is the bottom-left corner, not
the centre, and `GridWidth * CellWorldSize` must cover the full span.

### The war map draws faction control, not terrain

`FMythicWarMapStyle::UnclaimedColor` is `FColor(0,0,0,0)` — **transparent by design**. The texture carries faction
colours and border shading only; the parchment behind it is the widget's own background. Unclaimed land is *meant*
to read as bare.

So the Map page is a war map ("Powers of the World"), not a topographic one. The island's shape is not drawn
anywhere — that wants **map artwork**, or a biome underlay.

**The biome layer is the cheap option.** `UMythicTerritoryGrid::GetBiomeAtCell` is pure and lock-free (a
deterministic function of cell + world seed, so clients need no replication), and biome already drives creature
spawning, patrol strength, region naming and activity eligibility. Tinting unclaimed cells by biome would make the
map readable *and* truthful about where wildlife lives. It needs a colour palette, which does not exist yet.
