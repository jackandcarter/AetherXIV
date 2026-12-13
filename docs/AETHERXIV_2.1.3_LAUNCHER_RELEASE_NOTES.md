# AetherXIV Launcher 2.1.3

Build **22052** is available for Windows x64, macOS on Apple silicon, Linux x64, and SteamOS in Desktop Mode. Each package includes Umbra. macOS, Linux, and SteamOS include the AetherXIV Wine runtime. Windows uses the native launcher helper.

## What changed

- Fixed an Umbra startup crash reproduced on Arch Linux with DXVK. Launcher uses Wine's Windows locale APIs for Umbra's managed startup on Linux and SteamOS.
- **Automatic** is the default graphics setting for new Linux and SteamOS profiles. Launcher uses DXVK after its Direct3D 9 probe passes and falls back to WineD3D if DXVK is unavailable. Existing profiles keep their settings.
- Turning Umbra off disables injection, including on Demi Dev Server. When Umbra is on, **Log In & Play** checks the signed catalog and installs the verified framework build if needed.
- After the game starts on Demi Dev Server, you can close Launcher. Its bundled helper keeps the connection open and exits when the game closes, including after a crash.
- The Launch Log records the selected renderer and startup errors. Linux and SteamOS have an option to record detailed Wine diagnostics.
- On Demi Dev Server, relogging during Gridania's opening wolf battle restores the last completed dialogue checkpoint. Talk to Yda to start the battle again. Completed conversations carry forward.

## Get started

Extract the Launcher archive for your platform, select and validate your Final Fantasy XIV 1.23b installation, and choose **Demi Dev Server** to play on **Shiva**. Download the matching archive and checksum file from the [build 22052 release](https://github.com/jackandcarter/AetherXIV/releases/tag/v2.1.3.22052).

Launcher checks for platform updates when **Demi Dev Server** is selected. Use **Umbra → Check for updates** to check the Launcher and Umbra catalogs manually. Follow the [Launcher guide](https://github.com/jackandcarter/AetherXIV/blob/2.1.3/docs/LAUNCHER_GUIDE.md) for setup and troubleshooting.

## Corresponding source

Find the Launcher corresponding-source download on [AetherXIV Discord](https://discord.gg/enumbQDz35). Sign in and join the server to access it.
