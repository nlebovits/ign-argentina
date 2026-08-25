# Line of Boundary 070111

Vector layer “Line of Boundary 070111” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 164
- **Geometry:** `MultiLineString`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "nam", "gna", "vlj"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_linea_de_limite_070111/ign_linea_de_limite_070111.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "objeto", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_linea_de_limite_070111/ign_linea_de_limite_070111.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "nam", "gna", "vlj", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_linea_de_limite_070111/ign_linea_de_limite_070111.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `entidad` | `int64` | Feature code published by the WFS; the source does not publish a code dictionary. |
| `objeto` | `string` | Feature class or type published by the WFS. |
| `fna` | `string` | Full feature name as published by the WFS. |
| `nam` | `string` | Specific or qualifying component of the feature name as published by the WFS. |
| `gna` | `string` | Generic feature name as published by the WFS. |
| `vlj` | `decimal128(38, 0)` | Field published by the WFS; the source provides no semantic definition. |
| `fdc` | `string` | Source or lineage reference published by the WFS; its coding is undocumented. |
| `sag` | `string` | Agency-attribution field published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 40463; 40456; 40584 |
| `entidad` | 10 |
| `objeto` | Límite Interprovincial |
| `fna` | Neuquén - Río Negro Tramo 10; Neuquén - Río Negro Tramo 09; Neuquén - Río Negro Tramo 08 |
| `nam` | Tramo 10; Tramo 09; Tramo 08 |
| `gna` | Neuquén - Río Negro; Chubut - Río Negro; Santa Cruz - Chubut |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
