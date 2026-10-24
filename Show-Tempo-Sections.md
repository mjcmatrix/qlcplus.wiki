# Show Tempo Sections

Per-song BPM sections that keep Beats-tempo Chasers and EFX in time across a Show with several songs, each with its own BPM and first downbeat. Newest and most involved fork feature; testing feedback welcome.

## Features and improvements

Nothing here is merged upstream. The whole feature is open as [mcallegari/qlcplus#2218](https://github.com/mcallegari/qlcplus/pull/2218) (fork [#119](https://github.com/mjcmatrix/qlcplus/pull/119)), which depends on [#2216](https://github.com/mcallegari/qlcplus/pull/2216) (Show Manager editing) and [#2217](https://github.com/mcallegari/qlcplus/pull/2217) (Beats tempo EFX).

**Tempo sections lane.** *(Fork [#56](https://github.com/mjcmatrix/qlcplus/pull/56))* A lane under the ruler holds sections, each with start, length, BPM (decimals allowed), beats per bar and name, normally one per song.

![Two tempo sections on the lane, each named and showing its own BPM and bar numbers, above the songs and the Chasers that follow them](images/tempo-lane-clip.png)

*How to use it:*
1. Click the drum-icon toolbar button to show the lane (shown automatically if the Show has sections).
2. **Add a section at the cursor** (runs to the next section, or one minute), or select audio items and click **Add sections from the selected items** for one section per item, matched to its start and length. If a new section overlaps an existing one, a dialog offers to cut the old one short.
3. A new section opens its editor (name, BPM, beats per bar). Select a section and use **Edit**, **Split at cursor** or **Delete**; double-click or right-click opens the editor. **Shift+click** Delete removes all sections in the Show (one undo step, after confirmation; Fork [#58](https://github.com/mjcmatrix/qlcplus/pull/58)).
4. Drag a section to move it, or its edges to resize. Sections stop at neighbours and snap to Show item edges.

Moving a section never moves Show items; only the beat grid and playback timing change. Insert/remove time range moves, crops and splits sections across the range and re-anchors the beat grid (Fork [#67](https://github.com/mjcmatrix/qlcplus/pull/67), [Show Manager](Show-Manager)).

**Beat clock from Show time.** *(Fork [#56](https://github.com/mjcmatrix/qlcplus/pull/56), [#59](https://github.com/mjcmatrix/qlcplus/pull/59))* While a section is active, Beats-tempo Chasers and Sequences (including those inside Collections) step on its beat grid, computed from Show time without drift or the global beat generator. The first time a Show gets a section, its Beats-tempo items are converted once to milliseconds (nothing moves on screen). The ruler's Time/BPM display setting never converts anything.

¹ Fixed: a one-tick flash of the next step at the end of a Beats-tempo Chaser item; the Chaser's fade out in beats now converts at the section's BPM *(Fork [#107](https://github.com/mjcmatrix/qlcplus/pull/107); the non-tempo-section case is [#108](https://github.com/mjcmatrix/qlcplus/pull/108), see [Engine and Playback Fixes](Engine-and-Playback-Fixes))*.

**Chaser tempo converter.** *(Fork [#56](https://github.com/mjcmatrix/qlcplus/pull/56), [#59](https://github.com/mjcmatrix/qlcplus/pull/59), [#61](https://github.com/mjcmatrix/qlcplus/pull/61))* Converts Time-tempo Chasers and EFX to Beats-tempo and back at a section's BPM, with a step-by-step preview and one undo. Works in place or as a clone, on Chasers reached through Collections (the Collection chain is copied), and across a selection, the whole Show, or all Shows. Chasers already at the target tempo are skipped.

*How to use it:*
1. Open it from the Show Manager toolbar (needs a Chaser in the selection) or from the button beside the tempo type selector in the Chaser editor.
2. Pick the **BPM source**: the section under each item's start (default), a chosen section, or a typed BPM.
3. Check the preview: hold, fade in and fade out are rounded to ¼ beat by default (⅛, ½, whole also available), e.g. "300 ms → ¾ beat". Non-zero values never round to 0; infinite holds stay infinite.
4. Choose **in place** (changes the Chaser everywhere it is used; uses are listed) or **as a clone** ("Name (beats)", repointing only the chosen Show items).
5. If the selection spans tempos: **one Beats Chaser per tempo**, or **one for all** at a chosen BPM.
6. Apply (one undo step, including repointed items).

![The Convert tempo dialog previewing a Time Chaser converted to Beats at the 128 BPM section under its item: 500 ms steps become 1 beat](images/tempo-converter-clip.png)

A warning is shown if a target Chaser is linked to a Virtual Console Speed Dial, which writes times without regard to tempo type.

**EFX follow tempo sections.** *(Fork [#92](https://github.com/mjcmatrix/qlcplus/pull/92), builds on [#89](https://github.com/mjcmatrix/qlcplus/pull/89))* A Beats-tempo EFX started by a Show steps on the active section's beat grid and follows section edits during playback. An EFX started between beats locks on by running at 0.5x–1.5x speed.

**Show master tempo.** *(Fork [#92](https://github.com/mjcmatrix/qlcplus/pull/92))* A per-Show option (off by default) in the tempo lane. While the Show plays or is paused it sets the global BPM and beats from its sections, so Beats-tempo Functions started elsewhere (e.g. a VC button) stay in time. It never overrides an external beat source. With several Shows enabled, the last started is followed.

*How to use it:* tick the master tempo toggle in the lane and play the Show.

**BPM auto-detect from audio.** *(Fork [#57](https://github.com/mjcmatrix/qlcplus/pull/57))* When adding sections from audio items, BPM is detected from the audio (existing beat-tracking code, no new dependency) instead of defaulting to 120. Sections already covering an item's start can be re-detected in place. Best on steady, percussive tracks.

*How to use it:* select the audio items, click **Add sections from the selected items** with **Detect the BPM of each item from its audio** ticked (remembered across restarts). Detection runs in the background; a review dialog lists each result with its agreement percentage and a ½ / ×2 button for octave errors. Untick an item to skip it. A track with no detectable beat shows "not found" and defaults to the current global BPM.

*1. Adding the sections, with detection ticked:*

![The Tempo sections dialog with "Detect the BPM of each item from its audio" ticked](images/bpm-detect-1-dialog.png)

*2. Reviewing the results:*

![The Detected tempos review dialog listing 12 tracks with their detected BPM](images/bpm-detect-2-review.png)

*3. The sections on the tempo lane:*

![The tempo lane showing two sections at 128 BPM and 123.37 BPM with their beat rulers](images/bpm-detect-3-sections.png)

**Toolbar beat/bar indicator.** *(Fork [#65](https://github.com/mjcmatrix/qlcplus/pull/65))* A "Tempo: <BPM>" label and flashing beat/bar indicator in the main toolbar, driven by the open Show's active section during playback, independent of the global BPM indicator.

![The toolbar's global BPM indicator next to the new Tempo indicator, showing the active section's BPM and beat number during playback](images/toolbar-tempo-indicator.png)
