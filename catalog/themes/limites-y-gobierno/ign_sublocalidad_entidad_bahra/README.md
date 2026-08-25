# Sublocalidad Entidad Bahra

Capa vectorial «Sublocalidad Entidad Bahra» del Instituto Geográfico Nacional de Argentina, extraída del servicio WFS oficial y publicada como GeoParquet y PMTiles.

## Qué contiene

- **Entidades:** 707
- **Geometría:** `MultiPoint`
- **CRS:** WGS 84 / EPSG:4326
- **Fuente:** [servicio WFS oficial del IGN](https://wms.ign.gob.ar/geoserver/ows)

## Acceso directo

El GeoParquet puede consultarse por HTTP sin descargar el conjunto completo:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
LIMIT 20;
```

La representación rápida está en el activo PMTiles; use `styles/default.json` como estilo MapLibre predeterminado.

## Consultas de ejemplo

### Clases o códigos más frecuentes

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
LIMIT 20;
```

### Selección espacial de ejemplo

```sql
INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna", ST_AsText(ST_Centroid(geometry)) AS centroide_wkt
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(-60, -35, -59, -34))
LIMIT 20;
```

La envolvente del segundo ejemplo es ilustrativa: cámbiela por el área de interés.

## Esquema efectivo

| Campo | Tipo GeoParquet | Nota |
| --- | --- | --- |
| `gid` | `int64` | Identificador interno de la entidad publicado por el WFS. |
| `cod_pcia` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_pcia` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cod_depto` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_depto` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cod_ase` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `fna` | `string` | Nombre completo de la entidad según el WFS. |
| `tipo_asent` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cod_aglo` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_aglo` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `cod_agl` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `nom_agl` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lat_gd` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `long_gd` | `double` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `lat_gs` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `long_gs` | `string` | Campo publicado por el WFS; la fuente no proporciona definición semántica. |
| `fdc` | `string` | Referencia de fuente o linaje publicada por el WFS; su codificación no está documentada. |
| `geometry` | `binary` | Geometría vectorial en WGS 84 (EPSG:4326). |
| `bbox` | `struct<xmin: double, ymin: double, xmax: double, ymax: double>` | Caja envolvente de la geometría, cuando está presente. |

## Valores observados

Valores no nulos del primer grupo de filas (muestra técnica, no estadística):

| Campo | Valores observados |
| --- | --- |
| `gid` | 591; 592; 588 |
| `cod_pcia` | 62.0; 26.0 |
| `nom_pcia` | Río Negro; Chubut |
| `cod_depto` | 62021.0; 26021.0 |
| `nom_depto` | Bariloche; Escalante |
| `cod_ase` | 6202106003.0; 6202106002.0; 6202106001.0 |

## Calidad, licencia y procedencia

El WFS no publica un diccionario de datos completo para estos campos; las notas anteriores distinguen la semántica confirmada de los códigos no documentados. Trate los atributos como una copia sincronizada y contraste interpretaciones con la fuente oficial. La licencia publicada es `LicenseRef-Ley-27275`; vea el [texto legal](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). El IGN es productor y editor; Nissim Lebovits procesó esta copia y Source Cooperative la aloja.
