# GeoInset Bangladesh

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahamudSES/geoinset-bangladesh/blob/main/GeoInset_Bangladesh.ipynb)

An automated Python-based map generator that enables researchers to create publication-ready study area maps of Bangladesh using their own sampling point coordinates.

## Getting started

1. Open `GeoInset_Bangladesh.ipynb` in [Google Colab](https://colab.research.google.com/github/mahamudSES/geoinset-bangladesh/blob/main/GeoInset_Bangladesh.ipynb).
2. Create or select a Google Cloud project, enable the Earth Engine API and register the project for Earth Engine access. See [Earth Engine setup](https://developers.google.com/earth-engine/guides/access).
3. Run the installation and authentication cells. Enter your own Cloud project ID when prompted and authorize access using your Google account. Do not share credentials.
4. Run the helper and generator cells, then run an example or enter your own title and coordinates in decimal degrees (longitude, latitude; WGS84).

```python
generate_map("My study area", [(90.365, 22.7045)])
```

## Requirements

Google Colab with Python 3, internet access, an Earth Engine-enabled Cloud project and appropriate access to the imagery service. Python packages: earthengine-api, rasterio, adjustText, requests, numpy and matplotlib. The notebook installs additional packages; `requirements.txt` lists direct dependencies. Versions are recorded in output metadata, not locked in this release.

## Examples

| Study area | Points | Setting |
|---|---:|---|
| Barishal | 1 | Urban |
| Kirtonkhola River | 4 | Riverine |
| Karnaphuli–Bay of Bengal Estuary | 4 | Coastal |

All three example inputs are included in the notebook. Generated showcase images are not bundled yet.

## Outputs

Each map is exported as PNG (600 DPI), PDF and JSON metadata under `geoinset_output/`. The notebook includes a Colab ZIP download cell. Maps include sampling points, country and regional insets, connectors, scale bars, north arrows, coordinate ticks, legend and source credits.

## Data and reproducibility

- [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9): default main basemap; live imagery can change and resolution varies. Users must comply with applicable service access, attribution and publication terms. Verify location-specific credits and permissions before redistributing maps. No imagery is bundled.
- [Sentinel-2 SR Harmonized](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED): fixed 2024 analysis window; use `basemap="sentinel2"` for the alternative main map. MNDWI water estimates are not independently validated.
- [geoBoundaries v6](https://developers.google.com/earth-engine/datasets/catalog/WM_geoLab_geoBoundaries_600_ADM2): Bangladesh administrative boundaries, CC BY 4.0.
- [JRC Global Surface Water v1.4](https://developers.google.com/earth-engine/datasets/catalog/JRC_GSW1_4_GlobalSurfaceWater): historical water occurrence, 1984–2021.

The workflow is reusable, not guaranteed pixel-identical: live services and package versions can change. Even the Esri mode currently requires Sentinel-2 processing and Earth Engine access. The tool supports Bangladesh and points within 10 km of its mapped boundary, with study windows up to 250 km. Inspect labels, boundaries, imagery and scale before publication. Live execution has not been independently verified for this release package.
