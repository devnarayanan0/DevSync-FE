# DevSync desktop (Electron + React)

Desktop client that watches local folders and syncs them to cloud storage (S3, Google Drive) through a separate Spring Boot backend. This repo is the client only.

**Intended behaviour for now: one-way, local -> cloud.** File bytes go through the backend as multipart uploads. The README describes direct-to-provider, bidirectional sync; that is not what the code does.

## Commands
- `npm install` - also rebuilds better-sqlite3 for Electron's ABI (postinstall)
- `npm run dev:all` - Vite on :3000 + Electron. The main process does not hot reload; restart after editing `electron/`
- `npm run lint` - typecheck (there are no tests); `npm run build` - renderer + main
- `npm run build:macos` / `build:windows` - installers

Config: copy `.env.example` to `.env` (`API_BASE_URL`, default `http://localhost:8080`).

## Layout
- `electron/main.ts` - window, tray, all IPC handlers
- `electron/preload.ts` - exposes `window.electronAPI`
- `electron/services/` - `FolderWatcherService` (chokidar -> `sync_queue`), `SyncService` (queue processing, full sync), `SyncSchedulerService` (cron), `AwsService` / `GoogleDriveService` (backend endpoints), `ApiClient` (axios + JWT), `DatabaseService` (SQLite schema, settings)
- `src/lib/electron.ts` - the renderer's only route to IPC, with browser fallbacks
- `src/App.tsx` - app state, tabs, dashboard; `src/components/` - pages and wizards

Live path: file change -> watcher -> `sync_queue` row -> `processQueueForRequest` -> provider service -> backend.

## Conventions
- A new IPC call touches four places: service, `main.ts` handler, `preload.ts`, `src/lib/electron.ts` (type + wrapper).
- Renderer never calls the backend or Node APIs directly.
- `dist-electron/` is generated; edit `electron/`.
- Packages imported by `electron/` belong in `dependencies` (they ship unbundled); build tools in `devDependencies`.
- The app's SQLite file lives in Electron `userData`, not the repo.

## Known gaps (delete each line once fixed)
- Uploads lose file contents: `ApiClient`'s default JSON content type makes axios serialise FormData as JSON.
- UI is mostly mocked: login/register, AWS verify, Google OAuth and Settings diagnostics are timers; bucket/drive lists are empty, so the wizards cannot get past step 5. The matching IPC wrappers exist but are unused.
- Wizards do not save `tenantId`, `bucketName` or `folderId`, which `SyncService` needs.
- "Sync" buttons only set status to `syncing`; nothing calls `syncTriggerNow`.
- `SyncService.runSync` (cron) is bidirectional and can overwrite local files.
- Scheduler does not recognise "Every 5 Minutes", "Every 15 Minutes" or "Every 1 Hour" (the default).
- Packaged builds load `localhost:3000` unless `NODE_ENV=production`; `/logo.png`-style paths also break under `file://`.
- AWS secret key and JWT are stored in plaintext SQLite.
