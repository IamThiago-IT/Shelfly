# Architecture

[← Back to Shelfly](../README.md)

## Overview

Shelfly is a React frontend with two persistence paths:

- **Web / PWA:** browser storage, IndexedDB PDFs, optional service-worker assets.
- **Desktop:** Tauri 2 + Rust, local app-data files, SQLite, native dialogs/filesystem, and OS webview.

The shared React UI reads and writes application state through Zustand. PDF rendering is handled by pdf.js; desktop-specific operations are isolated behind wrappers in `src/lib/tauri.ts`.

## Project structure

```text
Shelfly/
├── src/
│   ├── main.tsx                 # Frontend entry point
│   ├── App.tsx                  # Root component, theme, error boundary
│   ├── index.css                # Tailwind + shadcn/ui CSS variables
│   ├── types/index.ts           # Book, bookmark, session, view types
│   ├── store/appStore.ts        # Zustand store + persistence
│   ├── lib/
│   │   ├── pdf.ts               # PDF loading, rendering, thumbnails
│   │   ├── pdfStorage.ts        # IndexedDB PDF + metadata storage
│   │   ├── tauri.ts             # Tauri API wrappers and object URLs
│   │   ├── keyboard.ts          # Keyboard shortcut hook
│   │   ├── toast.ts             # Toast events
│   │   └── logger.ts            # Structured logging
│   ├── components/
│   │   ├── Layout.tsx           # App shell and view routing
│   │   ├── Sidebar.tsx          # Navigation and library shortcuts
│   │   ├── Library.tsx          # Book grid, search, sort, import
│   │   ├── BookCard.tsx         # Book cover, progress, actions
│   │   ├── Reader.tsx           # Main PDF reader
│   │   ├── Bookmarks.tsx        # Per-book bookmarks
│   │   ├── BookmarksView.tsx    # Library-wide bookmarks
│   │   ├── RecentView.tsx       # Recently read books
│   │   ├── CommandPalette.tsx   # Ctrl/Cmd+K palette
│   │   ├── InstallPrompt.tsx    # PWA installation prompt
│   │   ├── ErrorBoundary.tsx    # Rendering error boundary
│   │   └── ui/                  # shadcn/ui primitives
│   └── hooks/useOnlineStatus.ts
├── src-tauri/
│   ├── Cargo.toml               # Rust package + dependencies
│   ├── tauri.conf.json          # Window, security, bundle config
│   ├── capabilities/default.json
│   └── src/
│       ├── main.rs              # Desktop entry point
│       ├── lib.rs               # App setup + command registration
│       └── db.rs                # SQLite CRUD + backup + transactions
├── docs/                        # Product, development, and technical docs
├── public/                      # Static + PWA assets
├── tailwind.config.js
├── vite.config.ts
└── package.json
```

## Rendering

- `Library` reads `books`, `searchQuery`, and `sortBy`, then uses the store’s `getFilteredBooks()` logic.
- The filtered list is selected with shallow equality to keep snapshot references stable and avoid unnecessary re-renders.
- `Reader` renders PDF pages to canvas. **Continuous** mode renders a bounded batch; **single-page** mode renders one page.
- Reader scale, rotation, mode, theme, progress, sessions, and bookmarks are shared through Zustand.
- Progress writes are debounced when pages change; saving also occurs when leaving relevant views.

## Persistence

### Web / PWA

- `appStore` uses Zustand `persist`.
- PDF files and PDF-specific metadata are stored in IndexedDB through `pdfStorage`.
- Saved PDFs can be loaded when offline; uncached remote or legacy sources can still require connectivity.
- `MAX_OFFLINE_BYTES` in `pdfStorage` defines the offline storage allowance.
- Service-worker caches support installation/offline app assets where available.

### Desktop / Tauri

- Books, reading sessions, bookmarks, and backup data use SQLite.
- `remove_book` removes related records transactionally and cleans up associated PDF data.
- PDFs are read from app-data/local paths through Tauri filesystem APIs.
- `$APPDATA` / app-data locations contain local application files and database state.

## Backup

`exportData` / `importData` and the Tauri `export_backup` / `import_backup` commands support application-data backup and restoration; PDF files themselves are stored separately. See [Tauri commands](tauri-commands.md).

## Security boundaries

- PDF contents are rendered locally; PDF files are not intentionally uploaded by the app.
- Tauri permissions are declared in `src-tauri/capabilities/default.json`.
- Content Security Policy is configured in `src-tauri/tauri.conf.json`.
- PWA/offline constraints and risks are tracked in [PWA-RISKS.md](../PWA-RISKS.md).
