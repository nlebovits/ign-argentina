# Catálogo cloud-native del IGN Argentina

Este repositorio Git contiene los metadatos, documentación, estilos, miniaturas y logotipo del [espejo cloud-native del WFS del Instituto Geográfico Nacional de Argentina](https://data.source.coop/nlebovits/ign-argentina/catalog.json). Los GeoParquet y PMTiles se mantienen fuera de Git y se publican desde la etapa local para mantener el historial manejable.

## Explorar

- [Catálogo STAC en español](https://data.source.coop/nlebovits/ign-argentina/catalog.json) (árbol fuente)
- [English STAC catalog](https://data.source.coop/nlebovits/ign-argentina/en/catalog.json)
- [Documentación publicada en español](catalog/README.md)
- [Documentación publicada en inglés](catalog/en/README.md)

## Contrato de publicación

`catalog/` es el único límite de publicación de metadatos. Contiene archivos pequeños y Git-tracked; no debe contener GeoParquet ni PMTiles. `catalog.publish.yaml` declara el prefijo de Source Cooperative y el directorio de datos de la etapa local.

1. Ejecute las comprobaciones antes de publicar.
2. Revise `python3 tools/upload_data.py` (sin `--confirm`) para los datos.
3. Revise `python3 tools/publish.py` (sin `--confirm`) para los metadatos.
4. El borrado de un prefijo remoto es una operación separada y explícita; estos scripts nunca borran objetos.

## Desarrollo y validación

```bash
CI_LIGHT=1 \
PATH=/home/nissim/Documents/dev/portolan/reis/.venv/bin:$PATH \
PYTHONPATH=/home/nissim/Documents/dev/portolan/reis/src \
python3 tests/run_all.py
```

El catálogo se valida localmente con la versión actual de Portolan CLI y Rashid. La CI de GitHub ejecuta las comprobaciones de repositorio para cada cambio en `main` o pull request.

## Créditos

El Instituto Geográfico Nacional de Argentina es productor y editor de las capas. Nissim Lebovits (nissim.lebovits@radiant.earth) procesó el espejo y es el contacto de mantenimiento. Source Cooperative aloja los objetos públicos. La licencia publicada por colección es `LicenseRef-Ley-27275`.
