<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/images/banner-paper.png">
    <img src="docs/images/banner.png" alt="Tally" width="800">
  </picture>
</p>

<p align="center">A self-hosted watch tracker that keeps your films, series and anime in step with <b>Plex, in both directions</b>.</p>

![Tally's dashboard: six counters for plays, screen time, films, episodes, anime plays and current streak, the Continue watching shelf under them, and the library navigation down the left](docs/images/dashboard.png)

## Download

**Tally 0.7.2** · [Release notes](https://github.com/Spillebulle/Tally/releases/latest)

| Registry | Image | Recommended tag |
|---|---|---|
| GitHub Container Registry | `ghcr.io/spillebulle/tally` | `0.7.2` |
| Docker Hub | `spillebulle/tally` | `0.7.2` |

Both serve the same image for `linux/amd64` and `linux/arm64`. `:latest` moves with every release, so pin a version if
you would rather choose when to upgrade.

## Install

```yaml
# docker-compose.yml, then: docker compose up -d
services:
  tally:
    image: ghcr.io/spillebulle/tally:0.7.2
    ports: ["8080:8080"]
    volumes: ["./data:/data"]
    environment:
      PUBLIC_URL: http://192.168.1.50:8080
    restart: unless-stopped
```

Set `PUBLIC_URL` to the address you type in the browser, open it and press **Continue with Plex**; the first account to
sign in becomes the administrator. Every setting is in [`docs/configuration.md`](docs/configuration.md), and building
from source is in [`docs/building.md`](docs/building.md).

## Two-way sync

Tally imports your whole Plex history, then keeps ratings, watch state and your watchlist matching in both directions.
It keeps the last value it saw on Plex beside your own, so it can tell which side changed
([how it decides](docs/sync.md)):

| Local | Plex | Result |
|---|---|---|
| unchanged | unchanged | nothing happens |
| changed | unchanged | pushed to Plex |
| unchanged | changed | pulled into Tally |
| changed | changed | the more recent change wins |

## Continue watching

<img src="docs/images/continue-watching.png" alt="The Continue watching shelf: six cards, each a poster beside an episode title, a progress bar and how long ago you watched it" align="right" width="300">

The dashboard picks up mid-episode playback and the next unwatched episode of anything you have started. It reads
Plex's On Deck window from your server, so a show you abandoned years ago does not sit at the top forever.

<br clear="right">

## History

<img src="docs/images/history-calendar.png" alt="A month of watching as a calendar: each day with plays drawn as the poster of the last thing watched and the number of plays in its corner" align="right" width="300">

Your watch log as a list, a wall of posters or a calendar a month at a time, one poster per day with its number of
plays. Days are counted in your own time zone, so a film started at half past eleven belongs to that evening.

<br clear="right">

## Anime, separated

<img src="docs/images/anime.png" alt="Two rows of the anime grid: twelve posters, each with a small ANIME mark and a green tick on the ones already watched" align="right" width="300">

Anime gets its own section, scored from your library layout, the metadata agent, genres, country and MyAnimeList, so a
Western cartoon is not filed as anime. Your per-library override always wins ([the signals](docs/anime.md)).

<br clear="right">

## Stats you can click

<img src="docs/images/stats.png" alt="The watch activity heatmap: a year of days shaded by how much was watched, the busiest days ranked under it and plays by month below" align="right" width="300">

Activity by day and hour, streaks, binges, rewatches and show completion over any date range. Every bar and heatmap day
links to the plays behind it; the same numbers feed [Grafana and Prometheus](docs/integrations/grafana.md) through the
[API](docs/api.md).

<br clear="right">

## Filters and saved views

<img src="docs/images/filters.png" alt="The filter bar with four chips for genre, your rating and On Plex, and the Filters panel open in three groups: Title, You and Library" align="right" width="300">

Multi-select and exclusion on genres, ranges for year, runtime, rating and dates, cast, crew, library and server. The
whole query lives in the URL, so a narrowed page is a link you can send, or a view you can save.

<br clear="right">

## Themes

<img src="docs/images/settings-themes.png" alt="Settings, Appearance: the Dark, Light and Follow the system theme cards, a New theme tile, and the swatch editor for a custom theme" align="right" width="300">

Dark, light or follow the device, or make your own in the swatch editor. Themes are `.umbertheme` files, the format
Umber and its sibling apps use, so one theme opens in all of them ([the format](docs/themes.md)).

<br clear="right">

## Multi-user

Each person signs in with their own Plex account and sees their own history, ratings, watchlist and stats. Tally holds
a Plex token per person, because ratings and watch state are per user in Plex too.

## Credits

| What | By | Licence |
|---|---|---|
| [Archivo](https://github.com/Omnibus-Type/Archivo), the typeface | Omnibus-Type | SIL Open Font License 1.1 |
| [Lucide](https://lucide.dev), the icons | Lucide Contributors | ISC |
| [Age-rating symbols](frontend/src/assets/ratings/PROVENANCE.md), 36 boards | Wikimedia Commons | Public domain and CC0 |
| [TMDB](https://www.themoviedb.org), [TheTVDB](https://thetvdb.com) and [MyAnimeList](https://myanimelist.net), metadata | their contributors | Their API terms |

Tally is not affiliated with or endorsed by Plex, TMDB, TheTVDB or MyAnimeList.

## Licence

GNU General Public License v3.0. See [LICENSE](LICENSE). Releases up to 0.4.0 were published under Apache 2.0.
