# Using Umbra with AetherXIV

Umbra ships inside the Launcher packages available from the public
[AetherXIV download page](https://github.com/jackandcarter/AetherXIV/releases).

## Launcher controls

Enable Umbra in the Launcher's **Umbra** tab to load the verified framework with
the supported game client. **Safe Mode** loads system plugins only.
**Check for updates** verifies the signed Launcher and Umbra catalogs on demand.
With **Demi Dev Server** selected, Launcher checks for newer Launcher builds at
startup and installs any required Umbra build before starting the game. Local
and custom profiles can play with the compatible installed or bundled framework.

## Plugins

Open **Umbra → Library** in game. On Demi Dev Server, Umbra refreshes the signed
**AetherXIV Public Repository** at startup. Browse compatible packages in
**Discover** and select a card to view its details. **Installed** shows the
source of each installed package. Use **Install supported release** to switch
an existing local copy to the official package when offered.

Click the startup update notice or open **Updates** to install available
updates. Framework build numbers and plugin API versions are independent. Umbra
2.1.3 accepts plugin APIs 2.0 through 2.1.3, subject to each plugin's minimum
framework version. Manage custom HTTPS sources under **Repositories**. See
the [SDK guide](../UMBRA_SDK.md) for package and API contracts.

## Troubleshooting context

Check the exact client build, Umbra bundle receipt, startup logs, and whether the
problem persists in safe mode. On macOS/Linux/SteamOS also identify the bundled
Wine version and platform. An unavailable client service is a reported capability
state, not permission to guess memory layouts or silently substitute another
client binding.

The local [launcher guide](../LAUNCHER_GUIDE.md) and
[debugging/reporting guide](../DEBUGGING_AND_BUG_REPORTING.md) are copies
from AetherXIV for convenient context. Their originals remain owned by AetherXIV.
