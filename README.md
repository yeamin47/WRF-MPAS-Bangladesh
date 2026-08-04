# WRF-ARW vs MPAS-A Physics Sensitivity — Extreme Precipitation & Heatwave Analysis over Bangladesh

![Python](https://img.shields.io/badge/python-3.11-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-active-brightgreen)

## Overview

This repository curates the analysis pipeline from my graduate research at **IWFM, BUET**
(Institute of Water and Flood Management, Bangladesh University of Engineering and Technology),
comparing **WRF-ARW** and **MPAS-A** (limited-area configuration) across multiple physics-scheme
members for simulating extreme precipitation and thunderstorm events over Bangladesh. A joint
heatwave case study (Relative Humidity, Skin Temperature, 10 m Wind vs. ERA5/MODIS) was
carried out together with labmate **Fahim** and is credited accordingly below.

The notebooks here are a curated, cleaned subset of a much larger experiment tree — selected to
show the full pipeline end to end: raw model output → CF-compliant extraction → regridding →
MET verification → skill scoring → bias-corrected observations → case-study visualization.

## Repository Structure

```
wrf-mpas-bangladesh/
├── notebooks/
│   ├── 01_data_extraction/       # WRF/MPAS-A raw output -> CF-1.8 NetCDF (pressure-level vars, wind, vorticity)
│   ├── 02_bias_correction/       # CHIRPS scaling bias correction, BMD station -> Thiessen-gridded NetCDF
│   ├── 03_verification_met/      # MET grid_stat pipelines (precip, wind) for skill verification
│   ├── 04_skill_scores/          # CSI/NRMSE, spatial bias maps, multi-station performance panels
│   ├── 05_case_studies/          # Event visualizations + joint heatwave case study (RH/LST/Wind vs obs)
│   └── 06_utilities/             # Reusable tools: CF-compliance converter, ECMWF wind splitter, MET-stat-to-Excel
├── src/                          # (planned) shared helper functions factored out of the notebooks
├── config/                       # MET config templates, namelist examples
├── data/sample/                  # Small sample files only — see Data section below
├── environment.yml
├── .gitignore
├── LICENSE
└── README.md
```

## Notebooks

| # | Notebook | Description |
|---|---|---|
| 1 | `01_data_extraction/mpas_pressure_level_extraction.ipynb` | MPAS-A T/theta/PV/PBLH, 3-hourly, interpolated to 8 pressure levels (300–1000 hPa), regridded from the native unstructured mesh via cKDTree, written as CF-1.8 NetCDF. |
| 2 | `01_data_extraction/wrf_850hpa_wind_extraction.ipynb` | WRF-ARW 850 hPa wind extraction across physics-scheme members, area-averaged with styled Excel export. |
| 3 | `01_data_extraction/relative_vorticity_stats.ipynb` | Relative vorticity statistics from WRF output. |
| 4 | `02_bias_correction/chirps_bias_correction.ipynb` | Per-file multiplicative scaling bias correction of CHIRPS precipitation against station observations. |
| 5 | `02_bias_correction/bmd_station_to_netcdf.ipynb` | Bangladesh Meteorological Department (BMD) station data → Thiessen-polygon gridded NetCDF. |
| 6 | `03_verification_met/wrf_precip_grid_stat.ipynb` | WRF 24 h accumulated precipitation prepared and run through MET `grid_stat` for CF-1.8-compliant verification. |
| 7 | `03_verification_met/wrf_wind_gridstat_validation.ipynb` | MET `grid_stat` validation pipeline for 10 m wind. |
| 8 | `04_skill_scores/csi_nrmse_72h.ipynb` | Critical Success Index (CSI) and normalized RMSE for 72 h precipitation accumulation across scheme members. |
| 9 | `04_skill_scores/spatial_bias_analysis.ipynb` | Spatial bias maps with summary statistics table. |
| 10 | `04_skill_scores/station_performance_panel.ipynb` | Multi-metric station performance panel (precipitation distribution + KGE spatial skill) across Observation/WRF/MPAS. |
| 11 | `05_case_studies/extreme_precip_visualization.ipynb` | Multi-scheme 24 h precipitation visualization for the extreme-precipitation case event. |
| 12 | `05_case_studies/wrf_domain_map.ipynb` | WRF domain configuration map. |
| 13 | `05_case_studies/heatwave_rh_era5_vs_model.ipynb` | **Joint w/ Fahim.** Relative humidity: ERA5 vs. model comparison for the heatwave case study. |
| 14 | `05_case_studies/heatwave_lst_modis_vs_model.ipynb` | **Joint w/ Fahim.** Land skin temperature: MODIS LST vs. model TSK, with bias/RMSE/MAE and time series. |
| 15 | `05_case_studies/heatwave_wind_era5_vs_model.ipynb` | **Joint w/ Fahim.** 10 m wind: ERA5 vs. model comparison. |
| 16 | `06_utilities/cf_compliance_converter.ipynb` | Generic WRF/CHIRPS → CF-1.8 NetCDF converter (dimension renaming, standard_name/units metadata). |
| 17 | `06_utilities/ecmwf_wind_splitter.ipynb` | Reusable tool: splits ECMWF/ERA5 wind NetCDF by pressure level × component × time chunk into CF-1.8 files. |
| 18 | `06_utilities/met_stat_to_excel.ipynb` | Parses MET `grid_stat` `.stat` output (WRF and MPAS) into formatted multi-sheet Excel workbooks. |

## Methodology Notes

- **CF-1.8 compliance**: all extraction notebooks standardize dimension names, `standard_name`,
  `long_name`, and `units` so outputs are directly usable by MET and other CF-aware tools.
- **Temperature from potential temperature**: recovered via the Poisson relation
  `T = theta * (p / p0)^kappa`, kappa = R_d/c_p = 0.2854, consistent with WRF's internal `tk` diagnostic.
- **MPAS unstructured-mesh regridding**: per-cell vertical interpolation followed by
  nearest-neighbor regridding to a regular lat/lon grid via `scipy.spatial.cKDTree`,
  with a maximum-neighbor-distance guard against domain-edge artifacts.
- **Verification**: MET `grid_stat`/`point_stat` for spatial skill, plus CSI, RMSE, NRMSE,
  NSE, and KGE at the station level.
- **Bias correction**: per-file multiplicative scaling for CHIRPS; Thiessen-polygon
  interpolation for sparse BMD station networks.

## Data

Raw model output (WRF/MPAS-A NetCDF), CHIRPS/IMERG/ERA5, and BMD station files are **not**
included in this repository (multi-GB, not redistributable). Each notebook's `CONFIG` cell
reads its data root from an environment variable with a relative fallback, e.g.:

```python
BASE_DIR_MPAS = Path(os.environ.get("MPAS_DATA_ROOT", "./data/Yeamin_MPAS_Data"))
```

Set the relevant environment variable(s) to point at your own local data before running a
notebook. `data/sample/` is reserved for small illustrative files only.

## Setup

```bash
conda env create -f environment.yml
conda activate wrf-mpas-bangladesh
jupyter lab
```

## Acknowledgments

Research conducted at IWFM, BUET. The heatwave case study notebooks
(`05_case_studies/heatwave_*`) were joint work with my labmate **Fahim**; the remaining
notebooks are my own contributions to the WRF vs. MPAS-A extreme-precipitation study.

## License

MIT — see [LICENSE](LICENSE).
