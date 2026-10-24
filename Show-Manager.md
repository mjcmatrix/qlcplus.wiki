# Show Manager

The Show Manager timeline editor: selection, editing, playback control and view persistence. Entries marked ✅ are merged upstream; the rest are fork-only.

> 🕓 **Upstream:** snapping fixes, snap toggle, playback keys, group moves, box selection, cut/copy/paste, boundary resize and edge snapping are open together in [mcallegari/qlcplus#2216](https://github.com/mcallegari/qlcplus/pull/2216) (fork [#117](https://github.com/mjcmatrix/qlcplus/pull/117)). Split/Join, insert/remove range, selector and zoom are not yet sent.

## Features and improvements

**Show selector in the toolbar.** *(Fork [#98](https://github.com/mjcmatrix/qlcplus/pull/98))* The toolbar's name box is a drop-down plus name editor. The drop-down lists the workspace's Shows (by name, open one highlighted) and opens the one picked. Typing renames the open Show (applied on **Return** or focus loss, one undo step). With no Show open the box is empty but the drop-down works.

![The Show box in the Show Manager toolbar, with its drop-down open listing the Shows in the workspace](images/show-selector.png)

**Mouse wheel zoom.** *(Fork [#99](https://github.com/mjcmatrix/qlcplus/pull/99))* **Ctrl+wheel**, or wheel with the middle button held, zooms around the pointer over the items area, ruler or tempo lane. Plain and Shift+wheel scroll as before. The toolbar **+**/**−** buttons zoom around the playback cursor.

**Cut, copy and paste.** *(Fork [#53](https://github.com/mjcmatrix/qlcplus/pull/53))* **Ctrl+X/C/V** and a **Cut** button. Cut items stay in place, dimmed, until pasted (undoable). Locked items can't be cut.

*How to use it:* select items, copy or cut, click the timeline where the paste should land (moves the cursor) and optionally a destination track, then paste. The earliest item lands at the cursor, the topmost source track on the clicked track (or its own), and other items keep their relative offsets. Paste is all-or-nothing: if any item would overlap or run past the last track, nothing pastes and a dialog says why. The pasted items become the selection.

![A refused paste: the copied item would overlap one already on the track, so nothing is pasted](images/showmanager-paste-clip.png)

**Box selection.** *(Fork [#52](https://github.com/mjcmatrix/qlcplus/pull/52))* **Ctrl+drag** on empty timeline selects items entirely inside the box; **Ctrl+Shift+drag** adds to the selection. The **Box select** button in the right panel does one box without a modifier. Dragging past the timeline edge scrolls, faster the further out.

![Three stages of a box selection: drawing the box, scrolling past the timeline edge, and the resulting selection](images/box-select-comparison.png)

**Group moves with axis lock.** *(Fork [#50](https://github.com/mjcmatrix/qlcplus/pull/50))* Dragging a selected item moves the whole selection (locked items stay), snapping to tracks. Holding **Shift** locks the drag to the axis it was moving along: vertical changes track only, horizontal changes time only.

**Select all on a track.** *(Fork [#50](https://github.com/mjcmatrix/qlcplus/pull/50))* **Ctrl+A** selects every item on the selected track.

**Resize adjacent items by their shared boundary.** *(Fork [#96](https://github.com/mjcmatrix/qlcplus/pull/96), [#97](https://github.com/mjcmatrix/qlcplus/pull/97))* Dragging the boundary between two touching items grows one by what the other loses. Both handles light up and the cursor changes on hover. One undo step; refused if it would leave a gap; never pairs with a locked item. The neighbour stops at its minimum width.

*How to use it:* grab the **outer** half of a handle to resize one item; grab the **inner** half (facing the neighbour), or select both items first, to move the boundary.

![Hovering the seam between two touching items lights up both handles; dragging it grows one item and shrinks the other](images/boundary-resize-clip.png)

**Edge snapping while dragging.** *(Fork [#120](https://github.com/mjcmatrix/qlcplus/pull/120))* A resized item edge, single or shared boundary, snaps to the grid during the drag. **Ctrl** suspends snapping.
> 🕓 **Upstream:** open, in [mcallegari/qlcplus#2216](https://github.com/mcallegari/qlcplus/pull/2216)

**Item snapping toggle.** *(Fork [#44](https://github.com/mjcmatrix/qlcplus/pull/44))* A toolbar button toggles snapping to nearby items (on by default, remembered locally). **Ctrl** suspends item and grid snapping for one drag or resize.

![The existing Snap to grid button and the new Snap to items button, side by side in the Show Manager toolbar](images/snap-buttons-clip.png)

**Insert/remove time range.** *(Fork [#67](https://github.com/mjcmatrix/qlcplus/pull/67), [#78](https://github.com/mjcmatrix/qlcplus/pull/78))* Remove a range from the whole Show or insert empty space. Later items and [tempo sections](Show-Tempo-Sections) shift; items crossing the edges are cropped (remove) or split (insert). One undo step. Blocked while the Show is running or paused.

*How to use it:* drag on the ruler (or in the tempo section editor) to select a range, then use the toolbar insert/remove button.
- **Insert with nothing selected:** a dialog asks for a duration (1 ms–7 days) and inserts it at the cursor, leaving the gap selected.
- **Edge handles:** drag a selected range's edge handle to adjust it; dragging past the other edge flips the range.
- **Shift-click** on the ruler moves the nearer edge to the click.

**Split and join items.** *(Fork [#71](https://github.com/mjcmatrix/qlcplus/pull/71), [#121](https://github.com/mjcmatrix/qlcplus/pull/121))* **Split** cuts every selected item at the cursor, both halves referencing the original Function. **Join** merges adjacent selected items referencing the same Function. Both validate the whole selection first and abort with an explanation. The Split buttons use a fork icon.

**Auto-page during playback.** *(Fork [#66](https://github.com/mjcmatrix/qlcplus/pull/66))* The timeline pages forward as the cursor nears the right edge.
> ✅ **Upstream:** merged ([mcallegari/qlcplus#2173](https://github.com/mcallegari/qlcplus/pull/2173))

**Playback shortcuts.** *(Fork [#46](https://github.com/mjcmatrix/qlcplus/pull/46))* **Space** plays/pauses/resumes; **Esc** stops and rewinds.

**Remembered Show and per-Show zoom.** *(Fork [#36](https://github.com/mjcmatrix/qlcplus/pull/36), [#102](https://github.com/mjcmatrix/qlcplus/pull/102))* The project stores the open Show and each Show's timeline zoom, restored on load and when switching Shows. A never-zoomed Show opens at the default for its time division; changing the division resets the zoom. Older builds read the open Show and its zoom from projects saved by this one.

¹ Fixed: crash on quit with a Show open *(Fork [#42](https://github.com/mjcmatrix/qlcplus/pull/42))*.

**Run properties expanded by default.** *(Fork [#63](https://github.com/mjcmatrix/qlcplus/pull/63))* The Chaser/Sequence editor's "Run properties" drawer opens expanded.
> ❌ **Upstream:** sent as [mcallegari/qlcplus#2170](https://github.com/mcallegari/qlcplus/pull/2170), closed (upstream prefers collapsed); fork-only

## Bug fixes

- Play/stop buttons stayed grey after resuming a paused Show whose cursor had moved. *(Fork [#112](https://github.com/mjcmatrix/qlcplus/pull/112))* 🕓 [#2214](https://github.com/mcallegari/qlcplus/pull/2214)
- Crash when the open Show is deleted other than via the Functions panel (e.g. undoing its creation). *(Fork [#36](https://github.com/mjcmatrix/qlcplus/pull/36))*
- NaN timeline header position when the visible area collapses to zero width. *(Fork [#40](https://github.com/mjcmatrix/qlcplus/pull/40))* ✅ [#2171](https://github.com/mcallegari/qlcplus/pull/2171)
- Zoom buttons worked backwards on a beat-based Show. *(Fork [#99](https://github.com/mjcmatrix/qlcplus/pull/99))*
- Zoom clamped to a usable range (it could reach zero, collapsing the ruler and using ~1 GB). *(Fork [#43](https://github.com/mjcmatrix/qlcplus/pull/43))*
- Item preview canvases bounded to the visible area (~1 GB → ~200 MB on a long Show). *(Fork [#45](https://github.com/mjcmatrix/qlcplus/pull/45))* ✅ [#2172](https://github.com/mcallegari/qlcplus/pull/2172)
- Snapping and overlap: dropping an item snapped against a neighbour was rejected as an overlap *(Fork [#38](https://github.com/mjcmatrix/qlcplus/pull/38))*; left-edge resize refused with a following item *(Fork [#49](https://github.com/mjcmatrix/qlcplus/pull/49))*; snap edges misplaced for items whose tempo type differs from the Show's *(Fork [#38](https://github.com/mjcmatrix/qlcplus/pull/38))*; beat items on a time ruler landing one unit short *(Fork [#39](https://github.com/mjcmatrix/qlcplus/pull/39))*; no snapping to other items using the same Function *(Fork [#55](https://github.com/mjcmatrix/qlcplus/pull/55))*.
- Items narrower than their resize handles were unselectable. *(Fork [#50](https://github.com/mjcmatrix/qlcplus/pull/50))*
- Delete and other shortcuts ignored after clicking the already-selected track. *(Fork [#53](https://github.com/mjcmatrix/qlcplus/pull/53))*
- Audio waveform painted over the item label; now drawn behind it. *(Fork [#48](https://github.com/mjcmatrix/qlcplus/pull/48))*

  ![Item label before and after: the waveform used to overwrite it](images/waveform-comparison.png)
- Horizontal scrollbar covered the bottom panel's Scene editor sliders; the fixture consoles gain a scrollbar. *(Fork [#37](https://github.com/mjcmatrix/qlcplus/pull/37))*
- Function Manager autostart marker hidden behind the list scrollbar. *(Fork [#47](https://github.com/mjcmatrix/qlcplus/pull/47))*

  ![Autostart marker before and after: hidden behind the scrollbar, then clear of it](images/autostart-marker-comparison.png)
