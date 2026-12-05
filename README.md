<h1 align="center">Roundo</h1>

<p align="center">Round the corners of your screen, with a click-through overlay for Deepin 25.</p>

Roundo draws a transparent, click-through overlay on each monitor and paints small opaque masks in the four corners. The result is rounded screen corners, similar to Displaperture on macOS, for Linux desktops.

The overlay never blocks input: it is sized to the corner radius only.

## Features

- Rounded masks on any combination of the four corners
- Adjustable corner radius (0–50 px, default 25 px)
- Adjustable mask opacity and color that follows the Deepin accent color
- Light and dark appearance that follows the Deepin theme
- Settings window with a per-corner toggle
- System tray icon (AyatanaAppIndicator3 when available, GTK status icon otherwise)
- Optional autostart at login
- Translated interface (German, Spanish, French, Italian, Japanese, Portuguese (Brazil), Russian, Simplified Chinese)

## Requirements

- Python 3.9 or newer
- GTK 3.24 with PyGObject (`python3-gi`, `python3-gi-cairo`, `gir1.2-gtk-3.0`)
- Optional: `gir1.2-ayatanaappindicator3-0.1` for the preferred tray backend

Roundo is developed for Deepin 25. It should run on other GTK 3 desktops, but this has not been tested.

## Session support

| Session | Status |
|---|---|
| X11 | Supported |
| Treeland (Deepin 25 Wayland compositor) | Supported with limitations: overlays may be mispositioned and may not pass clicks through as expected. A warning is shown in the settings window. |
| Other Wayland compositors | Same warning as Treeland. Behavior depends on the compositor. |

Roundo detects the session from `XDG_SESSION_TYPE`, `XDG_CURRENT_DESKTOP` and `XDG_SESSION_DESKTOP`.

## Installation

Install the Debian package:

```bash
sudo apt install ./roundo_1.0.1_all.deb
```

Then start Roundo from the application menu, or run:

```bash
roundo
```

## Usage

- Open the settings window from the application menu or the tray icon.
- Click a corner in the settings window to toggle its mask.
- Use the radius and opacity sliders to adjust the masks.
- Enable **Rounded corners** to start Roundo at login.
- Use **Reset to Defaults** to restore all settings.

To start in the background without opening the settings window:

```bash
roundo --autostart
```

