# Guía para agentes — Sublocalidad Entidad Bahra

## Uso correcto

Esta es una capa vectorial sincronizada del WFS del IGN, con **707** entidades `MultiPoint`. Lea el `README.md` para el esquema y los valores observados antes de inferir el significado de un código. El dato analítico es `ign_sublocalidad_entidad_bahra.parquet`; el visual es el activo PMTiles.

## Consultas verificadas

Los siguientes ejemplos usan columnas que existen en este GeoParquet:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
LIMIT 20;
```

```sql
INSTALL httpfs; LOAD httpfs;
SELECT "cod_pcia", "nom_pcia", "cod_depto", "nom_depto", "cod_ase", "fna"
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_sublocalidad_entidad_bahra/ign_sublocalidad_entidad_bahra.parquet')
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
