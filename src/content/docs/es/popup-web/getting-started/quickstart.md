---
title: Quickstart
description: Pon el SDK a funcionar en tu producto en tres pasos.
---

Tus popups, triggers y segmentación viven en Deepdots y se cargan en tiempo de ejecución. Solo tienes que montar el SDK, darle tu app key y arrancarlo.

## 1. Obtén tu app key

En Deepdots, abre **Integrations**, abre tu app y abre sus ajustes. Copia la **SDK key** que aparece debajo de Install.

Esta única clave hace tres cosas: envía la analítica, carga los popups de la app y vincula a los usuarios registrados como contactos.

## 2. Instalación

```bash
npm install @magicfeedback/popup-sdk@^1.25.0
```

`key` necesita la versión **1.25.0** o posterior. Las versiones anteriores solo aceptan las [claves antiguas](#cambiar-desde-las-claves-antiguas).

## 3. Inicialización y auto-launch

```ts
import { DeepdotsPopups } from '@magicfeedback/popup-sdk';

const popups = new DeepdotsPopups();

popups.init({
  key: 'YOUR_APP_KEY',     // the SDK key from your app's settings
  userId: 'customer-123',  // optional, your id for the signed-in user
});

popups.autoLaunch();
```

Con esto basta para que los popups aparezcan en los momentos configurados en Deepdots. ¿Usas React Native? Consulta [React Native](/es/popup-web/reference/react-native/): mismo paquete, misma `key`.

## 4. (Opcional) Indica a Deepdots quién es el usuario

Hay tres tipos de información de usuario. Usa solo lo que necesites.

| Qué | Cómo | Qué hace |
| --- | --- | --- |
| Id de usuario | `userId` en `init()`, o [`setUserId(id)`](/es/popup-web/reference/api/#setuseriduserid-y-endsession) al iniciar sesión. `setUserId()` sin id al cerrar sesión. | Vincula las sesiones de la persona entre dispositivos y la convierte en contacto de la app. Sin él, el SDK usa un id anónimo por dispositivo. |
| Campos de contacto | `contactAttributes` en `init()`, o [`setContactAttributes(attributes)`](/es/popup-web/reference/api/#setcontactattributesattributes). Necesita un id de usuario. | Rellena el contacto del usuario en Deepdots. `name`, `lastname`, `email`, `phone`, `address`, `city`, `state` y `postalCode` van a los campos propios del contacto; cualquier otra clave se convierte en campo personalizado. Se guarda en Deepdots, así que los popups pueden segmentar o excluir por ellos. Consulta [Campos del contacto y campos personalizados](/es/popup-web/reference/api/#campos-del-contacto-y-campos-personalizados). |
| Atributos de analítica | [`setUserAttributes(attributes)`](/es/popup-web/reference/api/#setuserattributesattributes) después de `init()`. | Dimensiones para separar tu analítica, como plan o sector. Solo viven en memoria: vuelve a fijarlos tras cada arranque y después de `setUserId()`. |

```ts
popups.init({
  key: 'YOUR_APP_KEY',
  userId: 'customer-123',
  contactAttributes: { email: 'ana@example.com', name: 'Ana', plan: 'premium' },
});
popups.setUserAttributes({ plan: 'premium', sector: 'retail' });

// Más tarde, al iniciar y cerrar sesión
popups.setUserId('customer-123');
popups.setUserId();
```

Envía datos personales solo cuando lo permitan tu política de privacidad y el consentimiento del usuario. `setTrackingEnabled(false)` detiene todos los envíos.

## 5. (Opcional) Suscríbete a los eventos

Si quieres registrar las interacciones con los popups en tu analítica, suscríbete a los eventos del SDK.

```ts
popups.on('popup_shown', (event) => analytics.track('popup_shown', event));
popups.on('survey_completed', (event) => analytics.track('survey_completed', event));
```

## 6. (Opcional) Lanza un evento de negocio

Si alguno de tus popups en Deepdots está configurado con un **trigger de tipo event**, lanza ese evento desde tu código cuando se cumpla la condición de negocio.

```ts
popups.triggerEvent('checkout_completed');
```

Consulta [Triggers](/es/popup-web/guides/triggers/) para la lista completa de tipos de trigger y ejemplos de código.

## Cambiar desde las claves antiguas

Antes de la 1.25.0, el SDK pedía dos juegos de claves: `apiKey` para popups y contactos, y `analytics: { publicKey, integration }` para la analítica. Siguen funcionando, así que no tienes que cambiar nada.

Al pasar a `key`, **elimina `apiKey` y `analytics`**. Si los dejas, cada clave antigua gana a `key` en su parte y la app sigue usando su configuración anterior.

```ts
// Antes
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
});

// Después
popups.init({ key: 'YOUR_APP_KEY' });
```

## Y ya está

No deberías necesitar definir payloads de popup en código. Popups, copys, triggers, cooldowns y segmentación por ruta se gestionan en Deepdots.
