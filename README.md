# StageControl

**StageControl** is a live-event and stage control desktop application built with Python and PySide6. It combines multi-playlist music playback, a PlayIt Live-style Quick Launch soundboard, fullscreen PowerPoint presentation control, an Event Plan cue sheet with **Behringer WING Compact** OSC automation, a Stage Timer, and emergency Panic / Technical Problem modes in a single dark-themed interface.

---

## Features

### Music Player
- **Multi-Playlist Support**: Switch between playlists or create new ones directly from the playlist dropdown.
- **Playback Modes**:
  - **AUTO**: Automatically advances to the next track in the originating playlist.
  - **DUCK**: Smoothly lowers music volume to 20% for speech and restores it on toggle.
  - **XFADE (Crossfade)**: Smoothly fades out the last 3 seconds between `AUTO` tracks (with per-track right-click exclusion).
  - **FADE IN**: Smoothly fades in audio over 0.35s when starting playback.
- **Drag & Drop Reordering**: Reorder tracks inside any playlist or drag them directly onto Quick Launch tiles.
- **Per-Device Audio Routing & Volume**: Select any Windows audio output device and control its Windows system master volume in real time.

### Quick Launch
- **PlayIt Live-Style Tiles**: Displays slot number, auto-fitting full track title, and audio duration.
- **Live Countdown & Fade-Out**: Clicking a playing tile shows remaining time (`-MM:SS`) with a progress bar; clicking it again smoothly fades out and stops playback.
- **Customizable**: Configurable slot count (`1–24`), right-click context menu to rename, set custom colors, or clear slots, plus **Edit Mode** for drag-and-drop slot swapping.
- **Keyboard Triggers**: Press `1`–`9`, `0` (or `Ctrl+1`–`Ctrl+0`) to trigger slots 1–10.

### PowerPoint / Projector Control
- **Dedicated Fullscreen Projector Window**: Renders slides edge-to-edge on the selected display without title bars or scrollbars, with slide caching and preloading for instant transitions.
- **Compact, Laptop-Friendly Panel Layout**: The Projector Control panel is arranged so the **Current Slide** and **Next Slide** previews stay fully visible on small laptop screens:
  - Loaded file name on the left and a rounded **status pill** (e.g. `Projector ready`, `Slideshow stopped`) on the right of the header.
  - **OPEN VIDEO (MP4)**, **WEB / YOUTUBE** and a framed, labelled **POWERPOINT** button group (`OPEN POWERPOINT` + `REPLACE`) share one row; all four buttons have the same height.
  - **Display**, **Audio** output and **Volume** share a single row.
  - **Previous**, **Go to Slide...** and **Next** share a single row.
- **Slide Previews & Navigation**: Current and next slide previews, `Previous`, `Next`, `Go to Slide...`, `Start Show`, `End Show`, and `Replace` presentation.
- **Custom Blackout**: Supports pure black or a custom Blackout background image.
- **Dedicated Audio Output & Volume**: Select and control the Windows audio output device from the PowerPoint panel.

### Event Plan & Behringer WING Compact OSC
- **Script Import**: Import `.docx`, `.pdf`, or `.txt` event scripts with automatic time extraction and keyword tagging (`AUDIO`, `SLIDES`, `MIC`, `LIGHTS`).
- **Interactive Cue Cards**: Multi-line cue editor, category filters, `Done` checkboxes, `Active Cue` highlighting, and `NEXT CUE` progression.
- **Direct Linking**: Link Quick Launch slots, PowerPoint slide numbers, and **Behringer WING Compact** OSC actions (`Snapshot`, `Channel Mute`, `Channel Fader`) to any cue.

### Stage Timer, Emergency Modes & Utilities
- **Stage Timer**: Centered countdown timer (`1–180 min`) with warning color (`≤ 1 min`) and flashing overtime counter (`+MM:SS`).
- **PANIC & TECH PROBLEM Switches**: Toggleable emergency modes with animated full-window color themes (crimson for Panic, amber for Tech Problem), automatic blackout/override image, technical audio playback, and optional WING OSC actions—restoring your previous state when turned off.
- **Show Profiles**: Save, load, reorder, and delete complete show configurations (`shows/*.json`), plus **Full Reset**.
- **Pre-Show Check**: One-click verification of audio files, displays, PowerPoint status, emergency media, and Behringer WING network reachability (`ping`).
- **Settings & Custom Shortcuts**: Sidebar-organized settings for media paths, WING IP/port, Show Profiles, and customizable keyboard shortcuts with keycap badges on buttons.

---

## Installation (Windows Installer)

The easiest way to install StageControl is with the installer `StageControl_Setup.exe`:

- Installs per-user to `%LOCALAPPDATA%\Programs\StageControl` (no administrator rights required).
- Creates the `shows` folder, which is also where `stagecontrol_settings.json` and the web profile are stored.
- Adds Start menu shortcuts (app and data folder) and an optional desktop shortcut using the StageControl icon.
- Includes an uninstaller. Installing a newer version over an existing one keeps your settings and saved shows.

To move existing data to a new install, copy `stagecontrol_settings.json` and the `shows` folder into the install folder. Note that file paths saved in settings (music, slides, media) must exist on the new computer.

---

## Requirements & Running from Source

- Windows 10 / 11
- Python 3.11+
- Microsoft PowerPoint (required only for PowerPoint presentation loading/exporting)

Settings (`stagecontrol_settings.json`) and saved shows (`shows\`) are stored next to the executable, which for the installed version is the install folder.

## Showcase
<img width="1920" height="1032" alt="stagecontrol_show1" src="https://github.com/user-attachments/assets/671799e0-4e68-44d8-b91a-586546012cc7" />
<img width="1920" height="1029" alt="stagecontrol_show2" src="https://github.com/user-attachments/assets/3258f6c6-0211-46f0-9efc-e68c0f2fce6a" />
<img width="443" height="317" alt="stagecontrol_show3" src="https://github.com/user-attachments/assets/1f7a7e2d-106f-41b0-a788-2ee0d5d9f7a5" />
<img width="689" height="438" alt="stagecontrol_show4" src="https://github.com/user-attachments/assets/99a2427a-ef31-4d15-9ceb-79051411b217" />




