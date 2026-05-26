# Myanmar Seismic Network Design Portal

Interactive GIS planning portal for the national earthquake-monitoring grid of Myanmar, redesigned in 2026 around **microtectonic monitoring of the Sagaing Fault** and **urban microzonation of Yangon**, under the supervision of the **Geographical Society of Myanmar (GSM)**.

The companion scientific document — design rationale, spacing derivation, GMPE choice, references — is in [`docs/network-design.md`](docs/network-design.md).

## Live application

Hosted serverless on GitHub Pages:
👉 **[https://geonet-myanmar.github.io/myanmar-seismic-network/](https://geonet-myanmar.github.io/myanmar-seismic-network/)**

## Network architecture

### National network — 32 stations across 5 corridors

| Corridor | Count | Sensor mix (broadband / strong-motion / hybrid) | Mean spacing |
|---|---|---|---|
| N-Sagaing (Myitkyina → Sagaing) | 4 | 3 / 0 / 1 | ~110 km |
| C-S Sagaing (Mandalay → Mottama) | 12 | 6 / 3 / 3 | ~55 km |
| Indo-Burma Ranges | 6 | 4 / 1 / 1 | ~80 km |
| Mon-Kayin | 4 | 2 / 1 / 1 | ~70 km |
| Shan plateau | 6 | 4 / 1 / 1 | ~100 km |

Each station carries seismological metadata (`sensor_type`, `sensor_model`, `vault_type`, `noise_class`, `gnss_colocated`, `telemetry`, `telemetry_redundant`, `power`, `eew_role`, `status`) in addition to the legacy operations fields.

### Yangon microzonation — three tiers

- **6 permanent stations** — broadband + co-located accelerograph, Pegu-ridge rock reference + 5 basin sites.
- **12 mobile / temporary stations** — strong-motion accelerographs on rotational quarterly deployment.
- **~120 HVSR survey points** — basin-biased layout (70 % soft soil, 20 % transition, 10 % ridge) with persistent per-point f<sub>0</sub>, A<sub>0</sub>, V<sub>s30</sub>, NEHRP class, κ<sub>0</sub>, and quality flag.

## Portal features

### Stations tab
- Dynamic counters: active stations, broadband / strong-motion / hybrid mix, GNSS co-located count, power resilience, target coverage (32-station goal).
- Filters: corridor, sensor type, power backup, telemetry link.
- Sensor-glyph markers (triangle = broadband, square = strong-motion, diamond = hybrid; colour = corridor; amber outline = planned).
- Two Chart.js panels: sensor composition (doughnut) and power resilience (bar).

### Microzonation tab
- Layer toggles for Yangon Permanent / Mobile / Survey / Site amplification heatmap / Tectonic GeoJSON.
- HVSR site-response curve plot from each survey point's *stored* (not randomized) attributes.
- NEHRP class colour coding on survey points (B → emerald, C → blue, D → amber, E → red).

### Event Simulator tab
- Magnitude (M<sub>w</sub> 4.0–8.0) and hypocentral depth (2–40 km) controls.
- Place an epicenter by clicking anywhere on the map or on a fault lineament.
- P-wave (6.0 km/s) and S-wave (3.5 km/s) propagation; live arrival feed with per-station PGA (%g) and MMI.

### Intensity / ShakeMap tab
- IDW-interpolated MMI surface from station amplifications computed with a Boore-Atkinson-style GMPE and Worden 2012 PGA→MMI.
- Interpolation controls: IDW power *p* ∈ {1, 2, 3}, cell size 0.01° / 0.025° / 0.05°, rock-bias toggle.
- USGS-style colour ramp (green → yellow → orange → red → purple) for MMI II–IX+.
- Static Yangon Vs30 / A0 amplification overlay independent of any simulated event.

### Tectonic background layer
- `Myanmar_Tectonic_Map_2011.geojson` (GSM 2011) loaded by `fetch()` at startup. Style differentiates strike-slip (red), thrust (purple), and normal (blue) faults where the GeoJSON properties allow.

## Technology stack
- **Structure**: HTML5 + Tailwind CSS (via CDN).
- **Mapping**: Leaflet 1.9.4 (vector GeoJSON, DivIcon SVG markers, Canvas → ImageOverlay rasters for ShakeMap).
- **Charts**: Chart.js (sensor composition doughnut + power resilience bar).
- **CSV parsing**: PapaParse (legacy import hook retained).
- **Fully serverless** — single `index.html` deployable to GitHub Pages with no build step.

## Project structure
```
myanmar-seismic-network/
├── index.html                          # Portal (data model + UI + ShakeMap module)
├── Myanmar_Tectonic_Map_2011.geojson   # GSM 2011 fault dataset (fetched at runtime)
├── docs/
│   └── network-design.md               # Scientific design rationale
├── RS Location_GSM_rv1.xlsx            # Legacy planning spreadsheet (reference only)
├── RS_Location_GSM_rv1.kmz             # Legacy Google Earth overlay (reference only)
└── README.md
```

## Local development

```bash
git clone https://github.com/geonet-myanmar/myanmar-seismic-network.git
cd myanmar-seismic-network
# Some browsers block fetch() under file:// — serve via a local HTTP server:
python -m http.server 8000
# then open http://localhost:8000
```

GitHub Pages deploys automatically on push to `main`.

---

*Geographical Society of Myanmar (GSM) © 2026 &middot; Interactive Scientific Platform &middot; v2.0 (microtectonic redesign)*
