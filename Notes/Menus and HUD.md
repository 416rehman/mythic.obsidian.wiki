#ui

# Menus and HUD

Live since 2026-08-17.

One shell holds every menu screen. There is no second inventory, no separate stats window. You
learn one screen.

## Getting in and out

| Key | Pad | Does |
|---|---|---|
| Tab | View | Opens the shell on the leftmost tab |
| I or C | D-Pad Up | Straight to Character |
| Q / E | LB / RB | Previous / next tab, wrapping both ways |
| M, J, K, V, B | — | Map, Journal, Skills, Witchcraft, Crafting |
| Esc | Start | Closes the menu; opens the pause screen when nothing is open |

Q and E stay free for [[Ability|abilities]] during play. The tab-cycle binding lives on the shell,
not the HUD, so CommonUI only listens for those keys while the menu is actually up.

## The tabs

Character, [[Ability|Abilities]], [[Rune|Runes]], Sockets, Skills ([[Proficiencies]]),
[[Incantations|Witchcraft]], [[Crafting]], Map, Journal.

Three of those names are easy to confuse, so they are kept apart deliberately:

| Tab | Is |
|---|---|
| **Abilities** | what sits on Q and E |
| **Runes** | the character's own passive slots |
| **Sockets** | gems and runewords set into an item |
| **Skills** | [[Proficiencies|proficiency]] tracks — Mining, Crafting, and the rest |

Build first, then world. Character and Runes are about what you *are*; Map and Journal are about
where you are and what you owe someone.

Settings is deliberately **not** a tab. It lives on the pause screen, because changing the
resolution is not part of the character fantasy the rest of the menu describes.

Adding a screen is a row in the shell's `Pages` array — an id, a label, and a widget class. It
gets a tab, controller navigation and activation lifecycle for free. A page can carry a
`RequiredUnlockTag`, in which case a locked system shows no tab at all rather than a tab that
explains itself away.

## Runes tab

Your socketed gear on the left, your loose gems on the right. Pick a gem, click an empty socket to
set it. Click a filled socket to pull the gem back out.

The runeword line under each item updates as you go, which is what makes the **order** of gems
worth thinking about instead of something you do without looking. See [[Rune]].

Every change goes through the server. The panel shows state and sends requests; it never decides
anything itself.

## Rules for anyone adding a screen

These are not style preferences. Each one is a bug we already hit.

- **A page must not dictate the input config.** Set `bSupportsActivationFocus = false` on it.
  CommonUI asks the leaf-most focus candidate what input mode to use, and a page with no opinion
  does not inherit — it resets to the default and takes the cursor away.
- **Register tabs from `NativeConstruct`, not `NativeOnInitialized`.** The tab list builds its
  button group in its own `NativeOnInitialized`, which runs later, so registering early fails
  silently and the strip comes up empty.
- **A brush with no texture and `DrawAs=Image` draws nothing.** Use `RoundedBox` for solid fills.
- **Tab buttons are not bound-action buttons.** A `CommonBoundActionButton` drives its own label
  from the action it is bound to, so using one as a tab makes every tab read "Text Block".
- **Pool and re-text.** Nothing creates a widget while a screen is open. See
  [[Performance Architecture]].
- **Registering tabs must be re-entrant.** The shell is torn down and rebuilt each time it opens,
  and the tab list loses its buttons with it. Registration behind a once-only flag gives you a
  full strip the first time and an empty one every time after.
- **Never show a prompt with `CommonActionWidget`.** It only resolves icons from DataTable rows,
  and our UI actions are tags in the ini. It silently collapses. Use `UMythicInputGlyph`.
- **`bDisplayInActionBar` on a widget overrides every binding beneath it.** It force-promotes each
  one into the action bar regardless of what that binding asked for. Leave it false and let each
  binding decide.

## HUD

Notices funnel through one stream rather than each event growing its own hook: a feed for small
things ("+1 Wood"), banners for beats worth stopping on, and a persistent objective tracker where
only completed rows count down.

Everything non-interactive is `HitTestInvisible`, and nothing on the HUD ticks.

## Input prompts

Every prompt in the game resolves through **`UMythicInputGlyph`**. It reads the key straight off the
live binding, or off the action tag in `CommonUIInputSettings` when there is no handle, so the glyph
and the key physically cannot disagree — there is no second table to keep in step. It repaints when
the player changes device and never on tick.

The art lives in two `CommonInputBaseControllerData` assets, `CUI_MnKBrushes` and
`CUI_GenericGamepadBrushes`. Their brush `ImageSize` is **real pixels at a 34px height**, not an
aspect ratio. This matters: an `SImage` draws at the brush's image size, so a table authored as
`1x1` renders every keyboard prompt one pixel wide.

CommonUI's own `CommonActionWidget` cannot work here. It resolves icons only from
`CommonInputActionDataBase` DataTable rows, and our actions are tags, so it always finds nothing and
collapses itself.

## Menu shell

Tab opens it on the leftmost page. Q/E — LB/RB on a pad — walk the strip, and the two glyphs that
show which key bracket the strip itself: previous on the far left, next on the far right. Each
system also has its own key that lands straight on its page.

**Character holds the inventory.** Not a copy of it — the same widget the HUD owns. The HUD builds it
once and hands it its view model; anything built fresh inside a menu page never gets that call and
comes up empty. So the page borrows the working one when it opens and hands it back, closed, when it
closes. One inventory, one view model, one pool of slot widgets.

There is no crafting page. Crafting happens at a station, because a station is a thing in the world
you had to build or find: recipes match against a station's own tags, homestead tiers grant those
tags as they are built, and raid damage takes them away. A menu tab would have thrown all of that
away for a shortcut. See [[Crafting]].

## Vital orbs

Health and stamina are liquid-filled glass orbs, driven by one material — `M_UI_VitalOrb`, a single
Custom HLSL node with no texture reads. The surface is two counter-scrolling sines, the light inside
is three more beating against each other, and there is a bright meniscus where the liquid meets air.

The orb reacts to what happens to you rather than just reporting a number:

| State | Reads as | Driven by |
|---|---|---|
| Hit | Red flash through the liquid, fading in about a third of a second | `HitFlash`, set on damage |
| Healed | Liquid brightens and bubbles rise | `HealGlow`, set on a jump of 6% or more |
| Delayed damage | A darker band drains down from where you were | `ChipPercent` |
| Low | Slow pulse | Computed **in the shader** from `Percent` — costs nothing |

The 6% floor on the heal glow is what keeps stamina's constant trickle from pinning the effect on.
Only the hit, heal and chip states need the CPU, and their timer stops itself the moment all three
have settled; the orbs are marked volatile only for that window. See [[Performance Architecture]].
