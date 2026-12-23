# Data sources, attribution and imagery rights

## Sources

- [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9): default main basemap; live imagery can change and resolution varies. Users must comply with applicable service access, attribution and publication terms. Verify location-specific credits and permissions before redistributing maps. Only static demonstration map previews are included, not source imagery or tiles.
- [Sentinel-2 SR Harmonized](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED): fixed 2024 analysis window; use `basemap="sentinel2"` for the alternative main map. MNDWI water estimates are not independently validated.
- [geoBoundaries v6](https://developers.google.com/earth-engine/datasets/catalog/WM_geoLab_geoBoundaries_600_ADM2): Bangladesh administrative boundaries, CC BY 4.0.
- [JRC Global Surface Water v1.4](https://developers.google.com/earth-engine/datasets/catalog/JRC_GSW1_4_GlobalSurfaceWater): historical water occurrence, 1984–2021.

The workflow is reusable, not guaranteed pixel-identical: live services and package versions can change. Even the Esri mode currently requires Sentinel-2 processing and Earth Engine access. The tool supports Bangladesh and points within 10 km of its mapped boundary, with study windows up to 250 km. Inspect labels, boundaries, imagery and scale before publication. Live execution has not been independently verified for this release package.

## Demonstration maps and rights

Input maps: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL; markers added using the supplied WGS84 coordinates. Output maps: static demonstration previews of the supplied exports. Main imagery: Esri World Imagery (Esri, Maxar, Earthstar Geographics, and the GIS User Community, as credited in the exports); geoBoundaries v6 (CC BY 4.0); JRC Global Surface Water v1.4. Map imagery is Esri and its licensors' intellectual property, copyright © 2026, all rights reserved. See [Esri static map terms](https://doc.esri.com/en/arcgis-online/latest/reference/static-maps.html) and [World Imagery item terms](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9). These examples do not grant permission to redistribute the underlying imagery or reuse it under an open-source license.

The six README previews use ordinary input maps and resized supplied output exports. Example inputs are listed in [sampling-points.csv](examples/sampling-points.csv). The supplied export metadata identifies v1.1, not an independent v1.3 run.

The repository is publicly accessible but does not declare a software license. Third-party data and imagery rights are separate; no license or redistribution permission is granted by this documentation.
