# Guía para agentes — Red Densificacion Posgar

## Uso correcto

Esta es una capa vectorial sincronizada del WFS del IGN, con **2,637** entidades `Point`. Lea el `README.md` para el esquema y los valores observados antes de inferir el significado de un código. El dato analítico es `ign_red_densificacion_posgar.parquet`; el visual es el activo PMTiles.

## Consultas verificadas

Los siguientes ejemplos usan columnas que existen en este GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "altura_elip", "estado"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_red_densificacion_posgar/ign_red_densificacion_posgar.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "nomenclatura", "red", "latitud", "longitud", "altura_elip", "estado"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/geodesia-y-redes-de-referencia/ign_red_densificacion_posgar/ign_red_densificacion_posgar.parquet')
LIMIT 20;
```

Para una inspección espacial, cargue `spatial` y use `geometry`; las coordenadas están en EPSG:4326.

## Convenciones y límites

- `gid` es el identificador interno de la entidad en la exportación WFS.
- No traduzca IDs, claves de activos, nombres de columna ni valores codificados.
- `entidad`, `fun`, `fdc` y `sag`, cuando existen, carecen de diccionario publicado por la fuente: no les asigne una semántica no verificada.
- Use `objeto`, `fna`, `gna` y `nam` como etiquetas publicadas por el WFS, no como una taxonomía normalizada.

## Procedencia y contacto

Fuente canónica: https://wms.ign.gob.ar/geoserver/ows. Productor y editor: Instituto Geográfico Nacional de Argentina. Procesador y contacto: Nissim Lebovits — nissim.lebovits@radiant.earth. Host: Source Cooperative.
