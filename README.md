# GeoInset Bangladesh

**No-code web extension:** [Open the map generator](https://mahamudses.github.io/geoinset-bangladesh/) — enter a title and sampling coordinates, generate a study-area map, and export PNG or PDF without an Earth Engine account. The original editable Python/Colab v1.4 workflow below remains available. [Web extension source ZIP](GeoInset_Web_Extension.zip).

Automated study area maps for Bangladesh using Python, GIS, remote sensing and Google Earth Engine. Generate a main map with country and district locator insets from a title and WGS84 sampling coordinates or CSV.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahamudSES/geoinset-bangladesh/blob/main/GeoInset_Bangladesh.ipynb)

## From sampling points to study area maps

Select locations on an ordinary map, copy the coordinates in longitude, latitude order, and run the notebook.

### Karnaphuli–Bay of Bengal Estuary (4 points)

| Before · Sampling points | After · Generated map |
| :---: | :---: |
| ![OpenStreetMap view of Karnaphuli estuary with four sampling points](examples/karnaphuli-input.png) | ![Sentinel-2 map of Karnaphuli estuary with sampling points and locator insets](examples/karnaphuli.jpg) |

### Kirtonkhola River (4 points)

| Before · Sampling points | After · Generated map |
| :---: | :---: |
| ![OpenStreetMap view of Kirtonkhola River with four sampling points](examples/kirtonkhola-input.png) | ![Sentinel-2 study area map of Kirtonkhola River](examples/kirtonkhola.jpg) |

### Barishal Urban (1 point)

| Before · Sampling point | After · Generated map |
| :---: | :---: |
| ![OpenStreetMap view of Barishal with one sampling point](examples/barishal-input.png) | ![Sentinel-2 Barishal urban study area map](examples/barishal.jpg) |

Outputs are actual v1.4 development-run Sentinel-2 maps, resized for web display. Original exports are 600 DPI. Input maps: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL. Outputs contain modified Copernicus Sentinel data (2024), geoBoundaries v6 (CC BY 4.0) and JRC Global Surface Water v1.4. [Example coordinates (CSV)](examples/sampling-points.csv). Barishal coordinates are illustrative, not field-verified.

## Features

- Automated country and district locator insets, straight connectors, north arrows, scale bars and legends.
- Custom sampling labels, CSV input, Bengali titles and labels, configurable buffer and water overlays.
- Sentinel-2 default basemap; optional Esri imagery subject to appropriate access and publication authorization.
- PNG, PDF and JSON metadata; unique output folders and ZIP download.

## Quick start

Open the notebook in Colab. Create or select a Google Cloud project, enable the Earth Engine API and register the project for Earth Engine access. Install dependencies, enter your own Earth Engine-enabled Cloud project ID, authenticate, and run the engine cells. Then run:

```python
generate_map("My study area", [(90.365, 22.7045)], basemap="sentinel2")
```

Coordinates are longitude, latitude in WGS84. CSV columns: `longitude,latitude,label` (label optional). For Bengali text run the optional font setup. See [Earth Engine access](https://developers.google.com/earth-engine/guides/access). Requirements: Python 3, internet access, an Earth Engine-enabled project and the packages in [requirements.txt](requirements.txt). Do not share credentials.

## Methodology and reproducibility

Title and points → input validation → study extent and administrative boundaries → imagery and optional water layers → cartographic layout → PNG/PDF/JSON.

Direct dependency versions are recorded in `requirements.txt` and example metadata. Live services may change; identical pixels are not guaranteed. See [methodology](METHODOLOGY.md) and [data sources](DATA_SOURCES.md).

## FAQ

**Can I use this for another river?** Yes, within Bangladesh and within 10 km of its mapped boundary, with study windows up to 250 km; replace the title and coordinates.

**Why does imagery look blurred?** Sentinel-2 RGB has 10 m native resolution. Higher export DPI does not add spatial detail.

**Can I publish Esri maps?** Only when applicable service access, attribution and publication permissions allow it. This repository does not grant those rights.

**Is it free to use?** Original code is MIT-licensed; Earth Engine and imagery services have separate eligibility, access and usage terms.

## Citation and license

See `CITATION.cff`. MIT applies to original software, not third-party data or imagery. Preserve source credits on maps.
