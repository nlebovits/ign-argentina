# Guía para agentes — catálogo IGN Argentina

## Qué es

Espejo cloud-native del WFS del IGN, actualizado el 25 de agosto de 2026: 191 colecciones no vacías, 1,865,509 entidades y GeoParquet/PMTiles almacenados en Source Cooperative. El IGN es la fuente canónica.

## Navegación

`catalog.json` → tema → subtema cuando existe → colección hoja. Cada hoja incluye `collection.json`, README, AGENTS, GeoParquet, PMTiles, estilo y miniatura. Los árboles `es` y `en` son equivalentes, no relaciones de contención entre sí.

## Consulta

Use URL HTTPS para DuckDB/GeoPandas y S3 para clientes autenticados. Instale/cargue `httpfs` y `spatial` en DuckDB. Antes de redactar una consulta, lea el README específico: contiene el conjunto de columnas existente, valores observados y ejemplos válidos.

## Campos y límites

No interprete códigos no documentados (`entidad`, `fun`, `fdc`, `sag`) como categorías verificadas. `objeto`, `fna`, `gna` y `nam` son etiquetas de la fuente, no un modelo semántico armonizado. GeoParquet es EPSG:4326; PMTiles no puede mostrar latitudes al sur de ~85.0511° por el límite de Web Mercator.

## Multilingüe

Edite el árbol raíz en español y regenere `en/`; no modifique los valores identificadores al traducir. `alternate` une los objetos equivalentes.

## Responsables

- Productor y editor: Instituto Geográfico Nacional (Argentina).
- Procesador y contacto: Nissim Lebovits — nissim.lebovits@radiant.earth.
- Host: Source Cooperative.
