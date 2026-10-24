# Fixture Library

New and corrected fixture definitions, plus a Fixture Manager display fix. All merged upstream except the reverted entry.

## Features and improvements

- **Equinox Fusion 140 and Fusion 260ZR:** moving-head wash definitions (2/10/16 and 2/8/17/25 channel modes), with Lumens from the manuals' lux figures. *(Fork [#13](https://github.com/mjcmatrix/qlcplus/pull/13), [#16](https://github.com/mjcmatrix/qlcplus/pull/16))*
  > ✅ **Upstream:** merged ([#2125](https://github.com/mcallegari/qlcplus/pull/2125))
- **American DJ Jolt 300:** full 64-macro colour chart, retyped as LED Bar (Pixels), Lumens and white LED colour temperature added. *(Fork [#11](https://github.com/mjcmatrix/qlcplus/pull/11), [#22](https://github.com/mjcmatrix/qlcplus/pull/22))*
  > ✅ **Upstream:** merged ([#2123](https://github.com/mcallegari/qlcplus/pull/2123))
- **Ledj Stage Par CZ200 3200K:** 200 W warm-white COB par with motorised zoom. *(Fork [#15](https://github.com/mjcmatrix/qlcplus/pull/15))*
  > ✅ **Upstream:** merged ([#2126](https://github.com/mcallegari/qlcplus/pull/2126))

## Bug fixes

- Fixture Manager: the fixture name is clipped to its column instead of painting over the icon. *(Fork [#10](https://github.com/mjcmatrix/qlcplus/pull/10))*
  > ✅ **Upstream:** merged ([#2122](https://github.com/mcallegari/qlcplus/pull/2122))

  ![Before: fixture name painted over the icon and panel edge](images/fixture-name-clipping-before.png)
  ![After: name clipped to the column](images/fixture-name-clipping-after.png)

## Reverted

- **Pulse LED BAR 320** retyping to LED Bar (Beams) (workaround for [LED Bar (Pixels) lighting](3D-View#features-and-improvements)); the fixture is LED Bar (Pixels) again. *(Fork [#12](https://github.com/mjcmatrix/qlcplus/pull/12), reverted by `88e631804`)*
  > ❌ **Upstream:** sent as [#2124](https://github.com/mcallegari/qlcplus/pull/2124), closed without merging
