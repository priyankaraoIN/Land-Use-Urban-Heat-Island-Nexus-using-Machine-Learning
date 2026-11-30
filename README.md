# Land-Use and Urban Heat Island (UHI) Nexus Using Machine Learning


[![Journal](https://img.shields.io/badge/Heliyon-Vol.%209%2C%20Issue%208%20(2023)-blue)](https://doi.org/10.1016/j.heliyon.2023.e18423)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.heliyon.2023.e18423-informational)](https://doi.org/10.1016/j.heliyon.2023.e18423)
[![License](https://img.shields.io/badge/License-Apache--2.0-green.svg)](LICENSE)

Code and workflows supporting the spatio-temporal analysis of **Land Surface Temperature (LST)**, **land use/land cover (LULC)**, and **spectral/land-use indices** to examine intra-urban heat island dynamics using machine learning.

<img width="2763" height="1862" alt="image" src="https://github.com/user-attachments/assets/e5621868-73cd-4835-bceb-0ef7393f608d" />
---

## Paper Reference

> **Title:** Exploring the Land-Use Urban Heat Island Nexus [Add full subtitle from paper]  
> **Journal:** *Heliyon* (2023)  
> **Full Text:** https://www.cell.com/heliyon/fulltext/S2405-8440(23)05631-1  


If you use this code or workflow in your research, please cite the paper above.

---

## Overview

Urbanization alters surface energy balances and intensifies the **Urban Heat Island (UHI)** effect. This repository provides reproducible scripts/notebooks for:

- Processing satellite imagery and deriving **Land Surface Temperature (LST)** and **land-use / spectral indices** (e.g., NDVI, NDBI, NDWI, and other indices used in the study).
- Analyzing **spatio-temporal patterns** across study periods and intra-urban zones.
- Training, evaluating, and interpreting **machine learning models** to capture non-linear relationships between land use/indices and LST.

---

## Data Sources & Study Area

- **Study Area:** Municipality of **Imola**, Emilia-Romagna region, northern Italy (a small, complex urban center surrounded by agricultural land, permanent crops/arable land, semi-natural areas, and forests); summer months (**June, July, August**) over **1991–2021** (31 years).
- **Remote Sensing / Spatial Data:**
  - **Landsat 5 (TM)** (1991–2011) and **Landsat 8 (OLI/TIRS)** (2013–2021) cloud-free imagery at **30 m** spatial resolution (processed via Google Earth Engine and QGIS 3.16.0).
  - **Regional Temporal LULC Maps** from the regional geoportal (covering years including `1994`, `2003`, `2008`, `2011`, `2014`, and `2017`).
- **Target Variable:** Land Surface Temperature (**LST**) and associated thermal indicators (**UTFVI**).
- **Predictor Variables:**
  - **Spectral Land-Use Indices:** **NDVI** (Normalized Difference Vegetation Index — vegetation), **NDWI** (Normalized Difference Water Index — water/surface moisture), **NDBI** (Normalized Difference Built-up Index — built-up areas), and **NDBaI** (Normalized Difference Bareness Index — bare land/soil).
  - **Land Use / Land Cover (LULC) Context:** Built-up areas, agricultural/arable land, permanent crops, vegetation/forests, bare/open land, and water bodies.

---
