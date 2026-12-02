# Illusion‑SkinEffects‑FOV‑Fix‑Tracker

**Author:** NoviceBarrier

**Category:** Games · Trainers · Mods

---

## Overview

Illusion‑SkinEffects‑FOV‑Fix‑Tracker is an open‑source enhancement for games that use the Illusion engine. It lets you fine‑tune the field‑of‑view (FOV) and adjust skin‑related visual effects, providing smoother gameplay and consistent visuals across different resolutions and monitor setups.

---

## Features

- **Precise FOV adjustment** – change the camera angle on the fly or via a saved preset.
- **Skin‑effects correction** – fix clipping, stretching, or flickering of character skins caused by resolution changes.
- **Overlay display** – optional on‑screen readout showing current FOV and effect status.
- **Automatic tracking** – detects when the game window gains focus and reapplies the last configuration.
- **Cross‑game compatibility** – works with any Illusion‑engine title that supports external configuration files.
- **Open‑source & community‑driven** – contributions are welcome via pull requests.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `IllusionSkinFOVFix.exe` (or the appropriate launcher for your OS).

4. Follow the on‑screen prompts to select the target game executable.

---

### Quick Start

| Action | Shortcut / Button |
|--------|-------------------|
| Open the main panel | `Ctrl + Alt + I` |
| Increase FOV by 5° | `Ctrl + ↑` |
| Decrease FOV by 5° | `Ctrl + ↓` |
| Toggle skin‑effects overlay | `Ctrl + O` |
| Save current settings as preset | `Ctrl + S` |
| Load a saved preset | `Ctrl + L` |

### Advanced Settings

The configuration file `config.ini` (generated after first run) contains sections such as:

```ini
[General]
AutoApply=true
OverlayEnabled=true

[FOV]
BaseValue=75
StepSize=5
MinValue=60
MaxValue=120

[SkinEffects]
FixClipping=true
FixStretching=true
Intensity=0.85
```

Edit the file with any text editor to customize defaults, step sizes, or enable/disable specific fixes.

### Command‑line options

```
IllusionSkinFOVFix.exe -game "Path\To\Game.exe" -fov 90 -preset default
```

- `-game` – path to the game executable.
- `-fov` – initial field‑of‑view value.
- `-preset` – name of a saved preset to load at start‑up.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑idea`).
3. Make your changes and ensure they pass the existing tests.
4. Submit a pull request with a clear description of the improvement.

Please follow the standard [GitHub Contributor Covenant](https://www.contributor-covenant.org/) and keep the code base well‑documented.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, open an **Issue** on GitHub or join the discussion in the repository’s **Discussions** tab.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```