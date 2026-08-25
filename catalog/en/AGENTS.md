# AI agent guide — IGN Argentina catalog

## What this is

Cloud-native mirror of the IGN WFS, updated 25 August 2026: 191 non-empty collections, 1,865,509 features, and GeoParquet/PMTiles stored on Source Cooperative. IGN is authoritative.

## Navigation

`catalog.json` → theme → subtheme where present → leaf collection. Each leaf has `collection.json`, README, AGENTS, GeoParquet, PMTiles, style, and thumbnail. The `es` and `en` trees are equivalents, not containment relationships.

## Querying

Use the HTTPS URLs with DuckDB/GeoPandas and S3 for authenticated clients. Load DuckDB’s `httpfs` and `spatial`. Before writing a query, read the collection-specific README: it lists actual columns, observed values, and valid examples.

## Fields and limits

Do not treat undocumented codes (`entidad`, `fun`, `fdc`, `sag`) as verified categories. `objeto`, `fna`, `gna`, and `nam` are source labels, not harmonized semantic models. GeoParquet is EPSG:4326; PMTiles cannot display south of ~85.0511° because of the Web Mercator limit.

## Multilingual maintenance

Edit the Spanish root tree and regenerate `en/`; never alter identifier values in translation. `alternate` connects equivalent objects.

## Responsible parties

- Producer and publisher: Instituto Geográfico Nacional (Argentina).
- Processor and contact: Nissim Lebovits — nissim.lebovits@radiant.earth.
- Host: Source Cooperative.
