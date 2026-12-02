# Windows packaging and acceptance

Use the [README prerequisites](../README.md#prerequisites) and package from the repository root.

```powershell
pnpm install --frozen-lockfile
pnpm package
pnpm test:desktop
```

## Artifacts for Windows x64

| Use | Artifact |
| --- | --- |
| Setup from the build directory | `build/stable-win-x64/LifeOS-Setup.exe` with its neighboring `.installer/` directory |
| Setup on another machine | Extract `artifacts/win-x64-LifeOS-Setup.zip` and run `LifeOS-Setup.exe` with `.installer/` beside it |
| Portable app | Extract `artifacts/stable-win-x64-LifeOS.tar.zst` and run `LifeOS/bin/launcher.exe` |

The package includes the Zig shell, the web client, and `Resources/app/lifeos-service/lifeos.exe`. The target machine needs the system WebView2 runtime. The installer and portable app use `%APPDATA%\dev.a5in.lifeos\lifeos.db` by default.

## What the smoke test covers

`pnpm test:desktop` extracts the portable archive and launches it with a temporary data directory. It checks that a CLI capture appears live in the desktop, a desktop capture is searchable from the CLI, and each of the six feature pages and Today render without browser errors. The test opens the More menu for the feature pages.

## Manual checks

Use a disposable Windows profile for install, upgrade, and uninstall testing. Close the previous window and run `lifeos stop` for that profile before switching builds so the next launch uses the intended service and client assets.

1. Run Setup, open LifeOS, capture an item, and confirm search, archive, and restore. Close and reopen the app and check that the record persists.
2. Use the installed `lifeos.exe` with the window closed. Reopen the app and check the same workspace and record. Use the CLI bundled with the tested build.
3. Install a newer build over the older one and verify the same data opens. Test the [in-app update](UPDATES.md#test-with-a-local-canary-feed) separately. After uninstalling, record whether the data directory remains.
4. Repeat installation and persistence on a second machine. To test Windows sign-in startup, enable it in the Workspace menu, sign out and back in, and verify that the local service starts in the background without opening the desktop.

The portable smoke test and manual checklist cover different entry points. Installer-over-installer behavior, second-machine behavior, and live Windows sign-in acceptance are tracked in the [reliability backlog](../TODO.md).
