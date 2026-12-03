# Climatic suitability for maize gray leaf spot in the Centre Region of Cameroon

GIS project in QGIS that ranks the ten departments of the Centre Region of Cameroon by **relative climatic suitability for maize gray leaf spot** (GLS, caused in Africa by *Cercospora zeina*), using free climate data and published environmental conditions.

**Full report:** [QGIS_Maize_GLS_Portfolio_Project.pdf](QGIS_Maize_GLS_Portfolio_Project .pdf)

> This is a map of climatic suitability, not of observed disease. It has not been validated against field observations.

## Key results

- All ten departments have a mean annual temperature (23.3 to 24.9 °C) inside the 22-30 °C range reported as favourable for the pathogen, so the whole region is climatically suitable. Differences between departments are modest.
- Nyong et Kéllé and Mbam et Inoubou rank highest and Mfoundi lowest under all weighting variants tested. The ranks of the middle departments depend on the weights.

| Department | Rainfall 2023 (mm) | Temp. (°C) | Elevation (m) | Index (0-1) | Class |
|---|---|---|---|---|---|
| Nyong et Kéllé | 1,914 | 24.9 | 393 | 1.00 | High |
| Mbam et Inoubou | 1,799 | 24.5 | 598 | 0.70 | High |
| Mbam et Kim | 1,773 | 23.9 | 721 | 0.47 | Medium |
| Nyong et Mfoumou | 1,777 | 23.7 | 695 | 0.42 | Medium |
| Lekié | 1,643 | 24.3 | 564 | 0.41 | Medium |
| Nyong et So'o | 1,778 | 23.5 | 688 | 0.36 | Medium |
| Mefou et Afamba | 1,718 | 23.8 | 669 | 0.35 | Medium |
| Mefou et Akono | 1,744 | 23.3 | 710 | 0.25 | Low |
| Haute Sanaga | 1,578 | 23.9 | 646 | 0.20 | Low |
| Mfoundi | 1,603 | 23.6 | 735 | 0.13 | Low |

## Maps

![Rainfall 2023](rainfall_2023_centre.png)

![Relative climatic suitability](Risk_map.png)

## Data (download from the original sources)

The raw datasets are not redistributed in this repository. GADM data may not be redistributed without permission.

| Layer | Dataset | Link |
|---|---|---|
| Boundaries | GADM 4.1, level 2 (departments) | https://gadm.org |
| Rainfall | CHIRPS v3.0, monthly, 2023 | https://data.chc.ucsb.edu/products/CHIRPS/v3.0/ |
| Temperature | WorldClim 2.1, average temperature (tavg), 2.5 arc-minutes, 1970-2000 | https://worldclim.org/data/worldclim21.html |
| Elevation | WorldClim 2.1, elevation (elev), 2.5 arc-minutes | https://worldclim.org/data/worldclim21.html |

## Method

1. Select the 10 departments of the Centre Region from the GADM level-2 layer (`NAME_1 = Centre`).
2. Rainfall: sum the 12 CHIRPS monthly rasters of 2023 (cell statistics, sum) and clip to the region; exclude no-data cells (-9999).
3. Temperature: average the 12 WorldClim monthly rasters (cell statistics, mean) and clip to the region.
4. Elevation: clip the WorldClim elevation raster to the region.
5. Zonal statistics (mean, minimum, maximum) of each raster by department.
6. Compute the index in Excel, join it to the department layer and map it in QGIS.

**Index:** each variable is rescaled from 0 to 1 across the ten departments, then `index = 0.5 x temperature score + 0.5 x rainfall score`. Classes: Low (< 1/3), Medium (1/3 to 2/3), High (>= 2/3). The classes rank departments within the region; they are not absolute risk levels. Elevation is not scored and is used only in the sensitivity test.

## Files

- `QGIS_Maize_GLS_Portfolio_Project.pdf` - full report
- `rainfall_2023_centre.png` - rainfall map (300 dpi)
- `Risk_map.png` - suitability map (300 dpi)
- `GLS_risk_index_Centre.xlsx` - index calculation, sources and sensitivity test
- `rain_by_department_2023.xlsx` - rainfall statistics by department

## Limitations

- Published thresholds concern temperature, humidity and leaf wetness during the growing season. This project uses annual means and annual rainfall as proxies and has no humidity or leaf-wetness data.
- Rainfall covers one year (2023); temperature is a 1970-2000 average.
- Departmental averages include non-agricultural land; no land-cover mask was applied.
- Equal weights are an assumption.
- No field validation.

## Main references

- Nsibo DL, Barnes I, Berger DK (2024). Recent advances in the population biology and management of maize foliar fungal pathogens *Exserohilum turcicum*, *Cercospora zeina* and *Bipolaris maydis* in Africa. *Frontiers in Plant Science* 15: 1404483. https://doi.org/10.3389/fpls.2024.1404483
- Paul PA, Munkvold GP (2005). Influence of temperature and relative humidity on sporulation of *Cercospora zeae-maydis* and expansion of gray leaf spot lesions on maize leaves. *Plant Disease* 89(6): 624-630. https://doi.org/10.1094/PD-89-0624
- Ward JMJ, Stromberg EL, Nowell DC, Nutter FW Jr (1999). Gray leaf spot: a disease of global importance in maize production. *Plant Disease* 83(10): 884-895. https://doi.org/10.1094/PDIS.1999.83.10.884
- Fick SE, Hijmans RJ (2017). WorldClim 2: new 1-km spatial resolution climate surfaces for global land areas. *International Journal of Climatology* 37(12): 4302-4315. https://doi.org/10.1002/joc.5086
- Funk C et al. (2015). The climate hazards infrared precipitation with stations - a new environmental record for monitoring extremes. *Scientific Data* 2: 150066. https://doi.org/10.1038/sdata.2015.66

## Author

Ezéchiel Marrion Andela Amougou, Institut Supérieur d'Agronomie (ISA), Université de Dschang, Cameroon.
