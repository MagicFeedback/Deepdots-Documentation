---
title: Modo claro y oscuro
description: Styles oscuros y enlaces de survey que siguen al dispositivo del visitante.
---

Los surveys toman sus colores del **Style** (Admin › survey › Settings › **Survey styling**).

## Styles oscuros

Cuando los colores del Style son oscuros (el fondo de la caja, o el de la página si no hay color de caja), el survey pasa a texto claro por sí solo: preguntas, respuestas, campos, botones y pantalla final. Un botón de marca claro sobre una tarjeta oscura lleva texto oscuro.

## Colores oscuros opcionales

En **Survey styling** los campos de color tienen dos pestañas, **Light** y **Dark (optional)**. Rellena la pestaña Dark cuando el survey se muestre en los dos modos:

- Un campo oscuro vacío usa el color claro.
- Un color claro en un campo oscuro se ignora (se usa un oscuro por defecto) y el Admin avisa.

Quién elige el modo:

| Dónde | Modo |
|---|---|
| Enlace del survey | El dispositivo del visitante (`prefers-color-scheme`). Añade `?mode=dark` o `?mode=light` al enlace para forzar uno. |
| SDK de popups | Su propia opción `appearance`. El SDK de popups la pasa a este SDK. |

Sin colores oscuros no se fuerza nada: decide el Style, como hasta ahora.

## En el SDK

Desde la 2.2.44, el SDK elige la paleta para cada contenedor de encuesta:

- Un Style con fondo oscuro (`boxBackgroundColor`, o `backgroundColor` si no hay caja) se renderiza con una paleta oscura. Los Styles claros se ven igual que antes.
- El contenedor recibe `data-mf-mode="dark"` (o `"light"`), y la hoja de estilos por defecto cambia cada token de color `--mf-*` por su versión oscura.
- El bloque opcional `dark` del Style (las mismas claves que el Style) define la tarjeta, las cajas de respuesta y los colores de marca en modo oscuro. Sin él, se usan los tokens oscuros por defecto.

Fuerza la paleta con la opción `mode`. Funciona en `generate()` y en `previewQuestion()`:

```ts
await form.generate("survey-root", {
  mode: "dark", // "light" | "dark" | "auto" (por defecto: sigue al Style)
});
```

Usa `mode` cuando tu app tenga su propio tema claro y oscuro y el survey deba seguirlo.

Para cambiar los colores, sobrescribe los tokens en el contenedor del survey, no en `:root`. Los tokens oscuros se fijan en el contenedor, así que un cambio en `:root` no les llega. Mira [Valores por defecto](/es/surveys/guides/customization/#valores-por-defecto-que-trae-el-sdk).
