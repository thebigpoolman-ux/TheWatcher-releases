# TheWatcher — Releases

Binary releases for [The Watcher](https://github.com/thebigpoolman-ux/TheWatcher), Richard's personal mission-control desktop app for OpsDev projects.

**The source repository is private.** This repo exists only to host the installer assets that the in-app auto-updater downloads.

## Install

Grab the latest `thewatcher-*-x64-setup.exe` from [Releases](https://github.com/thebigpoolman-ux/TheWatcher-releases/releases/latest) and run it. After that first install, every subsequent version updates itself — the app downloads new releases in the background and installs them on next quit.

## Auto-update manifest

Each release ships three assets:

- `thewatcher-<version>-x64-setup.exe` — the NSIS installer
- `thewatcher-<version>-x64-setup.exe.blockmap` — delta-update map (electron-updater)
- `latest.yml` — version manifest electron-updater fetches on launch
