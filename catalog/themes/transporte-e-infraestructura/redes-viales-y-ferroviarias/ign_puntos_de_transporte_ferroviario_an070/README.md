# Puntos de Transporte Ferroviario AN070

Capa vectorial «Puntos de Transporte Ferroviario AN070» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 2,672
- **Geometría:** `Point`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fun", "fdc"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_puntos_de_transporte_ferroviario_an070/ign_puntos_de_transporte_ferroviario_an070.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "entidad", count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_puntos_de_transporte_ferroviario_an070/ign_puntos_de_transporte_ferroviario_an070.parquet')
GROUP BY 1
ORDER BY entidades DESC, 1
LIMIT 25;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "entidad", "fna", "gna", "nam", "fun", "fdc", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/transporte-e-infraestructura/redes-viales-y-ferroviarias/ign_puntos_de_transporte_ferroviario_an070/ign_puntos_de_transporte_ferroviario_an070.parquet')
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
| `fun` | `int64` | Código funcional publicado por el WFS; la fuente no publica un diccionario de códigos. |
| `fdc` | `string` | Referencia de fuente o linaje publicada por el WFS; su codificación no está documentada. |
| `sag` | `string` | Campo de atribución de agencia publicado por el WFS; su codificación no está documentada. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 4664; 4663; 3999 |
| `entidad` | 0 |
| `fna` | Estación Ingeniero Cappa; Estación Gobernador Moyano; Estación Río Turbio |
| `gna` | Estación |
| `nam` | Ingeniero Cappa; Gobernador Moyano; Río Turbio |
| `fun` | 6; 2 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
