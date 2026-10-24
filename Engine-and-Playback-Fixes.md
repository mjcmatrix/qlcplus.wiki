# Engine and Playback Fixes

Playback correctness fixes, plus app-wide UI fixes not tied to one editor. Entries marked ✅ are merged upstream; the rest are fork-only.

## Fixes and changes

### Not yet merged upstream

- **DMX output no longer waits for a busy UI.** *(Fork [#111](https://github.com/mjcmatrix/qlcplus/pull/111))* The engine timer wakes the outputs directly instead of via the UI thread's event queue. Test step timing under a busy 3D view: ±25 ms (worst ~95 ms) → within 7 ms (3 ms with [frame pacing](3D-View)). Input, passthrough and external beat sources still use the UI thread.
  > ➖ **Upstream:** not yet sent individually
- **Beats-tempo EFX run on the beats.** *(Fork [#89](https://github.com/mjcmatrix/qlcplus/pull/89), [#91](https://github.com/mjcmatrix/qlcplus/pull/91))* Loop duration and fade in follow the global BPM (locking on without a jump; free-running if the beat generator is off). The EFX editor gains a **Tempo type** selector. Changing tempo type in the RGB Matrix, Scene and EFX editors converts speeds once, and selectors follow undo/redo. A Chaser tempo type change is undoable.
  > 🕓 **Upstream:** open ([mcallegari/qlcplus#2217](https://github.com/mcallegari/qlcplus/pull/2217), fork [#118](https://github.com/mjcmatrix/qlcplus/pull/118))
- **A running Show follows edits.** *(Fork [#90](https://github.com/mjcmatrix/qlcplus/pull/90))* Adding, moving, resizing or deleting items, deleting Functions, adding or muting tracks and editing tempo sections take effect while a Show plays or is paused. The Show runner tracks items and Functions by ID rather than raw pointers (fixes use-after-free crashes). Muting a track does not stop items already playing.
  > ➖ **Upstream:** not yet sent individually
- **Paused faders complete their fade-out.** *(Fork [#69](https://github.com/mjcmatrix/qlcplus/pull/69))* A fader paused mid-Scene and then faded out (Show stopped or restarted from a new cursor) no longer holds its last value; fade-out clears the pause flag.
  ¹ A Chaser now releases exactly the faders it paused, including its previous step's, even if their Scene was deleted, and no longer advances a step on the tick it pauses *(Fork [#105](https://github.com/mjcmatrix/qlcplus/pull/105))*.
  > ✅ **Upstream:** fade-out fix merged ([mcallegari/qlcplus#2205](https://github.com/mcallegari/qlcplus/pull/2205)); the Chaser fader release is fork-only
- **VC Adjust slider no longer stops a just-restarted Function.** *(Fork [#70](https://github.com/mjcmatrix/qlcplus/pull/70))* A stale stop notification is ignored if the Function has restarted.
  > 🕓 **Upstream:** open, in [mcallegari/qlcplus#2212](https://github.com/mcallegari/qlcplus/pull/2212)
- **Show audio start held until heard.** *(Fork [#72](https://github.com/mjcmatrix/qlcplus/pull/72))* The Show clock waits (up to ~300–400 ms, 2 s timeout) for the audio device to report playback, on start and resume. Backends that can't report position (ALSA, PortAudio, CoreAudio, WaveOut) are unaffected.
  ¹ Items ending exactly where an Audio item begins are stopped before the hold; an Audio item ending where another of the same Audio begins is now stopped and restarted like any other Function *(Fork [#106](https://github.com/mjcmatrix/qlcplus/pull/106))*.
  > ➖ **Upstream:** not yet sent individually
- **Channel modifiers kept on load/save.** *(Fork [#9](https://github.com/mjcmatrix/qlcplus/pull/9))* A `<Modifier>` whose template is missing from the cache is round-tripped by name instead of being dropped on the next save.
  > 🕓 **Upstream:** open ([mcallegari/qlcplus#2121](https://github.com/mcallegari/qlcplus/pull/2121))

### Merged upstream

- **Chaser steps started part way in no longer run a tick ahead.** *(Fork [#108](https://github.com/mjcmatrix/qlcplus/pull/108))* Removes a one-tick flash of the next step at the end of a Show Chaser item; steps set directly (e.g. a Cue List jump) last their full duration.
  > ✅ [mcallegari/qlcplus#2207](https://github.com/mcallegari/qlcplus/pull/2207)
- **No thread warnings drawing audio waveforms.** *(Fork [#101](https://github.com/mjcmatrix/qlcplus/pull/101))* The audio plugin cache's temporary loaders no longer take a parent from another thread.
  > ✅ [mcallegari/qlcplus#2206](https://github.com/mcallegari/qlcplus/pull/2206)

## App-wide UI fixes

### Merged upstream

- **Actions menu sub-menus on Qt 6.11; scrollbars in file dialogs.** *(Fork [#5](https://github.com/mjcmatrix/qlcplus/pull/5))* ✅ [#2118](https://github.com/mcallegari/qlcplus/pull/2118)
- **Crash clicking away from the Actions menu with a sub-menu open.** *(Fork [#31](https://github.com/mjcmatrix/qlcplus/pull/31))* ✅ [#2157](https://github.com/mcallegari/qlcplus/pull/2157)
- **Crash opening a Function editor while another of the same type was open.** *(Fork [#79](https://github.com/mjcmatrix/qlcplus/pull/79))* Editors now publish themselves to QML only once fully constructed. ✅ [#2169](https://github.com/mcallegari/qlcplus/pull/2169)

### Not yet merged upstream

- **Actions menu closes when it asks to save the project first.** *(Fork [#32](https://github.com/mjcmatrix/qlcplus/pull/32))*
  > ➖ **Upstream:** not yet sent individually
- **Mouse wheel no longer changes combo box values.** *(Fork [#75](https://github.com/mjcmatrix/qlcplus/pull/75))* The wheel only scrolls the containing list (change in the shared `CustomComboBox`).
  > ➖ **Upstream:** sent in error as [mcallegari/qlcplus#2164](https://github.com/mcallegari/qlcplus/pull/2164) and closed; not formally submitted
- **Editable combo boxes work.** *(Fork [#98](https://github.com/mjcmatrix/qlcplus/pull/98))* Typing and clicking to open now work in `CustomComboBox` (Fixture Editor bulb type, Show selector). Combo box text is vertically centred.
  > ➖ **Upstream:** not yet sent individually
- **Scrollbar no longer jumps in long fixture and function trees.** *(Fork [#95](https://github.com/mjcmatrix/qlcplus/pull/95))* Affects the Fixture Manager and selection panels, Functions tree, Import Project trees, manual input source list and Stage Wizard lists, which now keep all top-level delegates loaded.
  > ➖ **Upstream:** not yet sent individually
