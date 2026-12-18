# OpenCrosshair

OpenCrosshair is a free, open-source crosshair overlay for Windows. It draws a customizable
crosshair over your games, keeps a library of presets, and can switch the crosshair automatically
when a game you set up comes to the foreground.

**Website:** [Open the download page](site/index.html) (also in [`site/`](site/) to publish with GitHub Pages).

## Why OpenCrosshair

- **Free.** MIT license. No paid tier, no ads, no accounts.
- **No telemetry.** No usage data, crash reports or analytics.
- **Local.** Presets, profiles and settings are plain JSON files on your computer.
- **No injection.** It does not touch game memory, inject code or hook input. It draws its own
  separate window on top of the screen.

## Features

- **Overlay.** Transparent, click-through, always-on-top window. It never takes focus from the game.
- **Editor.** Live preview with controls for shape, length, thickness, gap, circle radius, dot size,
  rotation, X/Y offset, color, opacity, outline and shadow. Seven shapes: cross, dot, circle,
  cross + dot, dot ring, T shape and chevron.
- **Presets.** 64 built-in crosshairs plus your own, with categories, favorites and a recently used
  list. Import and export collections as JSON.
- **Game profiles.** Link a preset to a game by its executable name (for example `cs2.exe`).
  OpenCrosshair can switch to it automatically when that game is in the foreground.
- **Global hotkeys.** Toggle the crosshair and overlay, cycle presets or toggle auto profiles while
  playing. All hotkeys can be changed in Settings.
- **Positioning.** Center on a monitor, on the game window or at a custom spot, with X/Y offsets.
- **System tray and optional autostart.** Starts minimized to the tray if you want.

## Download

Download the latest release from the
**[Releases page](https://github.com/Pausiar/OpenCroshair/releases)**.

- **Installer** (`OpenCrosshair-<version>-setup.exe`): installs for your user, no administrator
  rights needed. Optional desktop shortcut and autostart.
- **Portable ZIP** (`OpenCrosshair-<version>-portable-win64.zip`): unzip and run
  `opencrosshair.exe`.

Requires **Windows 10 or newer, 64-bit**.

Settings, presets and game profiles are stored as JSON in `%APPDATA%\OpenCrosshair`. Logs go to
`%LOCALAPPDATA%\OpenCrosshair`. Nothing is sent anywhere.

## Quick start

1. Start OpenCrosshair and open the **Editor**. Adjust the crosshair and press **Apply**.
2. Turn on the overlay. The crosshair appears on the monitor you selected.
3. Save crosshairs you like in the **Presets** library, or pick one of the 64 built-in presets.
4. Under **Profiles**, add a game by its executable name and pick a preset for it. Turn on
   automatic profile switching to apply it when the game is in front.
5. Set games to **borderless fullscreen** or **windowed** mode.

### Default hotkeys

| Action | Hotkey |
|---|---|
| Toggle crosshair | `Ctrl+Alt+F1` |
| Toggle overlay | `Ctrl+Alt+F2` |
| Next preset | `Ctrl+Alt+Right` |
| Previous preset | `Ctrl+Alt+Left` |
| Toggle automatic game profiles | `Ctrl+Alt+F3` |

## Limitations

- **Exclusive fullscreen games cannot be overlaid.** Use borderless fullscreen or windowed mode.
- **Some anti-cheat systems may block or flag overlays.** Check your game's rules before use.
  OpenCrosshair never tries to get around anti-cheat or security restrictions.
- **Windows 10 or newer, 64-bit only.**
- **Process detection cannot see every process.** Programs running as administrator or with
  protected status may not match a game profile.
- **Hotkeys can conflict** with other programs that use the same keys; Settings reports conflicts.

## Build from source

Requires stable Rust (edition 2024, Rust 1.85+) and the MSVC build tools for Windows.

```powershell
cargo build --release
cargo test
```

See [docs/BUILDING.md](docs/BUILDING.md) for packaging and the installer.
More details: [privacy](docs/PRIVACY.md), [file format](docs/FILE_FORMAT.md),
[testing](docs/TESTING.md).

## License

MIT. See [LICENSE](LICENSE).
