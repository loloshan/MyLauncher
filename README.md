# MyLauncher

A small, free, non-commercial desktop launcher for Minecraft: Java Edition, written in C# with Avalonia and [CmlLib.Core](https://github.com/CmlLib/CmlLib.Core). It is a personal project that I use myself and share privately with a few friends.

MyLauncher is not affiliated with, endorsed by or sponsored by Mojang, Microsoft, CurseForge, Overwolf or Modrinth. Minecraft is a trademark of Mojang Synergies AB.

## Features

- **Instances.** Every game setup is a separate instance with its own mods, saves, resource packs and settings. Libraries, assets and Java runtimes are shared between instances to save disk space.
- **Mod loaders.** Vanilla, Fabric, Forge and NeoForge. Releases, snapshots and April Fools versions can be chosen when creating an instance.
- **Mod manager.** For each instance the launcher shows the installed mods and lets the user enable, disable or delete them, or open the mods folder.
- **Mod catalog.** The user can search and install mods directly in the launcher, filtered by the game version and mod loader of the selected instance:
  - Modrinth (public API, no key needed);
  - CurseForge (requires an API key, see below).
- **Dependencies.** Required dependencies of a mod (for example Fabric API) are installed together with it.
- **Safe downloads.** Files are downloaded to a temporary file, checked against the SHA-1 hash from the API and only then moved into the mods folder. A file that is already installed is not downloaded again.
- **Customization.** Dark/light theme, accent color, animated gradient background.

## How the launcher uses the CurseForge API

The launcher is a client for the user's own computer. It does not host, mirror or redistribute any mod files.

- Requests are made only when the user acts: opening the catalog, searching, or clicking Install. There is no background polling, scraping or bulk downloading.
- A mod file is downloaded straight from the download URL given by the CurseForge API (or from the official download-url endpoint), and only when the user clicks Install.
- **Authors' choice is respected.** If an author has disabled third-party distribution for a project, the launcher does not download the file. It opens the mod's page on CurseForge instead, so the user can download it there.
- The launcher contains no ads, no payments, no donations and no paid features, so it takes no revenue away from authors.
- The API key is stored on the user's computer and is never uploaded anywhere or published in this repository.

## Status

Early personal project. The game is currently launched in offline mode with a nickname; Microsoft account sign-in is planned. Ready-made modpack support (Modrinth, FTB, CurseForge) is planned.

## Source code

The source code is not published yet. This repository currently only describes the project. A public release of the code may follow later.

## Contact

Questions or concerns from platform owners or mod authors are welcome. Please open an issue in this repository.
