# Geoportal Lotniczy Polski — Interactive Aviation GIS Web App

An interactive, client-side **Web GIS geoportal** mapping **commercial, aeroclub, and historic airfields across Poland**, built with **Leaflet.js**, inline GeoJSON layers, and **OpenStreetMap** tools.

> **Tip before publishing:** Enable GitHub Pages (from `geoportal/`) and add a screenshot at `docs/screenshot-main.png` so recruiters can explore it with one click!

## Preview

**Live Demo:** [https://jaszczombrb10.github.io/geoportal_kj/](https://jaszczombrb10.github.io/geoportal_kj/)

<!-- Add a screenshot at docs/screenshot-main.png and uncomment below: -->
<!-- ![Geoportal Lotniczy Polski Screenshot](docs/screenshot-main.png) -->

## Key Features

- **3 Toggleable GeoJSON Airfield Layers** with custom SVG plane markers:
  - **Commercial Passenger Airports** (`15` airports — e.g., EPWA/WAW, EPKK/KRK, EPGD/GDN, EPKT/KTW, EPMO/WMI, EPWR/WRO)
  - **Aeroclub / Non-Commercial Airfields** (`13` airfields — e.g., Leszno, Toruń, Suwałki, Mielec, Jelenia Góra, Kielce Masłów)
  - **Historic Airfields** (e.g., Kraków Rakowice-Czyżyny `EPKC`)
- **4 Switchable Basemaps:** OpenStreetMap Standard, Esri World Imagery (Satellite), OpenTopoMap (Topographic), and CartoDB Dark Matter (Night Radar)
- **Rich Airport Popups:** ICAO / IATA codes, photo preview (with fallback icon), description, Wikipedia link, and a live **Flightradar24** arrivals/departures button
- **Interactive GIS Tools:**
  - Airport search by name (`leaflet-search`)
  - Distance & polyline measurement (`Leaflet.PolylineMeasure`)
  - User geolocation (*"Gdzie jestem?"*)
  - Overview MiniMap (`leaflet-minimap`)
  - Polygon-based **OpenStreetMap** tag query control (`leaflet.osmdatapicker`)

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (zero build step, pure static client-side app)
- **Mapping & Plugins:** Leaflet `1.9.4`, `leaflet-search`, `leaflet-minimap`, `Leaflet.PolylineMeasure`, `leaflet.osmdatapicker` (MIT)
- **Data Format:** Inline GeoJSON (`komercyjneGeoJSON`, `aerokluboweGeoJSON`, `historyczneGeoJSON`)
- **Icons:** Font Awesome `6.4.0`

## Project Structure

```text
geoportal_kj/
├── geoportal/
│   ├── index.html                  # Main Leaflet app, styles, GeoJSON layers & UI
│   ├── leaflet-osmdatapicker.js    # OSM polygon query plugin
│   ├── osmdatapicker-page.css      # Plugin styles
│   └── assets/
│       ├── openstreetmap.svg
│       └── osmtags.json
└── README.md
```

## Run Locally

No backend or build step required — simply serve the `geoportal/` directory:

```bash
git clone https://github.com/jaszczombRB10/geoportal_kj.git
cd geoportal_kj/geoportal
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```

## Planned Cleanup & Improvements

- Remove unused bundled `geoportal/leaflet/` folder (since `index.html` loads Leaflet from CDN)
- Fix GitHub Pages workflow to publish `./geoportal` directly from `main`
- Extract inline GeoJSON datasets into separate `.geojson` files under `data/`

## Author

**Krystian Jastrzębski** — B.Sc. Geoinformatics, Warsaw University of Technology · Erasmus+ Exchange, KTH Royal Institute of Technology
