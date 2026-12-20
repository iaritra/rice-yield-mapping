# rice-yield-mapping
# Rice Yield Mapping and Analysis Using Satellite Data (West Bengal)

Estimates district-level aman (winter) rice yield in West Bengal from satellite data,
using Google Earth Engine and Python in Google Colab.

## Data
- Sentinel-1 radar, Sentinel-2 optical imagery and CHIRPS rainfall (Google Earth Engine)
- District-wise rice area and production for 2019-2022 (cleaned in wb_rice_yields_clean.csv;
  source: https://data.desagri.gov.in/website/apy-query-report-web )

## Method
1. Rice mask from radar backscatter (early flooding, then canopy growth).
2. NDVI, EVI, LSWI, VV, VH and rainfall features for four growth windows.
3. Random Forest regression, validated leave-one-year-out.

## Results (18 districts, 2019-2022)
| Model | R2 | RMSE (t/ha) | MAE (t/ha) |
| --- | --- | --- | --- |
| Linear (peak NDVI) | 0.008 | 0.373 | 0.304 |
| Random Forest | 0.335 | 0.305 | 0.229 |
| District average | 0.356 | 0.3 | 0.225 |

## Limitations
Only 72 district-year records. District yields are used to train, so the map shows
relative differences and is not measured field yield.

## How to run
Open the notebook in Google Colab, set PROJECT to your Earth Engine project ID,
and run the cells in order. You need a registered Earth Engine account.
