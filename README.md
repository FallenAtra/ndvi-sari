# NDVI Map of Sari County (Sentinel-2)

Vegetation map of Sari County, Mazandaran, Iran, built with Python and Google Earth Engine from Sentinel-2 imagery (summer 2025)

![NDVI map of Sari](outputs/ndvi_sari.png)

## Goal
Practice a basic remote sensing workflow with the Earth Engine Python API: filtering imagery, masking clouds, computing a vegetation index and visualizing it

## Data
- **Imagery:** Sentinel-2 Level-2A (`COPERNICUS/S2_SR_HARMONIZED`), June–August 2025
- **Boundary:** FAO GAUL 2015 (level 2). Note: county borders have changed since 2015, so the area may differ slightly from the current official boundary.

## Method
1. Filter images by boundary, date and cloud percentage (< 30%)
2. Mask clouds, cloud shadows and cirrus using the Scene Classification Layer (SCL)
3. Build a median composite
4. Compute NDVI = (NIR - Red) / (NIR + Red) = (B8 - B4) / (B8 + B4)
5. Visualize on an interactive map with `geemap` and export a PNG

## Result
Dense forests in the southern (Alborz foothills) part of the county show the highest NDVI. The northern plains show high values over farmland and rice paddies, while the city of Sari and bare surfaces show low values.

## How to run
1. Clone the repo and create a virtual environment
2. `pip install -r requirements.txt`
3. Authenticate: `earthengine authenticate`
4. Open `ndvi_sari.ipynb`, set your own Google Cloud project ID in `ee.Initialize(project=...)` and run all cells

## Tools
Python, Google Earth Engine, geemap

## Author
Amirali Tayyebi, M.Sc. student in Remote Sensing, University of Mazandaran
