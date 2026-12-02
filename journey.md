# LifeOS — Build Journey

A local-first desktop app I'm building for myself. One place for my life data, running on my machine, not in someone's cloud.

This is the build history. See the [README](README.md) for the current stack and commands.

---

## The Goal

- **LifeOS** is my personal dream project.
- Local-first, offline by default. My data stays on my disk.
- Desktop native, not a browser tab. Tray, autostart, updates, files, database.
- Built in public, one small milestone at a time.

_Detailed product vision: coming in a later entry._

## Why I Chose the Original Stack

- **Tauri v2** — real native shell, small binary, offline-first. Rejected Electron (too heavy), PWA (no real native access), Capacitor (mobile-first).
- **Solid 2 RC** — fine-grained reactivity, no virtual DOM. Fewer moving parts than React for a state-heavy app.
- **Vite 8 + TypeScript 7** — fast dev server, strict types.
- **pnpm** — stable, predictable lockfile.
- **SQLite** — single local file as the source of truth. No server, no sync, no login.
- Rule: **exact version pins**, no floating ranges on prerelease packages.

## Milestones

Five milestones in one sitting (Oct 27, 2026): an empty folder at 19:46, a signed self-updating app by 21:14 — 88 minutes start to finish.

**1 minute in — Foundation**
_19:47 · a window opens, every version pinned_
- Chose the stack and locked every version.
- Scaffolded the Tauri + Solid 2 project, no template magic.
- Got a window to open with a working dev build.

**13 minutes in — Local database**
_19:59 · todos survive a restart_
- Wired SQLite through the official Tauri SQL plugin.
- First migration creates the `todos` table; the DB file lives in app config, offline by default.
- First real feature: add, complete, and delete todos, persisted on disk.

**23 minutes in — Update pipeline, first pass**
_20:09 · the loop is wired, nothing to update yet_
- Signed update artifacts enabled in the bundle.
- In-app check → download → install → relaunch, with a silent startup check.
- No release host yet, so the flow is wired but not yet exercised end to end.

**48 minutes in — The port**
_20:34 · the real app, minus the cloud_
- Brought the hosted LifeOS interface over and replaced Convex and Better Auth with SQLite and a local profile.
- One SQLite file now backs a single reactive store: reads are memos, writes go to disk and reload the store.
- Swapped TanStack Router for Solid Router, so the whole stack is Solid-native again.
- Next: walk the real flow on desktop — capture, areas, item families, today, archive and restore.

**88 minutes in — Updates that ship**
_21:14 · 0.1.0 upgrades itself to 0.1.1_
- Dropped the placeholder host: the manifest is served from this machine on `127.0.0.1:8123`.
- One command builds the NSIS installer, signs it, and writes `latest.json`; another serves the folder.
- Ran the real loop: 0.1.0 found 0.1.1 in the sidebar, downloaded it, verified the signature, installed, and relaunched as 0.1.1.
- The repo stays at 0.1.0 on purpose, so the update stays testable without bumping anything.

**Next up, as of October 27**
- Walk the real product flow end to end on desktop: capture → areas → item families → today → archive/restore.
- Tray icon + autostart, plus the system-wide capture hotkey.
- Package a signed `.msi` next to the NSIS installer.
- Backup/export, so one SQLite file is never a single point of failure.
- Then the redesign pass on the new product vision.

### October 29, 2026 — A shared local backend and productivity workflows

_Times below are commit times in IST, not measured working sessions._

- **12:01–12:08 PM:** Made local mutations transactional, unified search behavior, and added a Windows MSI test build (`a79dfee`, `8c708cc`, `143139c`).
- **12:56 PM:** Added a local service and CLI, establishing a shared backend for desktop and command-line workflows (`590e471`).
- **9:53 PM:** Replaced the completed plan with new milestones and added reusable item templates with a starter library (`c77e502`, `89e0fb6`).
- **10:32–10:59 PM:** Added productivity and local intelligence engines and desktop workflows, then reconciled generated items, project checkpoints, and obligation follow-ups (`7b648ad`, `ecf0969`, `6e75975`).

### October 30, 2026 — Habits and progress

