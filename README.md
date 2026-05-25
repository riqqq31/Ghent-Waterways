# 🌊 Ghent Waterway Network WebGIS

Interactive WebGIS application visualizing the waterway network and urban water infrastructure of **Ghent (Gent), Belgium**.

Built with **Leaflet.js** using data from **OpenStreetMap** via **HOT Export Tools**.

![Leaflet](https://img.shields.io/badge/Leaflet.js-1.9.4-199900?style=flat-square&logo=leaflet)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

---

## 🗺️ Features

### Core Features
- **Interactive Map** — Zoom, pan, and explore Ghent's waterway network
- **Color-Coded Waterways** — Rivers (dark blue), Canals (blue), Streams (light blue)
- **Click Popups** — View detailed waterway attributes (name, type, OSM ID)
- **Layer Control** — Toggle waterway layers and labels on/off
- **Basemap Switcher** — Choose from OpenStreetMap, CartoDB Dark/Light, Esri Satellite

### Bonus Features
- **🔍 Search & Filter** — Search waterways by name with auto-zoom
- **💡 Hover Tooltips** — See waterway names on hover
- **📊 Legend** — Color-coded legend for waterway types
- **ℹ️ Info Sidebar** — Dataset info, statistics, and links (collapsible)
- **⊕ Zoom-to-Feature** — Center button in popups for quick navigation
- **🖥️ Fullscreen Mode** — Expand map to fullscreen view
- **📏 Scale Bar** — Metric scale indicator

---

## 📁 File Structure

```
project-root/
├── index.html                    # Main application (all CSS & JS inline)
├── data/
│   └── ghent_waterways.geojson   # GeoJSON waterway data
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/username/webgis-ghent-waterways.git
   cd webgis-ghent-waterways
   ```

2. **Serve locally** (any static server works)
   ```bash
   # Python 3
   python -m http.server 8000

   # Node.js (npx)
   npx serve .
   ```

3. **Open in browser**
   ```
   http://localhost:8000
   ```

> ⚠️ Opening `index.html` directly via `file://` may block the GeoJSON fetch. Use a local server.

---

## 🎨 Color Scheme

| Waterway Type | Color     | Hex Code  |
|---------------|-----------|-----------|
| River         | Dark Blue | `#0d47a1` |
| Canal         | Blue      | `#1f77b4` |
| Stream        | Light Blue| `#4da6ff` |

---

## 📊 Data Source

- **Dataset**: Waterways of Ghent, Belgium
- **Source**: [OpenStreetMap](https://www.openstreetmap.org) via [HOT Export Tools](https://export.hotosm.org)
- **Format**: GeoJSON (EPSG:4326 / WGS84)
- **Extent**: ~51.0°N – 51.1°N, 3.66°E – 3.76°E

---

## 🛠️ Technology Stack

| Technology      | Version | Purpose            |
|----------------|---------|--------------------|
| HTML5          | –       | Structure          |
| CSS3           | –       | Styling (inline)   |
| JavaScript     | ES6+    | Logic              |
| Leaflet.js     | 1.9.4   | Map rendering      |
| Leaflet Fullscreen | 3.0.2 | Fullscreen plugin |
| Inter (Google Fonts) | – | Typography        |

---

## 🌐 Deployment

### Vercel
1. Login to [vercel.com](https://vercel.com)
2. Import this GitHub repository
3. Framework Preset: **Other** (static site)
4. Deploy → Get live URL

### GitHub Pages
1. Go to repo Settings → Pages
2. Source: Deploy from branch (`main`)
3. Your site will be at `https://username.github.io/webgis-ghent-waterways/`

---

## 📝 Credits

- Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Basemaps: OpenStreetMap, CARTO, Esri
- Map library: [Leaflet.js](https://leafletjs.com/)
- Export tool: [HOT Export Tools](https://export.hotosm.org)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).
