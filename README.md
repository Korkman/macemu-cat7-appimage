# macemu-cat7-appimage

[![Release](https://github.com/Korkman/macemu-cat7-appimage/actions/workflows/release.yml/badge.svg)](https://github.com/Korkman/macemu-cat7-appimage/actions/workflows/release.yml)

AppImages of the classic Macintosh emulators SheepShaver (PowerPC Macs) and BasiliskII (68k Macs) with cat7's **experimental enhancements**, for 64-bit x86 Linux. They are built from [cat7's version](https://github.com/cat7/macemu-cat7) with [a few changes](docker/build/PATCHES.md).

For everyday use, take the [regular AppImages](https://github.com/Korkman/macemu-appimage-builder). cat7's version has many new features, for example Mac OS 9.1 and 9.2 in SheepShaver, but cat7 develops it on macOS and Windows and it has seen little use on Linux. **Work on copies of your disk images.**

## Usage
Download the AppImages from one of these:
- [Latest release](https://github.com/Korkman/macemu-cat7-appimage/releases/latest): the same version as cat7's newest release.
- [Continuous release](https://github.com/Korkman/macemu-cat7-appimage/releases/tag/continuous): cat7's newest development version, updated daily if something changed.

Then:
```
chmod +x ./SheepShaver-cat7-x86_64.AppImage
./SheepShaver-cat7-x86_64.AppImage
# optional: copy it to ~/.local/bin and add a menu item
./SheepShaver-cat7-x86_64.AppImage --install
```
Everything else works as described in the [README of the regular AppImages](https://github.com/Korkman/macemu-appimage-builder#usage), including the dialog about low memory access.

### Alongside the regular version
Both can be installed. This version has its own menu items and settings:

| | Settings |
|---|---|
| SheepShaver | `~/.config/SheepShaver-cat7/` |
| BasiliskII | `~/.config/BasiliskII-cat7/` |

It starts with empty settings. To take over your existing ones, copy the prefs file (`~/.config/SheepShaver/prefs`, or the older `~/.sheepshaver_prefs`) to `~/.config/SheepShaver-cat7/prefs` and change the disks in it to copies. Do not run both versions with the same disk image at the same time.

## What to expect on Linux
cat7's [README](https://github.com/cat7/macemu-cat7#about-this-fork) describes the features. Mac OS boots in SheepShaver. The rest of this table is based on the source code and has not been tested:

| Feature | On Linux |
|---|---|
| Mac OS 9.1 and 9.2 | included |
| SCSI disks and CD-ROMs, inserting disks while running, sound input | included |
| Host Printer | saves PDFs only, no printing on the host's printers |
| QuickDraw 3D / RAVE | included, drawn in software without the GPU |
| USB pass-through | included, but you probably have to give your user access to the USB device |
| New settings app | not included, use the settings window or edit the prefs file |
| MIDI | not available |

The CD image with the RAVE extension and USB support, and the disk image with the printer driver, are in the zip files of [cat7's releases](https://github.com/cat7/macemu-cat7/releases). The settings window does not know most of the new settings. Add them to the prefs file, for example `printer pdf`.

## Reporting problems
Please report problems [here](https://github.com/Korkman/macemu-cat7-appimage/issues) first, not to cat7, unless they also occur with cat7's own macOS or Windows builds. Add the output of `--version`.

## Building your own
See [BUILD.md](BUILD.md)

## AI usage disclosure
_Applies to this repository, which contains scripts to build AppImages, and to [our changes to the emulators](docker/build/PATCHES.md). Does not apply to the code of cat7, SheepShaver or BasiliskII._

Large parts of these scripts are non-AI content. Recent additions were partially AI coded with human guidance and review.
