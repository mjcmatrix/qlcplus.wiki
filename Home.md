## QLC Matrix Fork

Welcome to the __qlcplus :star: matrix fork__ :sparkles: wiki

This wiki documents what's built on this fork of [QLC+](https://github.com/mcallegari/qlcplus) 5 and how it differs from upstream. Features are tested here, in regular use on real shows and rehearsals, before upstream submission is considered. Each page marks what is merged upstream.

### Features in this fork

* **[3D View](3D-View)**: on-demand rendering, frame pacing (experimental), Lumens photometric rendering, beam edge softness, pixel bar lighting, stage curtain, item and stage colours, bulb colour temperature
* **[Show Manager](Show-Manager)**: Show selector, wheel zoom, box selection, cut/copy/paste, group moves, insert/remove time range, split/join, playback shortcuts, remembered Show and zoom
* **[Show Tempo Sections](Show-Tempo-Sections)**: per-song BPM sections for beat-synced Chasers and EFX, Chaser tempo converter, BPM auto-detection
* **[Function Manager](Function-Manager)**: container-from-selection, F2 rename, clone selects copies, Shift+click range and touch multiple selection
* **[Input/Output](Input-Output)**: per-patch configure button, Replace mode for universe passthrough
* **[UI Settings](UI-Settings)**: automatic saving, load/save profiles
* **[Virtual Console](Virtual-Console)**: channel selection panel for Level mode Sliders

### Fixes

* **[Engine and Playback Fixes](Engine-and-Playback-Fixes)**: DMX output timing, paused faders, Chaser step timing, Show audio sync, channel modifiers, app-wide UI fixes
* **[Input/Output](Input-Output#bug-fixes)**, **[Show Manager](Show-Manager#bug-fixes)**, **[3D View](3D-View#bug-fixes)**, **[Function Manager](Function-Manager#bug-fixes)**, **[Virtual Console](Virtual-Console#bug-fixes)**, **[Fixture Library](Fixture-Library#bug-fixes)**
* **[AI Code Scan Bugfixes](AI-Code-Scan-Bugfixes)**: 27 upstream bugs found by an AI-assisted scan of the QLC+ 5 UI and engine, each reproduced before fixing; 26 fixed in nine bundles, most sent upstream (eleven fixes merged)

### Upstream PRs

* Show Manager editing, Beats tempo EFX and Show tempo sections: [#2216](https://github.com/mcallegari/qlcplus/pull/2216), [#2217](https://github.com/mcallegari/qlcplus/pull/2217), [#2218](https://github.com/mcallegari/qlcplus/pull/2218) (dependent, in that order)
* Virtual Console fixes: [#2212](https://github.com/mcallegari/qlcplus/pull/2212) open. Split out at the maintainer's request and merged: [#2221](https://github.com/mcallegari/qlcplus/pull/2221), [#2222](https://github.com/mcallegari/qlcplus/pull/2222), [#2223](https://github.com/mcallegari/qlcplus/pull/2223). [#2224](https://github.com/mcallegari/qlcplus/pull/2224) closed (fixed upstream)
* Merged: LED Bar (Beams) rendering, Show Manager auto-paging and preview memory, Function tree rename fixes, paused fader fix, Chaser start tick fix, audio waveform thread warning, and code-scan fixes

### Experimental features

* **3D View → Lumens** (Rendering setting): photometric rendering. Off by default.
* **3D View → Output trim** (per fixture): 0–400% correction on top of Lumens. Fork PR still open.
* **3D View → Frame pacing**: keeps the UI responsive under a busy 3D view. On by default; `QLCPLUS_3D_PACER=0` disables it. Merged on the fork, still being tested on a real rig.

### Fork builds

The fork builds QLC+ 5 (QML UI) with Qt 6.11.2 for Ubuntu and Debian (AppImage), macOS (dmg) and Windows (installer). Nightly pre-releases are published daily when there are new commits; stable releases are built from `v<upstream version>-matrix.<N>` tags. Fork-only.
