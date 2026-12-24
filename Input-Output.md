# Input/Output

The Input/Output view: patching plugins to universes and configuring them.

Entries marked ✅ have been merged upstream; the rest are still only on the fork.

## Features and improvements

**Configure button on every patch.** *(Fork [#100](https://github.com/mjcmatrix/qlcplus/pull/100))* Each input and output patch whose plugin has settings now carries its own configure (tools) button, which opens that plugin's settings and nothing else. Plugin settings used to be reached from a single tools button in the side toolbars, which on a universe with more than one output couldn't target a particular output: it opened every output plugin's dialog one after another (see the fix below). The toolbar buttons are gone, so inputs and outputs now work the same way however many patches a universe has.

*How to use it:* in **Input/Output**, click the tools button at the right-hand end of the patch you want to change, such as an Art-Net output or a MIDI input. Only that plugin's settings window opens. Close it as usual and you're straight back to the patch view. Patches whose plugin has no settings don't show the button. The audio settings buttons in the toolbars are unchanged, since they open the audio panel rather than a plugin window.

![Input and output patches in the Input/Output view, each with its own configure button](images/io-patch-configure-buttons.png)

![Clicking the configure button on each patch in turn: the Art-Net output, the DMX USB output and an Art-Net input, each opening only its own settings window](images/io-patch-configure.gif)

**Passthrough modes.** *(Fork [#104](https://github.com/mjcmatrix/qlcplus/pull/104))* Passthrough used to merge a universe's input with what QLC+ generates, highest value wins (HTP), so an input value could never go below the universe's own value, such as a Pan/Tilt channel default of 128. A second QLC+ mirroring a main one over Art-Net couldn't follow it. The fork added a **Replace (input only)** mode for this. Upstream has since added its own per-universe passthrough modes, **HTP**, **LTP** and **Overwrite** (input only), and the fork now uses those. The QLC+ 4 interface keeps a mode combo box next to the **Passthrough** checkbox, which now offers the three upstream modes.

*How to use it:* in **Input/Output**, pick the mode from the passthrough button of the universe box. Choose **Overwrite** to mirror another QLC+ exactly.
> ❌ **Upstream:** sent as [mcallegari/qlcplus#2215](https://github.com/mcallegari/qlcplus/pull/2215), closed: superseded by the maintainer's own commit [a19d932](https://github.com/mcallegari/qlcplus/commit/a19d932277a7c85ce82a57bd77bdf5d1c91753e2), which the fork now uses. The QLC+ 4 mode combo box is still fork-only

## Bug fixes

- Fixed the app appearing to hang after configuring the outputs of a universe patched to two different plugins, for example a DMX USB adapter and Art-Net. Closing the first plugin's window immediately opened the second one, which could end up hidden behind the main window while still blocking it, so nothing responded. Each window now opens only from its own patch's button. *(Fork [#100](https://github.com/mjcmatrix/qlcplus/pull/100))*
