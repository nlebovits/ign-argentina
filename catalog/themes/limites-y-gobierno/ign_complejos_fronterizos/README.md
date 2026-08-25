# Complejos Fronterizos

Capa vectorial «Complejos Fronterizos» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 144
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_cf", "nom_cf", "cod_pfi", "nom_pfi", "region", "nom_adf", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_complejos_fronterizos/ign_complejos_fronterizos.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `cod_cf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_cf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cod_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `region` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_adf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `num_adf` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `prov` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `depto` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `muni` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lat_cf` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lon_cf` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cruce_pfi` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `pvecino` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 73; 75; 74 |
| `cod_cf` | CF.079; CF.081; CF.080 |
| `nom_cf` | RÍO DON GUILLERMO; LAURITA; DOROTEA |
| `cod_pfi` | MINSEG.079; MINSEG.081; MINSEG.080 |
| `nom_pfi` | RÍO DON GUILLERMO; LAURITA - CASAS VIEJAS; DOROTEA |
| `region` | CORDILLERA SUR |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
