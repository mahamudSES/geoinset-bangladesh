# Methodology

1. Validate WGS84 longitude/latitude points, optional labels or CSV, buffer and basemap.
2. Determine study extent and Bangladesh administrative context using geoBoundaries.
3. Retrieve Sentinel-2 imagery for the fixed 2024 window with cloud masking, or authorized optional Esri imagery. Esri mode skips Sentinel-2 processing.
4. Optionally overlay MNDWI water estimates (Sentinel-2) and historical JRC water. MNDWI is not independently validated.
5. Render the main map and equal-size locator insets, straight connectors, labels, north arrows, scale bars and credits.
6. Export 600 DPI PNG by default, PDF and JSON metadata to a unique folder.

Inspect maps before publication. Scale bars approximate horizontal ground distances at panel center latitude. Dense labels and live service changes can affect results. The workflow is reusable rather than guaranteed pixel-identical.
