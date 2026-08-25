# Complejos Border

Vector layer “Complejos Border” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 144
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `cod_cf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nom_cf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cod_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nom_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `region` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nom_adf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `num_adf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `prov` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `depto` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `muni` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `lat_cf` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `lon_cf` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `cruce_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `pvecino` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 73; 75; 74 |
| `cod_cf` | CF.079; CF.081; CF.080 |
| `nom_cf` | RÍO DON GUILLERMO; LAURITA; DOROTEA |
| `cod_pfi` | MINSEG.079; MINSEG.081; MINSEG.080 |
| `nom_pfi` | RÍO DON GUILLERMO; LAURITA - CASAS VIEJAS; DOROTEA |
| `region` | CORDILLERA SUR |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
