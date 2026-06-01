# BDL Forestry Data Pipeline

## Overview
An automated ETL (Extract, Transform, Load) pipeline designed to extract, process, and visualize spatial forestry data directly from the Polish State Forests (Lasy Państwowe) OGC API. This project demonstrates the ability to handle raw geospatial datasets, perform spatial calculations, and generate interactive WebGIS business reports.

## Technologies Used
* **Python 3**
* **GeoPandas & Pandas:** For spatial data manipulation, CRS reprojections, and attribute table aggregation.
* **Requests:** For robust API connections, bypassing local SSL restrictions via staging layers.
* **Folium:** For generating interactive WebGIS frontend visualizations.

## Pipeline Architecture
1. **Extract:** Securely connects to the BDL OGC API (`https://ogcapi.bdl.lasy.gov.pl`), managing data extraction to retrieve large-scale administrative boundaries and precise subcompartment (wydzielenia) geometries.
2. **Transform (Spatial & Tabular):**
   * Isolates specific regions of interest (e.g., Daleszyce Forest District) from national-scale datasets.
   * Performs mathematical Coordinate Reference System (CRS) reprojections from spherical GPS (EPSG:4326) to flat metric projections (EPSG:2180) to calculate accurate physical areas in hectares.
   * Cleans and aggregates tabular taxonomy data to calculate the exact acreage of specific forest functions (e.g., protective forests, water-protection zones).
3. **Load (Visualization):** Dynamically generates an interactive HTML map. It overlays the isolated spatial polygons and injects the aggregated taxonomy data into interactive tooltips for immediate business intelligence evaluation.

## Business Value
Replaces hours of manual GIS software operation and data entry with a scalable, automated Python script. This pipeline transforms raw, disjointed server responses into actionable insights ready for forestry management, environmental analysis, and smart forestry applications.
