# GeoInset Bangladesh

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahamudSES/geoinset-bangladesh/blob/main/GeoInset_Bangladesh.ipynb)

Create research study area maps of Bangladesh from sampling coordinates using Python, Google Colab and Google Earth Engine. Enter a study title and one or more locations to generate a publication-oriented map with satellite imagery, sampling markers, locator insets, scale bars, north arrows and a legend.

## From sampling points to study area maps

**1. Select locations** on an ordinary map. **2. Copy coordinates** in longitude, latitude order. **3. Run the notebook** in Colab.

### Barishal — Urban study area (1 point)

| Before · Sampling point | After · Generated study area map |
| :---: | :---: |
| ![OpenStreetMap view of Barishal with one urban research sampling point](examples/barishal-input.png) | ![Generated Barishal urban study area map with Bangladesh and regional insets and one sampling point](examples/barishal-output.png) |

### Kirtonkhola River — Riverine study area (4 points)

| Before · Sampling points | After · Generated study area map |
| :---: | :---: |
| ![OpenStreetMap view of Kirtonkhola River with four riverine sampling points](examples/kirtonkhola-input.png) | ![Generated Kirtonkhola River study area map with four sampling points, locator insets and scale bars](examples/kirtonkhola-output.png) |

### Karnaphuli–Bay of Bengal Estuary — Coastal study area (4 points)

| Before · Sampling points | After · Generated study area map |
| :---: | :---: |
| ![OpenStreetMap view of Karnaphuli–Bay of Bengal Estuary with four coastal sampling points](examples/karnaphuli-input.png) | ![Generated Karnaphuli–Bay of Bengal Estuary study area map with four sampling points and locator insets](examples/karnaphuli-output.png) |

Input maps: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL. Output previews credit Esri World Imagery (Esri, Maxar, Earthstar Geographics, GIS User Community), geoBoundaries v6 (CC BY 4.0) and JRC Global Surface Water v1.4. Imagery rights and attribution: [Data sources](DATA_SOURCES.md). [Example coordinates (CSV)](examples/sampling-points.csv).

The supplied output previews have v1.1 export metadata; the notebook is v1.3. They illustrate the design, not an independently verified v1.3 run.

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

## Outputs

PNG (600 DPI), PDF and JSON metadata are saved in `geoinset_output/`. A Colab cell downloads them as a ZIP. Inspect imagery, labels, scale and boundaries before publication.

## Frequently asked questions

**Can I use my own sampling points?** Yes. Enter a title and one or more WGS84 coordinate pairs (longitude, latitude).

**Does it work outside Bangladesh?** No. v1.3 supports Bangladesh and locations within 10 km of its mapped boundary, with study windows up to 250 km.

**Do I need Google Earth Engine?** Yes, even with the default Esri imagery. Use your own registered Cloud project.

**Can I use the maps in my research paper?** Review the data and imagery provider terms, retain attribution and check map accuracy before publication. Live imagery and dependencies may change; pixel-identical reproduction is not guaranteed.

## Documentation

- [Methodology and reproducibility](METHODOLOGY.md)
- [Data sources, attribution and imagery rights](DATA_SOURCES.md)
- [How to cite this software](CITATION.cff)
