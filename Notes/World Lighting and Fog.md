# World Lighting and Fog

How `IslandMap_WP` is lit, and the one setting that can make all of it look broken at once.

## The near clip plane

`Config/DefaultEngine.ini`, `[/Script/Engine.Engine]`:

```
NearClipPlane=10.000000
```

**Never set this to 0.** A zero near plane makes the projection matrix degenerate. Depth precision collapses, depth
testing stops working, and every object renders **see-through with whatever is behind it drawing on top**.

It does not look like a depth bug. It looks like broken fog, broken exposure, broken materials, a broken Nanite
landscape and a broken sky atmosphere, all at once — and each of those has a plausible suspect sitting right next to
it. Two details that mislead badly:

- Terrain still reports collision hits from `trace_world` while drawing nothing.
- Screen-space traces report "no solid surface" exactly where world traces succeed.

**Confirm it in one step:** drop `/Engine/BasicShapes/Cube` with the default material in front of the camera. A stock
opaque cube rendering translucent, with editor wireframes showing through it, is the near plane — not the content.

**And read the config diff first.** `git diff -- Config/DefaultEngine.ini` finds this in seconds. The line is not in
git HEAD; it gets written when the editor rewrites the `[/Script/Engine.Engine]` section after a Project Settings
change, such as pointing `GameUserSettingsClassName` at `MythicUserSettings`.

This cost four iterations of chasing fog, atmosphere, exposure, water, clouds and Nanite. Every "fix" from those
passes was a compensating hack and all of them were reverted.

## The authored values are correct

With the near plane right, none of this needs adjusting:

| Thing | Value |
|---|---|
| Height fog | density 0.02, falloff 0.2, `StartDistance` 0, `FogMaxOpacity` 1, actor at Z −8,465 |
| Weather fog | Clear 0.01–0.015 … Snow 0.07–0.20, falloff 0.2 |
| SkyAtmosphere | `PlanetTopAtAbsoluteWorldOrigin`, world origin, `BottomRadius` 100 |
| Landscape | Nanite **enabled** |
| Exposure | `r.EyeAdaptationQuality=0`, `r.DefaultFeature.AutoExposure=0`, `ExtendDefaultLuminanceRange=True` |

## The world does not sit at the origin

`IslandMap_WP` is built far below world zero. Measured from real actors:

| Thing | Z |
|---|---|
| Playable ground | **≈ −13,400** |
| Landscape actor pivot | +100 (the pivot is *not* the surface) |
| Landscape proxy bounds | −23,268 … +100 |
| Ocean surface | ≈ −21,276 (below the terrain, so nothing is submerged) |

The island spans X/Y −63,700 … +63,800, about 1.27 km across. This is worth knowing when placing things, but it is
**not** a problem and needs no compensation. The fog and atmosphere handle it fine.

## The lights

Two directional lights, both owned by `MythicEnvironmentController`:

- **`DirectionalLight_1`** — the sun. Atmosphere sun light index **0**, intensity 10. The controller drives its
  *pitch* across the day (`GetSunPositionForCurrentTime` maps a day onto 90°…449.9°), so it rises and sets on its
  own and needs no intensity ramp.
- **`DirectionalLight_0`** — the moon. Atmosphere sun light index **1**. Fixed −30° pitch, so it *does* need an
  intensity ramp, and the controller fades it between 0 and the value cached at BeginPlay.

The moon's authored intensity is **0**, so nights get no moonlight. Worth a decision: either that is deliberate
(dark nights, torches matter) or it wants a real value.

There is a load-bearing clamp on the moon ramp. An older version stepped past zero and parked the moon at a small
**negative** intensity; because it is registered as an atmosphere sun light, the sky integrated negative radiance,
ambient collapsed, and the world went black at noon. Do not remove that clamp.

## The weather system owns the fog at runtime

`MythicEnvironmentController` ticks in the editor as well as at runtime and writes `FogDensity` and
`FogHeightFalloff` straight from the active `Weather_*` asset on every update. Editing the fog actor alone does not
hold — it is overwritten within seconds. Change the weather assets.

## Measurement trap when testing any of this

`CaptureViewport` called in the **same** tool script as a property write returns the **previous** frame. Lights,
atmosphere and visibility need a tick to reach the render thread; only post-process values apply the same frame.

This produces byte-identical "no change" readings that are really stale frames. **Set in one MCP call, capture in
the next.** Two byte-identical measurements mean a stale frame, not no effect.

Desktop screenshots have the same trap for a different reason: the editor throttles rendering when it is not the
foreground window, and Windows often refuses a foreground steal from a background process.

## Open

~~`r.AntiAliasingMethod=0` in the `[SystemSettings]` block is None, while the committed config had TSR and the
settings menu offers an anti-aliasing row that cannot take effect against a SystemSettings write. Owner decision.~~

**Corrected 2026-08-20 — the line is gone.** `r.AntiAliasingMethod` no longer appears anywhere in `Config/`.
The `[SystemSettings]` block still carries the three-line *comment* about it, so a reader of the ini will think
the override is present when it is not. Anti-aliasing now falls through to the engine default, which means the
settings menu's anti-aliasing row is no longer being fought by a SystemSettings write. **NEEDS REVIEW** —
whether the row actually drives anything was not tested, and the orphaned comment in `DefaultEngine.ini` should
be removed by whoever owns that file.

See [[Weather and Combat]] for what weather does to gameplay, and [[Performance Architecture]] for the budget these
settings protect.
