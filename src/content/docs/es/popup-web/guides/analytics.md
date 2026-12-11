---
title: Analítica
description: Analítica de comportamiento automática y tracking de eventos propios con el SDK de popups web de Deepdots.
---

El SDK de popups web de Deepdots incluye una capa de analítica integrada que recoge datos de comportamiento de tus usuarios y los envía a una integración dedicada en tu espacio de Deepdots. Así puedes medir el engagement, los patrones de navegación y los eventos críticos de negocio sin añadir otra herramienta de analítica.

## Configuración

Pasa tu app `key` a `init()` (1.25.0 o posterior). La misma clave que carga los popups también envía la analítica. La encuentras en Deepdots: abre **Integrations**, abre tu app, abre sus ajustes y copia la **SDK key**.

```ts
import { DeepdotsPopups } from '@magicfeedback/popup-sdk';

const popups = new DeepdotsPopups();
popups.init({ key: 'YOUR_APP_KEY' });
```

Sin `key` (ni las claves `analytics` antiguas), el SDK funciona en **modo dry-run**: no se envía nada, y con `debug: true` cada payload de evento se imprime en consola.

Antes de la 1.25.0, la analítica tenía sus propias claves. Siguen funcionando, y si las pasas ganan a `key`, así que elimínalas al cambiar:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: {
    publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY',
    integration: 'YOUR_INTEGRATION_ID',
  },
});
```

:::tip
Omitir `key` y `analytics` es seguro durante el desarrollo: con `debug: true`, el modo dry-run imprime en consola cada payload exactamente como se enviaría, para que puedas verificar los datos antes de activarlo en producción.
:::

:::note[La analítica no se envía desde localhost por defecto]
En `localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0` y `::1` la analítica se queda en modo dry-run aunque tengas `analytics` configurado (desde la **1.23.0**). Tus pruebas en local no llegan a tu proyecto de producción. Los popups, las encuestas y las respuestas funcionan igual. Para enviar analítica desde localhost, por ejemplo para comprobar la integración contra DEV, pasa `trackLocalhost: true`.
:::

---

## Datos automáticos

Los siguientes datos se recopilan **sin ningún código adicional** mientras el SDK esté inicializado:

| Dato | Cómo | Dónde aparece |
| --- | --- | --- |
| Vistas de pantalla (`deepdots_page_view`) | History API (pushState / popstate / hashchange) | Eventos |
| Tiempo activo de engagement (`deepdots_user_engagement`) | Listener de `visibilitychange` | Eventos |
| Identidad persistente del usuario (`user_id`) | Generada en la primera visita, guardada en `localStorage` | Metadata |
| Tipo de dispositivo | Calculado a partir del User-Agent (mobile / tablet / desktop) | Contexto |
| User agent | `navigator.userAgent` | Contexto |
| Idioma (`deepdots_language`) | Detectado automáticamente (ver [Detección de idioma](#detección-de-idioma)) | Contexto |
| Versión de la app | `appVersion` pasado en `init()` | Contexto |

Cada flush (pestaña oculta, página cerrada o `flushAnalytics()` manual) envía los eventos acumulados como un lote. El backend agrupa los lotes por sesión para que veas una única línea de tiempo por visita de usuario, no un registro por flush.

:::note[React Native]
En React Native la History API no está disponible. Desde NEXT_WEB, `useDeepdotsNavigation(ref)` sigue React Navigation por ti; si no, usa [`setScreen(name)`](#react-native) para reportar la navegación manualmente. El SDK sigue el `AppState` de la app por sí mismo, así que no hay nada que conectar para el ciclo de vida (ver [React Native](#react-native)).
:::

### Detección de idioma

El idioma que se reporta en el contexto de analítica, enviado como `deepdots_language` en el metadata del Feedback, se resuelve **automáticamente**, en este orden:

1. El `language` pasado a `init()`: una etiqueta [BCP-47](https://www.rfc-editor.org/info/bcp47) explícita, como `'es-ES'`. Úsalo cuando tu app tiene su propio i18n y quieres forzar el idioma reportado.
2. `navigator.language`: el idioma del navegador (web).
3. El locale de `Intl` (`Intl.DateTimeFormat().resolvedOptions().locale`): el recurso de respaldo cuando `navigator.language` no está disponible. Es lo que hace que la detección funcione en **React Native con Hermes**, donde `navigator.language` no existe.
4. Si nada de lo anterior resuelve, el campo se omite.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
  language: 'es-ES', // opcional: fuerza el idioma de analítica; se detecta si se omite
});
```

