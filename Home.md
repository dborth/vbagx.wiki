# Visual Boy Advance GX

A Game Boy / Game Boy Color / Game Boy Advance emulator for the **Nintendo GameCube**, **Wii** and **Wii U**, built on [VBA-M](https://github.com/visualboyadvance-m/visualboyadvance-m) and the shared [libgui](https://github.com/dborth/libgui) framework.

The README and CHANGELOG in the repository are the single source of truth for this project, so this wiki is only a signpost to them and holds no instructions of its own. Everything below links straight to the relevant section.

## Download

| Platform | Latest build |
|---|---|
| Wii / vWii | [VisualBoyAdvanceGX-Wii.zip](https://github.com/dborth/vbagx/releases/download/Pre-release/VisualBoyAdvanceGX-Wii.zip) |
| GameCube | [VisualBoyAdvanceGX-GameCube.zip](https://github.com/dborth/vbagx/releases/download/Pre-release/VisualBoyAdvanceGX-GameCube.zip) |
| Wii U (native, Aroma) | [VisualBoyAdvanceGX-WiiU.zip](https://github.com/dborth/vbagx/releases/download/Pre-release/VisualBoyAdvanceGX-WiiU.zip) |

These are rolling builds of the latest `master` ([Nightly Builds](https://github.com/dborth/vbagx/blob/master/README.md#nightly-builds)). Tagged versions and the Wii forwarder channel installer are on the [releases page](https://github.com/dborth/vbagx/releases). Not sure which Wii U option you want (vWii, VC-style injection or native)? See the [Wii U comparison](https://github.com/dborth/vbagx/blob/master/README.md#wii-u).

## Install and set up

Visual Boy Advance GX is homebrew, so your console needs to be set up to run unsigned code first. The README walks you through it for each console:

* [SD card and folder layout](https://github.com/dborth/vbagx/blob/master/README.md#all-platforms-sd-card--folder-layout) (all platforms)
* [Wii](https://github.com/dborth/vbagx/blob/master/README.md#wii), including the forwarder channel
* [GameCube](https://github.com/dborth/vbagx/blob/master/README.md#gamecube)
* [Wii U](https://github.com/dborth/vbagx/blob/master/README.md#wii-u): [native Aroma build](https://github.com/dborth/vbagx/blob/master/README.md#native-wii-u-aroma), vWii, and VC-style injection
* [Initial Setup](https://github.com/dborth/vbagx/blob/master/README.md#initial-setup)

## Using it

* [Features](https://github.com/dborth/vbagx/blob/master/README.md#features)
* [Configuration](https://github.com/dborth/vbagx/blob/master/README.md#configuration): [Button Mappings](https://github.com/dborth/vbagx/blob/master/README.md#button-mappings), [Video](https://github.com/dborth/vbagx/blob/master/README.md#video), [Emulation](https://github.com/dborth/vbagx/blob/master/README.md#emulation), [Saving & Loading](https://github.com/dborth/vbagx/blob/master/README.md#saving--loading), [Menu](https://github.com/dborth/vbagx/blob/master/README.md#menu), [Language & Custom Fonts](https://github.com/dborth/vbagx/blob/master/README.md#language--custom-fonts), [Artwork](https://github.com/dborth/vbagx/blob/master/README.md#artwork) and [Network Shares (SMB)](https://github.com/dborth/vbagx/blob/master/README.md#network-shares-smb)
* [File Browser](https://github.com/dborth/vbagx/blob/master/README.md#file-browser) and [Gameplay](https://github.com/dborth/vbagx/blob/master/README.md#gameplay)
* [Cheats](https://github.com/dborth/vbagx/blob/master/README.md#cheats)
* [Dynamic Recompilation (JIT)](https://github.com/dborth/vbagx/blob/master/README.md#dynamic-recompilation-jit) - the GBA JIT, including on Wii U
* [Super Game Boy Borders](https://github.com/dborth/vbagx/blob/master/README.md#super-game-boy-borders)
* [Patches (IPS/UPS)](https://github.com/dborth/vbagx/blob/master/README.md#patches-ipsups)
* [Special Wii Controls](https://github.com/dborth/vbagx/blob/master/README.md#special-wii-controls)
* [Turbo Mode](https://github.com/dborth/vbagx/blob/master/README.md#turbo-mode)
* [Importing and Exporting SRAM](https://github.com/dborth/vbagx/blob/master/README.md#importing-and-exporting-sram)

## What's new

See the [CHANGELOG](https://github.com/dborth/vbagx/blob/master/CHANGELOG.md) for every release, newest first.

## Building from source

* [Building from Source](https://github.com/dborth/vbagx/blob/master/README.md#building-from-source): the make commands and output files for this project.
* [libgui Building guide](https://github.com/dborth/libgui/blob/master/doc/building.md): the full toolchain and dependency setup (devkitPro, `libogc2` / `wut`, `libsmb2`, `libmocha`, `libdvm`), shared by all of our projects.
* [build.yml](https://github.com/dborth/vbagx/blob/master/.github/workflows/build.yml): the CI workflow, a complete working reference.

## Help and contributing

Found a bug or have a request? Open an [issue](https://github.com/dborth/vbagx/issues). We are always looking for volunteers to help with coding, documentation, translations, or anything else, and pull requests are welcome.

See also the README's [Credits](https://github.com/dborth/vbagx/blob/master/README.md#credits) and [Links](https://github.com/dborth/vbagx/blob/master/README.md#links) sections.
