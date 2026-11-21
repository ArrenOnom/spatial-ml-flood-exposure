# Decadal Flood Hazard Mapping and Generation Mechanisms: A Spatially Block-Validated Machine Learning Approach across North-Central Nigeria

## Overview
This repository hosts the research project **"Evaluating Pluvial and Fluvial Flood Dynamics in Data-Scarce Tropical Catchments: An Integrated Explainable AI (XAI) and Spaceborne SAR-Hydrodynamic Modeling Framework across North Central Nigeria"** by Joseph James Umar and Nelson Oyenbuchi Nwobi.

The project integrates:
- Sentinel-1 Synthetic Aperture Radar (SAR) imagery
- Geospatial predictors (hydro-geomorphic, atmospheric, land surface)
- Machine learning algorithms (Random Forest, XGBoost, LightGBM)
- Explainable AI (TreeSHAP)
- Population exposure mapping using WorldPop data

The workflow provides a reproducible framework for flood susceptibility modeling, mechanism disentanglement, and risk assessment in tropical, data-scarce environments.

---

## Repository Contents
- **/GEE Script** → This Google Earth Engine script extracts empirical Sentinel-1 SAR flood inundation masks along with eight environmental predictors, exporting a cleaned tabular CSV dataset for downstream spatial ML modelling and exposure assessment.  
- **Spatial_ML_Flood_Modeling_and_Exposure.ipynb** → End-to-end Python pipeline for spatial machine learning model training, hyperparameter evaluation, and 5-class population exposure assessment.  

---

## How to Use
1. Clone or download this repository:
   ```bash
   git clone https://github.com/ArrenOnom/spatial-ml-flood-exposure
2. Or open the **Spatial_ML_Flood_Modeling_and_Exposure.ipynb** in colab and follow the instructions
