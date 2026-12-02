# Desktop, CLI, and local service

The Windows desktop and CLI share one Bun service per data directory. The service owns the SQLite connection, domain validation, writes, and background scheduling. Desktop and CLI actions therefore use the same rules and records.

## Startup and service lifetime

- `lifeos.exe` doubles as the CLI and the service launcher. [The launcher](../server/launcher.mjs) discovers a running service through `service.json` in the data directory. It checks the PID and makes an authenticated request before reusing the service. When needed, it starts a detached `serve` process that uses a lock file to coordinate startup and listens on a dynamic `127.0.0.1` port.
- [The Zig shell](../src/main.zig) calls `lifeos connection` and opens the Solid 2 interface in WebView2 through `/auth`. [The service middleware](../src/server/middleware.ts) exchanges the startup token for an HTTP-only session cookie. The CLI uses the token as a bearer credential on `/api`. `service.json` and the output of `lifeos connection` contain that credential.
- Closing the desktop leaves the service running. Recurrence and automations run while the service is active and catch up as applicable when it restarts. `lifeos stop` shuts down the service for the selected data directory. Discovery reuses a reachable service without a build compatibility check, so stop the old service before switching builds.
- Packaged builds serve bundled client assets. `pnpm dev:desktop` loads Vite at `127.0.0.1:1420` and [proxies](../vite.config.ts) `/auth`, `/api`, and `/_server` to the local service. Set `LIFEOS_DEV_DATA_DIR` for an isolated development profile and `LIFEOS_DATA_DIR` for a CLI invocation targeting that profile.

## Writes and live updates

[The backend](../server/backend.mjs) maps CLI requests and Solid server functions to the shared [domain API](../src/local/api.ts). [Storage](../server/storage.mjs) runs SQLite transactions and checks the checksums in `_sqlx_migrations` before applying new [migrations](../server/migrations). The default Windows database is `%APPDATA%\dev.a5in.lifeos\lifeos.db`.

The service sends an initial snapshot and publishes updated snapshots after mutations and scheduler changes. Each snapshot carries a service epoch and revision. The UI subscribes through [Solid's `live()` server function](../src/local/server-functions.ts) and applies snapshots to its [reactive store](../src/local/store.ts) through an async memo. A CLI capture can appear in an open desktop window without a refresh. Desktop mutations also receive the updated snapshot in their response.

## CLI contract

Run `lifeos help` for the named commands. Data commands default to the active workspace and accept `--workspace ID`. With `--json`, successful data commands write JSON to stdout. Failures write a message to stderr and exit nonzero. Run `help` and `stop` as standalone commands.

`lifeos query QUERY_NAME [ARGS_JSON]` and `lifeos run OPERATION_NAME ARGS_JSON` accept JSON objects and supply the chosen workspace ID. `run` is limited to the productivity feature namespaces. Dedicated commands cover item capture, completion, archive, and restore. The workspace argument alone does not guarantee that every generic selector checks ownership. The [reliability backlog](../TODO.md) tracks scoping, full desktop-to-CLI parity, and retry behavior.

See the [README](../README.md) for setup and commands, the [Windows testing guide](WINDOWS-TESTING.md) for acceptance checks, and the [update guide](UPDATES.md) for release and canary testing.
