<div align="center">

<img src="assets/logo.png" alt="PocketMC" width="140" />

# PocketMC

**Local-first Minecraft server management, without the terminal mess.**

Create, run, customize, monitor, back up, and share Minecraft servers on your own hardware.

[![Windows](https://img.shields.io/badge/Download-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/PocketMC/pocket-mc-windows/releases/latest)
[![Linux](https://img.shields.io/badge/Download-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/PocketMC/pocket-mc-linux-mac/releases)
[![macOS](https://img.shields.io/badge/Download-macOS-555555?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/PocketMC/pocket-mc-linux-mac/releases)

[Website](https://pocketmc.github.io/pocket-mc-website/) · [Discord](https://discord.gg/mWdMr8Mc2m) · [Reddit](https://www.reddit.com/r/PocketMC/) · [YouTube](https://www.youtube.com/@OfficialPocketMC) · [Support us](https://www.buymeacoffee.com/sahaj33)

[![Windows release](https://img.shields.io/github/v/release/PocketMC/pocket-mc-windows?style=flat-square&label=Windows)](https://github.com/PocketMC/pocket-mc-windows/releases)
[![Linux and macOS releases](https://img.shields.io/github/v/release/PocketMC/pocket-mc-linux-mac?style=flat-square&label=Linux%20%26%20macOS)](https://github.com/PocketMC/pocket-mc-linux-mac/releases)
[![MIT license](https://img.shields.io/github/license/PocketMC/pocket-mc-windows?style=flat-square)](https://github.com/PocketMC/pocket-mc-windows/blob/master/LICENSE)

</div>

---

## Your hardware. Your servers. Your worlds.

PocketMC is an independent open-source project building desktop tools for Minecraft players, server owners, and communities. It brings server setup, runtime management, networking, add-ons, and day-to-day administration into one graphical application.

PocketMC is **not a cloud hosting service or Minecraft client launcher**. Your servers run on your machine, with optional integrations for public connectivity, remote administration, and off-site backups.

## Choose your platform

| | Windows | Linux & macOS |
| :--- | :--- | :--- |
| Application | [PocketMC Windows](https://github.com/PocketMC/pocket-mc-windows) | [PocketMC Linux & macOS](https://github.com/PocketMC/pocket-mc-linux-mac) |
| Platforms | Windows 10 (1809+) / 11, x64 | Linux x64; macOS Apple Silicon / Intel |
| Desktop framework | C# / .NET 8 / WPF | C# / .NET 8 / Avalonia UI |
| Installation | Windows setup executable | Universal installer, Linux archives, macOS DMG / ZIP |
| Downloads | [Latest release](https://github.com/PocketMC/pocket-mc-windows/releases/latest) | [Releases & packages](https://github.com/PocketMC/pocket-mc-linux-mac/releases) |
| Documentation | [Windows guide](https://github.com/PocketMC/pocket-mc-windows#readme) | [Linux & macOS guide](https://github.com/PocketMC/pocket-mc-linux-mac#readme) |

The Windows application is the reference experience for the cross-platform project. Consult each platform's release notes for current feature availability and limitations.

## Supported Minecraft server software

| Java Edition | Bedrock Edition | Cross-play |
| :--- | :--- | :--- |
| Vanilla, Paper, Fabric, Forge, NeoForge | Bedrock Dedicated Server, PocketMine-MP | Geyser + Floodgate on compatible Java servers |

## What you can do with PocketMC

The Windows application provides the following capabilities; Linux and macOS availability may vary by release.

| Feature | Capabilities |
| :--- | :--- |
| Server management | Isolated instances, managed Java and PHP runtimes, existing server imports, portable exports, scheduled restarts, crash recovery |
| Live monitoring | CPU, RAM and player metrics, searchable console, persistent logs and diagnostics |
| Multiplayer networking | Playit.gg game tunnels, port conflict detection, interactive ports map, Geyser/Floodgate and Simple Voice Chat integration |
| Mods & plugins | Modrinth, CurseForge, Poggit, modpacks, Bedrock packs, compatibility checks and dependency resolution |
| World protection | Scheduled and manual backups, integrity checks, staged restore, Google Drive, Dropbox and OneDrive replication |
| Version updates | Compatibility checks, staged updates, pre-update snapshots and rollback |
| Remote administration | Mobile-friendly web dashboard, live console, players, files, backups, granular user permissions, QR pairing and optional HTTPS tunnels |
| AI intelligence | Session summaries and crash analysis with supported AI providers, including local Ollama models |
| Desktop experience | Custom themes, accent colors, wallpapers, notifications, tray integration and Discord Rich Presence |

### See PocketMC in action

<div align="center">

<a href="https://github.com/PocketMC/pocket-mc-windows#screenshots">
<img src="https://raw.githubusercontent.com/PocketMC/pocket-mc-windows/master/docs/assets/screenshots/screenshot-dashboard.png" alt="PocketMC Windows dashboard" width="850" />
</a>

<sub>Windows desktop dashboard. Explore more screenshots in the platform repository.</sub>

</div>

## The PocketMC ecosystem

| Project | Purpose |
| :--- | :--- |
| [pocket-mc-windows](https://github.com/PocketMC/pocket-mc-windows) | Windows desktop server manager |
| [pocket-mc-linux-mac](https://github.com/PocketMC/pocket-mc-linux-mac) | Cross-platform desktop server manager |
| [pocket-mc-website](https://github.com/PocketMC/pocket-mc-website) | Official website and product information |
| [pocket-mc-telemetry](https://github.com/PocketMC/pocket-mc-telemetry) | Public telemetry dashboard and aggregate usage visualizations |
| [.github](https://github.com/PocketMC/.github) | Organization profile and community configuration |

Explore the [live telemetry dashboard](https://pocketmc.github.io/pocket-mc-telemetry/) for ecosystem activity and adoption metrics.

## What we believe in

- **Local-first:** keep your server files and worlds on hardware you control.
- **Accessible by design:** make server hosting approachable without sacrificing advanced controls.
- **Reliability matters:** prioritize safe downloads, recoverable updates, backups, and clear diagnostics.
- **Open development:** welcome contributions, feedback, and transparent discussions.

## Contribute

Whether you write code, report bugs, improve documentation, test releases, or help other players, you can contribute to PocketMC.

- [Windows issues](https://github.com/PocketMC/pocket-mc-windows/issues) · [Windows contributing guide](https://github.com/PocketMC/pocket-mc-windows/blob/master/CONTRIBUTING.md)
- [Linux & macOS issues](https://github.com/PocketMC/pocket-mc-linux-mac/issues)
- [Join the Discord community](https://discord.gg/mWdMr8Mc2m)
- [Security reporting](https://github.com/PocketMC/pocket-mc-windows/blob/master/SECURITY.md)

For development, follow the platform-specific build and testing instructions. For significant changes, open an issue to discuss the approach before submitting a pull request.

## License & independence

The Windows desktop application is released under the [MIT License](https://github.com/PocketMC/pocket-mc-windows/blob/master/LICENSE). Refer to individual repositories for their licensing terms.

PocketMC is an independent project and is not affiliated with or endorsed by Mojang or Microsoft. Minecraft and third-party trademarks belong to their respective owners. Optional integrations may require separate accounts, API keys, or service terms.

---

<div align="center">

**Build servers locally. Manage them cleanly. Keep your worlds yours.**

[![Support PocketMC](https://img.shields.io/badge/Support-PocketMC-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/sahaj33)

</div>