- **1:50 PM:** Added core habits and progress tracking (`f305486`).

### October 31, 2026 — Desktop reliability and daily flow

- **5:17–6:27 PM:** Fixed desktop startup after connecting to the service, refined responsive layouts, stabilized the sidebar, and corrected app-shell sizing (`184b7e8`, `b6584a2`, `f572ade`, `a0486ee`).
- **7:04–8:03 PM:** Refined daily workflow pages, documented reliability and CLI parity work, preserved form drafts, normalized mutation arguments, and added a live desktop development command (`eb97ad4`, `78a4af3`, `251ae76`, `9b57ea9`).

These timestamps show when changes were committed; they don't establish start times, continuous work, or time spent between commits.

## What Broke (and How I Fixed It)

- **First build failed: `icons/icon.ico not found`.** Tauri needs a Windows icon resource even when the icon list is empty. Fixed by generating a 1024px icon and running the Tauri icon generator.
- **Ecosystem lag is real.** TanStack's Solid adapters still target Solid 1, so they were dropped for v1. Only the few packages that actually support Solid 2 made the cut.
- **Editing a migration that already ran blocks startup.** SQLx stores a checksum per migration, so the app refused to boot: *"migration 1 was previously applied but has been modified"*. Fix was resetting the dev DB — and the new rule is: applied migrations are immutable, changes go in a new file.
- **The bundler could not download NSIS, but curl could.** Tauri's tool download kept failing with `timeout: global` while the same zip downloaded fine by hand. Fixed by pre-seeding `%LOCALAPPDATA%\tauri\NSIS` with the hashed toolset, so the bundler verifies it and skips the network entirely.
- **The Windows updater artifact is the installer, not a zip.** The publisher expected a `.nsis.zip` from v1 habits; v2 signs the `.exe` itself. One line of artifact matching fixed it.
- **A blank window was a stale dev cache.** An old Vite server held port 1420, so `tauri dev` never started and an older app instance answered instead. Killing the leftovers and clearing `node_modules/.vite` brought the real UI back.

## What I'm Learning

- Prerelease ecosystems reward patience: check tags, not just `latest`.
- Native builds fail on assets, not logic. Icons, manifests, and config bite first.
- Boring local storage beats clever cloud sync when the goal is owning your data.
- Small, committed milestones make the journey easy to tell.

## Ground Rules I'm Keeping

- Local-first or nothing. The app works with an on-device service and database.
- Pin versions. Upgrade deliberately, not by accident.
- No library before the problem exists.
- Ship a working window before shipping features.

## November 2, 2026 — Rethinking the foundation

**9:32 AM–2:48 PM IST · about 5 hours 16 minutes wall-clock** (including breaks).

Stepped back to rethink LifeOS's data model: keep a small, opinionated set of item types so people can capture life without designing their own database. Explored an immutable event log for future automation, formulas and relationships, and optional add-ons for domains like finance.

Researched local AI capture, model formats and inference speed, then benchmarked local Qwen and LFM alongside hosted models on 12 synthetic Hindi, Hinglish and English captures. Muse Glimmer passed 12/12 selected checks in one run but took 56 seconds; faster models made extraction mistakes. The benchmark is small, so the model choice still needs more testing. Saved the architecture draft, test prompt and benchmark results for the next session.

[Architecture research draft](docs/ARCHITECTURE-RETHINK-DRAFT.md) · [Benchmark prompt](docs/LIFEOS-MODEL-TEST-PROMPT.md) · [Benchmark results](docs/benchmarks)

## November 20, 2026 · Electrobun port

Replaced the Tauri desktop shell with a Zig shell using Electrobun and WebView2 while keeping the Solid interface and Bun service. Moved the ten SQLite migration files to `server/migrations` and checked that their bytes still matched. Added the Windows Setup bundle and an Electrobun updater. A local canary upgraded from 0.1.1 to 0.1.2 and reopened an existing SQLite record after relaunch.

The port landed on `main` in `0979a4d`. The [architecture guide](docs/CLI-ARCHITECTURE.md) and [update guide](docs/UPDATES.md) describe the current workflows.
