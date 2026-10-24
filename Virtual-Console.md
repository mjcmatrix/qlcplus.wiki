# Virtual Console

Choosing what a widget controls, and moving, cutting, copying, pasting and undoing widget edits.

Merged upstream: the no-pages hang fix. The rest is open in [mcallegari/qlcplus#2212](https://github.com/mcallegari/qlcplus/pull/2212).

## Features and improvements

**Channel selection panel for Level mode Sliders.** *(Fork [#94](https://github.com/mjcmatrix/qlcplus/pull/94))* The ☰ button next to *Channels* opens a dedicated panel:
- **Controlled channels:** fixture, channel and DMX address per row, with remove and "remove all".
- **Add channels:** search by fixture/channel name, type filters (All / Dimmer / Colour / Position / Beam), "Add all" for the listed channels, and "Apply to fixtures of the same type".
- **Fixture ticks:** tick = all listed channels selected, dash = some (click selects the rest), empty = none. "n sel." includes channels hidden by filters.
- **Expand all / Collapse all.** While searching, fixtures with a matching channel open automatically.
- The *Channels* field shows the channel name for one channel, otherwise "N selected".

![VC Slider channel selection panel](images/vcslider-channel-panel.png)
> ➖ **Upstream:** not yet sent individually

## Bug fixes

**Widgets lost by edit mode moves, cut/paste and undo.** *(Fork [#93](https://github.com/mjcmatrix/qlcplus/pull/93))* Each was reproduced on unmodified upstream, except those marked *code review*. Widgets were generally not deleted but left outside the visible frame area or on a page that isn't shown.
- Crash pasting a cut frame into its own child; the paste is skipped.
- Undo after loading a project: page-level widgets can be restored, and new widgets no longer reuse a page's ID.
- Undo of a move restores the original position (a drag no longer records a temporary one).
- Dropping outside any frame returns the widget to where it was.
- Pasting into multi-page frames lands on the page showing; copying a multi-page frame sets its page setting correctly.
- Switching VC page, pasting or deleting updates the selection *(code review)*.
- Undoing a frame deletion restores its widgets once, not twice.
- Pasted and restored widgets are placed inside their frame, and respond to controllers and shortcuts *(code review)*.
- Copy keeps keyboard shortcuts and Solo Frame mixing settings *(code review)*; shortcuts also fixed upstream in [13b2ce2](https://github.com/mcallegari/qlcplus/commit/13b2ce27443d28418028ebe4aa16e972d4302e02).
- Collapsed frames keep following undo and property size changes *(code review)*.

Depends on the Tardis history fix [#81](https://github.com/mjcmatrix/qlcplus/pull/81) ([AI Code Scan Bugfixes](AI-Code-Scan-Bugfixes)). Known remaining: undoing a move into a multi-page frame uses the frame's current page; IDs of deleted widgets are reused; each page switch leaks items.
> 🕓 **Upstream:** open, in [mcallegari/qlcplus#2212](https://github.com/mcallegari/qlcplus/pull/2212). The key sequence copy fix ([#2224](https://github.com/mcallegari/qlcplus/pull/2224)) was closed: fixed upstream by the maintainer.

**Hang loading a Virtual Console with no pages.** *(Fork [#103](https://github.com/mjcmatrix/qlcplus/pull/103))* Such a project now opens with one empty page.
> ✅ **Upstream:** merged ([mcallegari/qlcplus#2222](https://github.com/mcallegari/qlcplus/pull/2222))
