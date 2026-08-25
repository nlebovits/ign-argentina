# Nivelación Alta Precisión

Capa vectorial «Nivelación Alta Precisión» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 18,738
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_alta_precision/ign_nivelacion_alta_precision.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `nomenclatura` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `red` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `latitud` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `longitud` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cota` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `marca` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `estado` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `ultima_visita` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 25768; 35953; 35952 |
| `nomenclatura` | PF13N(376); PF12N(376); PF11N(376) |
| `red` | Alta Precisión |
| `latitud` | -51° 47' 10.6''; -51° 50' 18.8''; -51° 53' 38.8'' |
| `longitud` | -71° 44' 34.8''; -71° 39' 57.2''; -71° 34' 38.4'' |
| `cota` | 150.733; 111.245; 123.68 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
