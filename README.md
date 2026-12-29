<p align="center">
  <img src="roundo.png" width="112" alt="Roundo icon">
</p>

<h1 align="center">Roundo</h1>

<p align="center">
  Rounded screen corners for Deepin 25 and other Linux desktops.
</p>

Roundo rounds the four corners of your desktop. It places a small transparent
window on each corner of each monitor and paints an opaque mask shaped like
the outside of a rounded corner. The window lets mouse clicks pass through,
so it never blocks the pointer. It works on X11, Wayland and Treeland.

## Features

- Click-through rounded corners on every monitor.
- Presets for the radius and corners, per-screen settings, and a choice of
  rounded corners.
- Mask colour and opacity controls.
- Deepin 25 look: Qt 6 with the official Deepin `chameleon` style, system
  font and size.
- Light, dark and automatic theme, with the desktop accent colour.
- Four application icon variants for the launcher, the dock and the windows.
- Tray icon through StatusNotifierItem, with hover text and a menu.
- Start at login, single instance, command-line control for keyboard
  shortcuts.
- English and 12 translations: French, German, Spanish, Italian, Japanese,
  Dutch, Polish, Portuguese (Brazil), Russian, Turkish, Ukrainian and
  Chinese (Simplified).

## Installation

Download a package from the releases page, or build it from the sources:

```sh
sudo apt install ./dist/coati-roundo_*.deb
```

Runtime dependencies: `python3` (3.9 or later), `python3-pyqt6`,
`python3-gi`, `qt6-wayland`, `libwayland-client0` and `dde-qt6integration`
(Deepin `chameleon` style; Qt falls back to Fusion when it is absent).
Recommended: `hicolor-icon-theme` and `xdg-utils`.

To build the package, you also need `gettext`, `desktop-file-utils` and
`dpkg-deb`.


## Settings

Four presets set the radius and the corners in one click: **Discreet**
(14 px), **Normal** (25 px), **Large** (40 px) and **Top only** (25 px, top
corners only). A click on a corner in the preview turns its mask on or off.

The mask colour is picked with the colour button. It is the same on every
screen. Sliders set the mask opacity and the radius.

On a multi-monitor desktop, the **Screen** list selects one screen. The
radius and corners then apply to that screen only. **Apply to all** gives
every screen the settings of the selected screen; **Reset screen** removes
the per-screen override. The list updates when a monitor is plugged in or
unplugged.

By default, Roundo rounds only the outer corners of the desktop. The corners
between two screens stay square, because rounding them would leave a notch
in the middle of the desktop. The option **Round only the outer corners of
the desktop** turns that filter off.

The settings window has three cards:

- **Rounded corners**: enable Roundo, start it at login, corner preview,
  presets and the outer-corners option.
- **Appearance**: radius, opacity, mask colour, theme.
- **Application icon**: the four icon variants.

Autostart uses the entry installed in `/etc/xdg/autostart/`. When you turn
it off, Roundo writes a mask file in `~/.config/autostart/roundo.desktop`;
when you turn it on again, it deletes that file.

Settings are saved in `~/.config/roundo/config.json`. The log is written to
`~/.config/roundo/roundo.log` and rotates to `roundo.log.1` at 1 MB. The
**Open log** link in the About dialog opens the log file.

## Command line

```sh
coati-roundo --toggle          # turn rounded corners on or off
coati-roundo --radius 30       # 30 px radius on all screens
coati-roundo --radius 30 --screen 2
coati-roundo --settings        # open the settings window
coati-roundo --version
coati-roundo --debug           # details on stderr and in the log file
coati-roundo --autostart       # start without the settings window
```

When Roundo is already running, the new command goes to the running
instance. `--toggle` is made for a keyboard shortcut.

## Desktop integration

### Theme and system font

The theme is chosen in the settings window: automatic (follows the light or
dark theme of the desktop, with a dedicated switch), light or dark. Roundo
builds the Qt palette for the chosen mode and uses the desktop accent colour.
Changes on the desktop are applied live. The interface uses the system font
family and size, and text sizes follow the system font size.

### Deepin 25 interface

The whole interface uses Qt 6 (PyQt6). Buttons, sliders, check boxes, group
boxes and lists use Deepin's official Qt style, `chameleon`, from
`dde-qt6integration`. Without that package, Qt falls back to Fusion.

The settings window and the About dialog follow the Deepin UI gallery:
Deepin group boxes, stock chameleon buttons, the Deepin switch (50 x 24 px
track, rounded-rectangle knob, accent colour when on, as in Luma) and the
window palette background.

### Application icon

The icon is chosen in the settings window. The chosen variant is copied to
`~/.local/share/icons/hicolor/<size>/apps/` for every hicolor size (16 to
512 px), with the `roundo.png` alias. Roundo also writes a desktop entry
override in `~/.local/share/applications/roundo.desktop` and sets the icon on
its windows.

| Default | Variant 1 | Variant 2 | Plain |
|---|---|---|---|
| <img src="roundo.png" width="72" alt="Default icon"> | <img src="roundo-2.png" width="72" alt="Variant 1 icon"> | <img src="roundo-3.png" width="72" alt="Variant 2 icon"> | <img src="roundo-plain.png" width="72" alt="Plain icon"> |

The four variants ship in `/usr/share/roundo/icons/`.

## Wayland and Treeland

On X11, the overlays are placed exactly. A Wayland client cannot place its
own windows, and Qt has no layer-shell support. On Treeland or another
Wayland compositor, Roundo creates its corner overlays with the
`zwlr_layer_shell_v1` protocol (the protocol used by `gtk-layer-shell`),
directly through `libwayland-client`: one small surface per corner, anchored
to the screen corner, with an exclusive zone of -1 and an empty input region
so clicks pass through. The settings window and the tray icon stay native
Qt 6. When the compositor does not offer `zwlr_layer_shell_v1`, Roundo falls
back to Qt windows and the settings window shows a warning.

## Tray icon

Roundo publishes its own tray item (StatusNotifierItem). Hover shows
"Roundo", a left click opens the settings window and a right click opens the
menu. The desktop draws the menu itself, so it also works on Wayland.
Without the D-Bus modules (python3-gi), Roundo falls back to the Qt system
tray icon (`QSystemTrayIcon`).

