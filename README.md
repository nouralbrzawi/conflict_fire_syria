# Conflict and Vegetation Fire Distribution in Syria

*Capstone project for the YSE Environmental Data Science Certificate.*
*Author: nour albrzawi · Last updated: Dec/2026*

## Project description

Fires in Syria are linked to complex factors, including armed conflicts affecting agricultural lands, burning, and worsening droughts aggravated by a warming climate. This project uses daily satellite fire detections and geocoded conflict data to examine whether vegetation fire distribution overlaps with conflict events in Syria's governorates.  


## Research question

**How are vegetation fires and conflict events distributed across Syria?**

## Data

| File | Description | Source |
|------|-------------|--------|
| `raw_data/firms_2025_Syria.csv` | daily satellite fire detections by type in Syria in 2025 | NASA FIRMS VIIRS 375 m active fire detections (NOAA-20) https://firms.modaps.eosdis.nasa.gov/country/ — downloaded December 2026 |
| `raw_data/acled_middleeast_aggregated.xlxs` | daily geocoded  conflict events aggregated by the Middle East, including data for Syria between 2017-2026 sorted by type | https://acleddata.com/conflict-data/download-data-files/aggregated-data — downloaded November 2026 |
| `clean_data/conflict_fires_by_date.csv` | Cleaned, combined data: one row per conflict & fire events per day | Made by `scripts/1_data_clean.ipynb` |

## Repository structure

```
conflict_fire_syria/
├── README.md                    ← you are here
├── raw_data/                    ← original data, never edited
│   ├── firms_2025_Syria.csv
│   └── acled_middleast_aggregated.xlxs
├── clean_data/                  ← output of 1_data_clean.ipynb
│   └── conflict_fires_by_date.csv
├── figures/                     ← plots and tables (coming in later scripts)
└── scripts/                     ← notebooks, numbered in the order they run
    ├── 0_project_setup.ipynb
    └── 1_data_clean.ipynb
```

## How to run the code

All scripts are Google Colab notebooks written in R. Run them in numerical order:

1. `scripts/0_project_setup.ipynb` creates the project folder and subfolders in Google Drive.
2. `scripts/1_data_clean.ipynb` reads both raw files, reshapes and joins them, and writes `clean_data/conflict_fires_by_date.csv`.
3. `scripts/1_conflict_fires_by_location.ipynb` *(coming soon)* will join data by location and save a clean dataset to `clean_date/conflict_fires_by_location`.

Each notebook mounts Google Drive with one Python cell (`drive.mount()`), then switches to the R runtime. See the notes at the top of each notebook.

## Data cleaning steps (`1_data_clean.ipynb`)

1. **Transformed date format to read as.Date** with `transform(readxl)`, changed the date format in the Excel file to match the date in the CSV, which will be important for joining the two datasets at this stage.
3. **Filtered and grouped by known variables** using `filter()`, `group_by()`, and `summarise()` to create subsets of the data, keeping the country variable as Syria and fire type as vegetation fire.
4. **Inspected missing data** using `is.na()` to detect and trace missing data; decided to keep the missing data columns as it's not relevant for the data cleaning step.
6. **Inspected the files for duplicates**; both files contain duplicates,
7. **Matched the key column names**: the conflict file calls the key "WEEK", so I made all column names lowercase and renamed the variable name to `date`.
8. **Joined the conflict date to the fire data by date** with `left_join()` by `date`, so each fire reading is associated with fire events.

**Known data issues:**
- **Population Exposure** in the ACLED dataset includes `NA`. However, It's kept in the first step of the dataset as it might be useful later for events where exposure to conflict is estimated. 
- **Geospatial Coordinates** The FIRMS fire dataset includes longitude and latitude, while the conflict data has centroid coordinates.

## Status and next steps

- [x] Set up the project folder and GitHub repository
- [x] Clean and combine the raw data
- [ ] Filter conflict data by year
- [ ] Find a better proxy for a unique identifier for a join than the date of the events (geospatial location)
- [ ] Comparative year: add and join a second FIRMS dataset for either 2024 or 2019.
