<div align="center">

# Sensor Readings

Cleaning a month of messy UC Berkeley building-sensor data in PostgreSQL: outliers, entity resolution, and gap interpolation

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Course](https://img.shields.io/badge/UC%20Berkeley-Data%20101-003262)

</div>

## Overview

A data-transformation project in SQL, built as Project 3 for UC Berkeley's Data 101 (Data Engineering), Fall 2022. The `ucb_buildings` database holds one month of readings from sensors in UC Berkeley buildings. The full dataset covers billions of readings over a decade. Like most real-world data, it is messy: there are ambiguous foreign keys, wild sensor outliers, inconsistent unit labels, OCR-garbled location names, and missing readings. Working entirely in PostgreSQL, the notebook validates the schema and then builds a chain of views that cleans the data.

## Highlights

- **Schema validation:** used CTEs and `json_agg` to show that `buildings_site_mapping.building` ↔ `real_estate_metadata.building_name` is many-to-many. A building therefore can't be uniquely determined from a sensor reading, and the column can't serve as a valid foreign key.
- **Robust outlier detection:** for each sensor, flagged readings more than 3 × 1.4826 × MAD (the Hampel X84 rule) from that sensor's median, in the `labeled_data` view
- **Winsorization:** clipped outliers to the nearest boundary in the `cleaned_data` view, leaving sensors with MAD = 0 unchanged
- **Entity resolution:** showed that the 34 distinct `units` labels include case variants of the same unit (such as `kWh`, `KWH`, `Kwh`), checked with a case-insensitive count, and repaired OCR-mangled city names
- **Gap filling:** used `LAG` window functions to find gaps of 30 minutes or more (`gaps`), `LATERAL generate_series` to insert the missing 15-minute timestamps (`complete`), and forward/backward window passes for per-sensor linear interpolation (`likely_data`)

## Results

**Outlier labeling with median absolute deviation (MAD)**, computed per sensor:

```sql
CREATE OR REPLACE VIEW labeled_data AS
WITH m AS (
  SELECT id, PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY value) AS median
  FROM data GROUP BY id
), md AS (
  SELECT d.id, PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY ABS(d.value - m.median)) AS mad
  FROM data AS d LEFT JOIN m ON d.id = m.id GROUP BY d.id
)
SELECT data.time, data.id, data.value, m.median, md.mad,
  CASE
    WHEN value BETWEEN (m.median - 3*1.4826*md.mad) AND (m.median + 3*1.4826*md.mad) THEN False
    WHEN md.mad = 0 THEN False
    ELSE True
  END AS outlier
FROM data, m, md
WHERE data.id = m.id AND data.id = md.id;
```

**Repairing OCR errors in `real_estate_metadata.location`.** The table has 15 distinct raw values, several of them garbled. A `CASE` expression maps them to clean city names:

| raw `location` (from the notebook output) | `clean_location` |
| --- | --- |
| `FRANCISC O`, `FRANCISC SOAN`, `FRANCISC OSAN` | `SAN FRANCISCO` |
| `SAN DSAIENG O` | `SAN DIEGO` |
| `SYSTEMWI DE` | `SYSTEMWIDE` |
| `BERKELEY`, `DAVIS`, `IRVINE`, `LOS ANGELES`, … | unchanged |

**Unit labels.** `SELECT DISTINCT units FROM metadata` returns 34 values, including case variants of the same unit (`kWh` / `KWH` / `Kwh` / `kWH`, `lbs` / `Lbs`, `Gal` / `gal`) and non-units such as `test` and `unused`.

## Project Structure

```
.
├── notebooks/
│   └── sensor_data_cleaning_sql.ipynb   # all queries and written answers
├── archive/                             # stray macOS .DS_Store from the original upload
└── README.md
```

## Getting Started

The notebook expects a local PostgreSQL server and the course-provided files `data/proj3.sql.gz` (the database dump) and `data/schema.png` (the schema diagram). These are **not included** in this repo. To run it:

1. Install PostgreSQL and start a server on `localhost:5432`.
2. Place the course data in `notebooks/data/`.
3. Open the notebook from the `notebooks/` folder. The loading cell creates the `ucb_buildings` database if it doesn't exist.

```bash
pip install jupyter ipython-sql psycopg2-binary pandas numpy
cd notebooks && jupyter notebook sensor_data_cleaning_sql.ipynb
```

The connection strings use the course JupyterHub user `jovyan`, so adjust them for your setup. Question 4c uses `coalesce_agg`, a user-defined aggregate that ships with the course database. The autograder cells (`otter`, `grader.check(...)`) need the course's test files and can be skipped.

## Tech Stack

PostgreSQL (window functions, CTEs, `LATERAL`, `generate_series`, ordered-set aggregates), SQL, Jupyter, `ipython-sql`

## Acknowledgments

Built for **UC Berkeley Data 101: Data Engineering** (Fall 2022) as an individual project. The project skeleton, questions, sensor database, and autograder tests were provided by the course staff. The interpolation in Q4c adapts the course's lecture code. I wrote the SQL queries and the written answers.
