---
title: Encuestas y parámetros de URL
description: Crea, edita y comparte una encuesta, y pasa valores como un número de cliente en el enlace de la encuesta.
sidebar:
  order: 6
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Las encuestas recogen respuestas con tus propias preguntas. Las creas en el editor, compartes un enlace o las muestras en un popup, y cada respuesta llega a tu feedback.

Dónde: **Menú › Fuentes de datos › Encuestas** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Quién puede hacerlo: todas las personas cuyo rol tiene **Integraciones y encuestas** ven la lista. Para crear necesitas **Crear**, y para editar necesitas **Editar** en esa fila del rol (**Menú › Ajustes › Usuarios**).

## Crea una encuesta

1. Haz clic en **Nueva encuesta**.
2. Escribe el **Nombre de la encuesta** y haz clic en **Crear**. Se abre el editor.
3. En **Preguntas**, añade preguntas. El selector agrupa los tipos: **Texto e imagen** (**Texto corto**, **Texto largo**), **Opción** (**Selección única**, **Selección múltiple**, **Desplegable**, **Si / No**, **Imagen**), **Calificaciones** (**Calificación emoji**, **Calificación numérica**, **Calificación estrellas**, **Deslizador**), **Otro** (**Número**, **Fecha**, **Correo electrónico**, **Consentimiento**, **Nombre y correo electrónico**, **Página de información**) y **Clasificaciones** (**Lista de prioridades**, **MaxDiff**, **Sistema de puntos**, **Matriz**).
4. Usa **Flujo de trabajo** para la lógica condicional entre páginas.
5. Haz clic en **Guardar**. **Más opciones de guardado** tiene **Guardar y salir** y **Guardar y probar**.

**Ayúdame a crear encuestas con IA** escribe preguntas a partir de una descripción corta.

## Ajustes y temas

La pestaña **Ajustes** tiene **Detalles de la encuesta** (nombre, descripción, **Idiomas de la encuesta**), **Estilo de la encuesta**, **Progreso**, **Respuestas**, **Enlaces y redirecciones de la encuesta** y **Estilo de la pestaña del navegador**.

Para reutilizar un aspecto, elige un tema guardado en **Estilo de la encuesta** (**Tema:**). Gestiona los temas con **Temas** en la página Encuestas.

## Comparte la encuesta

En la lista, abre **⋯** en la fila de la encuesta:

* **Copiar enlace** copia el enlace de la encuesta.
* **Compartir** muestra el enlace y te deja rellenar respuestas por adelantado (mira más abajo).
* **Configuración** muestra el código para insertar la encuesta. Para desarrolladores, consulta el [SDK de Surveys](/es/surveys/).

**Vista previa** abre la encuesta en modo demo: las respuestas que des ahí no se guardan. Para mostrar la encuesta en tu web o tu app, usa un [popup](/es/platform/guides/popups/).

El enlace acepta respuestas en cuanto guardas la encuesta.

## Parámetros de URL y metadatos ocultos

Añade tus propios valores al final del enlace de la encuesta, por ejemplo `?customer=12345&store=north`. La persona que responde no los ve.

* Cada parámetro se guarda con la respuesta como metadato, con el nombre `query-` más el nombre del parámetro, por ejemplo `query-customer` con el valor `12345`.
* Para verlo, abre la encuesta, ve a **Feedback**, abre una respuesta y haz clic en su pestaña **Metadatos**.
* Un parámetro con el mismo nombre que la referencia de una pregunta rellena esa pregunta por adelantado. En **Compartir**, elige la pregunta en **Preguntas**, elige un **Valor** y haz clic en **Agregar**: el enlace se actualiza.
* `?lang=` con un código de idioma abre la encuesta en ese idioma.

Para aceptar una respuesta por cliente, activa **Una respuesta por enlace** en **Ajustes › Respuestas** y escribe el parámetro en **Parámetro de URL**, por ejemplo `orderId`. Cada valor de ese parámetro puede responder una vez.

## Edita, pausa o elimina

Desde la fila: **Editar encuesta**, **Ver resultados**, y en **⋯**: **Duplicar**, **Pausar análisis**, **Eliminar**.

## Conviene saber

* Las respuestas enviadas mientras el análisis está en pausa se guardan, pero no se analizan. Al reanudar, marca **Analizarlas** para analizarlas también. Cuenta para tu límite mensual de análisis.
* **Una respuesta por enlace** solo cuenta las respuestas terminadas después de activarlo. El nombre del parámetro no distingue mayúsculas y minúsculas.
* Los valores de los parámetros se pueden añadir como columnas en las exportaciones del panel: elígelos en **Metadatos para añadir como columnas** (solo Filas o Columnas).
* El enlace copiado ya contiene `?project=...`. Añade tus propios parámetros con `&`.
