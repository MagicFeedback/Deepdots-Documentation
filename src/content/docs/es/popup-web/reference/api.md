---
title: API
description: Métodos públicos que usarás desde tu aplicación.
---

Estos son los métodos públicos de la clase `DeepdotsPopups`. Cubren todo lo que una aplicación host necesita para montar el SDK, reaccionar a los popups y lanzar eventos de negocio.

## `init(config)`

Inicializa el SDK y carga las definiciones de popup desde Deepdots.

```ts
popups.init({
  key: 'YOUR_APP_KEY',
  userId: 'customer-123', // opcional
});
```

| Campo    | Obligatorio | Descripción                                              |
| -------- | ----------- | -------------------------------------------------------- |
| `key` | sí (o `apiKey`) | Tu app key, de los ajustes de la app en Deepdots (**SDK key**). Una clave para popups, analytics y contactos. Desde la **1.25.0**. Ver [Quickstart](/es/popup-web/getting-started/quickstart/#cambiar-desde-las-claves-antiguas). |
| `apiKey` | no | Clave antigua de popups. Sigue funcionando. Si la pasas, gana a `key` en popups y contactos. |
| `userId` | no          | Identificador enviado con cada evento de popup.          |
| `language` | no        | Etiqueta de idioma BCP-47 (p. ej. `es-ES`). Determina tanto el contexto de analytics como la [segmentación por idioma](/es/popup-web/reference/popup-definition/#campos-que-afectan-al-comportamiento) de los popups (`segments.lang`). Se detecta automáticamente desde el navegador (o `Intl` en React Native) si se omite. Ver [Analytics → Detección de idioma](/es/popup-web/guides/analytics/#detección-de-idioma). |
| `contactAttributes` | no | Atributos internos del usuario a enviar al Contact (requiere `userId`). Ver [`setContactAttributes`](#setcontactattributesattributes). |
| `nodeEnv` | no | `'production'` (por defecto) o `'development'`. Elige el host de la API. Ver [Instalación](/es/popup-web/getting-started/installation/#entornos). |
| `trackingEnabled` | no | Analítica activada (por defecto) o desactivada. Usa `false` hasta que el usuario dé su consentimiento y luego llama a `setTrackingEnabled(true)`. |
| `appVersion` | no | Versión de tu app, que se reporta en el contexto de dispositivo de la analítica. |
| `analytics` | no | Claves antiguas de analítica, `{ publicKey, integration }`. No hacen falta con `key`. Si las pasas, ganan a `key` en la analítica. Sin `key` ni `analytics`, la analítica queda en modo de prueba: no se envía nada. Ver [Analítica](/es/popup-web/guides/analytics/). |
| `trackLocalhost` | no | Por defecto `false`. En un host de desarrollo local (`localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0`, `::1`) la analítica queda en modo de prueba, para que el trabajo en local no llegue a tu proyecto de producción. `true` envía igualmente desde localhost. Los popups no se ven afectados. |
| `allowAutomatedBrowsers` | no | Por defecto `false`. Ver la advertencia de más abajo. Solo web. |
| `appearance` | no | `'system'`, `'light'` o `'dark'`. Ver [Modo claro y oscuro](/es/popup-web/guides/dark-mode/). |
| `geolocation` | no | Por defecto `true`. `false` desactiva la búsqueda de país y ciudad. |
| `onFeedbackSession` | no | Se llama con `{ sessionId, status }` cuando una sesión de analítica se abre o se cierra. Ver [Vincular tu backend a una sesión](/es/popup-web/guides/analytics/#vincular-tu-backend-a-una-sesión). |
| `autoTrack` | no | Lo que el SDK detecta por sí mismo: `{ lifecycle?, screens?, scroll?, clicks?, errors? }`, todo activado por defecto. `screens` es de React Native; `screens`, `scroll` y `clicks` desde NEXT_WEB. Un `setScreen`, `onScroll` o `triggerClick` manual desactiva esa señal en la instancia. Ver [React Native](/es/popup-web/reference/react-native/#pantallas-scroll-y-clics). |
| `screenName` | no | React Native, desde NEXT_WEB. `(route) => string \| null`: renombra las pantallas que detecta el helper de navegación (`route` es `{ name, params }`). `null` mantiene el nombre de la ruta. No se aplica a `setScreen`. |
| `backgroundTask` | no | React Native en iOS. Sustituye la tarea de segundo plano integrada para las peticiones de analítica. Normalmente no hace falta. |
| `debug`  | no          | Activa la salida de debug del SDK. Desactivada por defecto. |
| `logger` | no          | Destino personalizado para esa salida de debug. Ver [Logger personalizado](#logger-personalizado). |
| `renderChrome` | no | **Solo React Native** (desde 1.4.0). Por defecto `true`. Ponlo en `false` cuando montas tu propio contenedor decorado, para que el WebView del survey se renderice sin la tarjeta ni el backdrop propios del SDK. Ver [React Native → renderChrome](/es/popup-web/reference/react-native/#renderizar-la-encuesta-sin-la-tarjeta-del-sdk-renderchrome). |
| `showProgressBar` | no | Desde 1.5.0. Muestra una etiqueta `Question X of Y` y una barra de progreso en la cabecera del popup. Omítelo para respetar lo que la plataforma haya configurado para el survey. Ver [Barra de progreso](#barra-de-progreso). |
| `surveyCss` | no | Desde 1.5.0. Tu propio CSS, inyectado como última hoja de estilos para que gane en cascada. Es la vía para reestilar el área de preguntas por integración. Ver [CSS personalizado](#css-personalizado). |
| `cspNonce` | no | Desde 1.15.0. El nonce de la Content-Security-Policy de tu página, para CSP estrictas (`style-src 'nonce-…'` sin `'unsafe-inline'`). El popup lo pone en cada `<style>` que inyecta; sin él, el survey sale sin estilos. Solo web. Ver [Angular → Content Security Policy](/es/popup-web/reference/angular/#content-security-policy). |

:::caution[Los navegadores automatizados no reciben popups]
Desde la **1.23.1**, el SDK no hace ninguna llamada a la API en un rastreador ni en un navegador controlado por automatización (`navigator.webdriver`: Playwright, Selenium, Puppeteer). Eso significa que no hay popups, ni contacto, ni analítica, y tampoco aparece ningún error. Así los bots no se convierten en contactos ni consumen la cuota diaria de visualizaciones de un popup.

Los hosts de desarrollo y de pruebas no se ven afectados: `localhost`, `127.x`, `::1`, `*.localhost`, `*.test`, `*.local`, `*.internal`, `*.example`, `app.deepdots.com` y `app-dev.deepdots.com` siguen recibiendo popups desde navegadores automatizados.

En cualquier otro host, los tests end-to-end que controlan un navegador real necesitan `allowAutomatedBrowsers: true`, o no recibirán popups ni ningún error:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  allowAutomatedBrowsers: true, // solo en tus builds de test end-to-end
});
```

Los webviews de apps (Android `; wv`, Capacitor, Electron, Facebook in-app) no se tratan como navegadores automatizados.
:::

### Barra de progreso

La cabecera del popup puede indicar por dónde va el survey: una etiqueta `Question 2 of 3`, el número en negrita y el resto atenuado, sobre una barra de progreso fina.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  showProgressBar: true,
});
```

El flag tiene tres estados:

| Valor | Comportamiento |
| --- | --- |
| `true` | Se muestra siempre. |
| `false` | No se muestra nunca. |
| omitido | Sigue el ajuste `showProgressBar` configurado para el survey en la plataforma. |

La barra solo aparece cuando hay más de una página, una vez pasada la pantalla de inicio y antes de la pantalla final. También respeta el `progressUnit` del propio survey (`fraction` → `Question 2 of 3`, `percentage` → `66%`), `showProgressUnit` y `loadingBarColor`.

:::note
Las preguntas de seguimiento dinámicas no forman parte del grafo de páginas: avanzan la barra medio paso pero no cambian el total. La etiqueta redondea hacia abajo, así que un seguimiento de la pregunta 2 sigue leyéndose `Question 2` mientras la barra avanza.
:::

El texto de la etiqueta se traduce a los mismos idiomas que los demás textos del popup. Si quieres tu propio texto, desactiva la unidad con `showProgressUnit` en la plataforma y pinta tu propia cabecera.

El Style del survey en Deepdots también decide qué cuenta la barra, con `progressMode`:

- `current` (por defecto): la barra muestra la pregunta actual.
- `completed`: la barra empieza en 0%, muestra `2 of 5 answered` en la pregunta 3, no se mueve mientras hay una pregunta de seguimiento abierta, y muestra 100% en la pantalla de agradecimiento.

Esto se configura en el Style del survey, no en `init()`.

### CSS personalizado

El área de preguntas, enunciados, opciones, escalas de valoración, la renderiza el SDK de Surveys con una hoja de estilos compartida por todos los clientes de Deepdots. `surveyCss` te permite reestilarla solo para tu integración: la cadena se inyecta como **última** hoja de estilos del popup, así que gana en cascada sin que nadie tenga que cambiar los valores por defecto compartidos.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  surveyCss: `
    /* Enunciado: más pequeño y compacto que el valor por defecto */
    .magicfeedback-label {
      font-size: 15px; font-weight: 600; color: #1a1a1a;
      display: block; margin-bottom: 12px; line-height: 1.4;
    }
    .magicfeedback-sublabel {
      font-size: 13px; font-weight: 400; color: #6b7280;
      display: block; margin-bottom: 12px;
    }
    /* Opciones como filas planas en lugar de tarjetas */
    .magicfeedback-radio-container {
      box-shadow: none !important; border: none !important;
      background: transparent !important; border-radius: 0 !important;
      padding: 6px 0 !important; margin: 0 !important;
    }
    .magicfeedback-radio-container label { font-size: 14px; font-weight: 400; color: #1a1a1a; }
  `,
});
```

Se aplica tanto al popup DOM de web como al WebView del survey en React Native.

:::note
La cadena se inyecta tal cual, sin sanear: es código tuyo, como cualquier hoja de estilos que publiques. No la construyas a partir de datos de usuario ni de terceros.
:::

Los nombres de clase vienen de `@magicfeedback/native` y no siempre son los evidentes. Los que más te van a interesar:

| Elemento | Selector |
| --- | --- |
| Enunciado de la pregunta | `label.magicfeedback-label` |
| Línea secundaria bajo la pregunta | `label.magicfeedback-sublabel` |
| Fila de opción radio / checkbox | `.magicfeedback-radio-container`, `.magicfeedback-checkbox-container` |
| Escala numérica de valoración | `.magicfeedback-rating-number-container`, `.magicfeedback-rating-number-option` |
| Campo de texto libre | `.magicfeedback-input` |

:::caution
El recuadro de una fila de opción es un `box-shadow`, no un `border`. Quitar solo el borde deja la tarjeta visible: hay que resetear `box-shadow`, `background` y `border-radius` a la vez.

```css
.magicfeedback-radio-container {
  box-shadow: none !important;
  background: transparent !important;
  border-radius: 0 !important;
}
```
:::

:::note
Inspecciona el DOM en vivo antes de escribir reglas: abre el popup en un navegador (o el inspector de WebView en React Native) y lee los nombres de clase reales. Adivinarlos es el motivo más común de que una regla parezca no hacer nada.
:::

#### Llegar al marco del popup

`surveyCss` se inyecta el último, así que también alcanza el chrome del propio SDK: cabecera, barra de progreso, footer y pantalla final. Desde la 1.5.0 todos los puntos de enganche de abajo existen en **ambos**, el popup web y el survey de React Native, así que una sola hoja de estilos cubre los dos.

| Parte | Selector |
| --- | --- |
| Contenedor del popup | `#dd-popup` · `.deepdots-popup` |
| Fila de cabecera | `.deepdots-popup-header` |
| Título de la cabecera | `#dd-title` · `.deepdots-popup-title` |
| Icono de cerrar | `#dd-close` |
| Bloque de progreso | `#dd-progress` · `.deepdots-progress` |
| Etiqueta de progreso | `#dd-progress-label` (`#dd-progress-current`, `#dd-progress-total`) |
| Barra de progreso | `.deepdots-progress-track` · `#dd-progress-bar` |
| Área de preguntas con scroll | `#dd-main` · `.deepdots-popup-main` |
| Footer | `#dd-footer` · `.deepdots-popup-footer` |
| Todos los botones de navegación | `.dd-nav-btn` |
| Botones individuales | `#dd-submit` · `#dd-back` · `#dd-start` · `#dd-complete` |
| Pantalla final | `.deepdots-success` |
| Aviso de validación | `#dd-error` · `.deepdots-error-hint` |

:::caution[Los valores que el SDK aplica inline necesitan `!important`]
Los colores que vienen del estilo del survey, `buttonPrimaryColor`, `buttonSecondaryColor`, `loadingBarColor`, `boxBackgroundColor`, se fijan como estilos inline en cuanto el survey carga, y un estilo inline gana a un selector de id. Para sobreescribir uno de esos desde `surveyCss`, marca la declaración:

```css
#dd-progress-bar { background: #0b5cd5 !important; }
```

Todo lo que el SDK estila desde su propia hoja de estilos (tamaños, espaciados, radios, tipografía) no necesita `!important`.
:::

Para los colores, mejor los ajustes de la plataforma que el CSS: el `theme`, la `position` y la `font` del popup, y el `buttonPrimaryColor`, `buttonSecondaryColor` y `loadingBarColor` del propio survey. Esos aplican en ambas plataformas y cambian sin publicar la app. En React Native también puedes ceder el marco entero a tu app con [`renderChrome: false`](/es/popup-web/reference/react-native/#renderizar-la-encuesta-sin-la-tarjeta-del-sdk-renderchrome).

### Logger personalizado

Por defecto el SDK escribe su salida de debug en `console`. Pasa un `logger` para enrutarla a otro sitio, un archivo de log, un servicio de logging remoto, tu propio buffer, lo que resulta útil en React Native, donde la consola de Metro no está disponible en builds de producción.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  debug: true,
  logger: {
    log: (...args) => myLogger.info(...args),
    warn: (...args) => myLogger.warn(...args),
    error: (...args) => myLogger.error(...args),
  },
});
```

Solo `log` es obligatorio, `warn`, `error` e `info` caen a `log` si se omiten. `console` cumple la forma, así que `logger: console` es válido y es el valor por defecto.

```ts
interface DeepdotsLogger {
  log: (...args: unknown[]) => void;
  warn?: (...args: unknown[]) => void;
  error?: (...args: unknown[]) => void;
  info?: (...args: unknown[]) => void;
}
```

:::note
`logger` solo cambia **dónde** va la salida, no cuánta hay: los mensajes de debug del SDK siguen requiriendo `debug: true`. Los errores que el SDK reporta independientemente de `debug` (un listener de evento que lanza, un aviso del renderer) también pasan por el logger una vez está fijado.
:::

## `autoLaunch()`

Arranca los triggers derivados de las definiciones cargadas durante `init()`. Llámalo una vez después de `init()`.

```ts
popups.autoLaunch();
```

## `trackNavigation(ref)` / `setScreen(name)` / `onScroll(percentage)` / `triggerClick(id)`

Helpers de React Native, desde **NEXT_WEB**. Ver [React Native → Pantallas, scroll y clics](/es/popup-web/reference/react-native/#pantallas-scroll-y-clics).

- `trackNavigation(ref)`: sigue un contenedor de React Navigation. Devuelve una función que lo detiene. `useDeepdotsNavigation(ref)` en `/react-native` es la versión hook.
- `setScreen(name)`: reporta la pantalla actual a mano. Alimenta `page_view`, los segmentos de path y los triggers `exit`, y desactiva `autoTrack.screens`.
- `onScroll(percentage)`: reporta la profundidad de scroll (0 a 100) a mano y desactiva `autoTrack.scroll`. `DeepdotsScrollView` y `useDeepdotsScroll()` lo llaman por ti.
- `triggerClick(id)`: muestra los popups cuyo trigger `click` tiene ese id. Desactiva `autoTrack.clicks`; en web es el listener de clics del DOM.

## `triggerEvent(eventName)`

Lanza un evento de negocio personalizado. Cualquier popup en Deepdots configurado con un trigger de tipo `event` cuyo nombre coincida con `eventName` se mostrará (respetando cooldowns y segmentación).

```ts
popups.triggerEvent('checkout_completed');
```

Consulta [Triggers → event](/es/popup-web/guides/triggers/#event) para más detalles.

## `triggerSurvey(surveyId, popupId?, options?)`

Abre un survey directamente, sin evaluar los triggers. `options.delaySeconds` espera antes de mostrarlo. La segmentación, los cooldowns y la regla de un popup a la vez siguen aplicándose.

```ts
popups.triggerSurvey('survey-home-001');
popups.triggerSurvey('survey-home-001', 'popup-42', { delaySeconds: 10 });
```

## `setAppearance(appearance?)` / `getAppearance()`

Cambia el modo claro u oscuro desde tu app. Se aplica al siguiente popup que se abra. Ver [Modo claro y oscuro](/es/popup-web/guides/dark-mode/).

```ts
popups.setAppearance('dark');
popups.getAppearance(); // 'dark'
```

## `setUserId(userId?)` y `endSession()`

`setUserId()` registra un inicio de sesión, un cierre de sesión o un cambio de cuenta. Cierra la sesión de analítica del usuario anterior y abre una nueva. Llámalo sin argumentos al cerrar sesión. `endSession()` cierra la sesión de analítica actual, por ejemplo al terminar un flujo independiente. Ver [Analítica → Sesiones](/es/popup-web/guides/analytics/#sesiones).

```ts
popups.setUserId('customer-123'); // tras el login
popups.setUserId();               // tras el logout
popups.endSession();
```

## `getFeedbackSessionId()`

Devuelve el id con el que se guardará en el feedback de Deepdots la sesión de analítica abierta, o `null`. Usa `onFeedbackSession` si necesitas que te avisen cuando cambie. Ver [Vincular tu backend a una sesión](/es/popup-web/guides/analytics/#vincular-tu-backend-a-una-sesión).

## `on(event, listener)` / `off(event, listener)`

Suscríbete a los eventos del SDK: `popup_shown`, `popup_clicked`, `survey_completed` y `survey_error`.

```ts
const onShown = (event) => analytics.track('popup_shown', event);

popups.on('popup_shown', onShown);
popups.off('popup_shown', onShown);
```

Mira [Events](/es/popup-web/guides/events/) para el payload completo.

## `setUserAttributes(attributes)`

Adjunta atributos de negocio al **contexto de analytics** del usuario: las dimensiones por las que desglosas tus informes (plan, sector, estado de registro). Viajan en el `metadata` de cada lote de analytics, junto a los eventos.

```ts
popups.setUserAttributes({
  plan: 'pro',
  registration_status: 'registered',
  sector: 'retail',
});
```

Los valores deben ser `string`, `number` o `boolean`. Se convierten a texto al enviarse (`34` viaja como `"34"`) y las claves vacías se ignoran.

:::caution[No sobreviven a una recarga]
Los atributos viven en memoria, en la instancia del SDK. Una recarga de página (o reiniciar la app en React Native) los borra, así que vuelve a fijarlos después de cada `init()`. Esa es la diferencia con [`setContactAttributes`](#setcontactattributesattributes), más abajo, que persiste un diff en storage y escribe en el Contact del usuario.
:::

Otros comportamientos a tener en cuenta:

- **Acumulativos**, cada llamada se fusiona con lo ya fijado, y repetir una clave sobrescribe su valor.
- **Se envían con el siguiente lote**, un flush solo sale si hay eventos pendientes, así que unos atributos fijados sin actividad posterior viajan en el primer lote con contenido.
- **Se descartan al cambiar de usuario**, `setUserId()` los borra junto con las métricas, porque pertenecían al usuario anterior.
- **Respetan el kill-switch**, no hacen nada mientras el tracking está desactivado.

Para valores medibles (total del carrito, número de artículos) usa [`setMetric`](#setmetrickey-value), que rellena el campo dedicado `metrics`. Ver [Analytics → Atributos de usuario](/es/popup-web/guides/analytics/#atributos-de-usuario).

## `setMetric(key, value)`

Registra un **valor medible** para reportarlo junto al contexto de analytics del usuario: total del carrito, número de artículos, una puntuación. Las métricas rellenan un campo dedicado `metrics` del payload de analytics, aparte del `metadata` por donde viajan los eventos y los [atributos de usuario](#setuserattributesattributes).

```ts
popups.setMetric('cart_value', 49.99);
popups.setMetric('items_in_cart', 3);
```

Firma: `setMetric(key: string, value: string | number | boolean): void`.

- **Se reenvía en cada flush**, una vez fijado, el valor viaja en todos los lotes hasta que cambie.
- **Sobrescribe por clave**, volver a llamarlo con la misma clave reemplaza el valor anterior.
- **Se convierte a texto**, `49.99` viaja como `"49.99"`, y las claves vacías se ignoran.
- **Solo en memoria**, igual que los atributos de usuario, una recarga de página los borra y `setUserId()` los descarta junto con los datos del usuario anterior.
- **Respeta el kill-switch**, no hace nada mientras el tracking está desactivado.

Usa [`setUserAttributes`](#setuserattributesattributes) para las dimensiones por las que agrupas y `setMetric` para las cantidades que mides. Ver [Analytics → Métricas](/es/popup-web/guides/analytics/#métricas).

## `setContactAttributes(attributes)`

Envía atributos internos del usuario que solo conoce tu aplicación, idioma, edad, plan, segmento, etc., al **Contact** del usuario en Deepdots, para usarlos en la segmentación y el targeting de popups.

Requiere un `userId` en `init()`: los atributos se asocian a esa identidad (el mismo id de tu propio sistema). Los valores de los atributos deben ser `string`, `number` o `boolean`.

```ts
const enviado = await popups.setContactAttributes({
  language: 'es',
  age: 34,
  plan: 'premium',
});
```

El SDK solo envía cuando los atributos **cambian** respecto al último envío, guarda un diff en el almacenamiento persistente , , así que puedes llamarlo en cada identificación de usuario sin generar peticiones de más. La promesa devuelta resuelve a:

- `true`, los atributos se enviaron al backend.
- `false`, no hubo cambios desde el último envío (o el tracking está desactivado, o no hay `userId`).

Por debajo hace `POST /sdk/popups/contact` con el body `{ publicKey, userId, userAttributes }`. El Contact se crea automáticamente en la primera carga de popups, así que no hace falta ningún orden concreto.

También puedes aportar los atributos iniciales directamente en `init()` con `contactAttributes` (equivale a llamar `setContactAttributes` justo después de init):

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'customer-123',
  contactAttributes: { language: 'es', plan: 'premium' },
});
```

### Campos del contacto y campos personalizados

La mayoría de claves se guardan como **campos personalizados** del contacto. Unas pocas claves reservadas rellenan los campos propios del contacto (distinguen mayúsculas):

| Clave | Campo del contacto |
| --- | --- |
| `name` | Nombre |
| `lastname` | Apellidos |
| `email` | Email |
| `phone` | Teléfono |
| `address`, `city`, `state`, `postalCode` | Dirección |

- El contacto se busca siempre por `userId`. El email nunca enlaza al usuario con otro contacto, así que usa el id del **usuario** logueado, no un número de cliente o cuenta que compartan varios usuarios.
- Un contacto creado antes de enviar nombre o email aparece como `Contact <userId>` y `contact_<userId>@example.com`. Se sustituyen en cuanto llegan valores reales, y un valor real nunca se sustituye por ellos.
- Un email no válido no hace fallar la llamada: se guarda como campo personalizado `email` y el email del contacto no cambia.
- `null` borra un campo personalizado, o vacía `lastname`, `phone` y los campos de dirección. `name` y `email` no se pueden vaciar.
- El resto de valores se guardan tal cual (`string`, `number` o `boolean`).

Ejemplo: datos de cliente B2B enviados cuando el usuario inicia sesión.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'user-8841',                   // id del usuario logueado en tu sistema
  contactAttributes: {
    name: 'Jens Hansen',                 // contact person
    email: 'jens.hansen@example.dk',
    kundenavn: 'Hansen Byg ApS',
    kundenummer: '100234',
    hovedmarkedssegment: 'Byggeri',
    markedssegment: 'Renovering',
    kundesegment: 'A',
    brugerprofil: 'admin',               // inactive | user | admin
  },
});
```

`name` y `email` van a los campos del contacto; `kundenavn`, `kundenummer`, los segmentos y `brugerprofil` quedan como campos personalizados para segmentar popups.

