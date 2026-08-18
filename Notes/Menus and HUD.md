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

## HUD

Notices funnel through one stream rather than each event growing its own hook: a feed for small
things ("+1 Wood"), banners for beats worth stopping on, and a persistent objective tracker where
only completed rows count down.

Everything non-interactive is `HitTestInvisible`, and nothing on the HUD ticks.
