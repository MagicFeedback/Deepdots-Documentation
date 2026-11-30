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

Cada encuesta tiene una **versión de encuesta** en el Admin (*Versión del frontend de encuesta*: **latest** o una versión fijada). Cada versión de encuesta es una publicación de la aplicación de encuestas creada con una versión de `@magicfeedback/native`, el **SDK de encuestas**, que dibuja las preguntas.

Desde **SDK de popup 1.19.0**, un popup dibuja su encuesta con el SDK de encuestas de la versión asignada en el Admin, igual que la página de la encuesta, siempre que el SDK de popup soporte ese SDK de encuestas. Los SDK de popup anteriores usan siempre el SDK de encuestas que llevan incluido.

## SDK de popup

| SDK de popup | SDK de encuestas incluido | SDK de encuestas soportados | Versiones de encuesta que sigue |
|---|---|---|---|
| 1.23.1 y posteriores | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.47, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| 1.23.0 | 2.2.47 | 2.2.38, 2.2.39, 2.2.44, 2.2.47 | 3.4.1, 3.6.0 |
| 1.22.0 y 1.22.1 | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| 1.19.0 a 1.21.1 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| 1.18.0 y anteriores | 2.2.37 | Ninguno | Ninguna: siempre el SDK de encuestas incluido |

Un SDK de encuestas que no está en la lista de soportados no lo dibuja ese SDK de popup, aunque su número quede entre dos versiones soportadas.

## Versiones de encuesta

| Versión de encuesta | SDK de encuestas | Seguida por los popups (1.23.1) | Estado |
|---|---|---|---|
| 3.14.2 | 2.2.48 | Sí | Estable (latest) |
| 3.12.2 | 2.2.48 | Sí | Estable |
| 3.12.1 | 2.2.45 | No: SDK de encuestas incluido | Estable |
| 3.9.0 | 2.2.42 | No: SDK de encuestas incluido | Estable |
| 3.8.0 | 2.2.41 | No: SDK de encuestas incluido | Estable |
| 3.6.0 | 2.2.39 | Sí | Candidata (se puede fijar) |
| 3.4.1 | 2.2.39 | Sí | Candidata (se puede fijar) |
| 3.2.1 | 2.2.36 | No: SDK de encuestas incluido | Candidata |
| 3.2.0 | 2.2.36 | No: SDK de encuestas incluido | Estable |
| 3.1.0 | 2.2.35 | No: SDK de encuestas incluido | Estable |
| 3.0.0 y anteriores | No registrado | No: SDK de encuestas incluido | Estable o retirada |

Estado a 30 de noviembre de 2026, según el registro de versiones. La lista actual está en `GET https://api.deepdots.com/sdk/survey-versions` (pública, solo lectura).

## Cuándo usa el popup su SDK de encuestas incluido

El popup recurre al SDK de encuestas que lleva incluido cuando:

- la versión de encuesta asignada en el Admin usa un SDK de encuestas que el SDK de popup no soporta (ver las tablas anteriores);
- la API no envía la versión de encuesta con el popup (API anterior);
- el SDK de encuestas asignado no se puede descargar (sin red, o una Content-Security-Policy que bloquea `cdn.jsdelivr.net` y `unpkg.com`).

La encuesta sigue funcionando: se ve y se comporta como con el SDK de encuestas incluido. El JavaScript y los estilos de un SDK de encuestas siempre cambian juntos.
