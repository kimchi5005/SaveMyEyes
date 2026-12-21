# SaveMyEyes

<p align="center">
  <strong>An open-source screen dimmer originally created by <a href="https://kraftpixel.com">KraftPixel</a></strong>
</p>

A lightweight Windows desktop utility that reduces screen luminance via a software overlay for visual comfort. The overlay is automatically hidden from screenshots and screen recordings.

<p align="center">
  <a href="https://github.com/kimchi5005/SaveMyEyes/releases/latest">
    <img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-2ea44f?style=for-the-badge&logo=windows&logoColor=white" />
  </a>
</p>

## Features

- **Adjustable Dimming** — Reduce screen brightness from 0% to 90%
- **Multi-Monitor Support** — Independent brightness per display, remembers settings by display name
- **Capture-Safe** — Automatically hidden from screenshots and recordings
- **Global Hotkeys** — Control dimming from anywhere (targets the monitor under the cursor)
- **Lightweight** — Native Windows app, near-zero CPU usage, minimal RAM
- **Modern UI** — Clean, dark theme interface with card-based layout
- **Windows Native** — Native Windows (Win32) build

## Hotkeys

### Windows

| Action | Shortcut |
|--------|----------|
| Toggle On/Off | `Ctrl + Alt + End` |
| Increase Opacity | `Ctrl + Alt + Up` |
| Decrease Opacity | `Ctrl + Alt + Down` |

## Installation

### Windows

Download the latest `.exe` from the [Releases](https://github.com/kimchi5005/SaveMyEyes/releases) page. The `.exe` is portable — no installation required.

## Screenshots

- Dimmer tab:

  ![Dimmer Tab](windows/src/assets/screenshot-dimmer.png)

- Settings tab:

  ![Settings Tab](windows/src/assets/screenshot-settings.png)

- Shortcuts tab:

  ![Shortcuts Tab](windows/src/assets/screenshot-shortcuts.png)

## Tech Stack

- **Language:** Rust
- **Windows UI:** Native Win32 owner-drawn controls (GDI) via [windows-rs](https://github.com/microsoft/windows-rs)

## Configuration

Settings are stored as JSON:

| Platform | Path |
|----------|------|
| Windows | `%AppData%\SaveMyEyes\config.json` |

Persisted settings include: opacity level, enabled state, autostart preference, and multi-monitor brightness per display name.

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE) for details.

## Acknowledgments

SaveMyEyes is built with these amazing open-source projects:

- [Rust](https://www.rust-lang.org) — Systems programming language
- [windows-rs](https://github.com/microsoft/windows-rs) — Rust bindings for Windows APIs

## Credits

Originally created by [KraftPixel](https://kraftpixel.com).

Modified and maintained by [kimchi](https://kimchi64.dev).