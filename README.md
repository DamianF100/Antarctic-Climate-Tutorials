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
|---|---|---|
<<<<<<< HEAD
| **Basics** | 00 Working with climate data | netCDF, metadata, units, projections, area-weighted means |
=======
| **Basics** | 00 Working with climate data | netCDF, metadata, units, projections, area-weighted means  |
>>>>>>> efd4ac91216c568b6c53aedfdf237e7d9e2f8992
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

You need Python 3.10 or newer and **Jupyter** (JupyterLab or Jupyter
Notebook) to run the notebooks; both are installed in step 2.

1. **Clone the repository** (or download it as a ZIP from the green *Code*
   button on GitHub):

   ```bash
   git clone https://github.com/DamianF100/Antarctic-Climate-Tutorials.git
   cd Antarctic-Climate-Tutorials
   ```

2. **Install the packages**, including Jupyter, preferably in a fresh virtual
   or conda environment:

   ```bash
   pip install -r requirements.txt
   ```

3. **Create a free [Climate Data Store](https://cds.climate.copernicus.eu)
   account** for notebooks 01 and 02, and copy your API key. Notebook 01
   explains where to put it.

4. **Start Jupyter** in the repository folder and open
   `notebooks/00_climate_data_basics.ipynb`:

   ```bash
   jupyter lab
   ```

The notebooks download everything they need into `data/` (ignored by git) and
skip files that already exist. Notebook 03 downloads about 1 GB; its RACMO
extra streams a 6.9 GB archive and keeps one file.

### Running in Google Colab

No installation needed, but Colab forgets all files when the session ends, and
notebooks 04 and 05 need the files written by 01–03. Keep the repository on
your Google Drive and run this cell at the top of each notebook:

```python
from google.colab import drive
drive.mount("/content/drive")
%cd /content/drive/MyDrive
!git clone -q https://github.com/DamianF100/Antarctic-Climate-Tutorials.git || true
%cd Antarctic-Climate-Tutorials/notebooks
!pip install -q -r ../requirements.txt
```

The downloads then count against your Drive storage (notebook 03 alone about
1 GB).

## Data sources

* PolarRES HCLIM and RACMO runs: [DMI CORDEX server](https://cordex.dmi.dk/thredds/fileServer/esg_cordex/PolarRes/ANT-12/)
* ERA5 and OSI SAF sea ice concentration: [Copernicus Climate Data Store](https://cds.climate.copernicus.eu)
* SAM index: [British Antarctic Survey (Marshall)](https://legacy.bas.ac.uk/met/gjma/newsam.1957.2007.txt); Niño 3.4: [NOAA PSL](https://psl.noaa.gov/data/correlation/nina34.anom.data)
* GRACE/GRACE-FO mass change: [Zenodo 20628977](https://doi.org/10.5281/zenodo.20628977); ice discharge: [Zenodo 15826972](https://doi.org/10.5281/zenodo.15826972)
* RACMO2.4 sublimation: [Zenodo 16902106](https://doi.org/10.5281/zenodo.16902106)
* Masks and projections of the paper: [Zenodo 24834805](https://doi.org/10.5281/zenodo.24834805)

## Acknowledgements

Written at the suggestion of Ruth Mottram (DMI). The simulations are part of
the EU Horizon 2020 project PolarRES. Satellite data from EUMETSAT OSI SAF,
the ESA Climate Change Initiative and the Copernicus Climate Change Service.

## Author

Damian Forck, Norwegian University of Science and Technology (NTNU)
[ORCID 0009-0003-1702-9539](https://orcid.org/0009-0003-1702-9539) ·
Questions, errors or ideas: damian.t.forck@ntnu.no


