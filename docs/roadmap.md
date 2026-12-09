# Roadmap

[← Back to Shelfly](../README.md)

## Shipped foundations

- [x] Library with first-page thumbnails, metadata, search, sorting, and batch import.
- [x] PDF reader with continuous + single-page modes.
- [x] Continuous + single-page rendering, zoom, rotation, fullscreen, and page navigation.
- [x] Auto-save reading progress.
- [x] Bookmarks: add, edit, remove, navigate, per-book and library views.
- [x] Light, dark, and system themes.
- [x] Keyboard shortcuts + command palette (`Ctrl+K` / `Cmd+K`).
- [x] Drag-and-drop import, with remaining polish tracked separately.
- [x] PWA support, installability, and offline reading for saved PDFs; see [PWA risks](../PWA-RISKS.md).
- [x] Application-data backup export/import.
- [x] Local web persistence + Tauri SQLite + local PDF storage.
- [x] Windows, macOS, and Linux release packaging.

## Planned

- [ ] Reading statistics.
- [ ] Folder import.
- [ ] Text-to-speech.
- [ ] Annotation / highlighting.
- [ ] Deeper mobile responsiveness, gestures, and swipe support.
- [ ] Commercial packaging, branding, licensing flows, and release polish.
- [ ] Additional accessibility, internationalization, and onboarding polish.

## Persistence details

### Web / PWA

- PDFs can be stored in IndexedDB, subject to browser quota and the app’s `MAX_OFFLINE_BYTES` limit.
- The current documented web offline allowance is **500 MB**.
- Offline app assets use service-worker caching where supported.
- Some legacy or remote PDF sources may require connectivity.

### Desktop / Tauri

- PDFs use app-data/local files.
- Metadata, progress, sessions, and bookmarks use SQLite.
- Backup exports/imports application data; PDF files themselves are stored separately.

### PWA vs Tauri summary

| Platform | PDF storage | Application data | Offline model |
|---|---|---|---|
| Web / PWA | IndexedDB for saved PDFs; legacy/remote sources need care | Browser-persisted app state + IndexedDB | Service worker + saved local PDFs; not every source is cached |
| Tauri desktop | Local app-data files | SQLite | Local files + database + app assets |