:::note
Es el idioma de los metadatos de la **integración de analítica**, no el de los metadatos de identidad de la encuesta. A diferencia de la navegación y el ciclo de vida, la detección de idioma no necesita código del host en React Native: el recurso `Intl` se encarga.
:::

El idioma resuelto es también el que se compara con la segmentación de popups por idioma (`segments.lang`), así que fijar `language` explícitamente fija ambos a la vez. En React Native esto requiere **1.1.8 o posterior**: ver [React Native → Segmentos de idioma](/es/popup-web/reference/react-native/#segmentación-por-idioma).

---

## Sesiones

Una sesión es una visita continua. El SDK genera un id de sesión al abrirla y lo envía con cada lote; el backend agrupa los lotes por ese id, así que una visita se lee como una sola línea de tiempo en lugar de un registro por flush. Cada sesión se convierte en un feedback en Deepdots.

Ambos extremos de una sesión se señalizan de forma explícita:

- **`deepdots_session_start`**: al abrir cada sesión, con un parámetro `reason` que indica por qué se abrió: `cold_start` (`init()`, carga de la página o arranque de la app), `foreground` (la app vuelve después de cerrarse la sesión), `tracking_enabled` (consentimiento concedido), `user_change` (un login o logout) e `idle_timeout` (una pestaña que vuelve a verse tras más de 30 minutos oculta). Se usa `bfcache_restore` cuando una página vuelve de la caché de adelante/atrás del navegador. Si haces `init` con `trackingEnabled: false`, la primera sesión se abre cuando se concede el consentimiento.
- **`deepdots_session_end`**: al cerrar, con un `reason`. El lote de cierre se envía con `completed: true`, lo que indica al backend que el registro está terminado.

El lote de cierre vacía todo lo que quede pendiente, en orden: la `deepdots_page_view` de la pantalla actual, cualquier `deepdots_mini_service_exit` pendiente, el `deepdots_user_engagement` acumulado y, por último, `deepdots_session_end`. No queda nada sin enviar por un flush que nunca llegará.

| `reason` | Cuándo |
| --- | --- |
| `page_hide` | La página se cierra y la sesión no puede suspenderse, o el backend cierra una suspendida. Web (ver más abajo) |
| `background` | La app pasa a segundo plano. React Native. Si vuelve en menos de 5 minutos, la misma sesión continúa |
| `idle_timeout` | Se vuelve a ver una pestaña que llevaba más de 30 minutos oculta. La sesión anterior se cierra y empieza una nueva |
| `user_change` | `setUserId()` cambió de usuario |
| `tracking_disabled` | `setTrackingEnabled(false)` |
| `manual` | `endSession()` |

### Visitante anónimo que inicia sesión

Si la app arranca sin `userId` y lo fija al iniciar sesión, el visitante se trata como la misma persona. La nueva sesión registra el id anónimo como `previous_user_id` y se conserva el historial de popups, así que el usuario no ve el mismo popup otra vez. Pasar de un usuario a otro, o cerrar sesión, es un cambio de usuario normal sin vínculo.

### Recargar mantiene la sesión

Desde la **1.11.0**, `pagehide` ya no cierra la sesión en web. El navegador dispara `pagehide` igual al recargar (Cmd+R / F5) o al navegar a otra página completa que al cerrar la pestaña, así que cerrar ahí partía cada recarga en dos registros. Ahora la sesión se **suspende**:

1. El último lote de la página envía lo pendiente (la `deepdots_page_view` actual, las salidas de mini-servicios y el engagement) con un evento `deepdots_session_suspend` y **sin** `completed`.
2. El id del registro se guarda en `sessionStorage`, que sobrevive a una recarga y desaparece con la pestaña.
3. Si la página vuelve a cargarse en la misma pestaña en menos de **1 minuto**, el SDK continúa en el mismo registro. Su primer lote lleva un evento `deepdots_session_resume` (con `suspended_ms`) en lugar de `deepdots_session_start`, así que no cuenta como sesión nueva.
4. Si la pestaña se cerró, el backend cierra la sesión unos minutos después y añade el `deepdots_session_end` con `reason: page_hide`.

Otra pestaña, otro usuario u otra integración de analítica nunca heredan una sesión suspendida. Si el registro todavía no se conoce cuando la página se oculta (el primer lote sigue en vuelo) o si `sessionStorage` no está disponible, la sesión se cierra como antes.

### Vincular tu backend a una sesión

Cada sesión de analítica se convierte en un feedback en Deepdots, y la API guarda el id de la sesión en él como `sdkSessionId`. Envía ese id a tu backend y podrá encontrar el feedback (`GET /feedbacks?filter={"where":{"sdkSessionId":"<id>"}}`) y añadirle datos más tarde, como las entregas de notificaciones push que la app no ve.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
  onFeedbackSession: ({ sessionId, status }) => {
    // 'open': la API aceptó el primer lote. 'closed': el feedback existe en segundos.
    myBackend.reportSession(sessionId, status);
  },
});
```

- `open` llega cuando la API acepta el primer lote de la sesión, y `closed` cuando acepta el de cierre. Una sesión cuyo único lote es el de cierre solo informa de `closed`.
- `closed` no llega si la página se descarga antes de que vuelva la petición de cierre, si una sesión se descarta tras estar más de 30 minutos oculta, o si la petición de cierre falla. En esos casos el id ya llegó con `open`, y la API cierra el registro por su cuenta más tarde.
- Guarda lo que recibes por `sessionId`, no por orden de llegada. El `open` de la sesión siguiente puede llegar antes que el `closed` de la anterior.
- `getFeedbackSessionId()` devuelve el id de la sesión abierta, o `null` antes de que se acepte su primer lote y después de cerrarse.
- No es lo mismo que `getSessionId()`, que es el id interno de sesión del SDK y no sirve para buscar el feedback.

### `endSession()`

Cierra la sesión explícitamente. Úsalo al cerrar sesión o al terminar un flujo independiente, cuando la visita ha terminado pero la página o la app no:

```ts
popups.endSession();
```

La siguiente acción registrada abre una nueva sesión.

### `setUserId(userId?)`

Registra un cambio de usuario: login, logout o cambio de cuenta. Cierra la sesión del usuario anterior con `reason: 'user_change'`, cambia la identidad y abre una nueva sesión, así que los dos usuarios nunca comparten línea de tiempo:

```ts
// Login: atribuye lo que sigue a tu propio id de usuario
popups.setUserId('customer-123');

