<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query US Energy Information Administration (EIA) Data in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-eia/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-eia/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-eia/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-eia?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/eia/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-eia</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Query US Energy Information Administration data from DuckDB through a Python VGI
worker. Explore API v2 routes, frequencies and facets, then stream observations
or retrieve a legacy series ID through EIA's v2 translation endpoint.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/eia/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'eia' AS eia (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-eia@v0.2.1 vgi-eia-worker'
);

-- Show the columns routes() returns without an API key: binding the
-- function with LIMIT 0 resolves its schema and makes no EIA API request
SELECT * FROM eia.main.routes(route := 'electricity') LIMIT 0;

-- Discover EIA routes
SELECT route, name
FROM eia.main.routes(route := 'electricity')
ORDER BY route;

-- Inspect EIA dataset metadata
SELECT name, start_period, end_period
FROM eia.main.metadata('electricity/retail-sales');
```

## Documentation

- **[Orchard: Query US Energy Information Administration (EIA) Data](https://query.farm/products/orchard/connectors/eia/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/eia/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover filter values

Use the same route for discovery and the data query. `facets(route).facet` provides
JSON keys; `facet_values(route, facet).id` provides values, while `name` is a label.

```sql
SELECT facet, description FROM eia.main.facets('electricity/retail-sales') ORDER BY facet;
SELECT id, name FROM eia.main.facet_values('electricity/retail-sales', 'sectorid') ORDER BY id;
SELECT period, value FROM eia.main.observations('electricity/retail-sales', 'price', 'annual',
  facets_json := '{"stateid":["CO"],"sectorid":["RES"]}', start_period := '2024', end_period := '2024');
```

`facets_json := '{}'` adds no facet filters. Measure and frequency ids come from
`measures(route)` and `frequencies(route)`. Listed facet values do not guarantee
observations for every combination of filters and periods.
