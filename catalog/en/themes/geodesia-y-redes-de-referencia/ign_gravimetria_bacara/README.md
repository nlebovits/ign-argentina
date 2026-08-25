# Gravimetria Bacara

Vector layer “Gravimetria Bacara” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 69
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "gravedad_oficial"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_gravimetria_bacara/ign_gravimetria_bacara.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "gravedad_oficial"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_gravimetria_bacara/ign_gravimetria_bacara.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "gravedad_oficial", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_gravimetria_bacara/ign_gravimetria_bacara.parquet')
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
| `gravedad_oficial` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `tipo_gravedad_oficial` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `gravedad_nueva` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 37721; 37723; 37720 |
| `nomenclatura` | PG072; PG074; PG071 |
| `red` | BACARA |
| `latitud` | -51° 01' 60.0''; -51° 40' 60.0''; -50° 19' 60.0'' |
| `longitud` | -70° 45' 00.0''; -72° 04' 60.0''; -72° 16' 00.0'' |
| `cota` | 120.0; 273.0; 223.0 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
