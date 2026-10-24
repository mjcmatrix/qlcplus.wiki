# 3D View

Rendering, lighting realism, custom scene items and selection handling. Entries marked ✅ are merged upstream; the rest are fork-only unless noted.

*Left to right: mainline QLC+ (with the stage curtain PR); this fork with Lumens on, Fixture light 100%, Beam edge softness 100%, Ambient light 2%; a photo of the venue. The fork's view combines several settings; see each entry.*

![Mainline QLC+'s 3D view of a real venue, the fork's view of the same scene, and a photo of the real thing](images/3dview-overview-comparison.png)

## Features and improvements

**Cheaper rendering.** *(Fork [#109](https://github.com/mjcmatrix/qlcplus/pull/109), staged from [mcallegari/qlcplus#2161](https://github.com/mcallegari/qlcplus/pull/2161) by [@CristianDeluxe](https://github.com/CristianDeluxe))* The view redraws only when something changes (fixture colour/position, pan/tilt, gobo/strobe animation, camera). Render targets are half-float (RGBA16F), the Scene3D framebuffer is no longer multisampled on top of FXAA, and FXAA draws straight to the screen. No configuration. Apple M1, static 31-fixture rig: GPU 100% → 12%.

> 🕓 **Upstream:** open ([mcallegari/qlcplus#2161](https://github.com/mcallegari/qlcplus/pull/2161))

**Frame pacing (experimental).** *(Fork [#110](https://github.com/mjcmatrix/qlcplus/pull/110))* Limits how often the 3D scene changes so a busy 3D view cannot stall the UI thread: updates run at the rate the GPU can draw while using at most half the UI thread's time, and never below 5 per second. On by default. Intel iGPU, 57 fixtures: UI response 255 ms → 70 ms.

| Setting | Effect |
|---|---|
| `QLCPLUS_3D_PACER=0` | Pacing off |
| `QLCPLUS_3D_PACER_SHARE` | UI thread share for the 3D view, 0.05–1.0 (default 0.5) |
| `QT_LOGGING_RULES="qlcplus.view3d.pacer.debug=true"` | Prints frame rate, 3D updates and UI-blocked % each second |

¹ Qt 3D always draws three frames after a change, so a slow GPU can drop to a few updates per second. DMX output timing under heavy 3D load: see [Engine and Playback Fixes](Engine-and-Playback-Fixes) (Fork [#111](https://github.com/mjcmatrix/qlcplus/pull/111)).

> ➖ **Upstream:** not sent; builds on [#2161](https://github.com/mcallegari/qlcplus/pull/2161)

**Lumens (experimental photometric rendering).** *(Fork [#21](https://github.com/mjcmatrix/qlcplus/pull/21))* Scales each fixture's light by its real output (definition Lumens and beam angle) with inverse-square distance falloff. Zooming a beam concentrates its light. Fixtures without Lumens data render at the rig's median output. Off by default.

*How to use it:* 3D view settings panel → **Rendering** → **Lumens (experimental)**. **Fixture light** sets overall exposure, Lumens sets the balance between fixtures, **Output trim** corrects individual fixtures.

![Lumens off vs on, compared against a photo of the real venue](images/lumens-comparison.png)

![Lumens off vs on isolating distance falloff: a flat flood vs. a falling-off pool of light](images/lumens-falloff-comparison.png)

¹ Corrections *(Fork [#74](https://github.com/mjcmatrix/qlcplus/pull/74))*: hidden items are excluded from the reference throw distance (existing Lumens projects look brighter; lower **Fixture light** to compensate); a head's emitters are summed (W, amber, lime full; indigo ½; UV ¼); falloff is softened within 1 m of the lens; the colour temperature tint is D50-adapted.

> ❌ **Upstream:** sent as [mcallegari/qlcplus#2129](https://github.com/mcallegari/qlcplus/pull/2129), closed without merging. Corrections are fork-only.

**Per-fixture Output trim (experimental).** *(Fork [#77](https://github.com/mjcmatrix/qlcplus/pull/77))* A 0–400% per-fixture multiplier on top of Lumens, saved in the project (only trimmed fixtures are written).

*How to use it:* with **Lumens** on, select fixtures in the 3D view; a **Light output** section appears in the settings panel. 100% is untouched.

> ➖ **Upstream:** not sent (depends on Lumens). 🔧 Fork PR #77 still open, not yet merged to fork `master`.

**Beam edge softness.** *(Fork [#20](https://github.com/mjcmatrix/qlcplus/pull/20))* A soft penumbra on the beam edge. A fixture's Focus channel, if any, adjusts it live (softest at one end, sharpest at the other). Default 0 (off).

*How to use it:* 3D view settings panel → **Rendering** → **Beam edge softness** (fraction of the beam cone radius).

![A soft-edged pool and wash on the stage curtain mesh, focus channel driving the penumbra](images/beam-edge-softness.png)

> ➖ **Upstream:** not yet sent individually

**LED Bar (Pixels) lights the scene.** *(Fork [#27](https://github.com/mjcmatrix/qlcplus/pull/27), docs [qlcplus-docs#4](https://github.com/mjcmatrix/qlcplus-docs/pull/4))* Pixel bars light the surfaces they face, with a visibly lit LED array, a soft wash-style edge and cells grouped into light zones to bound cost. No configuration. Supersedes the [Pulse LED BAR 320 retyping workaround](Fixture-Library#reverted).

![LED Bar (Pixels) before and after: dark housing vs. a lit curtain wash](images/ledbar-pixels-comparison.png)

> ➖ **Upstream:** not yet sent individually

**LED Bar (Beams) render beams.** *(Fork [#4](https://github.com/mjcmatrix/qlcplus/pull/4))* One real beam per cell; cost scales with lit cells.
> ✅ **Upstream:** merged ([mcallegari/qlcplus#2115](https://github.com/mcallegari/qlcplus/pull/2115))

**Fixture light.** *(Fork [#3](https://github.com/mjcmatrix/qlcplus/pull/3))* A global percentage multiplier on fixture light onto surfaces, to stop a busy rig clipping to white.

*How to use it:* 3D view settings panel → **Rendering** → **Fixture light**.

> ➖ **Upstream:** not yet sent individually (part of the persisted-rendering-settings chain)

**Rendering settings persist.** *(Fork [#2](https://github.com/mjcmatrix/qlcplus/pull/2))* Quality, Ambient light, Smoke amount and Show FPS are saved in the project.
> 🕓 **Upstream:** open ([mcallegari/qlcplus#2116](https://github.com/mcallegari/qlcplus/pull/2116))

**Stage curtain custom item.** *(Fork [#6](https://github.com/mjcmatrix/qlcplus/pull/6))* A pleated curtain mesh in Custom items, tileable to widen without stretching the pleats.
> 🕓 **Upstream:** open ([mcallegari/qlcplus#2119](https://github.com/mcallegari/qlcplus/pull/2119))

**Custom item name and colour.** *(Fork [#19](https://github.com/mjcmatrix/qlcplus/pull/19))* A custom item has its own name and a base colour that tints the mesh without flattening its shading. Default colour renders unchanged.

*How to use it:* select a custom item (in the view or the **Custom items** list); **Name** (single selection only) and a colour swatch appear above the list. The colour applies to the whole selection.

> 🕓 **Upstream:** open ([mcallegari/qlcplus#2128](https://github.com/mcallegari/qlcplus/pull/2128))

**Built-in stage colour.** *(Fork [#76](https://github.com/mjcmatrix/qlcplus/pull/76))* Base colour for the Simple, Box, Rock and Theatre stages. Default is the previous light grey; stored in the project once changed.

*How to use it:* 3D view settings panel → **Environment** → **Color**.

> ➖ **Upstream:** not yet sent individually

**Bulb colour temperature.** *(Fork [#73](https://github.com/mjcmatrix/qlcplus/pull/73))* White-only fixtures are tinted by the definition's `ColourTemperature` (1667–25000 K, via the Planckian locus, brightness-neutral, D50-adapted). Colour-channel fixtures and the 2D view are unaffected; no colour temperature renders pure white. No configuration.

> ➖ **Upstream:** not yet sent individually

## Bug fixes

- G-buffer normal normalised when shading fixture light (incorrect lighting angles). *(Fork [#8](https://github.com/mjcmatrix/qlcplus/pull/8))* ✅ [#2120](https://github.com/mcallegari/qlcplus/pull/2120)
- Multi-head RGBW fixtures in a single mesh composite all heads' colours instead of showing only the last. *(Fork [#64](https://github.com/mjcmatrix/qlcplus/pull/64))* Fork-only.
- Selection sync between the 3D view and custom items list; stale Position/Rotation/Scale fields after multi-selection shrink or undo/redo; mixed fixture + item selections move relatively; fixture highlighted in the Fixtures panel on open. *(Fork [#18](https://github.com/mjcmatrix/qlcplus/pull/18), [#25](https://github.com/mjcmatrix/qlcplus/pull/25), [#26](https://github.com/mjcmatrix/qlcplus/pull/26), [#33](https://github.com/mjcmatrix/qlcplus/pull/33), [#35](https://github.com/mjcmatrix/qlcplus/pull/35))* 🔀 [#2127](https://github.com/mcallegari/qlcplus/pull/2127) open; [#2130](https://github.com/mcallegari/qlcplus/pull/2130) and [#2131](https://github.com/mcallegari/qlcplus/pull/2131) ❌ closed, superseded.
- 3D view no longer renders underneath the settings panel (camera off-centre). *(Fork [#33](https://github.com/mjcmatrix/qlcplus/pull/33))*
- Render quality changes apply immediately. *(Fork [#29](https://github.com/mjcmatrix/qlcplus/pull/29))* ✅ [#2132](https://github.com/mcallegari/qlcplus/pull/2132)
- "Show FPS" survives switching views. *(Fork [#1](https://github.com/mjcmatrix/qlcplus/pull/1))* ✅ [#2114](https://github.com/mcallegari/qlcplus/pull/2114)
