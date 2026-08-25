# AI agent guide — Areas of Waters Inland Intermittent

## Correct use

This is a synchronized IGN WFS vector layer with **1,329** `MultiPolygon` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_areas_de_aguas_continentales_intermitente.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "gna", "nam", "hyp"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/hidrografia-y-costas/aguas-continentales/ign_areas_de_aguas_continentales_intermitente/ign_areas_de_aguas_continentales_intermitente.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "objeto", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/hidrografia-y-costas/aguas-continentales/ign_areas_de_aguas_continentales_intermitente/ign_areas_de_aguas_continentales_intermitente.parquet')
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
