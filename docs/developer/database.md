# Database Schema

Django models live in `core/models.py`, `countries/models.py`, `journal/models.py` and `news/models.py`. The default SQLite database is `database/db.sqlite3`. The Windows installer stores it under `library/database/`.

## Journal and Country Data

`Entry` and `EntrySection` share text and source fields through the abstract `ResearchContent` model. Rich text is stored as JSON in `body`. `body_text` holds plain text for search.

`Country.code` is the key shared by Journal tags, favorites and presets. ISO codes cover most entries. Bundled custom territories use local `X` codes. Their display names and facts can be edited while their keys stay the same.

## Key Models Overview

### Journal

* **`Entry`** stores the main record, collection, country tags and source details. `updated_at` is the Activity Date. `created_at`, `source_published_at` and `event_date` record separate dates.
* **`EntrySection`** stores ordered sections within an entry. Each section can have its own source or video reference.
* **`Collection`** groups entries. **`Attachment`** links uploaded files under `media/` to an entry or section.
* **`DeletedEntry`** records deleted IDs so an open editor cannot recreate them during autosave.

### Countries and Settings

* **`Country`** stores stable codes and names. **`TerritoryDetails`** holds edits to bundled custom territories.
* **`CountryFavorite`** records favorites. **`CountrySelection`** counts selections to rank countries for the next Google News sweep.
* **`MapPreset`** defines a preset. **`PresetCountry`** assigns a color to a country and **`PresetColorGroup`** stores legend labels and order.
* **`CountryProfile`** links a country to its Overview note.
* **`AppSettings`** holds shared preferences such as theme, font, map display, home country and active preset.

### News

* **`CustomSource`** stores user-added feeds or channels. **`SourcePreference`** stores enabled and disabled choices. **`NewsPreferences`** holds the refresh interval, archive budget and Google News request gaps.
* **`FeedState`** indexes when each cached feed expires and what has been archived. **`FeedSchedule`** stores refresh deadlines and sweep progress. Feed payloads live separately in `world_journal_cache`.
* **`ArchivedNews`** stores article and video metadata. **`ArchivedNewsSource`** records which feeds supplied an item and **`ArchivedNewsCountry`** records country matches.
* **`ArchiveUsage`** tracks estimated bytes and item count for pruning. Journal saves are stored separately from the rolling archive.

## Backups and Migrations

The ZIP stores Journal entries, images, presets and settings. Login accounts and archived news stay in the local database. Map position and player state stay in the browser.

Import validates records and attachments before writing. It recalculates conflicts when you confirm, skips existing entries and adds new records in a database transaction.

Django migrations define the schema and seed the country catalog. When changing a model included in backups, update the versioned mappings and import handling in `core/backups.py`.
