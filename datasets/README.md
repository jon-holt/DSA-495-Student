# DSA 495 data pack

These are the data files the DSA 495 labs use, prepared for North Carolina. Every lab reads
from this folder, so a lab still works if a website that published the original data changes
or goes offline. Each file is pinned to one version for the Spring 2027 semester.

| File | Used in | Source | Version | Accessed | License | What was changed |
|---|---|---|---|---|---|---|
| `nc_places.gpkg` | Week 1 on | U.S. Census Bureau: [ACS table-based summary file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/) (tables B01003, B19013, B01001, B17001, B03002) and [2024 cartographic boundary files](https://www2.census.gov/geo/tiger/GENZ2024/shp/), 1:500,000 | ACS 2020–2024 5-year estimates; 2020 census tracts | 2026-12-31 | Public domain (U.S. government work) | Kept NC only; joined ACS columns to tract and county shapes; computed percentages; projected to EPSG:32119 |

## `nc_places.gpkg`

A GeoPackage with two layers, both in **EPSG:32119** (NAD83 / North Carolina, meters).

- `tracts`: 2,660 rows, one for each North Carolina census tract with land. The Census
  Bureau lists 2,672 NC tracts; the other 12 cover only water, have no residents, and are not
  in the cartographic boundary file.
- `counties`: 100 rows, one for each North Carolina county.

| Column | Meaning | ACS table |
|---|---|---|
| `GEOID` | Census ID, stored as text: 11 digits for a tract (state 2 + county 3 + tract 6), 5 for a county | — |
| `tract_name` | Tract number as the Census Bureau writes it (tracts layer only) | — |
| `county_fips`, `county_name` | County of the tract (tracts layer only; the counties layer has `county_name`) | — |
| `land_km2` | Land area, square kilometers | — |
| `total_pop` | Total population | B01003 |
| `med_hh_income` | Median household income, dollars. Missing where the ACS publishes no estimate. **250001 means "$250,000 or more"** | B19013 |
| `med_hh_income_moe` | Margin of error of the median income (90% level). Missing where not published | B19013 |
| `pct_age65plus` | Percent of residents age 65 or older | B01001 |
| `pct_poverty` | Percent of residents (for whom poverty status is determined) below the poverty line | B17001 |
| `pct_nh_white`, `pct_nh_black`, `pct_hispanic` | Percent non-Hispanic white, non-Hispanic Black, Hispanic or Latino (any race) | B03002 |

ACS codes for "not available" (-666666666 and similar) are stored as missing values.
Percentages are rounded to one decimal place and are missing for tracts with no residents.
