# Methodology and reproducibility

GeoInset Bangladesh v1.3 is a Python notebook for producing study area maps from researcher-supplied sampling coordinates. It is a cartographic workflow, not a validated geographic or hydrological analysis product.

## Workflow

1. Provide a study title and one or more decimal-degree WGS84 (EPSG:4326) coordinate pairs in longitude, latitude order. The notebook derives the study extent using a default 0.8 km buffer.
2. Check that every point is inside Bangladesh or within 10 km of its mapped boundary. The study window is limited to 250 km.
3. Obtain Bangladesh geoBoundaries v6 administrative boundaries, match nearby ADM2 regions and fall back to ADM1 where necessary. Country and regional contexts use bounded fallback extents if required.
4. Retrieve Sentinel-2 surface reflectance for 1 January–31 December 2024, mask clouds, prioritize January–March imagery where available, rank scenes by valid-pixel coverage and fill remaining masked gaps with the collection median. The alternative satellite basemap is selected with `basemap="sentinel2"`; the default main imagery is Esri World Imagery.
5. Compute MNDWI from Sentinel-2 green (B3) and SWIR (B11) bands with a threshold of 0.30. Historical JRC water occurrence uses a 10% threshold for context. Water estimates are not independently validated.
6. Render the map with sampling markers, coordinate ticks, country and regional locator insets, connectors, north arrows, scale bars, legend and source credits. Save PNG (600 DPI), PDF and JSON metadata under `geoinset_output/`.

## Reproduce a map

Follow the setup in the [README](README.md) with your own Earth Engine-enabled Google Cloud project. Run the installation, authentication and generator cells in order. Use `generate_map("My study area", [(90.365, 22.7045)])` or substitute your own title and points. Three inputs are available in the notebook and [example coordinate CSV](examples/sampling-points.csv). Use the ZIP download cell to retrieve files.

## Limitations

- The notebook is v1.3; supplied demonstration map exports have v1.1 metadata. They have not been independently regenerated or verified in v1.3.
- Live services, imagery resolution and package versions can change. Output metadata records parameters and dependency versions; the dependencies are not locked. Reuse of the workflow does not guarantee identical pixels.
- Earth Engine access is required even in Esri mode. Access, quotas, network conditions and provider terms may affect execution.
- Map export DPI is not the native imagery resolution. Administrative boundaries and water estimates are approximate; JRC data are historical. Inspect each map before publication.

See [data sources and imagery rights](DATA_SOURCES.md).
