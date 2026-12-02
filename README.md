# LifeOS Local

LifeOS is a personal, local-first desktop app for capturing what is on your mind and organizing the parts of life that matter to you. The desktop app and CLI use the same local service and SQLite database; an account or cloud connection is not required.

## What is here

- An inbox for quick capture, with areas and workspaces for organizing items.
- Tasks, notes, events, expenses, income, item families, tags, calendars, Today, and Upcoming.
- Search across item titles, descriptions, types, tags, and area names.
- Archive and restore, plus confirmation before permanent deletion.
- A local CLI and desktop app backed by the same SQLite data and mutation logic.
- A Windows setup package containing the desktop, client assets, and local service.
- Reusable templates, recurring tasks/financial reminders, and durable automation rules.
- Habits, measurable goals, and activity history with Today check-ins.
- Project checkpoints, source snapshots, resume briefs, and read-only repository revival reviews.
- Reviewed client obligations, conflicting terms, invoices, partial payments/refunds, and evidence-based Today suggestions.

See [Productivity and local intelligence](docs/PRODUCTIVITY.md) and [Habits and progress](docs/HABITS.md) for workflows, CLI commands, and current limits.

## How it fits together

The Zig desktop shell uses Electrobun and system WebView2. It starts or discovers the Bun service, then opens the Solid 2 interface at the authenticated loopback URL. The service handles shared domain operations and SQLite transactions. The UI consumes the service's `live()` snapshot stream through a Solid async memo, so CLI writes appear in an open window. Solid Primitives handles responsive layout, event listeners, and the shared clock on Today.

The `lifeos` executable starts or discovers the service as needed, including when the desktop window is closed. The service listens on loopback and stores data on the machine. See [Desktop, CLI, and local service](docs/CLI-ARCHITECTURE.md) for process lifetime, authentication, and the CLI contract.

## Prerequisites

For Windows development and packaging, install:

- Node.js 22.12 or newer and pnpm 12.15.0 (pinned through `packageManager`).
- The Windows WebView2 runtime and Hutch on `PATH`. Install Hutch with:

  ```powershell
  & ([scriptblock]::Create((irm https://hutch.blackboard.sh/hutch/install.ps1)))
  ```

  The `@hutch` pragma in `hutch.config.ts` selects Hutch 0.31.0, which resolves the Electrobun 2.0.8 and Zig 0.17.0 versions pinned by the project.
- [Bun](https://bun.com/) 1.4 or newer to compile the service executable.
- [uv](https://docs.astral.sh/uv/) for the Python utility scripts.

## Run the desktop app

```powershell
pnpm install --frozen-lockfile
pnpm dev:desktop
```

The command builds the service and desktop shell, then opens the UI with Vite live reload. It shares the installed app's local data by default. Set `LIFEOS_DEV_DATA_DIR` before launch to develop against an isolated profile. A running service is reused. To load backend changes, close the app, run `lifeos stop` for the relevant data directory, then restart development.

## Use the CLI

The Windows package includes `lifeos.exe` under `Resources/app/lifeos-service` in the installed app directory. Run it from that folder, or add the folder to your user `PATH`.

```powershell
lifeos help
lifeos workspaces
lifeos areas
lifeos list
lifeos capture "Call the dentist"
lifeos search "dentist"
lifeos done ITEM_ID
lifeos archive ITEM_ID
lifeos restore ITEM_ID
lifeos --workspace WORKSPACE_ID --json list
lifeos stop
```

Data commands default to the active workspace. With `--json`, successful data commands produce machine-readable output. Errors go to stderr with a nonzero exit code. `capture` creates an unsorted inbox item. `done` applies to an item already typed as a task. Run `lifeos stop` to stop the local service. It starts again when needed. Use the CLI and service from the same build.

## Data and migrations

On Windows, the database is `%APPDATA%\dev.a5in.lifeos\lifeos.db`. The desktop and CLI share this file. Migrations are in [`server/migrations`](server/migrations). Add a new file for schema changes so applied migrations retain their checksums.

```powershell
uv run --no-project scripts/inspect_db.py
```

Back up data you want to keep before migration or uninstall experiments. `scripts/reset-db.py` moves the database aside and removes its sidecar files in the default profile, which is shared by the installed app and development by default. Use it only for an intentional reset after closing the app and stopping the service.

## Build and run Windows Setup

```powershell
pnpm package
```

Run `build/stable-win-x64/LifeOS-Setup.exe` with its neighboring `.installer` folder. To move Setup, extract all of `artifacts/win-x64-LifeOS-Setup.zip` and run the EXE from the extracted folder. For a portable run, extract `artifacts/stable-win-x64-LifeOS.tar.zst` and open `LifeOS/bin/launcher.exe` inside the extracted bundle.

Close the old desktop and stop its local service before switching builds so the newly packaged service supplies the client assets.

See [Windows packaging and acceptance](docs/WINDOWS-TESTING.md) for installed and portable checks.

## Checks

```powershell
pnpm check:fast
node --conditions=browser scripts/test_mutation_transport.mjs
node scripts/build-service.mjs
node scripts/test_live_server.mjs
node scripts/test_productivity_service.mjs
node scripts/test_habits_service.mjs
pnpm package
pnpm test:desktop
```

`pnpm check:fast` combines `pnpm typecheck` and `pnpm test:productivity`. Build the service before the compiled-service checks, and package the app before the desktop smoke test.

The domain, service, and desktop checks use isolated data. The desktop smoke test launches the extracted portable bundle and exercises capture in both directions with the CLI, plus navigation through the productivity pages.

## In-app updates

In a packaged build with a configured feed, open **More → Check for updates**. See [In-app updates](docs/UPDATES.md) for release artifacts and the local canary workflow. Publisher-signature enforcement, MSI distribution, and second-machine testing remain open.

## Project notes

- [Product milestones](plan.md) and [reliability backlog](TODO.md).
- [Build journey](journey.md) and [architecture research draft](docs/ARCHITECTURE-RETHINK-DRAFT.md).
