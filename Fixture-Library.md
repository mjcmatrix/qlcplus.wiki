# Fixture Library

New and corrected fixture definitions, plus a Fixture Manager display fix.

Everything on this page except the reverted entry has been merged upstream.

## Features and improvements

- Equinox Fusion 140 and Fusion 260ZR: two new moving-head wash definitions (2/10/16 channel and 2/8/17/25 channel modes respectively), with Lumens derived from each manual's published lux figures. *(Fork [#13](https://github.com/mjcmatrix/qlcplus/pull/13), [#16](https://github.com/mjcmatrix/qlcplus/pull/16))*
  > ✅ **Upstream:** merged ([#2125](https://github.com/mcallegari/qlcplus/pull/2125))
- American DJ Jolt 300: expanded the colour macro channel into the manual's full 64-macro chart, retyped as LED Bar (Pixels), added Lumens and white LED colour temperature, and normalised a label typo ("LED's" → "LEDs"). *(Fork [#11](https://github.com/mjcmatrix/qlcplus/pull/11), [#22](https://github.com/mjcmatrix/qlcplus/pull/22))*
  > ✅ **Upstream:** merged ([#2123](https://github.com/mcallegari/qlcplus/pull/2123))
- Ledj Stage Par CZ200 3200K: new 200 W warm-white COB par definition with motorised zoom, no colour mixing. *(Fork [#15](https://github.com/mjcmatrix/qlcplus/pull/15))*
  > ✅ **Upstream:** merged ([#2126](https://github.com/mcallegari/qlcplus/pull/2126))

## Bug fixes

- Clip the fixture name column in the Fixture Manager, so a name wider than the column no longer paints over the fixture icon and off the left edge of the panel. *(Fork [#10](https://github.com/mjcmatrix/qlcplus/pull/10))*
  > ✅ **Upstream:** merged ([mcallegari/qlcplus#2122](https://github.com/mcallegari/qlcplus/pull/2122))

  ![Before: fixture name painted over the icon and panel edge](images/fixture-name-clipping-before.png)
  ![After: name clipped to the column](images/fixture-name-clipping-after.png)

## Reverted

- Pulse LED BAR 320: was retyped from LED Bar (Pixels) to LED Bar (Beams) as a workaround, because LED Bar (Pixels) fixtures cast no light in the 3D view and so read as dark on stage. That underlying problem is now fixed properly — see [LED Bar (Pixels) lights the scene](3D-View#features-and-improvements) — so the retyping workaround has been reverted; the fixture is LED Bar (Pixels) again, matching how it's actually built. *(Fork [#12](https://github.com/mjcmatrix/qlcplus/pull/12), reverted by commit `88e631804` on fork `master`)*
  > ❌ **Upstream:** was sent as [#2124](https://github.com/mcallegari/qlcplus/pull/2124), closed without merging — since reverted on the fork too, no longer proposed
