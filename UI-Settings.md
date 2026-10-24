# UI Settings

Scaling, colours, automatic saving and shareable profiles. Nothing on this page is merged upstream.

## Features and improvements

**Automatic saving.** *(Fork [#41](https://github.com/mjcmatrix/qlcplus/pull/41))* UI scaling and colour changes are saved automatically (one write per burst of changes). Only settings that differ from default are written.

**Profiles.** *(Fork [#51](https://github.com/mjcmatrix/qlcplus/pull/51))* **Load profile** and **Save profile** replace "Save to file", for sharing UI setups between machines or users. A profile holds only non-default settings.

*How to use it:* **Actions → UI Settings**, adjust, then **Save profile** and name it. **Load profile** applies a file immediately, after resetting everything to default first. A file that isn't a valid profile is rejected with an error.

## Bug fixes

- Folder browser dialog (profiles, project Open/Save/Import) refreshes its file list each time it opens. *(Fork [#51](https://github.com/mjcmatrix/qlcplus/pull/51))*
- Closing the UI Settings editor returns to the view it was opened from. *(Fork [#34](https://github.com/mjcmatrix/qlcplus/pull/34))*
