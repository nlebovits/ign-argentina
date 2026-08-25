# Area Vuelos Dsr Sig

Capa vectorial «Area Vuelos Dsr Sig» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 99
- **Geometría:** `MultiPolygon`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "num_proyec", "nombre_ign", "sector", "fecha_vuel", "cant_fotos", "pixel_cm"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_dsr_sig/ign_area_vuelos_dsr_sig.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "sag", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_dsr_sig/ign_area_vuelos_dsr_sig.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "num_proyec", "nombre_ign", "sector", "fecha_vuel", "cant_fotos", "pixel_cm", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/aviacion-y-defensa/ign_area_vuelos_dsr_sig/ign_area_vuelos_dsr_sig.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `num_proyec` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nombre_ign` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `sector` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `fecha_vuel` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cant_fotos` | `int64` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `pixel_cm` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `sag` | `string` | Campo de atribución de agencia publicado por el WFS; su codificación no está documentada. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 66; 48; 47 |
| `num_proyec` | 29.0; 30.0; 45.0 |
| `nombre_ign` | 2015 Ciudades; 2015 Santa Cruz; 2018 EBISA |
| `sector` | El Calafate; 2.3; 2.4 |
| `fecha_vuel` | 27/03/2015; 10, 17, 19, 20 y 24/03/2015; 06, 12, 13 y 20/03/2018 |
| `cant_fotos` | 141; 1135; 1313 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
