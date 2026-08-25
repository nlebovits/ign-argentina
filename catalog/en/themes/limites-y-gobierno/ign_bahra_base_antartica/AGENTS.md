# AI agent guide — Bahra Base Antartica

## Correct use

This is a synchronized IGN WFS vector layer with **13** `MultiPoint` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_bahra_base_antartica.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_bahra_base_antartica/ign_bahra_base_antartica.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_bahra_base_antartica/ign_bahra_base_antartica.parquet')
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
