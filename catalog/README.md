# Espejo cloud-native del WFS del Instituto Geográfico Nacional de Argentina

Un catálogo STAC de lectura pública que convierte el [WFS oficial del Instituto Geográfico Nacional (IGN)](https://wms.ign.gob.ar/geoserver/ows) en GeoParquet para análisis y PMTiles para visualización. Es una **copia**, no la fuente canónica: el IGN conserva la autoridad sobre los atributos, la clasificación y las actualizaciones.

## Explorar

- **STAC (español, fuente):** `https://data.source.coop/nlebovits/ign-argentina/catalog.json`
- **STAC (English):** `https://data.source.coop/nlebovits/ign-argentina/en/catalog.json`
- **Navegador STAC:** `https://browser.portolan-sdi.org/#/external/data.source.coop/nlebovits/ign-argentina/catalog.json`
- **Base HTTP:** `https://data.source.coop/nlebovits/ign-argentina/`
- **Base S3:** `s3://us-west-2.opendata.source.coop/nlebovits/ign-argentina/`
- **Repositorio de metadatos:** https://github.com/nlebovits/ign-argentina

## Alcance de esta instantánea

La sincronización del **25 de agosto de 2026** descubrió 192 capas WFS; **191** devolvieron entidades y se publican aquí, con **1,865,509** entidades vectoriales y 1.18 GiB de GeoParquet. `ign:lineas_de_mareas_y_corrientes_040601` devolvió cero entidades en tres comprobaciones y se registra como exclusión de migración, no como colección vacía.

| Subcatálogo | Alcance | Colecciones | Entidades |
| --- | --- | ---: | ---: |
| [Aviación y defensa](themes/aviacion-y-defensa/README.md) | Espacios de vuelo, obstrucciones, instalaciones militares y estructuras defensivas. | 7 | 5,934 |
| [Cartografía y productos de referencia](themes/cartografia-y-productos-de-referencia/README.md) | Modelos de elevación, cartas topográficas y productos cartográficos de referencia. | 4 | 14,302 |
| [Entorno construido y uso del suelo](themes/entorno-construido-y-uso-del-suelo/README.md) | Asentamientos, equipamientos, actividades productivas, servicios y uso del suelo. | 44 | 379,735 |
| [Geodesia y redes de referencia](themes/geodesia-y-redes-de-referencia/README.md) | Redes geodésicas, nivelación, gravimetría y marcos de referencia espacial. | 16 | 59,978 |
| [Hidrografía y costas](themes/hidrografia-y-costas/README.md) | Aguas continentales, puertos, navegación, espacios marítimos y rasgos de la costa argentina. | 35 | 375,121 |
| [Límites y gobierno](themes/limites-y-gobierno/README.md) | Divisiones político-administrativas, límites, localidades y referencias de gobierno de la República Argentina. | 17 | 28,378 |
| [Relieve, ambiente y cobertura del suelo](themes/relieve-ambiente-y-cobertura/README.md) | Geomorfología, suelos, vegetación, glaciología, áreas protegidas y actividad agropecuaria. | 41 | 320,154 |
| [Transporte e infraestructura](themes/transporte-e-infraestructura/README.md) | Redes viales, ferrocarriles, transporte aéreo, energía, comunicaciones e infraestructura asociada. | 27 | 681,907 |

## Empezar con DuckDB

Los GeoParquet se leen por HTTP Range; no hace falta descargar una capa completa. Este ejemplo usa las provincias, pero cada README de colección ofrece consultas ajustadas a sus campos reales:

```sql
INSTALL httpfs; LOAD httpfs;
INSTALL spatial; LOAD spatial;
SELECT objeto, count(*) AS entidades
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_provincia/ign_provincia.parquet')
GROUP BY 1
ORDER BY entidades DESC;
```

## Formatos y coordenadas

- **GeoParquet** es el activo analítico principal: atributos, esquema y geometrías WGS 84 / EPSG:4326.
- **PMTiles** es el activo visual: funciona directamente desde almacenamiento de objetos con `styles/default.json`.
- **STAC 1.1** describe cobertura, activos, proveedores, licencia, procedencia y traducciones.

Las cuatro capas con geometría antártica y una capa glaciológica se extienden al sur del límite de Web Mercator. PMTiles limita la visualización a aproximadamente 85.0511° S, mientras que GeoParquet conserva la extensión geográfica correcta. Esto es una limitación de proyección del formato visual, no un recorte de los datos analíticos.

## Calidad y límites de interpretación

La extracción conserva los atributos del WFS. La fuente no publica un diccionario completo para campos como `entidad`, `fun`, `fdc` y `sag`; por eso cada colección presenta sus tipos y valores observados y evita asignarles una semántica no verificada. Se corrigieron antes de publicar tres coordenadas centinela inválidas y cuatro redondeos de latitud antártica fuera de rango; la auditoría de migración guarda las copias previas fuera del catálogo publicado.

## Licencia, procedencia y contacto

Cada colección declara `LicenseRef-Ley-27275`; consulte el [texto de la Ley 27.275](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). **Instituto Geográfico Nacional (Argentina)** es productor y editor. **Nissim Lebovits** (nissim.lebovits@radiant.earth) procesó esta copia y es el contacto de mantenimiento. **Source Cooperative** aloja los objetos públicos.

## Idiomas

El español (`es`) es el árbol fuente. [`en/`](en/README.md) es la traducción inglesa derivada, con enlaces STAC `alternate` y la extensión Language en cada catálogo y colección equivalente. Los IDs, claves de activos, columnas, CRS y licencias son idénticos entre ambos árboles.

## Identidad visual

El icono del catálogo es el logotipo oficial del IGN, descargado desde https://www.ign.gob.ar/sites/default/files/logo2012blanco.png y enlazado como `rel: icon` en el STAC raíz.
