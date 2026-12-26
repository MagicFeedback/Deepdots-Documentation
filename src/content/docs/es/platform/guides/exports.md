---
title: Exportaciones
description: Descarga las respuestas de una encuesta o una integración en CSV o Google Sheets, o guarda una página en PDF.
sidebar:
  order: 9
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Puedes sacar tus respuestas de la plataforma como un archivo CSV o una hoja de Google Sheets, y guardar las páginas de resultados en PDF.

Dónde: **Menú › Fuentes de datos › Encuestas** o **Menú › Fuentes de datos › Integraciones** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Quién puede hacerlo: todas las personas cuyo rol puede ver **Integraciones y encuestas**.

## Exporta todo de una fuente

1. Abre **⋯** en la fila de la encuesta o la integración y haz clic en **Exportar**.
2. En **Exportar datos**, rellena el **Nombre** y el **Formato**: **CSV Excel** o **Google Sheets**.
3. En **Cómo mostrar las preguntas y respuestas**, elige **Filas** o **Columnas**. Google Sheets también ofrece **Pivot (Preguntas en columnas y respuestas en filas)**.
4. Opcional: elige métricas para añadirlas como columnas en **Qué métricas desea mostrar?**, y marca **Usar solo feedbacks completados**.
5. Haz clic en **Exportar**.

Esta exportación incluye todas las respuestas de la fuente, sin filtro de fechas.

## Exporta un periodo o una vista filtrada

1. Abre la encuesta o la integración y ve a **Resultados**.
2. Elige el periodo y los filtros de respuesta en la página.
3. Haz clic en **Exportar resultados** y elige **PDF**, **CSV Excel** o **Google Sheets**.
4. Para CSV, **Resultados** da los totales por respuesta en lugar de una línea por cada respuesta recibida.
5. Haz clic en **Exportar**.

Los archivos CSV y Google Sheets siguen el periodo y los filtros de la página. El PDF es la página de Resultados tal como la ves.

## Qué obtienes

* **CSV Excel** descarga un archivo CSV que se abre en Excel.
* **Google Sheets** crea una hoja nueva, la comparte con tu correo y la abre en una pestaña nueva. Con **Pivot**, la hoja tiene una segunda pestaña con los valores numéricos.
* **PDF** guarda la página tal como la ves.

## Otras exportaciones en PDF

**Explorador** y **Paneles de control** tienen **Exportar PDF** en su menú. **Señales** y **Oportunidades** también se exportan en PDF.

## Conviene saber

* **Filas**, **Columnas** y **Pivot** solo incluyen las respuestas cuyo análisis ha terminado. Puede faltar una respuesta enviada hace unos minutos. Las respuestas recibidas mientras el análisis de una integración está en pausa no aparecen en el panel ni en las exportaciones, salvo que elijas analizarlas al reanudar.
* Un CSV desde el menú de la fila, o con **Resultados** elegido, llega por un enlace de descarga que funciona durante 24 horas.
* Los valores que se pasan en el enlace de la encuesta (parámetros de URL) se pueden añadir como columnas en **Filas** y **Columnas**: elígelos en **Metadatos para añadir como columnas**. Cada uno añade dos columnas, su nombre y su valor. La opción solo aparece cuando la encuesta los tiene. También los ves en la pestaña **Metadatos** de cada respuesta.
* Las fuentes sin feedback, como Google Cloud Storage, Amazon S3 y Amplitude, no tienen **Exportar**.
* La página **Comentarios** de **Menú › Fuentes de datos** exporta desde **⋯** › **Exportar tabla**: consulta [Feedback](/es/platform/guides/feedback/).
