# AetherXIV

AetherXIV restores the Final Fantasy XIV 1.23b experience through Core, Launcher,
and the optional Umbra plugin framework.

**Launcher 2.1.3 · Build 22052**

See the [2.1.3 Launcher release notes](docs/AETHERXIV_2.1.3_LAUNCHER_RELEASE_NOTES.md).

## Downloads

Choose the Launcher archive for your platform from [the 2.1.3 release](https://github.com/jackandcarter/AetherXIV/releases/tag/v2.1.3.22052).

| Platform | Launcher archive |
|---|---|
| Windows 11 x64 | `AetherXIV-2.1.3.22052-Windows-x64-Launcher.zip` |
| macOS 14+ on Apple silicon | `AetherXIV-2.1.3.22052-MacOS-arm64-Launcher.zip` |
| Linux x64 | `AetherXIV-2.1.3.22052-Linux-x64-Launcher.tar.gz` |
| SteamOS x64, Desktop Mode | `AetherXIV-2.1.3.22052-SteamOS-x64-Launcher.tar.gz` |

Each Launcher archive includes Umbra. macOS, Linux, and SteamOS also include
Wine. Windows uses the native client helper. The [2.1.2 release](https://github.com/jackandcarter/AetherXIV/releases/tag/v2.1.2)
continues to provide Core and full packages for self-hosting.

## Corresponding source

Find the 2.1.3 Launcher corresponding-source download on [AetherXIV Discord](https://discord.gg/enumbQDz35). Sign in to Discord and join the server to access it.

See [third-party notices](THIRD_PARTY_NOTICES.md) for bundled dependency sources.

## Getting started

1. Extract the archive into a writable folder and open AetherXIV Launcher.
2. Select **Demi Dev Server** to play on **Shiva**, or select your existing server.
3. Locate and validate your own Final Fantasy XIV 1.23b client. macOS requires
   Rosetta 2. Linux and SteamOS users should check the requirements in **Runtime**.
4. For framework updates and plugin installation, see the [Launcher guide](docs/LAUNCHER_GUIDE.md#launcher-and-umbra-updates).

## Documentation

Start with the [documentation index](docs/README.md) or choose your platform:

| Windows | macOS | Linux | SteamOS |
|---|---|---|---|
| [Install and dependencies](docs/setup/WINDOWS.md) | [Install and dependencies](docs/setup/MACOS.md) | [Install and dependencies](docs/setup/LINUX.md) | [Install and dependencies](docs/setup/STEAMOS.md) |

- [Core guide](docs/AETHERXIV_CORE_GUIDE.md): services, maintenance, character recovery, backups, and realm status.
- [Launcher guide](docs/LAUNCHER_GUIDE.md): server profiles, client and runtime validation, graphics, and Umbra.
- [Database setup and migration](docs/DATABASE_SETUP_AND_MIGRATION.md), [hosted servers](docs/HOSTED_SERVER.md), and [runtime requirements](docs/BUILD_AND_RUNTIME_DEPENDENCIES.md).
- [Using Umbra](docs/umbra/USING_UMBRA.md) and [Factory](docs/umbra/FACTORY.md).
- [Plugin SDK quickstart](docs/UMBRA_SDK.md) and [API reference](docs/umbra/PLUGIN_DEVELOPMENT.md), including UI, diagnostics, resource loading, and appearance services.
- [Troubleshooting and bug reports](docs/DEBUGGING_AND_BUG_REPORTING.md).

Plugin authors can use the public API DLL shipped with Launcher. This repository
provides SDK documentation and examples; it does not add a separate SDK download.

## Integrity and support

`SHA256SUMS.txt` covers the four 2.1.3 Launcher archives. Compare your download
against that file before extracting it.

For issues, include the platform, build number, steps to reproduce, and relevant
Core or Launcher logs. Remove passwords, account details and other private data
before sharing logs. Restoration remains ongoing; see the release notes for
features that are incomplete or disabled by default.

The game client and extracted game assets are not distributed here. See the
included [license](LICENSE), [third-party notices](THIRD_PARTY_NOTICES.md), and
[trademark notice](TRADEMARKS.md).
