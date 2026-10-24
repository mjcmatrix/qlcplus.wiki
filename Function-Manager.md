# Function Manager

The Functions tree: cloning, renaming, selection and organisation. Entries marked ✅ are merged upstream; the rest are fork-only.

## Features and improvements

**Container-from-selection, F2 rename, scroll restore.** *(Fork [#68](https://github.com/mjcmatrix/qlcplus/pull/68), builds on [#60](https://github.com/mjcmatrix/qlcplus/pull/60), [#62](https://github.com/mjcmatrix/qlcplus/pull/62))* A toolbar action adds the selection to a new Folder, Chaser or Collection. F2 renames the focused row, and the tree keeps its scroll position across Clone and filter changes. Plain **Add** creates an empty item at the tree root.

*How to use it:* select Functions in the tree, use the container action and choose **Folder**, **Chaser** or **Collection**.

> ➖ **Upstream:** not yet sent individually

**Clone/duplicate selects the copies.** *(Fork [#54](https://github.com/mjcmatrix/qlcplus/pull/54), docs [qlcplus-docs#12](https://github.com/mjcmatrix/qlcplus-docs/pull/12))* After **Clone** (Functions) or **Duplicate the selected step(s)** (Chaser/Sequence), the copies are selected and a running preview follows them.

> ➖ **Upstream:** not yet sent individually

**Shift+click range selection and touch multiple selection.** *(Fork [#115](https://github.com/mjcmatrix/qlcplus/pull/115), docs [qlcplus-docs#21](https://github.com/mjcmatrix/qlcplus-docs/pull/21))*
- **Shift+click** selects every visible item from the anchor (last item selected) to the clicked one, folders included; **Ctrl+Shift+click** adds the range. Applies to the Function Manager, Palettes, Chaser steps, and the Collection, EFX, Scene, fixture editor and XY Pad fixture lists.
- **Toggle multiple selection** (touch): a tap acts as Ctrl+click and a press-and-hold selects the range. One shared setting, available from the left toolbar, bottom panel, Show Manager, Function Manager right toolbar, fixture editor and XY Pad fixture lists, Import from project popup and VC edit mode panel.

> ➖ **Upstream:** not yet sent individually

## Bug fixes

- Tree corruption when cloning the same Function twice; new items/folders created at the root instead of inside the selection. *(Fork [#68](https://github.com/mjcmatrix/qlcplus/pull/68))*
- Function renamed outside the Function Manager left its old row. *(Fork [#60](https://github.com/mjcmatrix/qlcplus/pull/60))* ✅ [#2174](https://github.com/mcallegari/qlcplus/pull/2174)
- Duplicate row when renaming a Function cloned inside a folder. *(Fork [#62](https://github.com/mjcmatrix/qlcplus/pull/62))* ✅ [#2175](https://github.com/mcallegari/qlcplus/pull/2175)
- Tree out of step with the project after routine edits (renames of same-named Functions, moves, path-change undo, emptied folders, type counters); rows are now matched by Function, not label. *(Fork [#113](https://github.com/mjcmatrix/qlcplus/pull/113))*
- Ctrl+click could not deselect, in any tree or list. *(Fork [#113](https://github.com/mjcmatrix/qlcplus/pull/113))*
- Drawer, toggle button and right panel width disagreeing. *(Fork [#114](https://github.com/mjcmatrix/qlcplus/pull/114))*
