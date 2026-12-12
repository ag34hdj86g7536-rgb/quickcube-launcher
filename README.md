# QuickCube Launcher

A native launcher for **Minecraft: Java Edition** on Linux and Windows.

Features include login via **Microsoft** and **Ely.by**, support for multiple **offline accounts**, mod installation
from **Modrinth**, support for **Fabric**, **Quilt**, **Forge**, and **NeoForge**, as well as
skins, capes, custom themes, and localization.

> This is an independent project. It is not an official product of Mojang Studios or
> Microsoft. Minecraft is a trademark of Mojang Studios.

## Features

- **Microsoft**: OAuth 2.0 device-code flow, Xbox Live, and Minecraft Services integration. 
Refresh tokens are stored locally, so you don't need to log in every time you launch the game.
- **Ely.by**: Yggdrasil authorization and `authlib-injector` support for playing on Ely.by servers.
- **Offline Accounts**: Manage multiple profiles, switch between them, delete them, and use offline UUIDs.
- **Minecraft Versions**: Install various releases, including the latest 26.x versions (requiring Java 25).
- **Mod Loaders**: Fabric, Quilt, Forge, and NeoForge.
- **Modrinth**: Search for and install mods, modpacks, resource packs, and shaders.
- **Skins and Capes**: Support for custom skins and capes, themes, and an interface available in Russian, Ukrainian, and English.

## Download

Builds are available in the **Releases** section of this repository:

- Windows: `QuickCubeLauncher.exe` (single file, no Python installation required)
- Linux: `QuickCubeLauncher-x86_64.AppImage` (64-bit)

> The download links point to the Releases section of this repository. ## Configuration

Data is stored locally:

- Linux: `~/.config/quickcube-launcher/`
- Windows: `%APPDATA%\quickcube-launcher\`

Key files:

- `config.json` — settings, accounts, and the selected version;
- `launcher.log` — local log file;
- `authlib-injector/` — component for Ely.by;
- `jdks/` — downloaded Java runtimes (if applicable).

Passwords are not saved. Access tokens and refresh tokens are stored only in the local
configuration file.

## Custom Microsoft `client_id`

A public `client_id` is used by default, which may cause the Microsoft consent
screen to display the name of a different launcher. You can specify your own
`client_id` in `config.json`:

```json
"ms_client_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

or via the `QUICKCUBE_MS_CLIENT_ID` environment variable. Note that new Microsoft
applications require separate approval for access to the Minecraft API.

## Privacy

The launcher does not collect telemetry and does not rely on a central server. For more
details, see: [privacy.html](privacy.html).
