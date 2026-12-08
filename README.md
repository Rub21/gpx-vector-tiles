# gpx-vector-tiles

Tilekiln config for the OpenStreetMap GPS traces as vector tiles (MVT), read from the PostGIS tables that [gpxtiler](https://github.com/Rub21/gpxtiler) fills. It has the same role as [spirit](https://github.com/pnorman/spirit) for vector.openstreetmap.org.

- `config.yaml`: the tileset, with one layer `traces` from z0 to z14.
- `traces.sql.jinja2`: the SQL of the layer.

## One tileset per year

A tileset has the traces of one year. The year is set in two places that go together: the id `gps-<year>` in `config.yaml` and `year` at the top of `traces.sql.jinja2`. To serve another year, copy both files and change the two values.

A map loads the years it wants, for example the last three. The tables are partitioned by year, so a tile reads only the partition of its year.

## The layer

The layer `traces` has the lines of the traces. The tile does not say which trace a line is from: the lines of many traces on the same place are kept once, with a count.

| Field | Value |
|---|---|
| `mode` | transport mode: 0 unknown, 1 walk, 2 bike, 3 vehicle, 4 plane |
| `dir` | direction of travel in 32 steps of 11.25 degrees: 0 = east, 8 = north, 16 = west, 24 = south |
| `fade` | 1 to 10. Long edges (GPS jumps) get a low value, so the style can dim them |
| `n` | 1 to 10. How many traces go through the line (10 = 10 or more) |
| `date` | day of the most recent trace that goes through the line, as a number like `20240131` (UTC) |

A style shows the lines since a date with `date >= 20240101`. A filter for one day or a range is not exact: a line with traces on two days has only the last date.

## Settings

At the top of `traces.sql.jinja2`:

| Setting | Default | Values |
|---|---|---|
| `year` | 2026 | the year of the tileset |
| `dir_steps` | 32 | 32, 16, 8 or 4 directions. The lines are cut where `dir` changes, so fewer steps make a smaller tile. `dir` stays in the 0-31 scale |
| | | 0: no `dir`. The lines are merged along the direction of travel, so the style can draw arrows. Needs GEOS 3.11 or newer |
| `n_steps` | 10 | 10 (1 to 10) or 4 (only 1, 2, 5 and 10) |

## Tables

`gpxtiler import` keeps the full lines and four simplified copies (`-simplified-zooms 5,8,11,14`, the default). A tile reads the copy of its zoom, or the next one above, like the PNG tiles:

| Tile zoom | Table | Detail |
|---|---|---|
| z0 to z5 | `trace_segments_z5` | simplified to 1 pixel of z5 (about 4.9 km) |
| z6 to z8 | `trace_segments_z8` | simplified to 1 pixel of z8 (about 610 m) |
| z9 to z11 | `trace_segments_z11` | simplified to 1 pixel of z11 (about 76 m) |
| z12, z13 | `trace_segments_z14` | simplified to 1 pixel of z14 (about 9.5 m) |
| z14 | `trace_segments` | full lines |

Zoom 14 is the last zoom and the map draws it bigger up to z20, so it reads the full lines.

The points of a tile are snapped to a grid: 2 px up to z4, 1 px up to z9, half a pixel up to z13. The low zooms take a few seconds of PostGIS per tile, so they are generated in advance (`tilekiln generate zooms`, see gpx-tiles-stack).

## Requirements

| | Minimum | Tested with |
|---|---|---|
| PostGIS | 3.2 (`ST_DumpSegments`) | 3.7 |
| GEOS | 3.11, only for `dir_steps = 0` (with PostGIS 3.3) | 3.15 |
| PostgreSQL | a version with PostGIS 3.2 | 19 |
| Tilekiln | | 0.8.4 |
| Python | | 3.13. `tilekiln generate` fails with 3.14 or newer |

## Run

With a database loaded by gpxtiler:

```
pip install "tilekiln==0.8.4" "psycopg[binary]"
tilekiln serve dev --config config.yaml --source-dbname gpxtiler
```

The TileJSON is on `http://localhost:8000/gps-2026/tilejson.json`. [gpx-tiles-stack](https://github.com/Rub21/gpx-tiles-stack) runs it with Docker next to gpxtiler.