// Logout: vuelve al id anónimo del SDK
popups.setUserId();
```

:::caution
Los atributos y métricas de usuario definidos con [`setUserAttributes`](#atributos-de-usuario) y [`setMetric`](#métricas) se **descartan** al cambiar de usuario, porque pertenecían al usuario anterior. Vuelve a definirlos después de cambiar.
:::

:::note
`setUserId()` sirve para un cambio durante la sesión. Para identificar al usuario que ya conoces al arrancar, pasa `userId` a `init()`.
:::

---

## Eventos propios

Usa `track(name, params?)` para registrar cualquier evento de negocio. Los nombres de evento son cadenas libres; usa snake_case en minúsculas para mantener la coherencia con los eventos automáticos.

```ts
popups.track('add_to_cart', { product_id: 'p-123', value: 49.9, currency: 'EUR' });
popups.track('checkout_started');
popups.track('plan_upgraded', { plan: 'pro', billing: 'annual' });
```

### Búsqueda

`trackSearch` registra una búsqueda junto con el número de resultados. El SDK añade automáticamente `has_results: boolean` a partir del recuento.

```ts
popups.trackSearch('running shoes', 0);   // sin resultados: has_results: false
popups.trackSearch('t-shirt', 142);       // has_results: true
```

### Fricción al encontrar

Registra los momentos en los que los usuarios tienen dificultades para encontrar lo que necesitan:

```ts
popups.trackFindabilityFriction('checkout_address');
popups.trackFindabilityFriction('plan_comparison');
```

### Pasos de un embudo

Registra pasos dentro de un embudo con nombre. Agrupa los pasos relacionados con el mismo `funnel` y `taskId` para que el backend pueda calcular las tasas de conversión:

```ts
popups.trackFunnelStep('onboarding', 'account_created', 'task-42');
popups.trackFunnelStep('onboarding', 'profile_completed', 'task-42');
popups.trackFunnelStep('onboarding', 'first_popup_seen', 'task-42');
```

### Interacciones significativas

Registra una interacción significativa: un momento que indica que el usuario obtuvo valor real de tu app. `interactionType` es la dimensión de agrupación, así que mantén un conjunto pequeño y estable de nombres (`get_help`, `homepage`, `contact_support`):

```ts
popups.trackMeaningfulInteraction('get_help');
popups.trackMeaningfulInteraction('homepage', { screen: '/home' });
```

Cada llamada emite un evento `deepdots_meaningful_interaction` que alimenta el dashboard de **Efectividad**.

:::caution
Usa este helper en lugar de `track('meaningful_interaction')`. Un evento propio sale con el espacio de nombres `deepdots_event_meaningful_interaction`, que los informes de Efectividad no leen, así que los datos llegarían a la integración pero nunca aparecerían en esa página. Una llamada con `interactionType` vacío se descarta con una advertencia en consola.
:::

---

## Tracking de mini-servicios

Un mini-servicio es cualquier flujo acotado dentro de tu app (un proceso de compra, un asistente de alta, un chat de soporte). El SDK registra automáticamente la entrada, la salida y la duración cuando indicas los límites:

```ts
// El usuario entra en el flujo de compra
popups.enterMiniService('checkout', 'home_banner');

