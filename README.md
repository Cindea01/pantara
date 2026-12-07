# PANTARA WRATI — Public WebGIS v1.0.0

**Pemetaan dan Pemantauan Kualitas Air Wrati**

Static, read-only WebGIS companion for the PIXEL infographic.

## Run locally (Android or desktop)
1. Extract this folder.
2. Start an HTTP server from this folder: `python -m http.server 8000 --bind 127.0.0.1` (Termux on Android supports this after installing Python).
3. Open `http://127.0.0.1:8000`.
4. Keep the terminal process active while testing.

Do not open `index.html` using `file://`; the app fetches its JSON dataset over HTTP.

## Deployment
Upload the extracted folder to GitHub and connect the repository to Netlify or Vercel. No build command is required; publish the project root. Re-test the deployed HTTPS URL.

## Features
- Leaflet map with Street, Satellite and Terrain layers.
- 10 water sampling markers, synchronized site list and detailed popups.
- Parameter and provenance filters; Chart.js profile; accessible table equivalent.
- Explicit TS1 upstream / TS10 downstream endpoint comparison only.
- Air monitoring metadata without invented coordinates or concentration charts.
- Source register, limitations, workbook download and record-level SHA-256 manifest.

## Data boundaries
The frozen workbook `WRATI_GIS_Data_Baseline_v1.0.0.xlsx` preserves the v0.4 source data and adds a release manifest plus record-level lineage. Ten values are exact transcriptions; 70 are chart digitization estimates. See the UI and `data/record-lineage.json`.

## Photo provenance
The two uploaded images are included as supplied for the current design build. Filenames identify Pexels contributors Tom Fisk and Beben Sugiarto, but the exact original asset pages and license terms have not yet been independently verified. Confirm the original Pexels pages and retain attribution/license evidence before public deployment. The images are captioned as illustrative, not verified Wrati documentation.

## Release integrity
`SHA256SUMS.txt` lists package file digests. `data/record-lineage.json` provides a SHA-256 digest for each measurement record.

## Resilience update
The interface now uses explicit local `<img>` assets for the hero and watershed-context photography. If external Leaflet or Chart.js scripts are unavailable, the app renders a coordinate-based SVG fallback and an SVG chart fallback so the explorer does not remain blank. The coordinate fallback is explicitly labelled as a coordinate plot, not a basemap. Full Leaflet basemaps still require network access to the configured tile providers.
