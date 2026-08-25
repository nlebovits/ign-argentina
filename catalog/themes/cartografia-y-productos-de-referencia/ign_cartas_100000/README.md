# Cartas 100000

Capa vectorial «Cartas 100000» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 1,898
- **Geometría:** `MultiPolygon`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "carac", "nombre", "num_faja", "fecha_edic", "meridiano_", "elipsoide", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/cartografia-y-productos-de-referencia/ign_cartas_100000/ign_cartas_100000.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `carac` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nombre` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `num_faja` | `int64` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `fecha_edic` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `meridiano_` | `int64` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `elipsoide` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `fecha_lev_` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `tipo_lev_c` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `marco_de_r` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `sist_de_pr` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 164; 163; 162 |
| `carac` | 5172-35; 5172-29; 5172-23 |
| `nombre` | EL ZURDO; ESTANCIA PUNTA DEL MONTE; ESTANCIA LA VANGUARDIA |
| `num_faja` | 1 |
| `fecha_edic` | 01/12/1947; 01/03/1948; 01/02/1948 |
| `meridiano_` | -72 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