// … el usuario completa o abandona el flujo …

// El usuario sale: pasa el mismo nombre; la duración se calcula sola
popups.exitMiniService('checkout');
```

Varios mini-servicios pueden estar activos a la vez (por ejemplo, un chat de soporte abierto durante la compra). Cierra siempre cada uno por **nombre**, para que el flujo correcto reciba su `deepdots_mini_service_exit` y su duración:

```ts
popups.enterMiniService('checkout', 'home_banner');
popups.enterMiniService('support_chat', 'fab');   // ambos activos ahora
popups.exitMiniService('checkout');               // cierra checkout; support_chat sigue abierto
```

Cualquier encuesta que se muestre mientras hay un mini-servicio activo recibe automáticamente una etiqueta de metadata `mini_service` (el último que se abrió), lo que te permite filtrar los resultados de CSAT por el contexto del flujo en Deepdots.

---

## Atributos de usuario

Llama a `setUserAttributes` para añadir atributos de negocio al contexto de analítica del usuario. Se incluyen en cada flush posterior.

```ts
popups.setUserAttributes({
  plan: 'pro',
  registration_status: 'registered',
  sector: 'retail',
});
```

Los atributos son acumulativos: cada llamada se combina con los anteriores.

:::caution[No sobreviven a una recarga]
Los atributos se guardan en memoria en la instancia del SDK: una recarga de la página (o un reinicio de la app en React Native) los borra. Vuelve a definirlos después de cada `init()`. [`setContactAttributes`](#registro-de-contacto) de más abajo es su equivalente persistente.
:::

Siguen las mismas reglas que las [métricas](#métricas): los valores se convierten a cadena, las claves vacías se ignoran y la llamada no hace nada mientras el tracking está desactivado. Un lote solo sale cuando hay eventos pendientes, así que los atributos definidos sin actividad posterior viajan con el primer lote que tenga contenido.

### Registro de contacto

`setContactAttributes` envía los atributos a `POST /sdk/popups/contact`, creando o actualizando el registro de contacto del usuario en Deepdots. Este endpoint solo se llama cuando se pasó un `userId` en `init()` y el tracking está activado.

```ts
const sent = await popups.setContactAttributes({ language: 'en', age: 34, plan: 'premium' });
// sent: true si se hizo un POST, false si los atributos no han cambiado (deduplicación)
```

También puedes pasar `contactAttributes` directamente a `init()` para enviar la actualización del contacto al arrancar:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'user-123',
  contactAttributes: { plan: 'premium', language: 'en' },
});
```

---

## Métricas

Llama a `setMetric(key, value)` para registrar un **valor medible**: una cantidad que quieres reportar junto al contexto de analítica del usuario, como el valor del carrito o el número de artículos en él.

```ts
popups.setMetric('cart_value', 49.99);
popups.setMetric('items_in_cart', 3);
```

La firma es:

```ts
setMetric(key: string, value: string | number | boolean): void
```

