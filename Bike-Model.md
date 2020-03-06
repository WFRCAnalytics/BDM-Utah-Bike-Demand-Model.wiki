## Overview
...

## AMBAG incremental logit model terms 
  - walk distance 
  - bike generalized cost route utility
  - walk, bike intrazonal movement term
  - motorized route utility
  - alternative specific constants by trip purpose and income

## Model flow chart
  - ArcGIS export [multimodal network](Multimodal-Network) to CSV files with headers
    - nodes, links, link shapes, transit stops
  - ArcGIS export microzone system to CSV files with headers
    - zones, zone shapes
  - Python script reads CSV files into pandas DataFrames and store in one HDF5 data store binary file for quick and efficient I/O
  - Cube export WFRC travel model zonal data to CSV files with headers
    - zones, zone shapes, land use data
  - Cube export WFRC mode choice matrices and network LOS skims to OMX files
    - trips by mode by time period
    - auto travel time matrix by time period
  - Python script adds z coordinate to every x,y coordinate in the HDF5 data store
  - Python script disaggregates WFRC model zone data to microzones
    - trips by mode by time period
    - auto travel time matrix by time period
  - 
