# DAW Toolbox

**English** · [Українська](README.uk.md)

A free menu bar app for Mac that makes **REAPER** and **Ableton Live** (11 and newer) faster to work with. Two tools, one mouse click away:

- **Project Manager**: every project you have in one window. Open, pin, find renders, go back to an older version.
- **Plugin Wheel**: a radial plugin menu right at your cursor. Pick a plugin and it lands on the track under the mouse.

Works on macOS 12 or newer, Apple Silicon and Intel. It runs quietly in the menu bar; your DAW only gets a small connection script.

**Support the author:** https://send.monobank.ua/jar/9DTge4Wjbz (the same link is in the menu bar icon and in Settings → General).

## Project Manager

Press **Mouse 5** (the side button) over your DAW, in Finder or on the desktop. No need to click into a window first: just point and press.

![Project Manager](docs/img/projects.jpg)

**What it does**

- **All your projects in one place.** Recent projects from the DAW first, then everything else from your project folders, with tempo, track count and date.
- **Open with one click.** In REAPER, ⌘-click opens a project in a new tab. If you use several DAWs (or two copies of REAPER), a switch in the top right picks which one.
- **Pin your current songs** to the top, and mark projects as **In progress** with a short note, so the songs you are working on are always one click away.
- **Go back in time.** **Autosaves** (REAPER) and **Backups** list older versions of the project; open any of them.
- **Templates.** Start a new song from a template, or turn any project into a template with a right-click. In Live these are the User Library templates.
- **Renders, found for you.** **Renders N** on a project shows every mixdown it has: the app looks where the project renders to (REAPER) or in the project folder (Live). New renders show up as soon as they are written.
  - Listen right there: double-click, ▶ or Space; a simple player with ±15 s, previous / next and a seek bar.
  - Send a mix in two clicks: right-click → **AirDrop** or **Telegram**. Hold **⌥** to send a WAV as MP3 (or an MP3 as WAV); the app converts it for you.
  - Drag a render straight into any app, or ⌘C / ⌘V it.
  - Files elsewhere that look like this song's renders (Desktop, Downloads) are offered under **Maybe from this project**: **Yes, mine** or **Hide**.
  - **Renders** next to **In progress** shows the renders of every project of this DAW at once.
- **Details** (right-click): time you have spent on the song, project size split into audio, renders and backups, tempo and length.
- **Safe for live work.** With **Safe mode** on, nothing opens in a DAW while it is recording.

| Do this | How |
|---|---|
| Open a project | click |
| Open in a new tab (REAPER) | ⌘ + click |
| New project | **New project** |
| Pin to the top | star, or drag to a free slot |
| Mark as in progress, add a note | briefcase |
| Open an older version | **Autosaves** (REAPER) or **Backups** |
| Rename, make a template, show in Finder | right-click |
| Renders of the project | **Renders N** on the tile |

Tabs: **Recent** (in list view, sort by Name, BPM, Tracks or Modified), **Templates**, and **Disk** (your project folders; add them with **Add folder**).

## Plugin Wheel

Point at a track in your DAW and press **Mouse 4**.

![Plugin Wheel](docs/img/wheel.jpg)

- Your plugins sorted into folders on a wheel around the cursor: EQ, Dynamics, Reverb, Delay, Saturation, or anything you like.
- Click a folder, then a plugin: it is added to the end of the chain of the **track under the mouse**, and its window opens. You don't have to select the track first.
- Every plugin is shown with a picture of its own interface, so you recognise it at a glance. **Capture from REAPER** takes the pictures for you; Live uses the same ones.
- Back: click the centre. Close: **Esc** or click outside the wheel.
- Build the wheel in **Settings → Wheel Plugins**: drag to reorder or move into a folder, Delete to remove.

## Install

1. Download **DAW-Toolbox-….pkg** from [Releases](../../releases/latest) and open it.
2. If macOS won't open it: **System Settings → Privacy & Security → Open Anyway**. You need this once, because the app is not from the App Store.
3. Click **Continue → Install**. The **Set Up** window opens:
   - permissions: **Accessibility** (mouse buttons and the track under the mouse) and **Screen Recording** (only for plugin pictures);
   - the buttons that open each tool;
   - the DAWs it found: keep them ticked and click **Connect**;
   - **Add** creates the EQ, Dynamics, Reverb, Delay and Saturation folders from your plugins.
4. Restart the connected DAWs.

Each DAW must have been started at least once before. To open **Set Up** again: menu bar icon → **First Setup…**

**Updates:** the app checks for a new version after it starts and twice a day. When there is one, the menu bar icon turns orange and its menu shows **Update**. DAW scripts are updated only while that DAW is closed, so a DAW that is running (during a live stream, say) is never touched.

## Settings

Menu bar icon → **Settings…**

- **General**: the buttons for each tool (any combination, for example ⌥ + middle click), number of pinned slots (4 to 16), language (English or Ukrainian), start with your Mac.
- **DAW**: connected DAWs. Rename with a double-click. For each one you can turn Project Manager, Plugin Wheel and **Safe mode** on or off. **Connect a DAW…** adds one; × removes it.

## Troubleshooting

- **The mouse button does nothing:** General → *macOS permissions*, both items must be green. If a permission is already on, turn it off and on again.
- **The DAW does not answer:** restart it and check that the DAW tab says *✓ Connected*.
- **Contact the author:** menu bar icon → **Contact the Author…**

## Uninstall

1. Menu bar icon → **Quit**.
2. Delete `DAW Toolbox.app` from `~/Applications`.
3. Delete the scripts: `Scripts/Plugin Wheel` in the REAPER resource folder (Options → Show REAPER resource path) and `Remote Scripts/DAWToolbox` in the Ableton Live User Library.

## Third-party code

MP3 encoding uses **LAME 3.100** (LGPL 2, https://lame.sourceforge.io) as a separate, unmodified library `Contents/Frameworks/libmp3lame.0.dylib`; its licence is in `Contents/Resources/LAME-COPYING.txt`.
