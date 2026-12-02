# In-app updates

Electrobun builds the update feed for the Zig desktop shell. The release feed and version come from [the packaging config](../electrobun.config.ts).

## Build and publish a Windows x64 update

Set the feed directory URL and new version before packaging. Use the same application identifier and channel as the installed build you want to update.

```powershell
$env:LIFEOS_RELEASE_URL = "https://downloads.example.com/lifeos"
$env:LIFEOS_RELEASE_VERSION = "0.1.1"
pnpm package
```

Upload the feed artifacts from `artifacts/` to that URL. Publish the archive, checksum, and any generated patches before replacing the update manifest so the files it references are already available.

- `stable-win-x64-LifeOS.tar.zst`
- `stable-win-x64-checksum.json`
- `stable-win-x64-update.json`
- Any generated patch files for this release

Distribute `win-x64-LifeOS-Setup.zip` for the initial install. Extract the entire ZIP before running Setup so the `.installer` payload remains beside the EXE. See [Windows testing](WINDOWS-TESTING.md) for install and persistence checks.

## Use the updater

Open **More → Check for updates** in a packaged build configured with a feed. Download the update, save any open edits, and select **Restart to update**. The Zig shell hands the staged update to Electrobun, stops the local service, and exits. The relaunched app uses the same default SQLite database.

## Test with a local canary feed

1. Use a disposable Windows profile. The updater relaunches with the normal user environment, so a session-only `LIFEOS_DATA_DIR` override can be lost on restart.
2. Set `LIFEOS_RELEASE_URL` to a loopback HTTP feed you control and set `LIFEOS_RELEASE_VERSION` to the older test version. Run `node scripts/build-service.mjs`, then `hutch electrobun build --env=canary`. Keep a copy of the older Setup ZIP and extract it before running Setup.
3. Install and launch the older canary, then create a record to check after the update. With the same feed URL, set a higher `LIFEOS_RELEASE_VERSION` and repeat the canary build. Serve the newer canary manifest, checksum, archive, and any patches from the feed directory.
4. Run the in-app update. Confirm it offers the newer version, restarts, opens the existing record, and serves the new build to the matching CLI.

The November 20 build recorded a same-machine canary relaunch with SQLite data intact. Production feed, publisher-signature enforcement, and second-machine acceptance remain open. [Build journey](../journey.md)
