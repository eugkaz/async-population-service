# Async Population Service

Asynchronous data pipeline that scrapes world population data, stores it in PostgreSQL and prints aggregated statistics by region.

**Stack:** Python 3 · asyncio · aiohttp · BeautifulSoup / lxml · SQLAlchemy 2.0 (async) · asyncpg · PostgreSQL · Docker Compose

## How it works

- **Pluggable scrapers** — `BaseScraper` interface with two sources (Wikipedia, StatisticsTimes) selected through a factory and the `DATA_SOURCE` env variable.
- **Async I/O end-to-end** — `aiohttp` for HTTP, `asyncpg` + async SQLAlchemy for the database.
- **Aggregation in SQL** — one query groups countries by region and returns total population plus the largest and smallest country (`SUM`, `MAX`, `MIN`, `array_agg` with ordering), instead of post-processing in Python.
- **Idempotent loads** — data is replaced per source on every run.
- **Docker Compose** — PostgreSQL with health check and two one-shot services: `get_data` and `print_data`.

## Run

```bash
docker compose up get_data     # scrape and save to PostgreSQL
docker compose up print_data   # print statistics by region
```

Switch the source with `DATA_SOURCE=WIKIPEDIA` or `DATA_SOURCE=STATISTICS_TIMES` in `docker-compose.yml`.

## Output format

```
Region: <region>
Total Population: <sum>
Largest Country: <country> (<population>)
Smallest Country: <country> (<population>)
```
