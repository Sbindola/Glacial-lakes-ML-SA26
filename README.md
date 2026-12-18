# Glacial lake segmentation in the Himalaya: NDWI threshold, Random Forest and U-Net

Code and input data to reproduce the project *Glacial lake segmentation in the Himalaya using machine learning*
(Machine Learning for Earth and Environmental Sciences, UNIL, autumn 2026), by Matteo Bertolazzi.

Three models are compared on the same 10 features (6 Sentinel-2 bands, NDWI, MNDWI, elevation, slope) and on the
same spatially separated training / validation / test regions (split by longitude at 86° E and 89.5° E):
an NDWI threshold baseline, Random Forest and a U-Net with spatial context.

## Contents

```
GLID_glacial_lakes_ML/
├── README.md
├── notebooks/
│   ├── 01_data_preparation.ipynb    cells, labels, quality check, NDWI threshold baseline
│   ├── 02_random_forest.ipynb       Random Forest
│   └── 03_unet.ipynb                U-Net and comparison of the three models
├── ML_project/                      -> copy to MyDrive/ML_project
│   ├── GLID_annotation/             GLID lake polygons (Ma, Li & Jiang 2025)
│   └── Wang2020/                    Wang et al. (2020) inventory, 2018 lakes
└── GLID_S2_2018_L1C/                -> 97 Sentinel-2 cells (shared separately in OneDrive, about 17 GB)
```

**Sentinel-2 cells (about 17 GB, not on GitHub):** [OneDrive folder GLID_S2_2018_L1C](https://unils-my.sharepoint.com/:f:/r/personal/matteo_bertolazzi_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fmatteo%5Fbertolazzi%5Funil%5Fch%2FDocuments%2FGLID%5FS2%5F2018%5FL1C&share=cgoBGyFsrgGkT7LwnwIGdCcZEgUDcU6LWCXvvDHd1iNGMBsrjQ).
Download the folder and copy it to `MyDrive/GLID_S2_2018_L1C/`.

## How to reproduce

1. **Copy the two data folders to the root of your Google Drive**, keeping their names:
   `MyDrive/ML_project/` and `MyDrive/GLID_S2_2018_L1C/`.
   The notebooks find all files from these two paths; no path has to be changed.
2. **Open the notebooks in Google Colab** and run them **in order**.
   Each notebook mounts Google Drive and installs its packages in its first cells.

| Notebook | Runtime | Approximate time | Main outputs (in `MyDrive/ML_project/dataset/`) |
|---|---|---|---|
| 01 | CPU | 1 h | `summary.csv`, `labels/`, `results_ndwi.csv`, map of the split |
| 02 | CPU | 2 h | `rf_model.joblib`, `pred_rf/`, `results_rf.csv`, `results_rf_by_size.csv` |
| 03 | **T4 GPU** (Runtime → Change runtime type) | 2–3 h | `unet_models/`, `pred_unet/`, `results_unet.csv`, `results_comparison.csv`, figures |

Every notebook saves its intermediate results on Drive and reads them again if they exist, so a notebook can be
restarted after a Colab disconnection without starting from zero. Random seeds are fixed (`SEED = 42`); small
differences in the U-Net results are possible because GPU computations are not fully deterministic.

**Sentinel-2 composite.** Notebook 01 uses the cells already exported (`RUN_EXPORT = False`). To rebuild them from
scratch, set `RUN_EXPORT = True` and `EE_PROJECT` to your own Google Earth Engine Cloud project; sections 3 and 4 then
export the composites (Sentinel-2 L1C, autumn 2018, cloud probability < 40%, plus Copernicus GLO-30 DEM) to Google
Drive, which takes a few hours.

## Data sources

- **GLID** (labels): Ma, Li & Jiang (2025), Glacial Lake Inventory Dataset, Zenodo, record 14838695,
  https://zenodo.org/records/14838695. File used: `GLID_annotation.shp`.
- **Wang et al. (2020)** (lakes missing from GLID, used as *ignore*): Wang X. et al., Glacial lake inventory of
  High Mountain Asia (1990–2018) derived from Landsat images, Earth System Science Data 12, 2169–2182;
  data: https://doi.org/10.12072/casnw.064.2019.db. File used: `High_Asia_glacial_lake_2018.shp`.
- **Sentinel-2** Level-1C (`COPERNICUS/S2_HARMONIZED`) and cloud probability (`COPERNICUS/S2_CLOUD_PROBABILITY`),
  Copernicus / ESA, via Google Earth Engine.
- **Copernicus DEM GLO-30** (`COPERNICUS/DEM/GLO30`), via Google Earth Engine.

Please cite the original datasets when reusing them.
