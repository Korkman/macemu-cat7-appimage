# Changes to the emulators

The AppImages are built from the branch `appimage` of [Korkman/macemu-cat7](https://github.com/Korkman/macemu-cat7). It contains the current [cat7/macemu-cat7](https://github.com/cat7/macemu-cat7) source (branch `usb-passthrough`) with these branches merged:

| Branch | Affects |
|---|---|
| [phantom-keys](https://github.com/Korkman/macemu-cat7/commits/phantom-keys) | BasiliskII and SheepShaver, all platforms |
| [jit-preserve-r15](https://github.com/Korkman/macemu-cat7/commits/jit-preserve-r15) | SheepShaver x86_64 |
| [lowmem-redirect](https://github.com/Korkman/macemu-cat7/commits/lowmem-redirect) | `SheepShaver-lowmem`, the second SheepShaver binary in the x86_64 AppImage |
| [bundled-keycodes](https://github.com/Korkman/macemu-cat7/commits/bundled-keycodes) | BasiliskII and SheepShaver, all platforms |
| [own-settings](https://github.com/Korkman/macemu-cat7/commits/own-settings) | BasiliskII and SheepShaver on Linux |

The first four are the same as in the regular AppImages, whose [PATCHES.md](https://github.com/Korkman/macemu-appimage-builder/blob/main/docker/build/PATCHES.md) describes them, with benchmarks. The benchmarks were not repeated with cat7's version.

A workflow in that repository merges them with cat7's branch daily. If a branch no longer merges, the workflow fails and `appimage` stays at its last version, so builds continue with older source. The [README](https://github.com/Korkman/macemu-cat7/blob/sync/README.md) there explains how to change, add or remove a branch. Each AppImage contains the exact commit it was built from in `usr/local/share/version-macemu`.

The emulators are licensed separately from this repository, and so are these changes.

## own-settings

**Problem:** the regular emulators use the same settings files, but do not know the settings which cat7 added.

**Change:** uses `~/.config/SheepShaver-cat7` and `~/.config/BasiliskII-cat7`. The names of the older files in the home directory change as well, for example to `~/.sheepshaver_cat7_prefs`, because the emulators read those first.

**Origin:** written for these AppImages.
