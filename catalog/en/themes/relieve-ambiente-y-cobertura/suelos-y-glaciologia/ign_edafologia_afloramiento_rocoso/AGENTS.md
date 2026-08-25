# AI agent guide — Soils Outcrop Rock

## Correct use

This is a synchronized IGN WFS vector layer with **2,450** `Polygon` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_edafologia_afloramiento_rocoso.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "gna", "nam", "sag"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/relieve-ambiente-y-cobertura/suelos-y-glaciologia/ign_edafologia_afloramiento_rocoso/ign_edafologia_afloramiento_rocoso.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "objeto", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/relieve-ambiente-y-cobertura/suelos-y-glaciologia/ign_edafologia_afloramiento_rocoso/ign_edafologia_afloramiento_rocoso.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

For spatial inspection, load `spatial` and use `geometry`; coordinates are EPSG:4326.

## Conventions and limits

- `gid` is the internal feature identifier in the WFS export.
- Do not translate IDs, asset keys, column names, or coded values.
- `entidad`, `fun`, `fdc`, and `sag`, when present, have no source-published dictionary; do not assign unverified meaning to them.
- Use `objeto`, `fna`, `gna`, and `nam` as WFS-published labels, not as a normalized taxonomy.

## Provenance and contact

Authoritative source: https://wms.ign.gob.ar/geoserver/ows. Producer and publisher: Instituto Geográfico Nacional of Argentina. Processor and contact: Nissim Lebovits — nissim.lebovits@radiant.earth. Host: Source Cooperative.
