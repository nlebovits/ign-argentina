# AI agent guide — Area Flights Vant Sig

## Correct use

This is a synchronized IGN WFS vector layer with **120** `MultiPolygon` features. Read `README.md` for the effective schema and observed values before inferring a code’s meaning. `ign_area_vuelos_vant_sig.parquet` is the analytical asset; PMTiles is the visualization asset.

## Verified queries

These examples use columns that exist in this GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "num_proyec", "nombre_ign", "sector", "fecha_vuel", "cant_fotos", "pixel_cm"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_vant_sig/ign_area_vuelos_vant_sig.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "sag", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_vant_sig/ign_area_vuelos_vant_sig.parquet')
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
