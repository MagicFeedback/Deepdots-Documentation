---
title: Instalación
description: Cómo instalar el SDK, qué navegadores y frameworks soporta y cómo preparar el entorno de desarrollo.
---

La versión actual es la **1.25.0**.

## Instalar el paquete

```bash
npm install @magicfeedback/popup-sdk
```

Para fijar la versión que tu equipo ha probado:

```bash
npm install @magicfeedback/popup-sdk@^1.25.0
```

El paquete incluye los tipos de TypeScript. No tiene dependencias en tiempo de ejecución.

## Navegadores

El SDK está compilado para ES2020. Estas son las versiones mínimas en las que está pensado para funcionar:

| Navegador | Mínimo | Probado |
| --- | --- | --- |
| Chrome | 90 | Sí (la suite end-to-end corre en Chromium) |
| Edge | 90 | No |
| Firefox | 90 | No |
| Safari, Safari en iOS | 14 | No |
| Samsung Internet | 15 | No |

El SDK también necesita `fetch` y `sessionStorage`. `sessionStorage` se usa para la cola de popups de salida y para mantener una sesión al recargar la página.

## Frameworks

| Framework | Soporte | Notas |
| --- | --- | --- |
| JavaScript o TypeScript sin framework | Soportado | Importa desde `@magicfeedback/popup-sdk`. |
| React 17 y posteriores | Soportado | Consulta [React](/es/popup-web/reference/react/). |
| Angular | Soportado | Consulta [Angular](/es/popup-web/reference/angular/). Usa `cspNonce` con una Content-Security-Policy estricta. |
| React Native | Soportado | Importa desde `@magicfeedback/popup-sdk/react-native`. Consulta [React Native](/es/popup-web/reference/react-native/). |
| Vue | Según el caso | Funciona en el navegador como cualquier integración sin framework. No se prueba en CI. |
| React Native Web | No soportado | En el navegador usa el punto de entrada principal. |

## Entornos

- `nodeEnv: 'production'` usa `https://api.deepdots.com`.
- `nodeEnv: 'development'` usa `https://api-dev.deepdots.com`.

## Content-Security-Policy

El SDK carga el JavaScript y el CSS de la encuesta desde `cdn.jsdelivr.net` y `unpkg.com` cuando un popup se dibuja con una versión de encuesta que no va incluida en el paquete. Permite ambos dominios en `script-src` y `style-src`, y el host de la API en `connect-src`. Consulta [Angular](/es/popup-web/reference/angular/#content-security-policy) para la lista completa y la opción `cspNonce`.

## Nota sobre SSR

En entornos sin `window` ni `document`, el SDK usa un renderizador vacío para que el renderizado del host no falle. Crea la instancia solo en el navegador (consulta [React](/es/popup-web/reference/react/) y [Angular](/es/popup-web/reference/angular/)).
