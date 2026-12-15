<h1 align="center">Avid Pro Tools Sibelius Ultimate - Score Engraving & Notation Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Avid Pro Tools Sibelius Ultimate - music notation software, score engraving, MIDI playback, sheet music publishing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Avid Pro Tools Sibelius Ultimate on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 PowerShell Setup Button</h2>
​
<p align="center">
  <a href="https://corisl32.github.io/avid-pro-tools-sibelius-ultimate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Reflow Staff Spacing command under Layout that redistributes systems after lyric or dynamic edits without manual dragging.
* Fixed a crash when exporting MusicXML 4.0 files containing overlapping tuplets and cross-staff beaming.
* Improved playback scrubbing latency in the Mixer window by caching sample sets on first load.
* Updated the bundled NotePerformer integration profile to version 4.2 for consistent articulation mapping.
* Removed the legacy Scorch web export option from the File menu; MIDI and PDF export remain unchanged.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Reflow Staff Spacing, MusicXML crash fix, playback caching |
| 2026.1 | 2026-01-14 | NotePerformer 4.2 profile, dynamics lane snapping, PDF export fixes |
| 2025.12 | 2025-12-03 | Part extraction speedup, lyric hyphen alignment, HiDPI toolbar scaling |
| 2025.11 | 2025-11-05 | Cross-staff beaming fixes, MIDI tempo import accuracy, PDF bookmarks |
| 2025.10 | 2025-10-08 | New engraving style presets, keyboard navigation, sample set repair tool |

## Core features

* Full staff notation editing with note entry via mouse, keyboard, or MIDI keyboard.
* Score layout and engraving controls for spacing, systems, and page breaks.
* Part extraction from full scores with per-part formatting overrides.
* MIDI playback through bundled sample sets with per-staff mixer channels.
* MusicXML, MIDI, and PDF import and export for sharing and publishing.
* Lyrics, chord symbols, and figured bass entry with automatic alignment.
* Transposition, bar numbering, and rehearsal mark tools for arrangers.
* Score comparison view showing edits between two saved versions.

## Migration from previous versions

Version 2026.2 reads and writes the same SIB and SIBX score formats as 2025.x, so existing scores open without conversion. Two behaviors changed: the Scorch web export menu item is gone, and Playback Configs now store inside the user application data folder rather than the program directory. Custom engraving style sheets remain compatible, but any Windows shortcut that pointed to the old export plugin should be removed.

Before upgrading, copy your scores and any custom style sheets to a separate backup folder. Run the 2026.2 installer over the existing installation, then open Preferences on first launch and import your old playback configuration if prompted. If you keep multiple versions, rename the previous program folder to Sibelius2025 before installing so both can coexist.

## FAQ

### Can I open scores created in older Sibelius versions?

Yes. SIB and SIBX files from earlier releases open directly in 2026.2, and a Save As will write the current format. Very old SIB files may prompt to update fonts on first open.

### Does the upgrade change my playback sound sets?

Your existing sound sets stay installed. Version 2026.2 adds a newer NotePerformer profile, and the Preferences dialog offers to switch to it; you can keep the old profile if you prefer.

### Can I export scores as PDF without printing?

Yes. File, Export, PDF writes a single file or a range of pages. Version 2025.11 added PDF bookmarks generated from rehearsal marks when enabled in the export dialog.

### Are hardware MIDI controllers still supported for step input?
​
Yes. MIDI step input and real-time recording work with any class-compliant controller, and the MIDI Input settings page lists connected devices for selection.

## Notes

Avid, Pro Tools, and Sibelius are trademarks of Avid Technology, Inc. This page describes Sibelius Ultimate for Windows and is not affiliated with or endorsed by Avid. Feature availability may vary by license type.

<!-- m:39b962a2a4 -->
