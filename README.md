# Assignment Question -

# Task 1:
Map Panel: Prepare a single panel of two maps for any region within the Himalayas.
(a) Elevation Map: An elevation map showing topographic variation. All major rivers should be
plotted on the map with their names clearly labelled. Elevation variation must be indexed with a
colorbar. (b) Slope Map: A slope map of the exact same region, complete with a proper index.
Provide a detailed caption for the panel explaining the data source, the region, and the key features
shown.
# Task 2:
Graph Panel: Prepare a single panel of four graphs. You can use any dataset of your
choice (e.g., topographic swath profiles, river longitudinal profiles, precipitation data, grain-size
distributions, simple-scatter plot data, etc.). Create four well-designed graphs. Provide a detailed
caption for the panel explaining the data and the purpose of each graph.

# Himalaya Project – What This Project Does

This project creates two figure panels for Central Nepal Himalaya (roughly 27–29°N, 85–88°E) using Python.

## Software and tools

- **Language:** Python  
- **Main libraries:** NumPy, Matplotlib, SciPy, Rasterio, GeoPandas, Cartopy, Shapely  

## 1. Map panel (`himalaya_map_panel.png`)

We load an SRTM elevation (DEM) raster for the study area and make one figure with two maps of the **same region**:

1. **Elevation map** – Shows how high the land is, with a terrain colour scale, hillshade for relief, major rivers drawn and labelled (for example Kosi, Arun, Sun Kosi), and a colourbar in metres.  
2. **Slope map** – Shows how steep the ground is in degrees over the same area, again with hillshade, rivers, and a colourbar.

**Data used:** SRTM DEM tile (`srtm_54_07.tif`) and Natural Earth river lines.

## 2. Graph panel (`graph_panel.png`)

We make one figure with **four graphs** related to Himalayan topography, rivers, climate, and sediment:

1. **Swath profile** – Mean elevation from south to north, with the min–max range and markers for the MBT and MCT fault zones.  
2. **River longitudinal profile** – Elevation of the Kosi River from its source downstream, with two knickpoints marked near the MCT and MBT zones.  
3. **Precipitation vs elevation** – How annual rainfall changes with height (peak around ~1900 m), based on patterns from published Central Nepal studies.  
4. **Grain-size distribution** – Cumulative size curves for channel bed, floodplain, and hillslope sediment in the Kosi catchment.


