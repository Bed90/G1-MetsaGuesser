# G1-MetsaGuesser
This project focuses on detecting Estonian Saaremaa forest tree species with machine learning

**Authors:** Kaarel Koido, Danila Kobozev

## Motivation
Forest inventories record the dominant tree species for each stand, but collecting that information in the field is slow and expensive. Satellite imagery and LiDAR scans cover big areas of land, so if species can be predicted from those sources, inventories can be checked or updated without visiting every stand.

## Data
Final data is composed from three sources:
- `data/saaremaa_geodata.csv`: forestry inventory fields from the Estonian Forest Register.
- `data/sentinel.csv`: mean Sentinel-2 band reflectance and NDVI for summer and winter.
- `data/lidar.csv`: stand height statistics.

The raw data is processed in the following notebooks:
- `get_forrestry_data.ipynb`: builds a WFS request to the Estonian Forest Register and saves the inventory data.
- `get_sentinel_data.ipynb`: uses the Sentinel Hub Statistical API to compute band statistics server-side. This requires an account and API credentials.
- `get_lidar_data.ipynb`: computes height and intensity statistics from the LiDAR point clouds.

The final processing is done in `model.ipynb`, which contains code for training and tuning a ML model. 