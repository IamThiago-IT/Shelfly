# Tauri commands

[← Back to Shelfly](../README.md)

These commands are registered in `src-tauri/src/lib.rs` and exposed to the React frontend. Most are invoked through `src/lib/tauri.ts`; implementation details are in `src-tauri/src/db.rs` and related modules.

| Command | Description |
|---|---|
| `get_app_data_dir` | Returns the app data directory path. |
| `add_book` | Insert a book into the library. |
| `get_library` | Get all books. |
| `get_book` | Get a single book by ID. |
| `remove_book` | Remove a book, related records, and associated data. |
| `save_progress` | Update reading progress. |
| `add_bookmark` | Add a bookmark. |
| `remove_bookmark` | Remove a bookmark. |
| `get_bookmarks` | Get bookmarks for a book. |
| `get_reading_session` | Get saved reading session. |
| `export_backup` | Export application data as JSON. |
| `import_backup` | Import data from JSON. |

## Registered Tauri plugins

- `dialog`
- `fs`
- `opener`

## Release workflow

Pushed releases can trigger `.github/workflows/build.yml`, which uses `tauri-apps/tauri-action@v1` to build and upload assets for Windows, macOS, and Linux.
