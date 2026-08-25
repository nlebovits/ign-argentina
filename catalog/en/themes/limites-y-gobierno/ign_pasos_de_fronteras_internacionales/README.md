# Crossings of Fronteras International

Vector layer “Crossings of Fronteras International” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 158
- **Geometry:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
LIMIT 20;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `cod_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nom_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cat_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `pres_aci` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `pres_cf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cant_cf` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `region` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `nom_adf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `num_adf` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `tipo_aci` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `prov` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `depto` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `muni` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `lat_pfi` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `lon_pfi` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `cruce_pfi` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `hab_migr` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `mod_migr` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `espec` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `autoridad` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `ffss_arg` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `pvecino` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 79; 80; 81 |
| `cod_pfi` | MINSEG.079; MINSEG.080; MINSEG.081 |
| `nom_pfi` | RÍO DON GUILLERMO; DOROTEA; LAURITA - CASAS VIEJAS |
| `cat_pfi` | Paso Internacional |
| `pres_aci` | NO |
| `pres_cf` | SI |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
