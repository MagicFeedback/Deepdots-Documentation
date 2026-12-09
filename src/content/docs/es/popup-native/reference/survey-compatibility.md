---
title: Compatibilidad de versiones de encuesta
description: Con qué SDK de encuestas pinta cada SDK de popup y qué versiones de encuesta asignadas en el Admin sigue.
sidebar:
  hidden: true
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Cada encuesta tiene una **versión de encuesta** en el Admin (*Versión del frontend de la encuesta*: **latest** o una versión fijada). Cada versión de encuesta es una release de la app de encuestas construida con una versión de `@magicfeedback/native`, el **SDK de encuestas** que dibuja las preguntas.

Desde el **nativo 0.7.11**, un popup dibuja su encuesta con el SDK de encuestas de la versión asignada en el Admin, igual que lo hace la página de la encuesta, siempre que el SDK de popup soporte ese SDK de encuestas. Las versiones anteriores siempre usan el SDK de encuestas que llevan incluido.

:::note
El nativo 0.7.10 se etiquetó pero nunca se publicó. Actualiza las apps nativas de 0.7.9 directamente a 0.7.11.
:::

## SDK de popup

| SDK de popup | SDK de encuestas incluido | SDK de encuestas soportados | Versiones de encuesta que sigue |
|---|---|---|---|
| Nativo 0.7.15 y 0.8.0 (Android, iOS) | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| Nativo 0.7.14 | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| Nativo 0.7.13 | 2.2.44 | 2.2.38 a 2.2.44 | 3.4.1, 3.6.0 |
| Nativo 0.7.11 y 0.7.12 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| Nativo 0.7.9 y anteriores | 2.2.31 (0.7.9) | Fijo | Ninguna: siempre el SDK de encuestas incluido |

La hoja de estilos de la encuesta que el web view carga en el nativo 0.7.14 es la de `@magicfeedback/popup-sdk` 1.22.0.

## Versiones de encuesta

| Versión de encuesta | SDK de encuestas | Seguida por los popups nativos 0.7.14 | Estado |
|---|---|---|---|
| 3.14.2 | 2.2.48 | No: SDK de encuestas incluido | Estable (latest) |
| 3.12.2 | 2.2.48 | No: SDK de encuestas incluido | Estable |
| 3.12.1 | 2.2.45 | No: SDK de encuestas incluido | Estable |
| 3.9.0 | 2.2.42 | No: SDK de encuestas incluido | Estable |
| 3.8.0 | 2.2.41 | No: SDK de encuestas incluido | Estable |
| 3.6.0 | 2.2.39 | Sí | Candidata (se puede fijar) |
| 3.4.1 | 2.2.39 | Sí | Candidata (se puede fijar) |
| 3.2.1 | 2.2.36 | No: SDK de encuestas incluido | Candidata |
| 3.2.0 | 2.2.36 | No: SDK de encuestas incluido | Estable |
| 3.1.0 | 2.2.35 | No: SDK de encuestas incluido | Estable |
| 3.0.0 y anteriores | No registrado | No: SDK de encuestas incluido | Estable u obsoleta |

Estado según el registro de versiones del 30 de noviembre de 2026. La lista actual, con el estado de cada versión de encuesta, está en `GET https://api.deepdots.com/sdk/survey-versions` (público, solo lectura).

Las versiones de encuesta que usan el SDK de encuestas 2.2.45 o posterior, como la más reciente, no las soporta el nativo 0.7.14. Los popups de esas encuestas usan el SDK de encuestas incluido, el 2.2.44. La encuesta sigue funcionando, pero con los cambios de la versión incluida, no con los de la versión asignada.

## Cuándo usa el popup su SDK de encuestas incluido

El popup usa el SDK de encuestas que lleva incluido cuando:

- la versión de encuesta asignada en el Admin usa un SDK de encuestas que el SDK de popup no soporta (ver la tabla anterior);
- la API no envía la versión de encuesta con el popup (API antigua);
- el SDK de encuestas asignado no se puede descargar (sin red, o una Content-Security-Policy que bloquea `cdn.jsdelivr.net` y `unpkg.com`).

La encuesta sigue funcionando: se ve y se comporta como el SDK de encuestas incluido. El JavaScript y los estilos de un SDK de encuestas siempre cambian a la vez.
