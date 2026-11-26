# Smiths Tach Firmware

Firmware releases for the Midnight Classics Smiths tachometer conversion module.

This repository holds the released firmware images only. Each release on the
[Releases page](../../releases) is one firmware version.

## Updating a module

Firmware is loaded with TachFlash, the Windows program for the module. Plug the
module into the PC with a USB-C cable, start TachFlash and press **Flash**.
TachFlash reads the release list from this repository, picks the right one and
checks the download before it writes anything.

There is nothing to install by hand from this page, and the files here are not
meant to be loaded with other tools.

## Which release

- **Stable releases** are the ones TachFlash offers by default. The newest stable
  release is the recommended firmware for every module.
- **Pre-releases** are trial builds. TachFlash lists them, marked, but never
  picks one on its own. Use one only when asked to.

Going back to an earlier release is safe: choose it in TachFlash and press
**Flash** again. Updating never changes the module's serial number.

## What is in a release

| File | What it is |
|---|---|
| `tach-g031-fw-vX.Y.bin` | the firmware image TachFlash loads |
| `tach-g031-fw-vX.Y.elf` | the same build with debug information |

The release notes give the build's version stamp and the SHA-256 of the image.
