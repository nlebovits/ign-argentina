# Road Tertiary

Vector layer “Road Tertiary” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 136,168
- **Geometry:** `MultiLineString`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna1", "gna1", "nam1", "fna2"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_vial_terciaria/ign_vial_terciaria.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "objeto", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_vial_terciaria/ign_vial_terciaria.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna1", "gna1", "nam1", "fna2", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_vial_terciaria/ign_vial_terciaria.parquet')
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
| `fna1` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `gna1` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nam1` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `fna2` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `gna2` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nam2` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `fun` | `decimal128(38, 0)` | Functional code published by the WFS; the source does not publish a code dictionary. |
| `rst` | `decimal128(38, 0)` | Field published by the WFS; the source provides no semantic definition. |
| `typ` | `decimal128(38, 0)` | Field published by the WFS; the source provides no semantic definition. |
| `mes` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `hct` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `loc` | `decimal128(38, 0)` | Field published by the WFS; the source provides no semantic definition. |
| `fdc` | `string` | Source or lineage reference published by the WFS; its coding is undocumented. |
| `nr` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `sag` | `string` | Agency-attribution field published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 824666; 824667; 824675 |
| `entidad` | 0 |
| `objeto` | Red Vial |
| `fun` | 6 |
| `rst` | 13 |
| `typ` | 51 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
