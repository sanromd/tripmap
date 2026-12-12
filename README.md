# tripmap

Watercolour route maps and opening-slide videos from trip data: places with dates, flight tracks (KML or CSV), rail legs traced on OpenStreetMap, and car legs. It runs on Windows and Linux, with conda-forge packages. GPU use (CuPy for the relief, NVENC for encoding) is optional and detected at run time.

## Install

1. Install Miniforge (conda-forge): https://conda-forge.org/download/
2. From this folder:
   - Windows (PowerShell): `powershell -ExecutionPolicy Bypass -File setup\setup.ps1` (add `-Gpu` for CuPy)
   - Linux: `bash setup/setup.sh` (add `--gpu` for CuPy)
3. `conda activate tripmap`, then `tripmap doctor`. It reports Chromium, ffmpeg encoders (NVENC), GPU, fonts and data access.

Licensed fonts (for example Michelangelus) are used only if installed on the machine. The pages call them with `local()` and fall back to Cormorant Garamond. Never copy font files into a trip, a package or a published page.

## Quick start

```
tripmap init mytrip          # trip.yaml, places.csv, legs.csv and a demo track
cd mytrip
tripmap geocode trip.yaml    # only for places without lat/lon; confirm places_geocoded.csv (confirmed = yes)
tripmap ingest trip.yaml     # track distances, airborne gaps
tripmap route trip.yaml      # rail legs with `via` stations (downloads the Geofabrik extract once)
tripmap relief trip.yaml     # the watercolour painting (add --gpu with CuPy)
tripmap page trip.yaml       # the layer-tagged map page
tripmap export trip.yaml --png --pdf
tripmap video trip.yaml --preview          # stills at key moments: the style check
tripmap video trip.yaml --clips 1-karachi  # the MP4
tripmap qa trip.yaml --labels --smooth     # distances, label collisions, paper at frame edges, camera smoothness
tripmap editor trip.yaml                   # timeline editor in the browser (127.0.0.1:8765)
```

## Inputs

**places.csv**: `id, name, kind, lat, lon, date_from, date_to, hosts, side, label`
- `kind` is `home`, `visit` (numbered in date order), `airport` or `town`.
- `hosts` takes several values separated by `;`.
- `side` puts the label `left`, `right`, `above` or `below` the marker.
- Leave `lat`/`lon` empty to look them up.

**legs.csv**: `id, seq, mode, from, to, date, label, track, via, osm_region, km, approx`
- `mode` is `air`, `rail`, `car` or `ship`.
- `track`: a Flightradar24 KML, a KML LineString or gx:Track, or a CSV with `time, lon, lat, alt`.
- `via` (rail): station names in order, separated by `;`. Use the OSM `name` or any `name:*` value, or `lat,lon`.
- `osm_region`: the Geofabrik name, for example `asia/china`.
- `km` overrides the computed distance. Set `approx = true` for estimates; they print with ≈.

**trip.yaml**: title, maps (extent or `auto`, worldview, labels, towns, optional video-only `extend`), clips, video settings and style. The template documents each field.

## Clips

Each clip draws one or more legs and ends on its destination. There are two camera modes:
- `glide`: holds a wide view, then glides in to the destination with no stop. `fill: true` keeps the map filling the frame.
- `track`: starts close on the origin, widens to the frame-filling limit while following the leg named in `follow`, then closes in on the destination.

The bottom bar shows the visit, the transport mode and route, the distance of the current leg, and a running total. The total counts every non-air leg by default; set `cum.legs` to choose. The scale bar is fixed at the bottom right and scales with the zoom. Timeline editor edits are saved to `trip.edits.json` and override the clip's settings on the next render.

## Speed

Relief rendering takes about 1–5 minutes per map, once. Frame capture is the slow part, about 5 minutes per 4K clip on 2 cores. Frames are a pure function of time, so `--workers N` splits a clip across N browsers. Use about half your CPU cores. NVENC encoding saves a few seconds per clip, and CuPy speeds up the large Gaussian filters in the relief.

## Data and credits

Data is downloaded once into `TRIPMAP_DATA` (default `~/.tripmap/data`):
- ETOPO 2022 15″ (NOAA NCEI)
- OSM land polygons and Geofabrik extracts (© OpenStreetMap contributors, ODbL)
- Natural Earth (public domain; worldview variants for borders)
- Nominatim lookups (cached, at most one per second)

Flight tracks remain the supplier's data; check their terms before sharing derived maps outside your organisation.

## Layout

- `tripmap/relief.py`: the strip renderer (the approved watercolour style)
- `page.py`: the layer-tagged page
- `video.py` and `assets/anim.js`: the timeline and camera
- `rail.py`, `geocode.py`, `ingest.py`, `fetch.py`, `qa.py`, `doctor.py`, `editor.py`
- `editor-src/`: the React editor (`npm install && npm run build` rebuilds `tripmap/editor_dist`)
