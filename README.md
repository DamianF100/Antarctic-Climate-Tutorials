# Antarctic climate data tutorials: sea ice, SMB, SAM and ENSO

Six Jupyter notebooks for people new to Antarctic climate data. They start
with opening a single netCDF file and end with the statistical methods of a
research paper. Along the way you compute climate indices, sea ice area and
the surface mass balance (SMB) of the ice sheet yourself.

The series builds on the PolarRES study by Forck et al., *Common drivers for
Antarctic sea ice decline and surface mass balance increases reveal two
possible futures* (submitted to Weather and Climate Dynamics). Data and code:
[doi:10.5281/zenodo.24834805](https://doi.org/10.5281/zenodo.24834805),
[SMB-SIC-AnalysisCode](https://github.com/DamianF100/SMB-SIC-AnalysisCode).

## Structure

| | Notebook | Idea |
|---|---|---|---|
| **Basics** | 00 Working with climate data | netCDF, metadata, units, projections, area-weighted means  |
| **Quantities** | 01 SAM and ENSO | compute both indices from ERA5, compare with Marshall and NOAA |
| | 02 Sea ice | extent, area, trends and sectors from 47 years of satellite data |
| | 03 Surface mass balance | *P − E* from HCLIM, masks, mass budget with GRACE and discharge |
| **Methods** | 04 Trends and significance | anomalies, trends, Mann–Kendall, autocorrelation |
| | 05 Drivers and lead–lag | block bootstrap, lead–lag, does sea ice drive snowfall? |

* **00** teaches the general skills needed for any climate data set.
* **01–03** each introduce one quantity of the paper, compare it with
  published values and save the results for later.
* **04–05** use these results to show the statistical methods of the paper,
  leading to its central question: *does less sea ice cause more snowfall, or
  are both driven by the same atmospheric circulation?* Notebook 05 ends with
  an outlook on the paper.

Run the notebooks **in order**: 04 and 05 need the files written by 01–03.

**Extras** at the end of most notebooks are optional and go deeper: a second
model (RACMO) in 00 and 03, the PolarRES projections in 02 and 03, false
discovery rate and change points in 04, and the King et al. (2023) GRACE
regression in 05. Every notebook also has exercises with hidden solutions.

## Getting started

1. **Install the packages** :
 `pip install -r requirements.txt`.

2. **Create a free [Climate Data Store](https://cds.climate.copernicus.eu)
   account** for notebooks 01 and 02, and copy your API key. Notebook 01
   explains where to put it. **Do not commit a notebook that contains your
   key.**

3. **Start with** `00_climate_data_basics.ipynb` in `jupyter lab`.

The notebooks download everything they need into `data/` (ignored by git) and
skip files that already exist. Notebook 03 downloads about 1 GB; its RACMO
extra streams a 6.9 GB archive and keeps one file.

## Data sources

* PolarRES HCLIM and RACMO runs: [DMI CORDEX server](https://cordex.dmi.dk/thredds/fileServer/esg_cordex/PolarRes/ANT-12/)
* ERA5 and OSI SAF sea ice concentration: [Copernicus Climate Data Store](https://cds.climate.copernicus.eu)
* SAM index: [British Antarctic Survey (Marshall)](https://legacy.bas.ac.uk/met/gjma/newsam.1957.2007.txt); Niño 3.4: [NOAA PSL](https://psl.noaa.gov/data/correlation/nina34.anom.data)
* GRACE/GRACE-FO mass change: [Zenodo 20628977](https://doi.org/10.5281/zenodo.20628977); ice discharge: [Zenodo 15826972](https://doi.org/10.5281/zenodo.15826972)
* RACMO2.4 sublimation: [Zenodo 16902106](https://doi.org/10.5281/zenodo.16902106)
* Masks and projections of the paper: [Zenodo 24834805](https://doi.org/10.5281/zenodo.24834805)

