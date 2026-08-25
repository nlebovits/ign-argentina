# Nivelación Topografica

Capa vectorial «Nivelación Topografica» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 8,576
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_topografica/ign_nivelacion_topografica.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_topografica/ign_nivelacion_topografica.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "cota", "marca", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_nivelacion_topografica/ign_nivelacion_topografica.parquet')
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
| `gid` | 11534; 33751; 17715 |
| `nomenclatura` | PF5n(46)a; PF4n(46)a; PF3n(46)a |
| `red` | Topográfica |
| `latitud` | -37° 54' 47.5''; -37° 51' 05.3''; -37° 48' 15.7'' |
| `longitud` | -67° 35' 38.5''; -67° 30' 35.4''; -67° 27' 51.4'' |
| `cota` | 322.066; 376.085; 380.962 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
