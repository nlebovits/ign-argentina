# Area Flights Vant Sig

Vector layer “Area Flights Vant Sig” from Argentina’s Instituto Geográfico Nacional, extracted from the official WFS service and published as GeoParquet and PMTiles.

## Contents

- **Features:** 120
- **Geometry:** `MultiPolygon`
- **CRS:** WGS 84 / EPSG:4326
- **Source:** [official IGN WFS service](https://wms.ign.gob.ar/geoserver/ows)

## Direct access

The GeoParquet can be queried over HTTP without downloading the complete dataset:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "num_proyec", "nombre_ign", "sector", "fecha_vuel", "cant_fotos", "pixel_cm"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_vant_sig/ign_area_vuelos_vant_sig.parquet')
LIMIT 20;
```

The fast display representation is the PMTiles asset; use `styles/default.json` as the default MapLibre style.

## Example queries

### Most common classes or codes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "sag", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_vant_sig/ign_area_vuelos_vant_sig.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Example spatial selection

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "num_proyec", "nombre_ign", "sector", "fecha_vuel", "cant_fotos", "pixel_cm", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_vant_sig/ign_area_vuelos_vant_sig.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

The second example’s envelope is illustrative; replace it with the area of interest.

## Effective schema

| Field | GeoParquet type | Note |
| --- | --- | --- |
| `gid` | `int64` | Internal feature identifier published by the WFS. |
| `num_proyec` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `nombre_ign` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `sector` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `fecha_vuel` | `string` | Field published by the WFS; the source provides no semantic definition. |
| `cant_fotos` | `int64` | Field published by the WFS; the source provides no semantic definition. |
| `pixel_cm` | `double` | Field published by the WFS; the source provides no semantic definition. |
| `sag` | `string` | Agency-attribution field published by the WFS; its coding is undocumented. |
| `geometry` | `binary` | Vector geometry in WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Geometry bounding box where present. |

## Observed values

Non-null values from the first row group (a technical sample, not a statistical sample):

| Field | Observed values |
| --- | --- |
| `gid` | 39; 64; 70 |
| `num_proyec` | 6 |
| `nombre_ign` | Comodoro Rivadavia; Bariloche 2019; San Martín de los Andes_sector2 |
| `fecha_vuel` | 01/09/2016; 30/08/2017 |
| `pixel_cm` | 5.0; 7.0; 6.0 |
| `sag` | DINAPREM - Ministerio del Interior; OpenAerialMap; Dirección Provincial de Catastro e Información Territorial del Neuquén |

## Quality, licence, and provenance

The WFS does not publish a complete data dictionary for these fields; the notes above distinguish confirmed semantics from undocumented codes. Treat attributes as a synchronized copy and check interpretations against the official source. The published licence is `LicenseRef-Ley-27275`; see the [legal text](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). IGN is the producer and publisher; Nissim Lebovits processed this copy, which Source Cooperative hosts.
