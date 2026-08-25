# Cloud-native mirror of the Instituto Geográfico Nacional of Argentina WFS

A public-read STAC catalog that converts the [WFS oficial del Instituto Geográfico Nacional (IGN)](https://wms.ign.gob.ar/geoserver/ows) into GeoParquet for analysis and PMTiles for visualization. It is a **mirror**, not the canonical source: IGN remains authoritative for attributes, classification, and updates.

## Explore

- **STAC (Spanish, source):** `https://data.source.coop/nlebovits/ign-argentina/catalog.json`
- **STAC (English):** `https://data.source.coop/nlebovits/ign-argentina/en/catalog.json`
- **STAC browser:** `https://browser.portolan-sdi.org/#/external/data.source.coop/nlebovits/ign-argentina/catalog.json`
- **Base HTTP:** `https://data.source.coop/nlebovits/ign-argentina/`
- **Base S3:** `s3://us-west-2.opendata.source.coop/nlebovits/ign-argentina/`
- **Metadata repository:** https://github.com/nlebovits/ign-argentina

## Snapshot scope

The synchronization of **25 de agosto de 2026** discovered 192 WFS layers; **191** returned features and are published here, with **1,865,509** vector features and 1.18 GiB de GeoParquet. `ign:lineas_de_mareas_y_corrientes_040601` returned zero features in three checks and is recorded as a migration exclusion, not an empty collection.

| Subcatalog | Scope | Collections | Features |
| --- | --- | ---: | ---: |
| [Aviación y defensa](themes/aviacion-y-defensa/README.md) | Espacios de vuelo, obstrucciones, instalaciones militares y estructuras defensivas. | 7 | 5,934 |
| [Cartografía y productos de referencia](themes/cartografia-y-productos-de-referencia/README.md) | Modelos de elevación, cartas topográficas y productos cartográficos de referencia. | 4 | 14,302 |
| [Entorno construido y uso del suelo](themes/entorno-construido-y-uso-del-suelo/README.md) | Asentamientos, equipamientos, actividades productivas, servicios y uso del suelo. | 44 | 379,735 |
| [Geodesia y redes de referencia](themes/geodesia-y-redes-de-referencia/README.md) | Redes geodésicas, nivelación, gravimetría y marcos de referencia espacial. | 16 | 59,978 |
| [Hidrografía y costas](themes/hidrografia-y-costas/README.md) | Aguas continentales, puertos, navegación, espacios marítimos y rasgos de la costa argentina. | 35 | 375,121 |
| [Límites y gobierno](themes/limites-y-gobierno/README.md) | Divisiones político-administrativas, límites, localidades y referencias de gobierno de la República Argentina. | 17 | 28,378 |
| [Relieve, ambiente y cobertura del suelo](themes/relieve-ambiente-y-cobertura/README.md) | Geomorfología, suelos, vegetación, glaciología, áreas protegidas y actividad agropecuaria. | 41 | 320,154 |
| [Transporte e infraestructura](themes/transporte-e-infraestructura/README.md) | Redes viales, ferrocarriles, transporte aéreo, energía, comunicaciones e infraestructura asociada. | 27 | 681,907 |

## Start with DuckDB

GeoParquet is readable over HTTP Range; a complete layer download is unnecessary. This example uses provinces, while each collection README includes queries matched to its actual fields:

```sql
INSTALL httpfs; LOAD httpfs;
INSTALL spatial; LOAD spatial;
SELECT objeto, count(*) AS features
FROM read_parquet('https://data.source.coop/nlebovits/ign-argentina/themes/limites-y-gobierno/ign_provincia/ign_provincia.parquet')
GROUP BY 1
ORDER BY features DESC;
```

## Formats and coordinates

- **GeoParquet** is the primary analytical asset: attributes, schema, and WGS 84 / EPSG:4326 geometries.
- **PMTiles** is the visual asset: it works directly from object storage with `styles/default.json`.
- **STAC 1.1** describes extent, assets, providers, licence, provenance, and translations.

Four Antarctic-geometry layers and one glaciology layer extend south of the Web Mercator limit. PMTiles limits display to approximately 85.0511° S, while GeoParquet retains the correct geographic extent. This is a projection limitation of the visual format, not a crop of analytical data.

## Quality and interpretation limits

The extraction preserves WFS attributes. The source does not publish a complete dictionary for fields such as `entidad`, `fun`, `fdc` y `sag`; each collection therefore shows their types and observed values and avoids assigning unverified semantics. Three invalid sentinel coordinates and four out-of-range Antarctic-latitude rounding artifacts were corrected before publishing; the migration audit retains pre-repair copies outside the published catalog.

## Licence, provenance, and contact

Each collection declares `LicenseRef-Ley-27275`; see the [Law text 27.275](http://servicios.infoleg.gob.ar/infolegInternet/anexos/265000-269999/265949/texact.htm). **Instituto Geográfico Nacional (Argentina)** is the producer and publisher. **Nissim Lebovits** (nissim.lebovits@radiant.earth) processed this mirror and is the maintenance contact. **Source Cooperative** hosts the public objects.

## Languages

Spanish (`es`) is the source tree. [`en/`](en/README.md) is the derived English translation, with STAC `alternate` y la extensión Language on every corresponding catalog and collection. IDs, asset keys, columns, CRS identifiers, and licences are identical across the two trees.

## Visual identity

The catalog icon is the official IGN logo, downloaded from https://www.ign.gob.ar/sites/default/files/logo2012blanco.png and linked as `rel: icon` on the root STAC catalog.