Las métricas van a un **campo `metrics` propio** del payload de analítica (`POST /sdk/feedback`), separado de `metadata` y de los [atributos de usuario](#atributos-de-usuario).

### Comportamiento

- **Persistente**: una vez definido, el valor se reenvía en cada flush hasta que cambia.
- **Se sobrescribe por clave**: llamar de nuevo a `setMetric` con la misma clave reemplaza el valor anterior.
- **Se convierte a cadena**: el valor viaja como cadena (`49.99` → `"49.99"`).
- **Las claves vacías se ignoran**: una llamada con `key` vacía no hace nada.
- **Respeta el interruptor de consentimiento**: no hace nada mientras el tracking está desactivado (ver [Privacidad y consentimiento](#privacidad-y-consentimiento)).

### Métricas frente a atributos de usuario

Ambos añaden contexto al usuario, pero responden a preguntas distintas:

| | [`setUserAttributes`](#atributos-de-usuario) | `setMetric` |
| --- | --- | --- |
| Representa | Dimensiones por las que **desglosar** | Valores medibles que **reportar** |
| Ejemplo | `plan: 'pro'`, `sector: 'retail'` | `cart_value: 49.99`, `items_in_cart: 3` |
| Campo del payload | `metadata` | `metrics` |

Usa atributos para el *quién* (las categorías por las que filtras y agrupas) y métricas para el *cuánto* (las cantidades que mides).

---

## Mensajería

Registra el ciclo de vida de las notificaciones de tu app (push e in-app) para que Deepdots pueda medir la entrega, el clic y la conversión de cada mensaje. Usa un solo método, `trackMessage(stage, options)`, en cada etapa del embudo de mensajes:

```ts
// La notificación se entregó (push recibido, o mensaje in-app mostrado)
popups.trackMessage('delivered', { id: 'msg-42', title: 'Summer Sale', channel: 'push', campaign: 'summer_sale' });

// El usuario la tocó o hizo clic
popups.trackMessage('clicked', { id: 'msg-42', title: 'Summer Sale', channel: 'push' });

// El usuario completó la acción prevista (por ejemplo, compró)
popups.trackMessage('converted', { id: 'msg-42', title: 'Summer Sale', channel: 'push', value: 49.9, currency: 'EUR' });
```

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `stage` (1.er argumento) | `'delivered'` / `'clicked'` / `'converted'` | Etapa del embudo de mensajes |
| `id` | string | Correlaciona las etapas del mismo mensaje |
| `title` | string | Dimensión de agrupación para las métricas de mensajería |
| `channel` | `'push'` / `'in_app'` | Canal de entrega |
| `campaign` | string? | Nombre de la campaña (opcional) |
| `value` / `currency` | number / string | Valor de la conversión (típico en `converted`) |
| `params` | object? | Pares clave/valor adicionales |

Cada llamada emite un evento `deepdots_message`; el backend agrupa por `title` (y desglosa por estado de registro o canal) para calcular entregas, CTR, usuarios únicos que hacen clic, tasa de conversión y usuarios que actúan.

:::note
La mensajería la instrumenta el host: el SDK no puede observar tu sistema de notificaciones de forma automática, así que llamas a `trackMessage` desde tus propios manejadores de push o in-app.
:::

### Reglas para un embudo correcto

El CTR y la tasa de conversión son ratios sobre `delivered`. Si las etapas no cuadran, esas métricas salen mal, y un `delivered` que falta produce valores imposibles porque el denominador es cero.

1. **Envía las tres etapas.** `delivered` se envía cuando el mensaje llega al dispositivo, *antes* de que el usuario lo abra; en los mensajes in-app, cuando se renderiza. Sin él no hay denominador.
2. **Usa el mismo `id` en las tres etapas.** Es lo que correlaciona el embudo, y debe ser único por envío, no por campaña.
3. **Un `id`, un canal.** Si una campaña sale como push y como mensaje in-app, usa dos valores de `id` distintos que compartan la misma `campaign`.
4. **Una llamada por etapa.** Si tu manejador de clic puede seguir dos caminos (abrir la notificación y un deep link), asegúrate de que solo uno emita `clicked`.

### Validación

Desde la **1.2.0**, el SDK descarta las llamadas que incumplen estas reglas en lugar de reenviarlas, y avisa en consola:

```
[DeepdotsPopups] trackMessage discarded (channel_conflict): message_id "msg-42" was already reported on channel "push"; discarding "in_app"
```

| Regla | Qué se descarta | `reason` |
| --- | --- | --- |
| `channel` debe ser `push` o `in_app` | Cualquier otro valor | `invalid_channel` |
| Cada par `(id, stage)` se envía una vez | La 2.ª llamada a la misma etapa del mismo mensaje | `duplicate_stage` |
| Un `id` mantiene su canal | Eventos de un canal distinto al primero visto | `channel_conflict` |

Las comprobaciones duran toda la sesión, son por dispositivo y registran hasta 500 ids de mensaje (se descarta primero el más antiguo). Una llamada rechazada no consume estado: tras un `channel_conflict` en `in_app`, la misma etapa en el canal correcto sí se envía.

Si estos avisos aparecen mientras integras, señalan un doble conteo real: corrige el punto de llamada en lugar de ignorarlos.

:::caution[`delivered` en push tiene un límite estructural]
En el dispositivo, la entrega solo es observable si el proceso de tu app recibe la notificación: un push de *datos* en Android, o una `UNNotificationServiceExtension` con `mutable-content` en iOS. Las notificaciones que llegan con la app cerrada, o con permisos restringidos, nunca lo disparan, así que un recuento de `delivered` medido en la app queda por debajo del real y el CTR sale alto.

Para un denominador fiable, toma `delivered` de tu proveedor de envíos (FCM/APNs o tu plataforma de campañas), y trata el `delivered` del SDK como señal secundaria y como fuente de verdad para `in_app`.
:::

---

## Registro de fallos y errores

El SDK captura errores de la aplicación y los publica como eventos `deepdots_app_crash`, que alimentan las métricas de estabilidad (usuarios sin fallos, fallos por versión y dispositivo). Se emite un evento `deepdots_session_start` al [abrir cada sesión](#sesiones) para que el backend pueda calcular las tasas de usuarios sin fallos.

### Captura automática

Los errores no controlados se capturan automáticamente: en web mediante `window.onerror` / `unhandledrejection`, y en React Native mediante `global.ErrorUtils` y, con Hermes, las promesas rechazadas sin `catch` (desde la **1.20.0**). Los fallos capturados se guardan localmente y se reenvían en el siguiente arranque, porque el proceso puede morir antes del siguiente flush; así, el fallo que terminó una sesión también llega a Deepdots. Pon `autoTrack: { errors: false }` para desactivar la captura automática. Los manejadores instalados por otras herramientas siguen recibiendo todos los errores.

Algunos ruidos del navegador nunca se reportan: los mensajes de "ResizeObserver loop". Los fallos de red y de almacenamiento, como una petición de autenticación fallida o una conexión de IndexedDB que se cierra, se reportan como advertencias no fatales y no cuentan contra los usuarios sin fallos (desde la **1.23.0**).

### Reportar errores manualmente

Usa `reportError` para errores controlados, con una severidad y un contexto libre opcionales:

```ts
try {
  await checkout();
} catch (e) {
  popups.reportError(e, { severity: 'error', context: { screen: 'Checkout', order_id: 'o-42' } });
}
```

| Opción | Valores | Por defecto |
| --- | --- | --- |
| `severity` | `'fatal'` / `'error'` / `'warning'` | `'error'` |
| `handled` | `boolean` | `true` |
| `context` | mapa libre clave/valor (con prefijo `ctx_` en el payload) |, |

El contexto del fallo (versión de la app, SO, dispositivo) se captura en el momento del fallo, así que un fallo en una versión antigua sigue indicando la versión en la que ocurrió.

:::caution
La cobertura abarca los errores de JS **gestionados**: los errores no controlados en web (`window.onerror` / `unhandledrejection`) y en React Native (`global.ErrorUtils`), más cualquier cosa que envíes con `reportError`. Los fallos **nativos** de React Native (iOS / Android) **no** se capturan: si ya usas un reporte de fallos nativo (Crashlytics, Sentry), reenvía sus informes a `reportError`.
:::

El registro de fallos respeta el mismo interruptor de consentimiento que el resto de la analítica (`trackingEnabled` / `setTrackingEnabled`).

---

## Privacidad y consentimiento

Pon `trackingEnabled: false` en `init()` para empezar con toda la analítica y el tracking de contactos desactivados. Es útil cuando necesitas el consentimiento explícito del usuario antes de recoger datos.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  trackingEnabled: false,
});

// Más tarde, cuando el usuario dé su consentimiento:
popups.setTrackingEnabled(true);
```

`setTrackingEnabled(false)` cierra la [sesión](#sesiones) actual con `reason: 'tracking_disabled'` y suspende todas las salidas (analítica y contacto). Los datos recogidos antes de la baja siguen enviándose, en lugar de descartarse. `setTrackingEnabled(true)` los reanuda, asigna un `user_id` persistente si no había uno guardado y abre una nueva sesión.

Para desactivar por completo la búsqueda de país y ciudad, pon `geolocation: false`. La búsqueda llama a servicios de terceros, así que desactívala si tus condiciones de consentimiento no la cubren.

---

## React Native

### Tracking de navegación

La History API no está disponible en React Native. Desde **NEXT_WEB**, pasa tu ref de React Navigation a `useDeepdotsNavigation(ref)` y el SDK reporta cada pantalla (ver [React Native → Pantallas, scroll y clics](/es/popup-web/reference/react-native/#pantallas-scroll-y-clics)). Antes de eso, o con otro navegador, reporta los cambios de pantalla manualmente tras cada evento de navegación. Un `setScreen` manual desactiva la detección automática en la instancia:

```ts
// En el callback onStateChange de React Navigation:
popups.setScreen(route.name);
```

### Ciclo de vida (tiempo de engagement)

El SDK escucha `AppState` por sí mismo (`autoTrack.lifecycle`, activado por defecto desde la **1.19.0**): `active` abre una sesión, `inactive` envía lo pendiente y `background` la cierra. No necesitas llamar a nada. Llamar tú a `onForeground()`, `onInactive()` o `onBackground()` no hace daño, porque nada se envía dos veces.

Volver a la app en menos de 5 minutos continúa la misma sesión (desde la **1.21.0**). Pasado ese tiempo, empieza una sesión nueva.

:::tip
El `<DeepdotsProvider>` de `@magicfeedback/popup-sdk/react-native` (y `setupReactNative()` por debajo) conecta el ciclo de vida por ti. La navegación necesita `useDeepdotsNavigation(ref)` (desde NEXT_WEB) o llamadas a `setScreen` desde tu navegador. Consulta la [referencia de React Native](/es/popup-web/reference/react-native/) para la configuración completa.
:::

---

## Previsualizar eventos antes de enviarlos

Durante el desarrollo, puedes inspeccionar el buffer de eventos sin hacer flush:

```ts
const preview = popups.previewAnalytics();
console.log(preview.events);   // todos los eventos en cola desde el último flush
```

Para forzar un envío manual (útil en pruebas):

```ts
popups.flushAnalytics();
```

## Garantías de entrega

Los envíos se hacen automáticamente: cada 30 segundos mientras la página o la app está visible, cuando el buffer se llena, cuando la pestaña se oculta y cuando la página o la app se cierra. Casi nunca necesitas llamar tú a `flushAnalytics()`. El canal está diseñado para que el último lote de una visita, el que lleva el `deepdots_page_view` y el `deepdots_user_engagement` de cierre, no se pierda:

- **Sobrevive a la navegación y al cierre**: cada lote se envía con `fetch`, y el de cierre también con `keepalive`, así el navegador no lo cancela a mitad de camino.
- **Reintenta los fallos transitorios**: un error de red, un timeout o un `5xx` / `408` / `429` conserva el lote tal como se construyó, con su sesión, y lo reenvía antes del siguiente lote.
- **Reporta los fallos permanentes**: un `4xx` se registra con su estado y el cuerpo de la respuesta, y el lote se descarta, en lugar de fallar en silencio.
- **Mantiene un registro por visita**: cada lote lleva el id de sesión generado al abrirse la sesión, así que una respuesta tardía no puede dividir la visita.
- **React Native**: un lote de cierre que no se pudo enviar se guarda y se envía en el siguiente arranque (los lotes pendientes de más de 24 horas se descartan).

:::note
Reintentar hace que la entrega sea **al menos una vez**: si una respuesta se pierde después de que el backend procesó un lote, esos eventos se envían de nuevo. Un evento se identifica de forma única por usuario + nombre del evento + timestamp, así que si construyes informes sobre los datos crudos de la integración, deduplica por esa terna.
:::

`flushAnalytics()` acepta un flag `final`, que el SDK usa internamente al cerrar la página. Pásalo solo si implementas tu propio camino de cierre. No espera la respuesta:

```ts
popups.flushAnalytics({ final: true });
```
