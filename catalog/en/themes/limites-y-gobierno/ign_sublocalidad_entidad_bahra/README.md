# Sub-locality Entity Bahra

Vector layer “Sub-locality Entity Bahra” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 707
- **Geometry:** `MultiPoint`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `cod_pcia` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `nom_pcia` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cod_depto` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `nom_depto` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cod_ase` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `fna` | `string` | Full feature name as published by the WFS. |
| `tipo_asent` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cod_aglo` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `nom_aglo` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cod_agl` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `nom_agl` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `lat_gd` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `long_gd` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `lat_gs` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `long_gs` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `fdc` | `string` | Source or lineage reference published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 591; 592; 588 |
| `cod_pcia` | 62.0; 26.0 |
| `nom_pcia` | Río Negro; Chubut |
| `cod_depto` | 62021.0; 26021.0 |
| `nom_depto` | Bariloche; Escalante |
| `cod_ase` | 6202106003.0; 6202106002.0; 6202106001.0 |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
