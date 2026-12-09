# Development guide

[← Back to Shelfly](../README.md)

## Prerequisites

- **Bun 1.2+** (recommended; the project declares `bun@1.2.0`).
- **Rust stable** for desktop builds.
- **Tauri system prerequisites** for your operating system, including WebView/runtime dependencies. See the [Tauri prerequisites guide](https://tauri.app/start/prerequisites/).
- **Node.js 18+** is an alternative for frontend-only workflows, but the documented commands use Bun.

## Install

```bash
git clone https://github.com/IamThiago-IT/Shelfly.git
cd Shelfly
bun install
```

Optional Rust dependency check:

```bash
cd src-tauri
cargo check
cd ..
```

## Run

### Web / PWA

```bash
bun run dev
```

The Vite development server is configured for `http://localhost:1420`.

### Desktop

```bash
bun run tauri dev
```

## Build

### Frontend only

```bash
bun run build
```

### Desktop installers

```bash
bun run tauri build
```

Release workflows can also produce Windows `.exe` / `.msi`, macOS `.dmg` / `.app.tar.gz`, and Linux `.AppImage` / `.deb` / `.rpm` packages. See `.github/workflows/build.yml`.

## Checks

```bash
bun run typecheck   # TypeScript checks
bun run lint        # TypeScript checks (currently aliases typecheck)
bun run build       # Typecheck + production frontend build
```

Rust checks:

```bash
cd src-tauri
cargo check
cargo test
```

## Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19 + TypeScript + Vite 7 |
| **Styling** | Tailwind CSS 3 + shadcn/ui |
| **State** | Zustand 5 (`persist`) |
| **PDF engine** | `pdfjs-dist` 4 |
| **Icons** | Lucide React |
| **Desktop** | Tauri 2 (Rust) |
| **Database** | SQLite (`rusqlite`) |
| **Tauri plugins** | `dialog`, `fs`, `opener` |
| **PWA** | `vite-plugin-pwa`, service worker, local/offline storage |

## Useful entry points

- `src/main.tsx` — frontend entry point.
- `src/App.tsx` — root application and theme synchronization.
- `src/components/Library.tsx` — library, import, search, and sorting.
- `src/components/Reader.tsx` — PDF rendering, reading progress, bookmarks, and shortcuts.
- `src/store/appStore.ts` — shared Zustand state and persistence.
- `src-tauri/src/lib.rs` — Tauri command registration and app setup.
- `src-tauri/src/db.rs` — SQLite schema, CRUD, progress, bookmarks, and backup.
