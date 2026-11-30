---
title: Changelog
description: Qué ha cambiado en @magicfeedback/native desde la 2.2.31, con los cambios que pueden requerir una acción por tu parte.
---

Esta documentación cubre la **2.2.48**, la última versión en npm. Esta página recoge los cambios que un integrador puede ver, de la 2.2.32 a la 2.2.48. Las versiones anteriores están en la [documentación de la 2.2.31](https://www.npmjs.com/package/@magicfeedback/native?activeTab=versions).

## Cambios que pueden requerir una acción

- **2.2.43:** la hoja de estilos ya no da estilo a tu página. Las reglas de `h2`, `p` e `input` solo se aplican dentro de la encuesta. Si tu marcado dependía de ellas, añade tus propios estilos.
- **2.2.41:** los subtítulos de las preguntas se alinean a la izquierda por defecto. Antes tomaban la alineación de la página anfitriona.
- **2.2.37 y 2.2.39:** los errores de envío llevan un `code`. Un email no válido ahora informa `INVALID_EMAIL` en lugar de `"No response"`. Mira [Eventos de ciclo de vida](/es/surveys/guides/events/).
- **2.2.47:** las reglas de salto se comprueban en el orden que se fija en el Admin, no por fecha de creación.
- **2.2.32:** las preguntas de seguimiento necesitan una API que acepte las respuestas previas y las preguntas siguientes. Una API más antigua responde `422` y la encuesta continúa sin seguimiento.

## 2.2.48 (26 nov 2026)

- Las peticiones de seguimiento llevan `lang`, el idioma en el que se muestra la encuesta, para que el seguimiento de IA se escriba en ese idioma.
- Una matriz muestra sus filas en el idioma de la encuesta cuando la API sirve filas traducidas. Las respuestas siguen usando las filas del idioma por defecto.

## 2.2.47 (26 nov 2026)

- Las reglas de salto se comprueban en el orden fijado en el Admin. La regla "Siempre" / "En otro caso" sigue al final.
- Las palabras largas y las URL saltan de línea dentro de la tarjeta en lugar de salirse de ella.

## 2.2.46 (24 nov 2026)

- El seguimiento de una pregunta abierta se pide mientras el encuestado escribe. Siguiente ya no espera, así que no hay una pausa de cerca de un segundo.

## 2.2.45 (23 nov 2026), encuestas dinámicas

- Un campo de email en una encuesta dinámica rechaza el texto que no es una dirección de email. El mensaje viene de la nueva opción `invalidEmailMessage`.
- `total` es el máximo de preguntas que puede hacer el agente, no cuántas hará. Los eventos del contador llevan `totalIsEstimate: true` e `isDynamic: true`, para que puedas ocultar el total.

## 2.2.44 (18 nov 2026), modo oscuro

- Un Style con fondo oscuro se renderiza con una paleta oscura. Los Styles claros se ven igual que antes.
- Nueva opción `mode`: `"light"`, `"dark"` o `"auto"`, en `generate()` y `previewQuestion()`. Mira [Modo claro y oscuro](/es/surveys/guides/dark-mode/).
- Los colores son ahora tokens `--mf-*`, así que puedes sobrescribirlos. Mira [Personalización](/es/surveys/guides/customization/#valores-por-defecto-que-trae-el-sdk).

## 2.2.43 (17 nov 2026)

- La hoja de estilos por defecto se limita a la encuesta. Mira el primer punto de "Cambios que pueden requerir una acción".

## 2.2.42 (13 nov 2026), pantallas finales

- Una encuesta puede tener más de una pantalla final. `afterSubmitEvent` lleva `endScreen` (`{id, message}` o `null`).

## 2.2.41 (11 nov 2026)

- La alineación del subtítulo se puede fijar por pregunta en el Admin. Por defecto los subtítulos van a la izquierda.

## 2.2.40 (10 nov 2026)

- Las valoraciones con estrellas pueden usar el color principal de la encuesta en lugar del amarillo.
- Se admite el catalán (`ca`). Una ruta Sí/No guardada con una opción traducida ahora coincide.

## 2.2.39 (4 nov 2026), idiomas

- Cada texto que renderiza el SDK está traducido a los 24 idiomas oficiales de la UE. Mira [Idiomas](/es/surveys/guides/customization/#idiomas).
- Los campos de email informan `INVALID_EMAIL` al enviar cuando el texto no es una dirección de email.

## 2.2.38 (3 nov 2026), email

- En un campo de email, Option/Alt + 2 escribe `@`, en cualquier distribución de teclado.
- Un botón @ opcional puede ir junto al campo o dentro de él. Se configura por pregunta en el Admin.

## 2.2.37 (30 oct 2026)

- Los errores de `send()` y `finish()` son objetos `SubmitError` con un `code`: `REQUIRED`, `INVALID_EMAIL`, `SEND_FAILED` o `NO_PAGE`. Los mensajes no cambiaron.

## 2.2.36 (27 oct 2026)

- Una pregunta de elección única puede mostrar sus opciones en una fila de cajas iguales (`direction: "row"`, en el Admin).
- Las escalas numéricas pueden mostrar un texto sobre cada número. Se puede fijar la posición del texto mín/máx.

## 2.2.34 y 2.2.33 (19 y 20 oct 2026), enlaces

- `?autoadvance=true` en un enlace de encuesta envía sola una primera pregunta precargada. Mira [Avance automático](/es/surveys/guides/customization/).
- En `onLoadedEvent`, `autoAdvancing` es `true` mientras se envía esa primera página.
- Una valoración con estrellas precargada desde la URL muestra la puntuación elegida.

## 2.2.32 (16 oct 2026), preguntas de seguimiento

- La petición de seguimiento envía las respuestas previas y las preguntas que quedan, para que el seguimiento no repita ni solape nada. Necesita el cambio de API descrito arriba y no requiere cambios de código por tu parte.
