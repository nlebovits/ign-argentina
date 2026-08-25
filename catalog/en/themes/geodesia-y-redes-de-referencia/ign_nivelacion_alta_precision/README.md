# Levelling High Precision

Vector layer “Levelling High Precision” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 18,738
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `nomenclatura` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `red` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `latitud` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `longitud` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cota` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `marca` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `estado` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `ultima_visita` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 25768; 35953; 35952 |
| `nomenclatura` | PF13N(376); PF12N(376); PF11N(376) |
| `red` | Alta Precisión |
| `latitud` | -51° 47' 10.6''; -51° 50' 18.8''; -51° 53' 38.8'' |
| `longitud` | -71° 44' 34.8''; -71° 39' 57.2''; -71° 34' 38.4'' |
| `cota` | 150.733; 111.245; 123.68 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
