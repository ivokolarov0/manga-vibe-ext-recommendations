# Recommendations for MangaVibe

A [MangaVibe](https://github.com/ivokolarov0/manga-vibe) plugin that adds two rows of covers at the end of a
series page:

- **If you liked this**: the series AniList's readers recommend, put together with MangaBaka's
  *similar series* (the ones sharing its tags). A series both sites name is shown once, and whatever
  one site lacks (a cover, the year) comes from the other.
- **Readers also like**: MangaBaka's list of what readers of this series also have in their libraries.

Each cover says whether the series is finished, still coming out, on hiatus or cancelled, and how many volumes
and chapters are out, where the sites know. A series you already have shows *In your library* and opens its page
here; the others open on the site that named them. AniList is asked for series matched on AniList. MangaBaka
finds a series by its MangaBaka match, or else by its AniList or MyAnimeList id. A series neither site knows shows
nothing extra; when one site is down, the other's rows still show.

## Settings

In **Settings → Plugins → Recommendations**:

- **MangaBaka:** *Ask MangaBaka too* (the default), or *AniList only*, which leaves out MangaBaka's
  similar series and the Readers also like row.
- **Covers:** *Saved on this server* (the default) downloads each cover once and keeps it, so they show
  offline and your browser only talks to MangaVibe. *Loaded from the sites* uses no disk space, but your
  browser asks AniList and MangaBaka for every cover.
- **How many:** up to 5, 10 (the default), 15 or 25 in each row.
- **Ask again after:** a day, a week (the default) or a month. Until then a series shows what it got
  last time.
- **Forget saved recommendations and covers** clears them all; the line under the plugin says how many are saved,
  and how much space they take.

Adult series are left out unless **Settings → Metadata → Include adult titles** is on.

The plugin's id is `anilist-recommendations`, its first name, so settings from before carry over.

## Install

It was part of MangaVibe before. **If you had it on, MangaVibe installs it by itself when it updates**, with
your settings and data.

Otherwise, in MangaVibe: **Settings → Plugins → Get more → Recommendations → Install**. Or by hand: copy the
`anilist_recommendations/` folder from the newest release's source zip into the `plugins` folder of your data folder, then
**Settings → Plugins → Reload plugins**.

A MangaVibe that still has it built in doesn't need this one.

**Updating:** MangaVibe offers a new version in **Settings → Plugins** when one is released.

**To publish a version:** raise `version` in `anilist_recommendations/__init__.py`, push it, then create a release tagged
`v<version>` (e.g. `gh release create v1.1.0 --generate-notes`).

## Tests

With a MangaVibe checkout next to this repo (`../manga-vibe`, or set `MANGAVIBE_DIR`):

    ..\manga-vibe\.venv\Scripts\python -m pytest        (Windows)
    ../manga-vibe/.venv/bin/python -m pytest              (Linux/macOS)

## Licence

MIT.
