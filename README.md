<h1 align="center">Beatsource DJ - Streaming DJ Library Manager for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Beatsource DJ - DJ streaming library, catalog browsing, track prep, live set playback</i></p>

<p align="center"><img src="./assets/cover.png" alt="Beatsource DJ on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://ksenia1993.github.io/beatsource-dj/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release
​
* Added offline crate caching so tracks marked for a set stay available when the venue network drops.
* Fixed a crash in the Crate Browser when dragging more than 200 tracks between folders during a live search.
* Improved catalog search indexing speed by roughly 40 percent on libraries above 50,000 entries.
* Removed the legacy WMA preview path; all previews now route through the unified audio engine.
* Updated the bundled audio codec libraries to the current upstream point release.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Offline crate caching, search speedup, WMA preview removal |
| 2026.1 | 2026-01-21 | Playlist sync fixes, cue point export, UI density option |
| 2025.12 | 2025-12-09 | Batch tag editing, waveform redraw fix, codec updates |
| 2025.11 | 2025-11-04 | New catalog filters, drag-drop repair, startup time reduction |
| 2025.10 | 2025-10-15 | History export to CSV, hot cue persistence, stability fixes |

## Core features

* Stream and browse the Beatsource catalog directly inside the desktop library view.
* Build crates and playlists that persist locally and reload with the app on launch.
* Prepare tracks with cue points, loops, and BPM and key metadata saved per entry.
* Preview any catalog track on demand without adding it to a crate first.
* Export set history and played track lists to CSV for review after a session.
* Filter the catalog by genre, BPM range, key, and release date in the sidebar.
* Run live playback from local crates with the same deck controls used for prep.
* Sync crate changes to disk so a crash does not lose unsaved edits.

## Migration from previous versions

Version 2026.2 changes the preview pipeline: legacy WMA previews are gone and every preview now runs through the unified audio engine, so any WMA-only entries in old crates will fall back to streamed AAC. Crate and history databases moved from the per-user AppData folder to a shared `BeatsourceDJ\data` directory under ProgramData, and the old cue point store is migrated on first launch. The deprecated offline cache toggle in Settings was removed because caching is now controlled per crate.

Before upgrading, open Settings, choose Export Library, and save the `.bslib` backup to a location outside the app directory. Install 2026.2 over the existing version, let the first launch finish the database migration, then use Import Library to restore any crates that did not carry over. Keep the exported `.bslib` until you have confirmed cue points and history are intact.

## FAQ

### Can I keep using crates built in 2025.10 after upgrading?

Yes. The migration on first launch converts old crate databases into the new ProgramData location. Cue points and BPM data carry over; WMA-only preview entries switch to streamed previews.

### Where does Beatsource DJ store my offline cache now?
​
Cached tracks live in the `BeatsourceDJ\cache` subfolder next to the data directory. The cache is per crate, so clearing a crate's offline flag also frees its cached audio.

### Does the CSV history export include the tracks I only previewed?

No. History export covers tracks that were loaded to a deck during a session, whether from a crate or direct from the catalog. Preview-only plays are excluded.

### What happens to hot cues if I reinstall Windows?

Hot cues are stored in the local library database, not in the catalog. Export a `.bslib` backup first, reinstall, then import it to restore cues, crates, and history.
​
## Notes

Beatsource DJ is a desktop client for the Beatsource streaming catalog and is not affiliated with or endorsed by Beatsource or its parent companies. Catalog availability depends on your active Beatsource subscription. Windows is a trademark of Microsoft Corporation.

<!-- m:20a8a99712 -->

