# Markers Interprovinciales

Vector layer “Markers Interprovinciales” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 143
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nombre"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_hitos_interprovinciales/ign_hitos_interprovinciales.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nombre"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_hitos_interprovinciales/ign_hitos_interprovinciales.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "nombre", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_hitos_interprovinciales/ign_hitos_interprovinciales.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `nombre` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 74; 84; 75 |
| `nombre` | HLV1; PLL1; HL02 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
