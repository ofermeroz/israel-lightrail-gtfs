# israel-lightrail-gtfs

A small, app-ready SQLite schedule for the Tel Aviv light rail Red Line and the fast-lane
park-and-ride shuttles (Shfayim 811–815, Rishon LeZion 861–864), rebuilt nightly from Israel's
national public-transport GTFS feed.

The national feed is ~150 MB zipped. This repo extracts only the Red Line (agency `22`, Tevel) and
the shuttles (routes whose name has `איסוף שאטלים`) into a typed ~8.5 MB SQLite database (~2 MB
gzipped) that mobile apps can download daily.

## Published files

- [`manifest-v3.json`](manifest-v3.json) — the current version for schema 3 clients: feed date,
  validity window, download URL, sha256 and size. Clients read this first and download only when
  `feedDate` changes.
- [`manifest-v2.json`](manifest-v2.json), [`manifest.json`](manifest.json) — the same database for
  schema 2 and schema 1 clients. Schema changes are
  additive, so an older client imports the tables and columns it knows and ignores the rest.
- `schedule.sqlite.gz` — attached to the release named in the manifest's `url`. Releases are
  immutable per feed version; the last 7 are kept.

## Schema (version 3)

| Table | Contents |
|---|---|
| `stations` | one row per station (`id` = GTFS `stop_code`), names in Hebrew/English/Arabic, coordinates, `sortOrder` north to south |
| `platforms` | GTFS stops (one per platform) mapped to their station, with the platform number (`code`, from the stop description) |
| `lines` | GTFS routes (`shortName` 1/2/3) and `color` (hex; the feed leaves it empty, so the Red Line red is the default) |
| `services` | weekday flags and `startDate`/`endDate` (`yyyymmdd`), shared by light rail and shuttle trips |
| `trips` | line, service, direction, and destination station |
| `stopTimes` | per-trip platform visits; `arrival`/`departure` in seconds since service-day midnight (may exceed 86 400), `canBoard`/`canAlight` |
| `stationOrder` | each line's station sequence |
| `linePaths` | each line's map path from GTFS shapes, simplified to ~4 m |
| `shuttleLines` | shuttle GTFS routes: `shortName` (811…), `directionID` (0 = morning, board at the park-and-ride and alight in Tel Aviv; 1 = afternoon, board in Tel Aviv and alight at the park-and-ride), `hubStopID` (the park-and-ride pickup stop), `color` (empty when the feed has none) |
| `shuttleStops` | one row per stop code (a park-and-ride's bays are merged), names in Hebrew/English/Arabic, coordinates |
| `shuttleTrips` | line and service; each trip is a loop from the park-and-ride through Tel Aviv and back |
| `shuttleStopTimes` | per-trip stop visits, like `stopTimes`, plus `distance` in meters along the line's path (for live position estimates) |
| `shuttlePaths` | each shuttle line's map path, simplified to ~4 m |
| `metadata` | `schemaVersion`, `feedDate`, `validFrom`, `validTo` |

`query.py` is a reference query for direct trips between two stations, including trips after
midnight that belong to the previous service day:

```sh
python3 build_schedule.py --out out
python3 query.py 20713 36307 "2026-10-11 08:00"
```

## Source and terms

Data: [Israel Ministry of Transport — National Public Transport Authority GTFS feed](https://www.gov.il/he/pages/gtfs_general_transit_feed_specifications).
Use of the data is subject to the Ministry's terms of use. The Ministry provides it without any
guarantee of accuracy or completeness, and so does this repository. This project is not
affiliated with the Ministry of Transport, NTA, Tevel, or Dankal.
