<h1 align="center">Native Instruments Solid Eq - Parametric Equalizer Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Native Instruments Solid Eq - parametric equalizer, four band EQ, shelving filters, mastering plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Solid Eq on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://idegroup1990.github.io/native-instruments-solid-eq/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-band solo toggle so a single bell or shelf can be auditioned without muting the rest of the chain.
* Fixed an A/B snapshot bug where the second slot reverted to default gain after closing and reopening the plugin window.
* Improved spectrum redraw performance on high refresh rate displays, cutting redraw time roughly in half.
* Changed the default save path for user presets from the old Documents folder to the shared VST3 preset directory.
* Removed the legacy 32-bit VST2 build from the installer package.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 11.3.1 | 2026-02-19 | Band solo toggles, A/B snapshot fix, faster spectrum redraw |
| 11.3.0 | 2025-11-04 | Spectrally modelled shelf curves, gain compensation, 64-bit only |
| 11.2.2 | 2025-08-12 | Preset browser sorting fix, histogram scaling, DPI fixes |
| 11.2.1 | 2025-05-27 | Q-link behavior fix, undo depth raised, installer cleanup |
| 11.2.0 | 2025-02-10 | Four-band layout refresh, mid/side mode, curve compare |

## Core features
​
* Four fully parametric bands with adjustable frequency, gain, and Q per band.
* Low shelf and high shelf filters with selectable slope shapes.
* Spectrally modelled filter curves that maintain their shape across the frequency range.
* Mid/side processing mode for stereo mastering work.
* A/B snapshot comparison with instant switching between two states.
* Frequency spectrum display with selectable resolution and peak hold.
* Gain compensation applied across the output stage when bands are engaged.
* Preset browser with category filtering and keyboard driven navigation.

## Migration from previous versions

Solid Eq 11.3 drops the 32-bit VST2 target, so projects that referenced the old 32-bit binary need to be repointed at the 64-bit VST3 or AAX build. User presets no longer live under Documents by default, and any settings saved from 11.1 or earlier are not read directly. The plugin will not scan the old directory on first launch.

Before installing, copy your existing preset folder to another location so nothing is overwritten by the installer. After upgrading, open the plugin and use Import Legacy Presets from the gear menu to point at the backup folder. The four band layout, Q ranges, and band numbering are unchanged, so exported automation maps correctly, but any saved snapshot slots need to be recreated by hand.

## FAQ
​
### Do the shelving filters use the same slope options as earlier versions?
The low and high shelves keep the same set of slopes introduced in 11.2, and the curve shapes are now generated from the spectral model rather than a fixed approximation. Presets saved with the older shelf approximations will sound slightly different when loaded.

### Can I run the mid/side mode alongside a stereo instance on the same bus?
Yes. Mid/side mode is a per-instance setting, so a stereo instance and a mid/side instance can sit on the same insert chain without interfering. The mode is saved with each preset.

### How deep is the undo history?
Undo now covers 64 operations, up from 32. History is kept per plugin window and is cleared when the window closes, so it does not persist across host sessions.

### What happens to automation recorded against the 32-bit VST2 build?
The parameter list and IDs are preserved in the 64-bit builds, so automated lanes map over after you repoint the track. Envelope shapes remain intact, and no re-record is needed for bands that still exist.
​
## Notes

Native Instruments and Solid Eq are trademarks of Native Instruments GmbH. This page is an independent release notes summary and is not affiliated with or endorsed by the vendor. Plugin behavior and feature availability may differ between host applications.

<!-- m:ea44af0bb1 -->

