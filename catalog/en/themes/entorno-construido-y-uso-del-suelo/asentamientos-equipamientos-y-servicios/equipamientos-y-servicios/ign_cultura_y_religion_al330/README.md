# Culture and Religion AL330

Vector layer “Culture and Religion AL330” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 9,804
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "gna", "nam", "rfa"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_cultura_y_religion_al330/ign_cultura_y_religion_al330.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "objeto", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_cultura_y_religion_al330/ign_cultura_y_religion_al330.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "objeto", "fna", "gna", "nam", "rfa", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_cultura_y_religion_al330/ign_cultura_y_religion_al330.parquet')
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
| `gna` | `string` | Generic feature name as published by the WFS. |
| `nam` | `string` | Specific or qualifying component of the feature name as published by the WFS. |
| `rfa` | `decimal128(38, 0)` | Field published by the WFS; the source provides no semantic definition. |
| `fdc` | `string` | Source or lineage reference published by the WFS; its coding is undocumented. |
| `sag` | `string` | Agency-attribution field published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 22859; 20582; 22843 |
| `entidad` | 0 |
| `objeto` | Edificio Religioso |
| `fna` | Parroquia María Auxiliadora; Iglesia Cristiana Evangélica de Río Turbio; Parroquia Santa Bárbara, Templo Santa María de la Paz |
| `gna` | Parroquia; Iglesia Cristiana Evangélica; Iglesia Evangélica |
| `nam` | María Auxiliadora; de Río Turbio; Santa Bárbara, Templo Santa María de la Paz |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
