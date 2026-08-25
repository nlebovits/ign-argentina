# AI agent guide — Crossings of Fronteras International

## Correct use

This is a synchronized IGN WFS vector layer with **158** `Point` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_pasos_de_fronteras_internacionales.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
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
