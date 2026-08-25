# Puntos de Ciencia y Educación 020602

Capa vectorial «Puntos de Ciencia y Educación 020602» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 1,132
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fdc", "sag"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fdc", "sag", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/entorno-construido-y-uso-del-suelo/asentamientos-equipamientos-y-servicios/equipamientos-y-servicios/ign_puntos_de_ciencia_y_educacion_020602/ign_puntos_de_ciencia_y_educacion_020602.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `entidad` | `int64` | Código de entidad publicado por el WFS; la fuente no publica un diccionario de códigos. |
| `fna` | `string` | Nombre completo de la entidad según el WFS. |
| `gna` | `string` | Nombre genérico de la entidad según el WFS. |
| `nam` | `string` | Componente específico o complementario del nombre según el WFS. |
| `fdc` | `string` | Referencia de fuente o linaje publicada por el WFS; su codificación no está documentada. |
| `sag` | `string` | Campo de atribución de agencia publicado por el WFS; su codificación no está documentada. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 84907; 89548; 89659 |
| `entidad` | 1 |
| `fna` | Universidad Nacional de la Patagonia Austral Unidad  Académica Río Turbio; Universidad Empresarial Siglo 21 Centro de Aprendizaje Universitario Río Turbio; Universidad Empresarial Siglo 21 Calafate Enseña |
| `gna` | Universidad Nacional; Universidad; Universidad Católica |
| `nam` | de la Patagonia Austral Unidad  Académica Río Turbio; Empresarial Siglo 21 Centro de Aprendizaje Universitario Río Turbio; Empresarial Siglo 21 Calafate Enseña |
| `fdc` | Ministerio del Interior |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
