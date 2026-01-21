# Project Overview and Data Description

## Purpose of the Project

The objective of this project is to **analyze solar energy potential and solar infrastructure**
by combining:

1. **Georeferenced climate data** (solar irradiance and temperature), and  
2. **Computer vision–based solar panel detection** from images.

The project addresses the following problem:

> *How can georeferenced climate data and visual detection of solar panels be combined
to better understand solar energy availability and existing solar infrastructure?*

By integrating **ERA5 climate data** with **image-based solar panel detection**, the project
demonstrates how environmental conditions and visual information can be jointly used
in renewable energy studies.

This repository is designed as a **code-based tutorial**, where each step of the analysis
is explained and reproduced directly through code.

---

## Data Used in the Project

The project uses **two complementary datasets**, corresponding to two different analysis tasks.

---

## 1. Georeferenced Data (Climate Analysis)

### Data Source
- **Dataset:** ERA5 Reanalysis  
- **Provider:** Copernicus Climate Data Store (CDS)  
- **Access method:** CDS API (`cdsapi`)

### Type of Data
- Gridded **georeferenced time-series data**
- Variables:
  - Solar irradiance (Global Horizontal Irradiance proxy)
  - Air temperature
- Dimensions:
  - Latitude
  - Longitude
  - Time (hourly)

### Main Variables
- `surface_solar_radiation_downwards`  
  Used as **Global Horizontal Irradiance (GHI)**
- `2m_temperature`  
  Air temperature at 2 meters above ground

### Spatial and Temporal Coverage
- **Location:** Bourget-du-Lac, France  
- **Coordinates:** Defined by a latitude–longitude bounding box  
- **Time period:** One full month (hourly resolution)

### Why This Data Is Appropriate
- ERA5 is a **widely used and scientifically validated reanalysis dataset**
- It provides **consistent spatial and temporal coverage**
- The data is **georeferenced**, enabling spatial analysis and mapping
- GHI and temperature are key variables for **solar energy assessment**

### Code-Based Walkthrough
This part of the project is implemented in:step1_data_extraction/
step2_processing/

The code:
- Downloads the data
- Handles coordinates and projections
- Converts physical units
- Produces georeferenced outputs (NetCDF, GeoTIFF)

---

## 2. Vision Computation (Solar Panel Detection)

### Data Source
- **Input data:** Images (e.g. aerial or satellite images)
- **Access method:** Image upload or file selection in the notebook

### Type of Data
- Image data (`.jpg`, `.png`)
- Visual features such as texture, shape, and contrast
- Model outputs:
  - Bounding boxes
  - Detected solar panel locations

### Dataset Characteristics
- Small to medium-sized image set
- Images may vary in resolution and lighting
- Labels are implicitly handled by a **pre-trained detection model**

### Why This Data Is Appropriate
- Images are the most direct way to **identify solar panels visually**
- Computer vision enables **automatic detection** without manual inspection
- The approach complements climate analysis by focusing on **existing infrastructure**

### Code-Based Walkthrough
This part of the project is implemented in:SOLAR DETECTION/solar detection.ipynb

The code:
- Loads a pre-trained object detection model
- Runs inference on input images
- Visualizes detections using bounding boxes

---

## 3. Illustration and Project Purpose (Visualization)

### Objective
To visually explain:
- Where solar energy potential is high (climate data)
- Where solar panels are present (vision detection)
- How both perspectives complement each other

### Type of Visualizations
- Maps of **Global Horizontal Irradiance**
- Temperature maps
- Annotated images with detected solar panels
- Time series plots (when applicable)

### Code-Based Walkthrough
Visualization is performed directly in code using:
- `matplotlib`
- `xarray` plotting
- Image annotation from detection results

Implemented in:step3_analysis_visualization/
SOLAR DETECTION/solar detection.ipynb



