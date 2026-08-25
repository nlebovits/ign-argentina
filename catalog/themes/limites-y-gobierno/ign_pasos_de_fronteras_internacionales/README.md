# Pasos de Fronteras Internacionales

Capa vectorial «Pasos de Fronteras Internacionales» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 158
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_pfi", "nom_pfi", "cat_pfi", "pres_aci", "pres_cf", "cant_cf", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_pasos_de_fronteras_internacionales/ign_pasos_de_fronteras_internacionales.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `cod_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cat_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `pres_aci` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `pres_cf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cant_cf` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `region` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_adf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `num_adf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `tipo_aci` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `prov` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `depto` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `muni` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lat_pfi` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lon_pfi` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cruce_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `hab_migr` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `mod_migr` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `espec` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `autoridad` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `ffss_arg` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `pvecino` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 79; 80; 81 |
| `cod_pfi` | MINSEG.079; MINSEG.080; MINSEG.081 |
| `nom_pfi` | RÍO DON GUILLERMO; DOROTEA; LAURITA - CASAS VIEJAS |
| `cat_pfi` | Paso Internacional |
| `pres_aci` | NO |
| `pres_cf` | SI |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
