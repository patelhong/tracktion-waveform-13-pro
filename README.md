<h1 align="center">Tracktion Waveform 13 Pro - Clip-Based DAW and Synth Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Tracktion Waveform 13 Pro - clip-based DAW, music production software, built-in synthesizers, drum engines, multitrack mixing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tracktion Waveform 13 Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup and Launch</h2>

<p align="center">
  <a href="https://patelhong.github.io/tracktion-waveform-13-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added nested clip stacking in the arrangement view, so edits to a parent clip propagate to every layered take inside it.
* Improved multitrack recording stability at buffer sizes of 64 samples and below, resolving dropouts on multi-channel USB interfaces.
* Fixed a crash in the drum engine editor when a kit was loaded from a network drive and the drive letter changed mid-session.
* Added MPE support to the synth engine's modulation matrix, with per-note pitch bend and pressure routed from the track input.
* Removed the legacy 32-bit plugin scan path, and clarified the plugin rescan progress dialog in Settings > Plugins.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 13.4.2 | 2026-02-18 | Nested clip stacking, low-buffer recording fixes, MPE modulation routing |
| 13.4.0 | 2026-01-27 | Piano roll velocity lanes, mixer strip preset import, VST3 rescan fix |
| 13.3.1 | 2025-12-09 | Waveform export crash fix, synth envelope smoothing, tray icon refresh |
| 13.3.0 | 2025-11-04 | Clip gain envelopes, drum kit browser, undo history panel |
| 13.2.0 | 2025-09-30 | Tempo map improvements, arrangement zoom presets, AU-style plugin grouping |

## Core features

* Compose in a clip-based arrangement where each clip holds its own audio, MIDI, or mixed sources and can be stacked, sliced, and reordered independently.
* Sequence drums through the built-in drum engine, with per-pad velocity lanes, choke groups, and kit presets saved inside the project file.
* Design sounds in the built-in synth engine, including oscillators, filter routing, and a modulation matrix that accepts MIDI CC, MPE, and clip lane data.
* Mix across unlimited tracks with per-track insert chains, send buses, and channel strip presets that can be dragged between projects.
* Record audio and MIDI simultaneously, with input monitoring per track and automatic take stacking on repeat passes.
* Edit MIDI in a piano roll with scale highlighting, note quantize, and velocity lane editing that follows the selected clip.
* Render mixes and stems offline, choosing whole-project, selected-track, or selected-clip scope with WAV, FLAC, and AIFF output.
* Automate any parameter from clip envelopes or track automation lanes, with undo history available as a browsable panel.

## Migration from previous versions

Waveform 12 projects open directly in version 13, but saving writes the new project format, which version 12 cannot reopen. Instrument presets from the older synth engine load into the new modulation matrix, though MPE routings and modulation sources added in 13 have no version 12 equivalent and are dropped on export. The 32-bit plugin scan path is gone, so any 32-bit VST2 plugins will no longer appear in the plugin list.

Before upgrading, back up your Waveform 12 settings folder at `%APPDATA%\Tracktion\Waveform 12` and copy any custom key bindings and mixer strip presets you want to keep. After installing version 13, use Settings > General > Import Settings to pull those files from the backed-up folder into the new location, then run Settings > Plugins > Rescan to rebuild the plugin database for 64-bit formats. Keep the version 12 installer on hand until your current projects have been saved once in 13.
​
## FAQ

### Can I open a Waveform 12 project and keep working on it in 13?

Yes. Version 13 reads Waveform 12 project files and migrates clips, automation, synth patches, and drum kits. The first save converts the file to the new format, so keep a copy of the original if you may need to return to version 12.

### How are the built-in synth and drum engines stored inside a project?

Both engines save their presets inline with the project rather than as external references, so a project file copied to another Windows machine arrives with its sounds intact. Presets you want to reuse elsewhere should be exported to the shared preset library from the engine editor.

### What happens to my 32-bit plugins after the upgrade?
​
They are skipped during the plugin scan and will not load. Replace them with 64-bit builds before opening older projects that depend on them, or keep a version 12 install to render those projects to audio first.

### Can I render stems for a collaborator who uses a different DAW?

Yes. Choose offline render, set the scope to selected tracks or the whole project, and pick WAV or FLAC at any bit depth the session needs. Clip positions and tempo are baked into the output, so stems line up at sample zero when imported into another application.

## Notes

Tracktion and Waveform are trademarks of Tracktion Corporation. Windows is a trademark of Microsoft Corporation. Version numbers, release dates, and feature details are examples prepared for this page and should be checked against official Tracktion announcements.

<!-- m:2022fbfec2 -->

