# Points of Science and Education 020602

Vector layer “Points of Science and Education 020602” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 1,132
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fdc", "sag"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fdc", "sag", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `entidad` | `int64` | Feature code published by the WFS; the source does not publish a code dictionary. |
| `fna` | `string` | Full feature name as published by the WFS. |
| `gna` | `string` | Generic feature name as published by the WFS. |
| `nam` | `string` | Specific or qualifying component of the feature name as published by the WFS. |
| `fdc` | `string` | Source or lineage reference published by the WFS; its coding is undocumented. |
| `sag` | `string` | Agency-attribution field published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 84907; 89548; 89659 |
| `entidad` | 1 |
| `fna` | Universidad Nacional de la Patagonia Austral Unidad  Académica Río Turbio; Universidad Empresarial Siglo 21 Centro de Aprendizaje Universitario Río Turbio; Universidad Empresarial Siglo 21 Calafate Enseña |
| `gna` | Universidad Nacional; Universidad; Universidad Católica |
| `nam` | de la Patagonia Austral Unidad  Académica Río Turbio; Empresarial Siglo 21 Centro de Aprendizaje Universitario Río Turbio; Empresarial Siglo 21 Calafate Enseña |
| `fdc` | Ministerio del Interior |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
