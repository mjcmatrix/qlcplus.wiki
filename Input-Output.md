# Input/Output

Patching plugins to universes and configuring them. Entries marked ✅ are merged upstream; the rest are fork-only.

## Features and improvements

**Configure button on every patch.** *(Fork [#100](https://github.com/mjcmatrix/qlcplus/pull/100))* Each input and output patch whose plugin has settings has its own configure (tools) button that opens only that plugin's settings. The side toolbar tools buttons are removed. The audio settings buttons are unchanged.

*How to use it:* in **Input/Output**, click the tools button at the right of the patch (e.g. an Art-Net output or a MIDI input).

![Input and output patches in the Input/Output view, each with its own configure button](images/io-patch-configure-buttons.png)

![Clicking the configure button on each patch in turn: the Art-Net output, the DMX USB output and an Art-Net input, each opening only its own settings window](images/io-patch-configure.gif)

**Replace mode for universe passthrough.** *(Fork [#104](https://github.com/mjcmatrix/qlcplus/pull/104))* A passthrough universe can output its input only (**Replace (input only)**), ignoring internally generated values, instead of the default **Merge (HTP)**. This lets a mirroring QLC+ (e.g. for a 3D preview) follow its input exactly. Output, 2D/3D previews and the DMX dump follow the mode, which is saved with the project.

*How to use it:* enable passthrough on the universe, then click the lock button at the top right of the universe box to toggle Replace/Merge. In the QLC+ 4 interface, use the combo box next to **Passthrough**. Changing the mode doesn't mark the project modified, so save to keep it.

> 🕓 **Upstream:** open, not yet merged ([mcallegari/qlcplus#2215](https://github.com/mcallegari/qlcplus/pull/2215))

## Bug fixes

- App hang after configuring the outputs of a universe patched to two different plugins (e.g. DMX USB and Art-Net). *(Fork [#100](https://github.com/mjcmatrix/qlcplus/pull/100))*
