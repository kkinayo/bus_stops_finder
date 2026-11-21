# Bus Stops Finder

Interactive map of public transport stops in Saint Petersburg, built from OpenStreetMap data. Click anywhere on the map to find the nearest stop and the distance to it.

**Live demo:** https://kkinayo.github.io/bus_stops_finder/

![Map with clustered stops and the nearest-stop popup](docs/screenshot.png)

## How it works

```
OpenStreetMap ──Overpass API──▶ download_stops.py ──▶ data/stops.geojson
                                                          │
                                   preprocess.py ◀────────┘
                                         │
                                         ▼
                             data/stops_processed.geojson ──▶ web/index.html (Leaflet)
```

1. **Extract** — `download_stops.py` queries the Overpass API for nodes tagged `highway=bus_stop`, `public_transport=platform` and `public_transport=stop_position` inside the city bounding box and saves them as GeoJSON (about 10K points).
2. **Transform** — `preprocess.py` classifies each stop (bus stop / platform / unknown), flags stops without a name and prints summary statistics.
3. **Visualize** — `web/index.html` loads the processed GeoJSON into Leaflet, clusters the markers and finds the nearest stop to a clicked point with the haversine formula.

## Stack

Python (requests, json) · GeoJSON · OpenStreetMap / Overpass API · JavaScript · Leaflet · Leaflet.markercluster

## Run locally

```bash
pip install -r requirements.txt
python download_stops.py      # fetch stops from OpenStreetMap
python preprocess.py          # classify and save processed GeoJSON
python -m http.server 8000    # then open http://localhost:8000/web/
```

### Another city

Change the bounding box `(min_lat, min_lon, max_lat, max_lon)` in the Overpass query in `download_stops.py`, run both scripts again, and change the map centre in `L.map('map').setView(...)` in `web/index.html`.

## Ideas for next steps

- Load the stops into PostgreSQL + PostGIS and answer nearest-stop queries with a spatial index instead of a linear scan in the browser.
- Add coverage analysis: share of residential buildings within 300 / 500 m of a stop.
- Keep transport mode tags (tram, trolleybus) during extraction to colour stops by mode.

---

## По-русски

Интерактивная карта остановок общественного транспорта Санкт-Петербурга по данным OpenStreetMap. Клик по карте показывает ближайшую остановку и расстояние до неё.

- `download_stops.py` — выгрузка остановок через Overpass API в GeoJSON;
- `preprocess.py` — классификация остановок и статистика;
- `web/index.html` — карта на Leaflet с кластеризацией и поиском ближайшей остановки (формула гаверсинуса).

Запуск — см. раздел **Run locally** выше. Демо: https://kkinayo.github.io/bus_stops_finder/
