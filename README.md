# data_eng_flight_pipeline

An Airflow pipeline that pulls live aircraft positions from the [OpenSky Network](https://opensky-network.org/) API every 30 minutes and summarises them by country. I built it to practise the bronze/silver/gold layout.

## How it works

The DAG `flights_ops_medallion_pipeline` runs three tasks in order:

| Task | What it does | Output |
|---|---|---|
| `bronze_ingest` | Saves the raw API response | `data/bronze/flights_<timestamp>.json` |
| `silver_transform` | Names the 17 OpenSky fields and keeps `icao24`, `origin_country`, `velocity`, `geo_altitude` and `on_ground` | `data/silver/flights_silver_<date>.csv` |
| `gold_aggregate` | Counts aircraft, averages velocity (m/s) and counts aircraft on the ground, per country | `data/gold/flights_gold_<date>.csv` |

Each task passes its output path to the next one through XCom.

## Running it

You need Docker with Compose. Ports 8080 and 5432 must be free.

1. Create a `.env` file in the project root:

   ```env
   POSTGRES_USER=airflow
   POSTGRES_PASSWORD=change_me
   POSTGRES_DB=airflow

   AIRFLOW_ADMIN_USER=admin
   AIRFLOW_ADMIN_FIRSTNAME=First
   AIRFLOW_ADMIN_LASTNAME=Last
   AIRFLOW_ADMIN_EMAIL=admin@example.com
   AIRFLOW_ADMIN_PASSWORD=change_me
   ```

2. Start the containers:

   ```bash
   docker compose up -d
   ```

3. Open http://localhost:8080, log in with the admin account from `.env`, and unpause the DAG.

## Project layout

```
dags/flight-pipeline.py       DAG definition
scripts/bronze_ingest.py      API call
scripts/silver_transform.py   column naming and selection
scripts/gold_aggregate.py     per-country summary
data/                         output, not committed
docker-compose.yml            Airflow 2.9.3 and Postgres 15
```

## Limitations

- Silver and gold files are named by date, so each run overwrites the previous one from the same day. Bronze keeps every snapshot.
- Postgres only stores Airflow's metadata. The flight data stays in files.
- Requests to OpenSky are anonymous and therefore rate limited. A failed task retries three times, five minutes apart.
