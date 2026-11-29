# Architecture

## Tech Stack

* Django on Python 3.13 for the backend
* SQLite for the Journal, settings and news archive
* Django templates, HTMX, CSS and vanilla JavaScript for the frontend
* MapLibre GL JS for the map and Tiptap for the Journal editor
* `httpx` and `feedparser` for RSS and Atom feeds

## Minimal Dependencies

`requirements.txt` pins runtime dependencies. `requirements-dev.txt` adds Material for MkDocs.

The app ships with a built editor at `static/vendor/tiptap/editor.js`. To rebuild it after changing the editor dependencies, run `npm ci` and `npm run build:editor`.

## Production Serving

Waitress serves the app in Docker, in the Windows installer and in the manual setup guides. WhiteNoise serves the files collected by `manage.py collectstatic`. Use Django's `runserver` for local development.

When `REQUIRE_LOGIN=True`, `GlobalLoginRequiredMiddleware` runs before WhiteNoise. The same login gate covers pages, static assets and uploads. Protected responses use `Cache-Control: private, no-store`.

## External Feeds and Map Data

The feed adapters in `news/adapters/` normalize RSS and Atom items. Built-in sources are defined in `data/news_sources.json`. Simple and Adventure use bundled country geometry. Terrain adds an OpenFreeMap basemap while keeping the same country selection. [Where the data comes from](../app-guide/how-it-works.md#1-where-the-data-comes-from)

## News Refresh and Archive

`news/services/background.py` starts the scheduler when the app is opened. It uses a small pool of threads and reads deadlines and progress from SQLite to resume after a restart. Publisher and YouTube feeds take priority over Google News. A Google News rate limit pauses that sweep while other feeds keep their own schedules.

`news/services/archive.py` reads refreshed snapshots, deduplicates items and prunes the oldest records when the archive exceeds its budget. The News page and country tabs read cached and archived results.

## Persistent Pages and Video Player

HTMX swaps `#app-content`. `static/js/page_memory.js` retains the Map, Journal, News and Countries views so the map can reuse its canvas and camera. The player stays outside the swap and can keep playing as you navigate. Its pop-out uses `/player/`.

## Journal Editor and Exports

`journal/documents.py` validates and renders the editor's rich-text JSON. `journal/exports.py` generates Word files and renders a print view for the browser's PDF export.

## Windows Installer

The installer in `installer/windows/` downloads the latest stable release and runs it with its own Python environment. Release files live in `releases/` and the user's data lives in `library/`.

The Windows installer workflow builds `WorldJournalSetup.exe` and its SHA-256 checksum, then attaches them to published stable releases. `config/version.py` supplies the app's release tag for Settings.

## Backups

`core/backup_views.py` handles upload, preview and confirmation. `core/backups.py` defines the ZIP format and validates and merges its records. [Backups and Migrations](database.md#backups-and-migrations)

## File Layout

`config/urls.py` links the app routes. Templates live in `templates/`. CSS and JavaScript live in `static/css/` and `static/js/`.

* **`core`** owns the shared shell, app settings and backup views.
* **`countries`** owns the catalog, territory edits, favorites and presets.
* **`journal`** owns entries, sections, collections and exports.
* **`news`** owns source settings, refreshes and the archive.
