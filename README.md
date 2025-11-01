# 🔥 CalFireInsight: Spatial Analytics for Disaster Management

## Overview

**CalFireInsight** focuses on the geospatial analysis of **wildfire incidents in California** as part of a broader initiative in **disaster management and environmental resilience**.  
Using real wildfire data from the **California Department of Forestry and Fire Protection (CAL FIRE)**, the project demonstrates how **spatial data processing and visualization** can enhance disaster preparedness, response, and policy formulation.

The notebook applies **GeoPandas**, **Matplotlib**, and **Folium** to explore wildfire occurrence, spatial distribution, and temporal trends, highlighting regions at greater risk and supporting data-driven decision-making for wildfire mitigation.

---

## Objectives

- Analyze the **spatial distribution** of wildfire incidents across California.  
- Identify **high-risk counties and fire-prone zones** based on historical data.  
- Perform **spatial joins, projections, and aggregations** for geospatial feature integration.  
- Visualize **fire perimeters, density, and spread patterns** using static and interactive maps.  
- Demonstrate how **geospatial analytics contributes to disaster management planning**.

---

## Dataset Description

**Data Source:**  
- [CAL FIRE – California Fire Perimeters (FRAP Dataset)](https://frap.fire.ca.gov/mapping/gis-data/)

**Data Format:** Shapefile (`.shp`)

**Key Attributes Used:**
| Column | Description |
|---------|--------------|
| `FIRE_NAME` | Name of the wildfire event |
| `YEAR_` | Year of the wildfire |
| `COUNTY` | County where the wildfire occurred |
| `GIS_ACRES` | Area affected by the fire (in acres) |
| `CAUSE` | Cause of ignition |
| `geometry` | Polygon representing the fire boundary |

---

## 🧠 Methods and Analysis

### 1️. Data Loading and Preprocessing
- Loaded shapefiles into **GeoDataFrames** using `GeoPandas`.  
- Ensured **coordinate reference system (CRS)** consistency (EPSG:4326).  
- Filtered data to include only **California wildfire incidents**.  
- Handled missing or irrelevant entries in attributes like `YEAR_`, `COUNTY`, and `GIS_ACRES`.

### 2️. Spatial Operations
- Performed **boundary overlays** and **geometric filtering** to isolate wildfires by region.  
- Aggregated wildfire areas by county to identify **most affected zones**.  
- Conducted spatial joins with county shapefiles for region-wise analysis.

### 3. Visualization and Mapping
- **Static maps** with `Matplotlib` and `GeoPandas.plot()` to show burned areas and fire density.  
- **Interactive maps** with `Folium` featuring zoom, layer control, and tooltips showing fire names and years.  
- **Heatmaps** representing intensity and frequency of fire incidents across California.

### 4. Temporal Analysis
- Grouped wildfire records by **year** to detect trends in frequency and spread.  
- Visualized **annual variation in total burned area**.  
- Highlighted increase in wildfire intensity over the past decade.

---

## Results and Insights

- **Northern and Central California** show the highest wildfire density, particularly in **Butte, Mendocino, and Shasta counties**.  
- Peak wildfire occurrences were observed between **July and October**, aligning with the dry season.  
- The **average fire size** has increased significantly in recent years, reflecting the growing severity of climate-driven disasters.  
- Recurrent fire zones indicate **high-risk areas** for targeted mitigation and emergency planning.  

---

## Visualizations

| Visualization | Description |
|----------------|-------------|
| **Wildfire Boundary Map** | Displays fire perimeters over California’s state outline. |
| **Heatmap of Fire Density** | Highlights high-frequency wildfire zones. |
| **Yearly Fire Trend Plot** | Shows increase in total burned acreage over time. |
| **Interactive Folium Map** | Enables exploration of wildfire locations with details on name, year, and area. |

---

## Environment Setup

To reproduce the results:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/username/calfireinsight.git
   cd calfireinsight
