# Myanmar Seismic Network Design Portal

An interactive, premium, fully responsive GIS web application developed for the planning, spatial diagnostics, and optimization of the national earthquake monitoring grid, under the planning and supervision of the **Geographical Society of Myanmar (GSM)**.

## 🌐 Live Application
The project is hosted completely serverless and is accessible via GitHub Pages:
👉 **[https://geonet-myanmar.github.io/myanmar-seismic-network/](https://geonet-myanmar.github.io/myanmar-seismic-network/)**

---

## 🎯 Key Features & Capabilities

### 1. **National Seismic Network Diagnostics**
- **Dynamic Inventory Summary**: Real-time trackers tracking active network count (against a 32-station regional goal), percent proportion of backup power resiliency, and overall coverage bars.
- **Dynamic Attribute Filters**: Instant filtering and real-time map opacity adjustments based on station name searches, network carrier systems (Atom Sim, Mytel FTTX, etc.), or power backup equipment (UPS, EcoFlow).
- **Diagnostics Charting**: An interactive, sleek donut chart powered by **Chart.js** displaying real-time power supply status distribution.

### 2. **Embedded Tectonic Fault Background Layer**
- **High-Contrast Vectors**: Renders active fault lineaments across Myanmar using minified and fully offline-inlined GeoJSON vectors (`Myanmar_Tectonic_Map_2011.geojson`) based on the official **GSM 2011** tectonic map.
- **Rich Hover Context**: Styled dark-mode popups displaying segment names (e.g., Sagaing Fault, Momeik Fault, Kyaukme Fault), tectonic classifications, and official geological codes.
- **Active Click Interactions**: Links fault segments directly to the earthquake event simulator for quick seismic wave scenario tests.

### 3. **Yangon Metropolitan Soil Microzonation Profile**
- **Ambient Resonance Grid**: Displays 120 survey points in Yangon region. Clicking any circle marker simulates and plots site response parameters.
- **HVSR Site Response Curves**: Generates a real-time shear-wave ambient resonance curve plot on select markers.
- **Geotechnical Parameters**: Automatically simulates resonance frequencies ($f_0$), soil amplification factors ($A_0$), shear wave velocity estimates ($V_{s30}$), and categorizes locations under **NEHRP Soil Classes** (Class B: Rock, Class C: Dense Soil, Class D: Stiff Soil, Class E: Soft Soil).

### 4. **Dynamic Seismic Propagation Simulator**
- **Magnitude Calibration**: Slide to configure earthquake magnitude scale ($M_w$ 4.0 - 8.0).
- **Temporal Animation**: Place an epicenter anywhere on the map (or click an active fault line) to trigger an accelerated time-lapsed concentric wave simulation representing:
  - **P-wave propagation** (Primary compressive wave at $6.0 \text{ km/s}$)
  - **S-wave propagation** (Secondary shear wave at $3.5 \text{ km/s}$)
- **Live Feed Arrivals**: Logs arrival times and sends spatial ripple rings to station markers as wavefronts cross their coordinates.

---

## 🛠️ Technology Stack
- **Structure**: Semantic HTML5 & Tailwind CSS (for modern UI, responsive sidebars, glassmorphic filters, and animated elements).
- **Mapping Engine**: **Leaflet.js** (for vector GeoJSON layers, DivIcon ring markers, zoom controls, and coordinates processing).
- **Data Visualizations**: **Chart.js** (modular canvas configurations, responsive legend labeling).
- **Data Parsers**: **PapaParse** (streamlined CSV parsing, automatic table formatting, and coordinate parsing validation).

---

## 📂 Project Structure
```
myanmar-seismic-network/
│
├── index.html                           # Core interactive portal interface (minified tectonic GeoJSON inlined)
├── Myanmar_Tectonic_Map_2011.geojson   # Complete standalone active fault lines dataset (GSM 2011)
├── RS Location_GSM_rv1.xlsx             # Reference spreadsheet of planning coordinates and telemetries
├── RS_Location_GSM_rv1.kmz              # Google Earth reference overlay mapping
└── .gitignore                           # Preconfigured system/temporary file exclusions
```

---

## ⚡ Deployment to GitHub Pages
To run the project locally, simply clone the repository and open `index.html` in your browser:
```bash
git clone https://github.com/geonet-myanmar/myanmar-seismic-network.git
cd myanmar-seismic-network
# Open index.html directly or host it on a local server
```

The application is deployed to GitHub Pages automatically upon pushing to the `main` branch:
1. Pushed code to `geonet-myanmar/myanmar-seismic-network`.
2. Activated GitHub Pages publishing source from the `main` branch root.
3. The dashboard is fully operational online with zero server maintenance requirements.

---
*Geographical Society of Myanmar (GSM) © 2026. Interactive Scientific Platform.*
