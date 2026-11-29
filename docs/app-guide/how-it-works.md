# How it works

## 1. Where the data comes from

World Journal uses these sources for news, maps and country facts.

* [Google News](https://news.google.com/) RSS for country searches and world headlines
* Publisher RSS and Atom feeds for articles
* Public YouTube channel feeds for recent videos
* Bundled Natural Earth boundaries and Wikidata snapshots for country outlines and facts
* [OpenFreeMap](https://openfreemap.org/) for the Terrain basemap

While the server is running, publisher and YouTube feeds refresh every six hours by default. Google News uses a separate 24-hour schedule. Both add one to five minutes to the interval.

## 2. Local Storage

Journal entries, favorites, presets and settings live in `database/db.sqlite3`. Uploaded images live in `media/`. The Windows installer keeps both folders under `library/`. Map position and video playback state are saved in your browser.

News stores article and video details in a rolling archive. When the archive reaches the storage limit you chose in **Settings > Sources**, World Journal removes the oldest items. Entries saved to the Journal stay there until you delete them.

## 3. Longevity and Source Reliability

Your Journal and bundled country facts stay available when a source goes offline. News can still show previously fetched articles and videos. If Terrain tiles are unavailable, switch to Simple or Adventure to use the bundled map.
