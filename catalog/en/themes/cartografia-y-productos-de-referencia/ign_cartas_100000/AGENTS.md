# AI agent guide — Maps 100000

## Correct use

This is a synchronized IGN WFS vector layer with **1,898** `MultiPolygon` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_cartas_100000.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

For spatial inspection, load `spatial` and use `geometry`; coordinates are EPSG:4326.

## Conventions and limits

- `gid` is the internal feature identifier in the WFS export.
- Do not translate IDs, asset keys, column names, or coded values.
- `entidad`, `fun`, `fdc`, and `sag`, when present, have no source-published dictionary; do not assign unverified meaning to them.
- Use `objeto`, `fna`, `gna`, and `nam` as WFS-published labels, not as a normalized taxonomy.

## Provenance and contact

Authoritative source: https://wms.ign.gob.ar/geoserver/ows. Producer and publisher: Instituto Geográfico Nacional of Argentina. Processor and contact: Nissim Lebovits — nissim.lebovits@radiant.earth. Host: Source Cooperative.
