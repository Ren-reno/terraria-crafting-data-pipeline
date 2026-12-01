# Terraria Crafting Data Pipeline

Desarrollé un pipeline en Python que convierte el catálogo de objetos y recetas de la wiki oficial de Terraria en un conjunto de datos listo para integrar en una aplicación. El resultado permite consultar qué se puede fabricar, con qué materiales y en qué estación de trabajo.

| Objetos del juego | Recetas de fabricación | Pruebas automatizadas |
| ---: | ---: | ---: |
| 6.141 | 3.942 | 36 |

*Datos de la extracción del 15 de octubre de 2026.*

**Tecnologías** · Python, API de MediaWiki (Cargo), Requests, Beautiful Soup, pytest y GitHub Actions.

[Ver datos generados](./data/) · [Ver pruebas de calidad](./tests/test_data_quality.py) · [Reproducir el pipeline](#cómo-reproducirlo)

## Qué resolví con los datos

| Problema de la fuente | Decisión y resultado |
| --- | --- |
| La wiki repetía identificadores y devolvía campos con formatos inconsistentes. | Normalicé tipos y valores, conservé el primer registro de cada identificador duplicado y guardé las colisiones para auditoría. |
| Algunas recetas apuntaban a objetos sin ficha en el catálogo. | Conservé 46 recetas recuperando el nombre del objeto desde la tabla de recetas. Verifiqué por HTTP las imágenes de 43 de los 45 objetos afectados. |
| Un ingrediente puede aceptar varias alternativas, como cualquier lingote de hierro. | Modelé los grupos de ingredientes como relaciones de uno a muchos. Cada receta conserva la cantidad requerida y el grupo con los objetos que pueden satisfacerla. |
| La wiki puede devolver las recetas en un orden distinto en cada extracción. | Generé identificadores a partir del objeto resultante y del orden por contenido de sus propias recetas, para que una aplicación pueda guardar favoritos o progreso entre extracciones. |

## Qué entrega el pipeline

| Archivo | Contenido |
| --- | --- |
| [`items.json`](./data/items.json) | Catálogo de objetos con identificador, nombre, categoría y atributos del juego. |
| [`recipes.json`](./data/recipes.json) | Resultado, cantidades, ingredientes, estaciones de trabajo y condiciones de cada receta. |
| [`ingredient_categories.json`](./data/ingredient_categories.json) | Objetos válidos para cada grupo de ingredientes intercambiables. |
| [`data/audit/`](./data/audit/) | Registros de identificadores duplicados, referencias incompletas y comprobaciones de imágenes. |

Por ejemplo, la receta de *Actuation Rod* requiere diez lingotes de cualquier tipo válido del grupo `Any Iron Bar`. La receta guarda la cantidad y la referencia al grupo, y el archivo de categorías permite resolver las alternativas. [Ver receta](./data/recipes.json) · [Ver categorías](./data/ingredient_categories.json)

## Cómo funciona y cómo se valida

1. [`extract.py`](./src/extract.py) consulta las tablas de objetos y recetas de la wiki con paginación y pausas entre solicitudes. [`extract_categories.py`](./src/extract_categories.py) obtiene el mapa de ingredientes intercambiables.
2. [`process.py`](./src/process.py) limpia campos, normaliza tipos, cruza referencias y genera los JSON. [`verify_orphan_images.py`](./src/verify_orphan_images.py) verifica las imágenes de objetos sin ficha.
3. [`pytest`](./tests/test_data_quality.py) comprueba tipos, identificadores únicos, ausencia de HTML sin procesar e integridad de las referencias entre archivos. [GitHub Actions](./.github/workflows/tests.yml) ejecuta la suite automáticamente.

Algunas pruebas usan umbrales relativos para distinguir variaciones esperadas en la wiki de desviaciones que ameritan revisión. Por ejemplo, la suite emite un aviso si cambia el conteo histórico de recetas sin ficha de resultado y falla si superan el 5 % del total. [Ver decisiones de extracción](./docs/03-avance-extraccion-cargo.md) · [Ver investigación tras una actualización del juego](./docs/actualizacion-version-1-4-5-7.md)

## Cómo reproducirlo

Los JSON generados están en `data/`. Para comprobar su calidad desde la raíz del repositorio, instala las dependencias y ejecuta las pruebas.

```bash
python -m pip install -r requirements.txt
python -m pytest tests/ -q
```

<details>
<summary>Volver a extraer los datos desde la wiki</summary>

Con las dependencias instaladas, ejecuta estos comandos en orden. La extracción, el mapeo de categorías y la verificación de imágenes requieren acceso a la wiki.

```bash
python src/extract.py
python src/extract_categories.py
python src/process.py
python src/verify_orphan_images.py
python src/process.py
python -m pytest tests/ -q
```

La primera ejecución de `process.py` genera las recetas que usa el verificador de imágenes. La segunda incorpora las URL verificadas. Los archivos crudos se guardan en `data/raw/` y se generan localmente.

</details>

<details>
<summary>Cómo se identifican las recetas</summary>

El identificador tiene el formato `{resultItemId}-{n}`. El valor `n` indica la posición de la receta entre las variantes del mismo objeto, ordenadas por contenido. El identificador se mantiene si cambia el orden de las filas de la wiki o si se modifican recetas de otros objetos. Agregar, quitar o modificar variantes del mismo objeto puede cambiar su numeración.

</details>

## Fuente y licencias

Proyecto independiente basado en la [wiki oficial de Terraria](https://terraria.wiki.gg/). El código se distribuye con licencia [MIT](./LICENSE) y los datos derivados de la wiki con [CC BY-NC-SA 4.0](./ATTRIBUTION.md). La atribución incluye el tratamiento de las imágenes enlazadas.
