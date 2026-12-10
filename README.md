# Spatio-Temporal Dynamics of Urban Expansion and Land Surface Temperature in Owo, Nigeria

### Implications for Climate Adaptation

## Project Overview

This project investigates the spatio-temporal dynamics of urban expansion, land use/land cover (LULC) changes, and Land Surface Temperature (LST) in Owo, Ondo State, southwestern Nigeria.

Using Google Earth Engine (GEE), Landsat satellite imagery, Geographic Information Systems (GIS), and Cellular Automata–Artificial Neural Network (CA–ANN) modelling, the study examines changes in the urban landscape between 2000 and 2024 and projects potential future land-use patterns for 2032.

The research provides geospatial evidence of urban growth and its relationship with surface thermal conditions, with implications for sustainable urban planning and climate adaptation.

## Study Area

The study focuses on Owo, Ondo State, Nigeria.

- **Location:** Southwestern Nigeria
- **Coordinates:** 7°12′N–7°25′N and 5°30′E–5°45′E
- **Study area:** Approximately 1,039 km²
- **Historical study period:** 2000, 2008, 2016 and 2024
- **Projection year:** 2032

## Research Objectives

The study aims to:

1. Examine the spatial and temporal patterns of LULC changes in Owo.
2. Assess changes in Land Surface Temperature across the study period.
3. Investigate the relationship between vegetation, built-up areas and surface temperature.
4. Model and project future LULC patterns for 2032.
5. Highlight the implications of urban expansion for climate adaptation and sustainable urban development.

## Data Sources

The analysis primarily uses:

- Landsat 5 TM
- Landsat 7 ETM+
- Landsat 8 OLI/TIRS
- Landsat Collection 2 Level-2 products
- Supporting geospatial datasets for spatial modelling.

Satellite imagery was processed using Google Earth Engine, with a spatial resolution of 30 metres.

## Methodology

### 1. Land Use/Land Cover Classification

Supervised Random Forest classification was used to classify satellite imagery into four major LULC categories:

- Vegetation
- Built-up areas
- Bare land
- Water bodies

The classification was conducted for 2000, 2008, 2016 and 2024.

### 2. Land Surface Temperature Analysis

Land Surface Temperature was retrieved from Landsat thermal data using radiometric and emissivity correction procedures.

The resulting LST maps were used to examine the spatial distribution and temporal variation of surface temperature.

### 3. Spectral Indices

The following indices were used to investigate land surface characteristics:

- **NDVI:** Normalized Difference Vegetation Index
- **NDBI:** Normalized Difference Built-up Index
- **BUI:** Built-up Index

### 4. Statistical Analysis

Linear regression analysis was used to investigate the relationships between:

- NDVI and LST
- NDBI and LST

A total of 1,260 sample pixels were used for each study year.

### 5. Future LULC Prediction

The Cellular Automata–Artificial Neural Network (CA–ANN) approach was implemented using the MOLUSCE plugin in QGIS to simulate future LULC patterns for 2032.

Model validation was conducted using classification agreement and Kappa-based metrics.

## Key Findings

### Land Use/Land Cover Changes

The study revealed a notable increase in built-up areas and a decline in vegetation cover over the study period.

| LULC Class | 2000 | 2024 |
|---|---:|---:|
| Vegetation | 63.08% | 57.04% |
| Built-up | 7.92% | 14.40% |
| Bare land | 25.78% | 25.91% |
| Water bodies | 3.22% | 2.65% |

### Land Surface Temperature

The mean Land Surface Temperature increased across the historical study years.

| Year | Mean LST |
|---|---:|
| 2000 | 22.31°C |
| 2008 | 22.72°C |
| 2016 | 28.23°C |
| 2024 | 31.94°C |

### Relationship Between Vegetation, Built-up Areas and Temperature

The regression analysis revealed:

- A negative relationship between NDVI and LST.
- A positive relationship between NDBI and LST.
- The strongest NDVI–LST relationship occurred in 2024, with an R² of 0.4918.
- The strongest NDBI–LST relationship occurred in 2000, with an R² of 0.5897.

### CA–ANN Model Validation

The CA–ANN model achieved the following validation results:

| Validation Metric | Result |
|---|---:|
| Degree of Correctness | 94.54% |
| Overall Kappa | 0.90762 |
| Kappa Histogram | 0.91346 |
| Kappa Location | 0.99360 |

## Tools and Technologies

- Google Earth Engine
- QGIS
- MOLUSCE Plugin
- Remote Sensing
- Geographic Information Systems (GIS)
- Landsat Satellite Imagery
- Random Forest Classification
- Cellular Automata–Artificial Neural Network
- Statistical Regression Analysis

## Project Outputs

The research produced geospatial outputs including:

- Historical LULC maps.
- Land Surface Temperature maps.
- NDVI, NDBI and BUI maps.
- Urban expansion analysis.
- LST and spectral-index regression analysis.
- CA–ANN-based future LULC projection.

## Research Significance

The findings demonstrate the importance of integrating remote sensing, GIS and spatial modelling to understand urban environmental change.

The research provides information that can support urban planning, vegetation conservation, thermal-environment monitoring and climate adaptation strategies in rapidly changing urban areas.

## Publication

**Title:** Spatio-Temporal Dynamics of Urban Expansion and Land Surface Temperature in Owo, Nigeria: Implications for Climate Adaptation.

**Publication Status:** Published.

## Author

**Olaoluwa Philip Oguntoyinbo**

MSc Geo-Information Science  
GIScientist | Climate Action Researcher

LinkedIn(http://linkedin.com/in/olaoluwa-philip-oguntoyinbo5)
---

*This repository documents the research methodology, geospatial analysis and findings of the Owo urban expansion and land surface temperature study.*
