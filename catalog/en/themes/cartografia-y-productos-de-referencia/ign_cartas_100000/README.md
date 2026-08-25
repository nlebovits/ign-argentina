# Maps 100000

Vector layer “Maps 100000” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 1,898
- **Geometry:** `MultiPolygon`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `carac` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nombre` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `num_faja` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `fecha_edic` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `meridiano_` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `elipsoide` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `fecha_lev_` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `tipo_lev_c` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `marco_de_r` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `sist_de_pr` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 164; 163; 162 |
| `carac` | 5172-35; 5172-29; 5172-23 |
| `nombre` | EL ZURDO; ESTANCIA PUNTA DEL MONTE; ESTANCIA LA VANGUARDIA |
| `num_faja` | 1 |
| `fecha_edic` | 01/12/1947; 01/03/1948; 01/02/1948 |
| `meridiano_` | -72 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
