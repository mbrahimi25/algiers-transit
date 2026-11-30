# Algiers GIS

This repository contains an interactive diagram of Algiers public transport and a QGIS project with supporting geographic data.

You can read my portfolio blog post here: https://mbrahimi.com/algiers-transit

## Repository layout

- `Interactive Transit Diagram/` — browser-based transit diagram, station information, styles, and design assets.
  - `index.html` is the page entry point.
  - `AlgiersTransit.svg` is the diagram displayed by the page.
  - `stations.js` contains station names, communes, statuses, and transit modes, keyed by the SVG element IDs.
  - `script.js` loads the SVG and connects station clicks to the information panel.
  - `AlgiersTransit.png` and `AlgiersTransit.ai` are accompanying image and Illustrator files.
- `GIS Project/` — the QGIS project (`map.qgz`), GeoPackage layers in `Layers/`, and zipped shapefile datasets.

## View the interactive diagram

Because the page uses JavaScript modules and fetches the SVG, serve the directory over HTTP instead of opening `index.html` directly with a `file://` URL.

From the repository root, run:

```powershell
cd "Interactive Transit Diagram"
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Click a station on the diagram to show its name, commune, status, and applicable mode badges. Stop the local server with `Ctrl+C`.

Python 3 is needed only to run this simple local server; the diagram does not use a package manager or build step.

## Open the GIS project

Open `GIS Project/map.qgz` in QGIS. The project’s geographic layers are stored in `GIS Project/Layers/` as GeoPackages. The two `.shp.zip` archives are included as source datasets; extract them if you need to work with their shapefiles outside the prepared project layers.

## Updating station information

When editing station data in `Interactive Transit Diagram/stations.js`, keep each object key aligned with the corresponding station element ID in `AlgiersTransit.svg` (for example, `metro_1`). The `lines` array controls which badges appear; supported values are `metro`, `tramway`, and `train`.
