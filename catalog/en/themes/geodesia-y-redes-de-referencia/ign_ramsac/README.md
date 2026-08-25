# Ramsac

Vector layer “Ramsac” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 153
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "codigo_estacion", "tipo_estacion", "estado", "link"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_ramsac/ign_ramsac.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "codigo_estacion", "tipo_estacion", "estado", "link"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_ramsac/ign_ramsac.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "codigo_estacion", "tipo_estacion", "estado", "link", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_ramsac/ign_ramsac.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `codigo_estacion` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `tipo_estacion` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `estado` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `link` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 51; 74; 99 |
| `codigo_estacion` | AUTF; RIO2; PWIL |
| `tipo_estacion` | 10; 11; 15 |
| `estado` | ONLINE; SIN NOVEDAD |
| `link` | <a href="https://dnsg.ign.gob.ar/apps/ramsac-forms-popup/#/AUTF" target="_blank">Ver informaci&oacut; <a href="https://dnsg.ign.gob.ar/apps/ramsac-forms-popup/#/RIO2" target="_blank">Ver informaci&oacut; <a href="https://dnsg.ign.gob.ar/apps/ramsac-forms-popup/#/PWIL" target="_blank">Ver informaci&oacut |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
