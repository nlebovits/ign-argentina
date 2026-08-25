# Guía para agentes — repositorio del catálogo IGN Argentina

## Límites

`catalog/` es el árbol publicado: STAC, READMEs, AGENTS, estilos, miniaturas y `ign-logo.png`. GeoParquet y PMTiles no entran en Git; residen en el directorio `data_dir` configurado en `catalog.publish.yaml`. Nunca añada datos binarios grandes al repositorio.

## Flujo de cambios

1. El árbol español de `catalog/` es la fuente de verdad. `catalog/en/` es su traducción derivada.
2. Mantenga idénticos los IDs, claves de activos, columnas, CRS y licencias de los objetos equivalentes.
3. Actualice las dos variantes de `collection.json`, README y AGENTS junto con una corrección de metadatos.
4. Ejecute `CI_LIGHT=1 python3 tests/run_all.py` con el entorno local de Rashid antes de comprometer.
5. Haga dry-run de ambos publicadores antes de cualquier `--confirm`.

## Publicación segura

`tools/upload_data.py` sólo admite GeoParquet/PMTiles/COG/COPC desde `data_dir`; `tools/publish.py` sólo recorre `catalog/`. Ninguno borra. Si una migración exige reemplazar el bucket, inventarie y elimine explícitamente el prefijo correcto sólo después de que los dry-runs y la validación local hayan pasado.

## Datos y semántica

La fuente canónica es el WFS del IGN. Los campos `entidad`, `fun`, `fdc` y `sag` no tienen diccionario publicado: no les invente significado. Las guías de colección muestran el esquema y valores observados.

## Contacto

Nissim Lebovits — nissim.lebovits@radiant.earth.
