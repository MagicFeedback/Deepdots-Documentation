---
title: Feedback
description: Lee y busca todas las respuestas que recibes, fíltralas y mira qué encontró el análisis en cada una.
sidebar:
  order: 19
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

La página Comentarios lista todas las respuestas que recibes, de todas las fuentes, una a una. Junto a cada respuesta ves lo que el análisis encontró en ella: problemas, elogios, temas y métricas.

Dónde: **Menú › Fuentes de datos › Comentarios** ([app.deepdots.com/feedback](https://app.deepdots.com/feedback))

Quién puede hacerlo: todas las personas que pueden ver feedback.

## Qué hay en la página

* Tarjetas con los totales para tus filtros: **Comentarios**, **Problemas**, **Elogios** y tu KPI principal, cada uno con su cambio en los últimos 30 días.
* Una **Línea de tiempo** de los tres en el tiempo. Cambia entre **Total** y **Por fuente de datos**.
* La lista, en tres pestañas: **Comentarios** (las respuestas), **Problemas** y **Elogios** (lo que el análisis encontró en ellas). Cada pestaña muestra su recuento.

El producto de arriba a la derecha de la página decide qué feedback ves. Consulta [Proyectos, productos y filtros](/es/platform/guides/filters-and-selectors/).

## Lee la lista

En la pestaña **Comentarios**, cada fila es una respuesta:

| Columna | Qué muestra |
|---|---|
| **Fecha** | Cuándo dio el cliente el feedback. |
| **Fuente** | La encuesta o la integración de la que vino. |
| **Estado** | En qué punto está el análisis: **En cola**, **Procesando**, **Procesado**, **Parcial** o **Error**. |
| **Calidad** | Lo útil que es la respuesta: baja, media o alta. Pasa el ratón por encima para ver por qué. |
| **Resumen** | Un resumen corto de la respuesta. |
| **Problemas**, **Elogios**, **Métricas** | Cuántos de cada uno encontró el análisis en ella. |

En las pestañas **Problemas** y **Elogios**, cada fila es un problema o un elogio, con su **Fecha**, su nombre, la **Cita del cliente** de la que viene y su **Fuente**.

**Parcial** significa que el análisis terminó pero falta una parte, como el resumen o los problemas. Usa **Regenerar** para completarlo.

## Busca y filtra

1. Escribe en el buscador. En **Comentarios** busca en el título, el resumen y lo que escribió el cliente (respuestas de encuestas, transcripciones de llamadas y reseñas; no tickets de soporte). Sin fechas elegidas, la búsqueda cubre los últimos 90 días, hasta hoy; borra las fechas para buscar en todo. En **Problemas** y **Elogios** busca en su nombre y su motivo.
2. Elige el rango de fechas, **Fuente de datos** y **Métricas** en la barra de filtros. Las métricas favoritas también aparecen como filtros propios.
3. Para más, abre el menú **⋯** y haz clic en **Más filtros**: **Estado**, **Calidad** y, en la pestaña **Comentarios**, también **Completado** (solo respuestas de encuestas terminadas) y un número mínimo y máximo de **Problemas** y **Elogios**. Haz clic en **Guardar** para aplicarlos.

El menú **⋯** también tiene **Filtros guardados**, **Restablecer**, **Copiar enlace** y **Exportar tabla**.

## Qué añade el análisis a cada respuesta

Cada respuesta se lee cuando llega. El análisis añade:

* **Problemas**: lo que le salió mal al cliente, cada uno con un motivo y las palabras del propio cliente.
* **Elogios**: lo que le gustó al cliente, de la misma forma.
* **Temas**: cada problema y cada elogio se clasifica en uno o más temas de tu [árbol de temas](/es/platform/guides/topic-tree/).
* **Métricas**: los valores leídos de la respuesta o enviados por la fuente, como una tienda, un plan o una puntuación. Consulta [Métricas y KPI](/es/platform/guides/metrics-and-kpis/).
* Un **Resumen** y un nivel de **Calidad**.

Esto es lo que cuentan el [Explorador](/es/platform/guides/explorer/), los dashboards, las [Señales](/es/platform/guides/signals/) y las [Oportunidades](/es/platform/guides/opportunities/).

## Abre una respuesta

Haz clic en una fila de cualquier pestaña. La respuesta se abre en un panel a la derecha:

1. Arriba: la fuente y **Fuente original**, un enlace a la respuesta en la herramienta de la que vino, cuando lo hay.
2. **Detalles**: el **Estado**, la **Calidad** y las fechas. Haz clic para abrirlo.
3. **Resumen** y **Texto original**: la respuesta tal como la escribió el cliente. En una encuesta, cada pregunta con su respuesta. En una llamada, la **Transcripción**.
4. Pestañas con lo encontrado: **Problemas**, **Elogios**, **Métricas**, **Metadatos** (los datos extra enviados con la respuesta), y **Perfil** o **Recorrido** cuando la fuente los envía.

Cada problema y cada elogio muestra sus temas y la cita del cliente. **Ver el original** muestra la cita en el idioma del cliente. Los pulgares de al lado nos dicen si el análisis acertó o se equivocó.

Con una respuesta abierta, **Copiar enlace** da un enlace que abre esa misma respuesta.

## Exporta

1. Abre el menú **⋯** y haz clic en **Exportar tabla**.
2. Elige el formato:
   * **CSV Excel**: elige **Comentarios**, **Problemas**, **Elogios** o más de uno. Recibes un archivo Excel con una hoja para cada uno.
   * **PDF**: la página tal como la ves.
3. Haz clic en **Exportar**.

El archivo Excel sigue los filtros de la página. Para exportar todas las respuestas de una fuente, consulta [Exportaciones](/es/platform/guides/exports/).

## Conviene saber

* Las respuestas nuevas muestran **En cola** o **Procesando** hasta que termina el análisis. Sus problemas y elogios aparecen cuando está **Procesado**.
* Las respuestas pueden estar en cualquier idioma. Los problemas, los elogios y los resúmenes se muestran en el idioma de tu producto.
* Los filtros guardados se guardan en tu navegador. No te siguen a otro ordenador.
* En **Detalles**, las personas que pueden editar feedback ven **Regenerar**, y las que pueden eliminarlo ven **Eliminar**. **Regenerar** vuelve a analizar esa respuesta, sin coste extra y sin contar para tu límite mensual de análisis. Eliminar no se puede deshacer.
