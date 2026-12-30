---
title: Instalación
description: Añade @magicfeedback/native a tu proyecto.
---

El Deepdots Surveys SDK se publica en npm como `@magicfeedback/native`. Esta documentación cubre la versión **2.2.48**, la última en npm. Para instalar exactamente esa versión, ejecuta:

```bash
npm install @magicfeedback/native@2.2.48
```

Mira el [Changelog](/es/surveys/reference/changelog/) para ver qué ha cambiado desde la 2.2.31.

## Instalación

```bash
npm install @magicfeedback/native
```

O con yarn / pnpm:

```bash
yarn add @magicfeedback/native
pnpm add @magicfeedback/native
```

## Importa la hoja de estilos

El SDK incluye una hoja de estilos por defecto. Impórtala una vez en el punto de entrada de tu app, o cárgala desde tu CDN en HTML plano.

### Bundler (Vite, Webpack, Next.js, etc.)

```ts
import "@magicfeedback/native/dist/styles/magicfeedback-default.css";
```

### HTML plano

```html
<link
  rel="stylesheet"
  href="./node_modules/@magicfeedback/native/dist/styles/magicfeedback-default.css"
/>
```

La hoja de estilos es necesaria para que la encuesta se renderice correctamente. Puedes sobrescribir su apariencia por completo con [variables CSS](/es/surveys/guides/customization/).

## Requisitos de navegador

Este SDK es **solo para navegador**. Depende de `window`, `document`, `navigator` y `localStorage`. No lo llames durante SSR — envuélvelo en un componente client-only o ejecútalo dentro de `useEffect` (React) u `onMount` (Svelte/Vue).

Para React Native, mira la [referencia de React Native](/es/surveys/reference/react-native/).

## Verificar la instalación

```ts
import magicfeedback from "@magicfeedback/native";

magicfeedback.init({ env: "dev", debug: true });
console.log("Deepdots Surveys SDK initialized");
```

Si ves la línea de log sin errores, estás listo para renderizar un formulario — pasa al [Quickstart](/es/surveys/getting-started/quickstart/).
