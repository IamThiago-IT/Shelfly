<div align="center">

<img src="public/pwa-512x512.png" alt="Shelfly logo" width="112" />

# Shelfly

### Your PDF library, without the clutter.

**Shelfly** is an offline-first PDF reader for desktop, browser, and PWA.

Organize your books, find what you need, remember where you stopped, and get back to reading.

<p>
  <a href="https://github.com/IamThiago-IT/Shelfly/releases/latest"><strong>Download the latest release →</strong></a>
  ·
  <a href="docs/development.md">Build from source</a>
  ·
  <a href="#features">Explore features</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/IamThiago-IT/Shelfly" alt="Latest release" />
  <img src="https://img.shields.io/github/actions/workflow/status/IamThiago-IT/Shelfly/ci.yml?branch=main&amp;label=CI" alt="CI status" />
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-supported-2ea44f" alt="Windows, macOS, and Linux supported" />
  <img src="https://img.shields.io/badge/license-proprietary-critical" alt="Proprietary license" />
</p>

</div>

---

## A reading space that gets out of your way

Shelfly turns a folder full of PDFs into a calm, searchable library. Open a book, adjust the view, mark what matters, and return to your place later.

| | |
|---|---|
| **Pick up where you left off** | Reading progress is saved automatically. |
| **Find your next read** | Search by title or author, then sort by recent activity, title, or progress. |
| **Stay in flow** | Continuous or single-page reading, keyboard shortcuts, command palette, and a focused fullscreen view. |
| **Read on your terms** | Light, dark, or system theme; zoom, rotation, and page navigation. |
| **Keep your library available** | Offline reading for saved PDFs; local storage on web and app data + SQLite on desktop. |
| **Carry your data with you** | Export and restore backups. |

## Features

### 📚 A library built for books, not files

- First-page thumbnails, titles, authors, total pages, progress, and last-read information.
- Import one PDF or a whole batch.
- Drag-and-drop import, native file dialogs on desktop, and multiple import sources.
- Search, sorting, and quick navigation with `Ctrl+K` / `Cmd+K`.
- A clean responsive layout for everyday use.

### 📖 Reading that stays comfortable

- Fast PDF rendering powered by **pdf.js**.
- Continuous scroll and single-page modes.
- Bookmarks per book, with editing, removal, and jump-to-page.
- Zoom, rotation, fullscreen, and keyboard shortcuts.
- Automatic progress saving, plus backup and restore.

### 🔐 Local-first, product-ready

- **Web / PWA:** saved PDFs use IndexedDB; app data can be persisted locally; service-worker support enables installation and offline use.
- **Desktop:** Tauri 2 with local PDF storage, SQLite metadata, and native integrations.
- No account or cloud workspace is required.

> **Offline note:** PDFs saved for offline reading can be opened without a connection. Network-dependent content and installation assets still require connectivity. See [PWA notes](PWA-RISKS.md) for current limits.

## Download

Get installers and archives from [**GitHub Releases**](https://github.com/IamThiago-IT/Shelfly/releases/latest).

| Platform | Packages |
|---|---|
| **Windows** | `.exe`, `.msi` |
| **macOS** | `.dmg`, `.app.tar.gz` |
| **Linux** | `.AppImage`, `.deb`, `.rpm` |
| **Web / PWA** | Run from source or serve the production build |

## Product direction

Shelfly is shaping up as a polished, commercial-ready personal reading product. Planned work includes reading statistics, folder import, annotation and highlighting, text-to-speech, and deeper mobile refinements.

See the full [roadmap](docs/roadmap.md).

## Documentation

- [Development guide](docs/development.md) — prerequisites, setup, commands, tech stack, and production builds.
- [Architecture](docs/architecture.md) — project structure, rendering, persistence, and backend integration.
- [Keyboard shortcuts](docs/keyboard-shortcuts.md) — reader, library, and navigation controls.
- [Tauri commands](docs/tauri-commands.md) — Rust backend API exposed to the frontend.
- [Roadmap](docs/roadmap.md) — shipped foundations and planned work.
- [PWA risks and limits](PWA-RISKS.md) — offline behavior, storage, and known trade-offs.

## License

**Proprietary — All Rights Reserved.**

Copyright © 2026 IamThiagoIT.

Source code, releases, modification, distribution, and commercial use are permitted only for the copyright holder or recipients expressly authorized in writing. No permission is granted to third parties. This does not require a fee for permitted releases; availability at no charge does not grant additional rights.

See [LICENSE](LICENSE).
