# NYC Taxi Demand Analytics

SQL analysis by Arystan Ardakuly (Ардақұлы Арыстан) of January 2024 NYC yellow-taxi records, using PySpark.

## Questions

- When and where are recorded pickups most concentrated?
- Which pickup zones have the highest recorded trip totals in each borough?
- What data-quality issues need investigation before reporting?
- How do storage format and partition count affect one local aggregation?

## Recorded findings

| Measure | Saved result |
|---|---:|
| Trip records | 2,964,624 |
| Non-positive base fares | 38,341 (about 1.29%) |
| Zero/missing passenger counts | 171,627 |
| Pickup timestamps outside January | 18 |
| Busiest pickup-hour bucket | 18:00–18:59; 212,788 trips |
| Top pickup zone | JFK Airport; 145,240 trips |
| Average-total aggregation, CSV | 8.306 seconds |
| Same aggregation, Parquet | 0.537 seconds |

The recorded pickup pattern can inform a discussion about taxi availability by hour and location. Non-positive fares need investigation before calling them invalid: adjustments/refunds may explain some cases. The notebook identifies these records and proposes quality rules; it does not claim that every subsequent query applies all cleaning rules.

## SQL and analysis

The executed notebook includes grouped summaries, joins to taxi-zone names, CTEs and `ROW_NUMBER()` to rank the top three pickup zones by recorded trip total within each borough. It also examines the query plan, compares 2 vs 16 partitions and compares CSV with Parquet. The original notebook's sources and assistance disclosure are retained.

## Reproduce

1. Obtain **Yellow Taxi Trip Records, January 2024**, and the **Taxi Zone Lookup Table** from the official NYC TLC page:
   https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
2. Put `yellow_tripdata_2024-01.parquet` and `taxi_zone_lookup.csv` in a local `data/` directory beside the notebook.
3. With Docker installed, run `docker compose up` in this repository. Open the local Jupyter URL printed in the logs and run `taxi_demand_analysis.ipynb`. The pinned container image and Spark UI port configuration are preserved in `compose.yaml`.
4. Alternatively, use a Java installation compatible with your Spark version, install `requirements.txt`, and start `jupyter lab`. The `!du` comparison cell assumes a Unix-like shell, available in the container.

Raw records and generated CSV/Parquet files are excluded from the repository. The notebook writes only to its own `out/` working directory when run.

## Scope and limits

This is one month of historical records processed locally, not a live dispatch system or a measured operational deployment. Hourly counts include the original timestamps; outside-month values should be filtered before making a strict January-only operational report. Recorded pickups are observed activity, not a measurement of unmet demand. Summed passenger charges are not net driver income.

Performance numbers come from the original saved execution, not a new benchmark. CSV and Parquet were measured sequentially without repeated trials or cache control, so the results illustrate the storage-format effect on this machine and should not be generalized as a guaranteed speedup.
