# Project Overview

This project automates the creation of a habitat suitability model for black bears in Connecticut using ArcGIS Pro and ArcPy

The workflow applies Multi-Criteria Decision Analysis (MCDA) to combine ecological variables that influence black bear habitat use:

  - Distance from roads
  - Distance from water
  - Land cover

The final output is a raster-based habitat suitability map that identifies areas ranging from low to high suitability for black bears across Connecticut.

# Objectives

The primary goal of this project was to automate a manual GIS workflow using ArcPy while maintaining the same analytical results produced in ArcGIS Pro.

The project demonstrates:

   - GIS workflow automation
   - Raster processing and analysis
   - Spatial Analyst tools
   - Habitat suitability modeling
   - Multi-Criteria Decision Analysis (MCDA)
   - Python scripting in ArcGIS Pro

# Data Sources

Connecticut State Boundaries: Study Area Extent (Census.gov)
Primary Roads: Road Distance Analysis (Census.gov - 2026 TIGER/Line Shapefiles:Roads)
Surface Water Layers: Water Distance Analysis (USGS Hydrography)
Land Cover Raster: Habitat Suitability Classification (MRLC - Multi Resolution Land Characteristics Consortium)

# Software

  - ArcGIS Pro
  - ArcPy
  - Spatial Analyst Extension
  - Python

# Workflow

1. Create Water Mosaic
   - Multiple water rasters are merged into a single raster layer
2. Generate Distance Rasters
   - Distance Accumulation is used to calculate:
       - Distance from roads
       - Distance from water
3. Reclassify Distance Rasters
   -  Distance values are converted into suitability scores.
         - Road Distance: Areas farther from roads receive higher suitability values.
         - Water Distance: Areas closer to water receive higher suitability values.
4. Reclassify Land Cover
   - Land cover classes are assigned habitat suitability scores based on ecological suitability for black bears.
5. Extract by Mask
   - The reclassified land cover raster is clipped to the Connecticut study area boundary.
6. Weighted Overlay
   - The final suitability map is generated using the following weights: Land Cover (50%), Roads (30%), and Water (20%)

# Outputs

The workflow produces the following raster datasets:
  - Connecticut_WaterMosaic_BlackBear
  - RoadDistance_CT_BlackBear
  - WaterDistance_CT_BlackBear
  - RoadReclass_CT_BlackBear
  - WaterReclass_CT_BlackBear
  - LandCoverReclass_CT_BlackBear
  - LandCoverReclass_CT_BlackBear_ExtractByMask
  - HabitatSuitability_CT_BlackBear

# Resulting Map


# Skills Demonstrated

  - ArcPy scripting
  - Raster analysis
  - Distance Accumulation
  - Reclassification
  - Raster Algebra
  - Weighted overlay analysis
  - GIS workflow automation
  - Habitat suitability modeling


