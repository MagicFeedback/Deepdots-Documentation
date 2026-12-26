---
title: Integraciones
description: Conecta una fuente que trae feedback a tu producto, mira sus resultados, edítala, pausa su análisis o su importación.
sidebar:
  order: 8
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Una integración es una fuente que trae feedback a un producto: tu app o tu web, una herramienta de soporte, una web de reseñas, una carpeta de archivos o un almacén de datos. Las encuestas tienen su propia página: consulta [Encuestas](/es/platform/guides/surveys/).

Dónde: **Menú › Fuentes de datos › Integraciones** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Quién puede hacerlo: todas las personas cuyo rol tiene **Integraciones y encuestas** ven la lista. Para añadir necesitas **Crear**, para editar y pausar necesitas **Editar**, y para eliminar necesitas **Eliminar** en esa fila del rol.

## Añade una fuente

1. Haz clic en **Nueva integración**. Se abre la página **Agregar datos**.
2. Busca la fuente con **Buscar fuentes**.
3. En su tarjeta:
   * **Conectar** primero inicia tu sesión en ese servicio. Cuando esté conectado, haz clic en **Agregar datos**. **Reconectar** renueva el inicio de sesión.
   * **Agregar datos** abre directamente el formulario de configuración.
4. Rellena el formulario: **Nombre**, **Descripción**, el producto y los campos propios de la fuente.
5. Haz clic en **Guardar**.

Las tarjetas vienen de las fuentes disponibles para tu proyecto. Incluyen:

* **App o web**: tu web, tu app web o tu app móvil. Añade analítica, popups, contactos y objetivos.
* Herramientas de atención al cliente, CRM y otras: Zendesk, Dixa, Puzzel, Herodesk, ServiceNow, Salesforce, HubSpot, Gong, Outlook, Email, Slack y Power BI. Microsoft Teams conecta el asistente a Teams y no recoge feedback: su tarjeta muestra **Pasos de instalación**.
* Llamadas: llamadas de Zendesk y Dixa, y tus propios archivos de audio.
* Reseñas y redes sociales: Trustpilot, Google Maps, Apple App Store, Google Play, G2, Booking.com, Opiniones Verificadas, Steam, Reddit, YouTube, TikTok, y grupos y páginas de Facebook.
* Encuestas de otras herramientas: Qualtrics.
* Archivos y datos: archivos CSV, Google Cloud Storage, Amazon S3, SFTP, BigQuery, Snowflake, Databricks y Amplitude (solo audiencias).
* Exportaciones: Medallia y Sprinklr reciben tu feedback analizado. No recogen feedback.

## Mira una integración

Haz clic en la fila, o en **Ver resultados**. La mayoría de las integraciones tienen estas pestañas:

* **Resultados**: respuestas por pregunta, cuando la fuente tiene preguntas.
* **Feedback**: todas las respuestas. Abre una para ver sus detalles y sus **Metadatos**.
* **Métricas**: las métricas que produce esta fuente y los KPI que las usan.

Una **App o web** tiene sus propias pestañas: **Resumen**, **Audiencias**, **Objetivos**, **Feedback**, **Popups**, **Contactos** y **Explorar**. Las integraciones de almacenamiento, SFTP y Amplitude tienen una página propia.

## Edita una integración

1. Haz clic en **Editar integración** en la fila.
2. Cambia los campos y haz clic en **Guardar**.

En **⋯**, **Asignar** vincula métricas a la integración.

## Pausa o desactiva

1. Abre **⋯** en la fila y haz clic en **Pausar análisis**.
2. Confirma en **Pausar el análisis?**.

El feedback nuevo se sigue guardando, pero no se analiza. La fila muestra **Análisis en pausa**. Haz clic en **Reanudar análisis** para empezar de nuevo. Si llegó feedback durante la pausa, puedes marcar **Analizarlas** para analizarlo también. Cuenta para tu límite mensual de análisis.

En Google Cloud Storage y Amazon S3, **Pausar** detiene la importación de archivos: esperan en el bucket y se importan cuando reanudas. En Amplitude, detiene la importación de audiencias.

### Detén la importación

Las fuentes que se importan cada día (por ejemplo webs de reseñas, tiendas de apps, herramientas de atención al cliente y CRM) también tienen **Pausar sincronización** en **⋯**. La importación diaria se detiene y la fila muestra **Sincronización pausada**. No se elimina nada. Haz clic en **Reanudar sincronización** para volver a importar desde la siguiente ejecución diaria. **Pausar análisis** y **Pausar sincronización** funcionan por separado.

Para quitar una fuente, haz clic en **Eliminar** en **⋯**.

## Conviene saber

* El feedback guardado mientras el análisis está en pausa solo se analiza si marcas **Analizarlas** al reanudar.
* Pausar una app o una web también detiene la actualización de su analítica.
* **Ejecutar analítica** en **⋯** inicia una ejecución de analítica para una app o una web. Necesita un rol que también pueda crear research.
* Para exportar el feedback de una fuente, consulta [Exportaciones](/es/platform/guides/exports/).
