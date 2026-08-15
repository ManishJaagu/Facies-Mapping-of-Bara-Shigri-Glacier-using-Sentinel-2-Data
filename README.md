# Facies Mapping of Bara Shigri Glacier using Sentinel-2

This project focuses on mapping and analyzing the surface facies of Bara Shigri Glacier in Himachal Pradesh, India using Sentinel-2 multispectral imagery. The study examines changes in glacier surface composition from 2021 to 2025.

Six glacier facies were identified: Rock, Debris-covered Ice, Clean Ice, Old Snow/Firn, Fresh Snow, and Water. Sentinel-2 surface reflectance data were processed in Google Earth Engine, with SRTM DEM data used for topographic correction. NDSI, NDGI, and NDWI were calculated and combined with threshold-based rules to classify the glacier surface into the six facies.

The classified maps were generated for each year and used to calculate the area of individual facies at 20 m scale. A temporal analysis was then carried out to understand how the different surface classes changed between 2021 and 2025.

## Results

- Old Snow/Firn decreased from **141.7 km² in 2022 to 45.744 km² in 2025**.
- Between 2024 and 2025, Old Snow/Firn decreased by **44.526 km² (49.1%)**.
- Rock increased by **9.562 km² (41.7%)** between 2024 and 2025.
- Fresh Snow increased by **27.06 km² (78.7%)** between 2024 and 2025.
- Clean Ice increased by **4.7 km² (108.8%)** during the same period.

## Workflow

1. Acquire Sentinel-2 surface reflectance imagery for 2021–2025.
2. Apply cloud masking and topographic correction using SRTM-derived terrain information.
3. Calculate NDSI, NDGI, and NDWI.
4. Classify glacier facies using index-based thresholds.
5. Calculate the area of each facies for every year.
6. Compare temporal changes in facies distribution.
7. Perform 2024–2025 change analysis.

## Tools & Technologies

- Google Earth Engine
- Sentinel-2
- SRTM DEM
- NDSI, NDGI, NDWI
- JavaScript
- Remote Sensing & GIS

## Repository Contents

The repository contains the project report and code(in the report) related to the facies mapping and temporal analysis.
