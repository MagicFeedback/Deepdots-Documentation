---
title: React Native
description: Cómo integrar el SDK de popups de Deepdots en una app React Native con el punto de entrada dedicado /react-native.
---

El SDK incluye un **punto de entrada específico para React Native**, `@magicfeedback/popup-sdk/react-native`, que hace toda la integración por ti: almacenamiento persistente, información del dispositivo, plataforma, ciclo de vida de la app, captura de fallos y renderizado de encuestas en un `Modal` + `WebView`.

Para la mayoría de apps la integración es un solo componente: envuelve tu app en `<DeepdotsProvider>`. Desde **1.27.0**, añade una línea para seguir tus pantallas de React Navigation, y el SDK detecta por sí solo las pantallas, los segmentos de path y los triggers `exit`. Ver [Pantallas, scroll y clics](#pantallas-scroll-y-clics).

## Instalación

```bash
npm install @magicfeedback/popup-sdk react-native-webview
```

:::caution[Usa la 1.21.1 o posterior]
La versión 1.20.0 hace que la app se caiga al importar el SDK en versiones recientes de Hermes (Expo SDK 58, React Native 0.88). Usa la **1.21.1** o posterior, e instala la versión actual con `npm install @magicfeedback/popup-sdk@^1.26.1`.
:::

Versiones soportadas: React Native 0.70 o posterior, `react-native-webview` 11 o posterior, `react-native-mmkv` 2 o posterior, y `react-native-device-info` 10 o posterior.

Dos paquetes opcionales desbloquean el resto de funciones. Instálalos los dos salvo que tengas un motivo para no hacerlo:

```bash
npm install react-native-mmkv react-native-device-info
```

```bash
cd ios && pod install
```

El paquete también incluye un pequeño módulo para iOS que pide tiempo de segundo plano al sistema mientras las peticiones de analítica están en vuelo, así la petición que cierra una sesión no se pierde cuando la app pasa a segundo plano. Se enlaza por autolinking en `pod install`, así que ejecútalo tras cada actualización. Expo Go no lo incluye: allí el lote de cierre se guarda y se envía en el siguiente arranque.

| Paquete | Obligatorio | Qué aporta |
| --- | --- | --- |
| `react-native-webview` | ✅ | Renderiza la UI de la encuesta |
| `react-native-mmkv` | Recomendado | Persiste el `user_id` entre reinicios de la app (usuarios recurrentes) |
| `react-native-device-info` | Recomendado | Tipo de dispositivo, versión del SO, modelo, versión de la app (métricas técnicas) |

Todos ellos son **peer dependencies opcionales**. Pasa MMKV y la información del dispositivo al Provider como props (ver el inicio rápido más abajo). Sin MMKV, el `user_id` vive solo en memoria y se genera uno nuevo en cada arranque; sin `react-native-device-info`, el contexto del dispositivo se omite.

:::tip
En versiones recientes de React Native (React 19), `npm install` puede avisar de conflictos de peer dependencies con los paquetes opcionales. Instálalos con `--legacy-peer-deps`.
:::

## Inicio rápido

```tsx
// App.tsx
import * as MMKV from 'react-native-mmkv';            // v2, v3 or v4
import DeviceInfo from 'react-native-device-info';
import { DeepdotsProvider } from '@magicfeedback/popup-sdk/react-native';

export default function App() {
  return (
    <DeepdotsProvider
      config={{
        key: 'YOUR_APP_KEY',          // the SDK key from your app's settings in Deepdots
        nodeEnv: __DEV__ ? 'development' : 'production',
        userId: 'customer-123',
        appVersion: '1.4.0',
      }}
      mmkv={MMKV}
      deviceInfo={DeviceInfo}
    >
      <YourNavigation />
    </DeepdotsProvider>
  );
}
```

`key` es tu app key: en Deepdots, abre **Integrations**, abre tu app, abre sus ajustes y copia la **SDK key**. Sirve para enviar la analítica, cargar los popups de la app y vincular a los usuarios registrados como contactos. Necesita la **1.25.0** o posterior. Las versiones anteriores usan `apiKey` más `analytics: { publicKey, integration }`. Siguen funcionando, y si las pasas ganan a `key`, así que elimínalas al cambiar.

Para el id de usuario, los campos de contacto y los atributos de analítica, consulta [Quickstart → Indica a Deepdots quién es el usuario](/es/popup-web/getting-started/quickstart/#4-opcional-indica-a-deepdots-quién-es-el-usuario). En React Native funcionan igual.

:::caution[Pasa `mmkv` y `deviceInfo` (1.25.0)]
Desde la 1.25.0 el Provider ya no carga `react-native-mmkv` ni `react-native-device-info` por sí mismo: Metro no puede resolver un módulo por nombre en tiempo de ejecución, y eso hacía caer las builds de Release al arrancar. Pásalos como props. `mmkv` recibe el módulo (el SDK crea su propia instancia `deepdots-sdk`) o una instancia que hayas creado. Sin `mmkv`, el SDK guarda su estado en memoria: el id de usuario, la analítica pendiente y los fallos fatales se pierden al cerrar la app. Sin `deviceInfo`, la analítica no lleva datos del dispositivo.
:::

`config` acepta el mismo objeto que [`init(config)`](/es/popup-web/reference/api/#initconfig): el Provider rellena por ti los campos específicos de React Native (`storage`, `device`, `platform`).

### Qué cablea el Provider automáticamente

| Aspecto | Cómo |
| --- | --- |
| Identidad persistente | MMKV desde la prop `mmkv` (su propia instancia `deepdots-sdk` cuando pasas el módulo) |
| Información del dispositivo | `react-native-device-info` desde la prop `deviceInfo` |
| Plataforma | `Platform.OS` → `'ios'` / `'android'` en el contexto de analítica |
| Sesión y engagement | `AppState`: `active` abre una sesión, `inactive` envía lo pendiente y `background` la cierra. Si vuelve en menos de 5 minutos, la misma sesión continúa. Pon `autoTrack: { lifecycle: false }` para desactivarlo |
| Captura de fallos | `global.ErrorUtils` y promesas rechazadas sin `catch` (con Hermes) → errores de JS no controlados como `deepdots_app_crash`. Pon `autoTrack: { errors: false }` para desactivarlo |
| Pantallas (desde 1.27.0) | `useDeepdotsNavigation(ref)` sigue tu contenedor de React Navigation: `page_view`, segmentos de path y triggers `exit`. Pon `autoTrack: { screens: false }` para desactivarlo |
| Scroll (desde 1.27.0) | `DeepdotsScrollView` o `useDeepdotsScroll()` alimentan los triggers `scroll`. Pon `autoTrack: { scroll: false }` para desactivarlo |
| Apariencia | `appearance: 'system' \| 'light' \| 'dark'` se pasa al WebView de la encuesta (ver [Modo claro y oscuro](/es/popup-web/guides/dark-mode/)) |
| Renderizado de encuestas | `ReactNativePopupRenderer` + un `Modal` con un `WebView`, montado bajo demanda |

Dos cosas necesitan una línea tuya: [pasar tu ref de navegación](#pantallas-scroll-y-clics) (desde 1.27.0; antes de eso, reportas cada pantalla tú) y [arrancar los triggers de tiempo y evento](#mostrar-popups) con `autoLaunch()`.

## Acceder al SDK

`useDeepdots()` devuelve la instancia compartida de `DeepdotsPopups` desde cualquier punto bajo el Provider. Tienes disponible la API de analítica completa; consulta la [guía de Analítica](/es/popup-web/guides/analytics/).

```tsx
import { useDeepdots } from '@magicfeedback/popup-sdk/react-native';

function ProductScreen() {
  const dd = useDeepdots();

  return (
    <Button
      title="Add to cart"
      onPress={() => {
        dd.track('add_to_cart', { product_id: 'p-123', value: 49.9 });
        dd.triggerEvent('added_to_cart');
      }}
    />
  );
}
```

## Mostrar popups

El Provider inicializa el SDK y carga las definiciones de popup, pero **no** arranca los triggers `time_on_page` ni `event`. Llama a `autoLaunch()` una vez desde un componente dentro del Provider. Desde 1.27.0, los triggers `exit`, `scroll` y `click` funcionan sin ello:

```tsx
function DeepdotsBootstrap() {
  const dd = useDeepdots();

  useEffect(() => {
    dd.autoLaunch();
  }, [dd]);

  return null;
}
```

Como alternativa, puedes omitir `autoLaunch()` y mostrar popups de forma imperativa con `dd.triggerEvent('some_event')`: los triggers `event` que coincidan se disparan al momento.

:::note[Qué triggers funcionan en React Native]
`time_on_page` y `event` funcionan tal como se documenta, incluido el Delay configurado en Deepdots. Los segmentos `lang` también funcionan, ver más abajo.

Desde **1.27.0**, los triggers `exit`, `scroll` y `click` y los segmentos `path` también funcionan. Usan la pantalla actual, `DeepdotsScrollView` y `triggerClick(id)`. Ver [Pantallas, scroll y clics](#pantallas-scroll-y-clics). Antes de 1.27.0 nunca se disparan en React Native, y un popup limitado por ruta coincide en todas partes.
:::

### Segmentación por idioma

Un popup restringido a ciertos idiomas (`segments.lang`) se evalúa contra el idioma que el SDK resolvió en `init()`: tu `language` explícito, si no `navigator.language`, si no el locale de `Intl`. Ese último recurso es lo que hace que funcione con Hermes, donde `navigator.language` no existe. La comparación es por prefijo, así que un segmento `en` coincide con `en-US`.

Si quieres controlar la segmentación de forma explícita en lugar de confiar en la detección (lo recomendable si tu app tiene su propio i18n), pasa el idioma en la configuración:

```tsx
<DeepdotsProvider config={{ key: 'YOUR_APP_KEY', language: 'es-ES' }}>
```

:::caution
En la **1.1.7 y anteriores**, esta ruta leía `navigator.language` directamente. En React Native `navigator` existe pero no tiene `language`, así que cualquier popup con un segmento de idioma lanzaba una excepción mientras se evaluaba el trigger. Eso abortaba la evaluación de **todos** los popups de ese evento, no solo el de ese popup. Corregido en la 1.1.8; si ves triggers que no hacen nada en RN, comprueba primero la versión instalada.
:::

Cuando se muestra un popup, el Provider monta un `Modal` a pantalla completa con un `WebView` que contiene la encuesta. El HTML de la encuesta es autocontenido, pero carga `@magicfeedback/native` desde un CDN, así que **renderizar una encuesta requiere acceso a la red**. El estado del popup (`SHOWED` / `PARTIAL` / `COMPLETED`) se reporta automáticamente a `POST /sdk/popups`, y el `user_id` persistente, el `session_id` y el `mini_service` activo se inyectan en los metadatos de identidad de la encuesta.

## Pantallas, scroll y clics

React Native no tiene `window.location`, ni History API, ni DOM. Desde **1.27.0** el SDK toma de tu app la pantalla actual, la profundidad de scroll y los clics:

```tsx
import { createNavigationContainerRef, NavigationContainer } from '@react-navigation/native';
import { DeepdotsScrollView, useDeepdotsNavigation, useDeepdots } from '@magicfeedback/popup-sdk/react-native';

const navigationRef = createNavigationContainerRef();

function Navigation() {
  useDeepdotsNavigation(navigationRef); // screens: no setScreen calls
  return <NavigationContainer ref={navigationRef}>{/* … */}</NavigationContainer>;
}

function Article() {
  const dd = useDeepdots();
  return (
    <DeepdotsScrollView>{/* same props as ScrollView; feeds scroll triggers */}
      <Button title="Buy" onPress={() => dd.triggerClick('buy-button')} />
    </DeepdotsScrollView>
  );
}
```

- **Pantallas.** `useDeepdotsNavigation(ref)` sigue cada cambio de ruta del `NavigationContainer`. Úsalo en un componente debajo del Provider. La pantalla actual envía `page_view`, y el SDK la usa para `segments.path`, `segments.excludedPaths` y el trigger `exit`. Salir de una pantalla pone en cola sus popups de salida para la siguiente. Con la entrada principal, `dd.trackNavigation(ref)` hace lo mismo y devuelve una función que lo detiene.
- **Rutas de pantalla.** La ruta es el nombre de la ruta con una `/` delante (`Cart` → `/Cart`). Configura el popup con esa ruta, o renombra las rutas con `screenName` en la configuración: `screenName: (route) => route.name === 'Cart' ? '/cart' : null`. `null` mantiene el nombre de la ruta. Mientras no se conozca ninguna pantalla, los segmentos de path no bloquean un popup.
- **Scroll.** `DeepdotsScrollView` es un `ScrollView` que reporta cuánto se ha desplazado el contenido. Para un `FlatList` o `SectionList`, pasa `onScroll={useDeepdotsScroll()}`. Cada popup `scroll` se dispara como mucho una vez por pantalla.
- **Clics.** Llama a `dd.triggerClick(id)` en el `onPress` del elemento. Muestra los popups cuyo trigger `click` tiene ese id.
- **Delay.** Los triggers de scroll, clic y `exit` esperan al Delay configurado en Deepdots. Un cambio de pantalla cancela un popup que sigue esperando.

Con la entrada principal (`import { DeepdotsPopups } from '@magicfeedback/popup-sdk'`) los componentes y hooks reciben la instancia del SDK como prop o argumento: `<DeepdotsScrollView sdk={dd}>`, `useDeepdotsNavigation(ref, dd)`.

### Desactiva una señal o repórtala tú

Cada señal se puede desactivar en la configuración: `autoTrack: { screens: false, scroll: false, clicks: false }`. Todas están activas por defecto.

También puedes seguir reportándolas tú. La primera llamada manual desactiva la detección de esa señal en la instancia, así que nada se cuenta dos veces:

| Llamada manual | Desactiva |
| --- | --- |
| `setScreen(name)` | `autoTrack.screens` |
| `onScroll(percentage)` | `autoTrack.scroll` |
| `triggerClick(id)` | `autoTrack.clicks` (en web, el listener de clics del DOM) |

### Reporta las pantallas a mano

Antes de 1.27.0, y con navegadores que no son React Navigation, reporta las pantallas con `setScreen(name)`. El SDK emite un evento `deepdots_page_view` con la duración de la pantalla **anterior** cuando reportas la siguiente. Desde 1.27.0, `setScreen` también alimenta los segmentos de path y los triggers `exit`.

Con React Navigation:

```tsx
import { NavigationContainer, createNavigationContainerRef } from '@react-navigation/native';
import { useDeepdots } from '@magicfeedback/popup-sdk/react-native';

const navRef = createNavigationContainerRef();

function Navigation() {
  const dd = useDeepdots();

  const report = () => {
    const route = navRef.getCurrentRoute();
    if (route) dd.setScreen(route.name);
  };

  return (
    <NavigationContainer ref={navRef} onReady={report} onStateChange={report}>
      <YourStack />
    </NavigationContainer>
  );
}
```

Los nombres de pantalla se normalizan igual que las rutas web: se eliminan las cadenas de consulta y los segmentos numéricos o UUID se convierten en `:id`, así que `/product/123` y `/product/456` se reportan como `/product/:id`.

## Avanzado: configuración manual sin el Provider

Si necesitas tu propia superficie (una bottom sheet, una pantalla dedicada) o tu propio árbol de React, usa `setupReactNative()` y `ReactNativePopupRenderer` directamente. Ambos vienen del punto de entrada **principal**.

```tsx
import { useEffect, useRef, useState } from 'react';
import { AppState, Modal, Platform, View } from 'react-native';
import { WebView } from 'react-native-webview';
import { MMKV } from 'react-native-mmkv';
import DeviceInfo from 'react-native-device-info';
import {
  DeepdotsPopups,
  ReactNativePopupRenderer,
  setupReactNative,
  type ReactNativeSurveyPayload,
} from '@magicfeedback/popup-sdk';

const sdk = new DeepdotsPopups();

export function DeepdotsHost({ children }: { children: React.ReactNode }) {
  const [survey, setSurvey] = useState<ReactNativeSurveyPayload | null>(null);
  const rendererRef = useRef<ReactNativePopupRenderer | null>(null);

  useEffect(() => {
    const renderer = new ReactNativePopupRenderer({
      onShow: (payload) => setSurvey(payload),
      onHide: () => setSurvey(null),
    });
    rendererRef.current = renderer;

    // Fija el renderer, inyecta storage/device/plataforma, llama a init()
    // y conecta AppState → onForeground/onBackground. Devuelve una función de limpieza.
    return setupReactNative(
      sdk,
      { key: 'YOUR_APP_KEY', nodeEnv: __DEV__ ? 'development' : 'production' },
      {
        mmkv: new MMKV({ id: 'deepdots-sdk' }),
        deviceInfo: DeviceInfo,
        appState: AppState,
        platform: Platform.OS === 'ios' ? 'ios' : 'android',
        renderer,
      },
    );
  }, []);

  return (
    <>
      {children}
      {survey ? (
        <Modal visible transparent animationType="slide">
          <View style={{ flex: 1 }}>
            <WebView
              style={{ flex: 1 }}
              originWhitelist={['*']}
              javaScriptEnabled
              source={{ html: survey.html, baseUrl: 'https://sdk.deepdots.com/' }}
              onMessage={(e) => rendererRef.current?.handleMessage(e.nativeEvent.data)}
            />
          </View>
        </Modal>
      ) : null}
    </>
  );
}
```

El renderer es un **puente**, no un stub: `onShow` te entrega `{ surveyId, productId, html }` listo para `<WebView source={{ html }}>`, y `handleMessage` traduce los mensajes del WebView a eventos del SDK: primera interacción → `popup_clicked` (`PARTIAL`), finalización → `survey_completed` (`COMPLETED`), una página que no se pudo enviar → `survey_error`.

Si la encuesta no se puede cargar, el WebView muestra un aviso breve con un botón de cancelar y envía un mensaje `error:*`. Trata cualquier mensaje `error:*` como "listo", para que el contenedor siga abriéndose. La carga fallida no se reporta como clic.

En iOS, el WebView ignora el foco establecido desde JavaScript salvo que el teclado pueda abrirse sin un toque directo. El Provider ya lo hace así. Si montas tú el WebView, añade `keyboardDisplayRequiresUserAction={false}`, para que una pregunta de texto al inicio de una página reciba el cursor.

:::caution[`survey_completed` ya no cierra el popup (1.5.0)]
Hasta la 1.4.0, el renderer desmontaba el WebView en cuanto se completaba la encuesta. Eso ocultaba la pantalla de agradecimiento de la propia encuesta, que acababa de renderizarse. Desde la 1.5.0, `survey_completed` solo informa del estado `COMPLETED`, y `onHide` se llama después, cuando el usuario pulsa el botón de finalización y el WebView envía `popup_close`.

Si tu app asumía que `survey_completed` era el final del flujo, mueve esa lógica a `onHide`. `survey_completed` sigue disparándose exactamente una vez por encuesta completada, así que sigue siendo el sitio correcto para registrar la finalización; solo que no para desmontar la interfaz.
:::

:::caution[Configura `baseUrl` en el WebView]
Pasa siempre `source={{ html, baseUrl: 'https://sdk.deepdots.com/' }}`. Sin `baseUrl`, el WebView se ejecuta en un origen opaco, y la petición interna de la encuesta para cargar `@magicfeedback/native` queda bloqueada en WKWebView (iOS): la encuesta nunca aparece. Además, dale al `WebView` un tamaño real (`style={{ flex: 1 }}`); según tu layout, puede colapsar a altura cero.
:::

### Renderizar la encuesta sin la tarjeta del SDK (`renderChrome`)

Desde la **1.4.0**, cuando montas tu propio contenedor con estilo (un `Modal`, una bottom sheet o una pantalla con su propia tarjeta, fondo, esquinas redondeadas o velo), pasa `renderChrome: false` en la configuración:

```tsx
setupReactNative(
  sdk,
  { key: 'YOUR_APP_KEY', renderChrome: false },
  { /* deps */ },
);
```

Desde la **1.3.0**, el HTML de la encuesta dibuja su propia tarjeta y su velo (cabecera con botón de cerrar, pie con los botones de navegación, tarjeta redondeada, fondo atenuado). Si tu contenedor también tiene estilo, las dos capas se apilan en un **"doble modal"**: una tarjeta dentro de otra. `renderChrome: false` hace que el HTML del WebView sea transparente y de borde a borde para que llene tu contenedor, manteniendo la encuesta totalmente funcional (puente de mensajes, formulario, botones de atrás, inicio, finalizar y enviar, y el botón de cerrar). Tú controlas el marco exterior; el SDK controla la encuesta.

La opción solo afecta a React Native (el HTML del WebView de la encuesta). No tiene efecto en el popup DOM web, y `<DeepdotsProvider>` por defecto la ignora, porque su `Modal` ya es transparente y a pantalla completa (así la ruta integrada muestra una sola tarjeta). Úsala en la ruta manual mostrada arriba.

### Reestilar la propia encuesta

`renderChrome` decide quién dibuja el marco. Para reestilar lo que hay **dentro**, como el texto de las preguntas, las opciones, las escalas de valoración y la cabecera, la barra de progreso y el pie propios del SDK, pasa tu propia hoja de estilos en [`surveyCss`](/es/popup-web/reference/api/#css-personalizado). Se inyecta como última hoja de estilos en el WebView, así que gana en cascada sin tocar los valores por defecto que comparten todos los clientes de Deepdots.

Esa página también lista los nombres de clase que puedes usar. Desde la 1.5.0, el SDK expone los mismos puntos de enganche en el popup web y en este WebView, así que una sola hoja de estilos sirve para ambas plataformas.

### `setupReactNative(sdk, config, deps)`

| Dependencia | Tipo | Valor por defecto si se omite |
| --- | --- | --- |
| `mmkv` | Instancia de MMKV | `config.storage`, si no, en memoria |
| `deviceInfo` | Módulo `react-native-device-info` | `config.device`, si no, se omite |
| `appState` | `AppState` | Sin conexión del ciclo de vida |
| `platform` | `'ios'` / `'android'` / `'web'` | `config.platform`, si no, `Platform.OS` |
| `renderer` | `PopupRenderer` | El renderer por defecto del SDK |
| `errorUtils` | `global.ErrorUtils` | `globalThis.ErrorUtils` si existe |

Todas las dependencias son opcionales. También se exportan helpers de más bajo nivel si quieres construir las piezas tú mismo: `mmkvStorage(mmkv)` (un adaptador `KeyValueStorage` síncrono), `collectRnDevice(deviceInfo)` y `buildSurveyHtml(options)`.

## Errores frecuentes

:::caution
Monta `<DeepdotsProvider>` **una sola vez**, por encima de tu navegador. Montarlo dentro de una pantalla desmonta el modal al navegar y pierde las encuestas en curso.
:::

:::caution
Importa el Provider desde `@magicfeedback/popup-sdk/react-native`. El punto de entrada por defecto está orientado a navegador: funciona en RN (el renderer de encuestas se carga de forma diferida), pero tendrías que conectar tú el almacenamiento, la información del dispositivo, el ciclo de vida y el WebView.
:::

:::caution
Sin `react-native-mmkv` el `user_id` no se persiste: cada arranque parece un usuario nuevo, y los cooldowns ("no volver a mostrar durante N días") se reinician con la app.
:::

:::caution
Los fallos nativos de iOS/Android no se capturan: solo los errores de **JS** no controlados a través de `global.ErrorUtils`. Si usas Crashlytics o Sentry, reenvía sus informes a `reportError()`.
:::

### Usar tu propio tracker de promesas rechazadas (desde 1.27.3)

Hermes admite un solo tracker de promesas rechazadas y una app de React Native no puede leer ni envolver el que está instalado. El SDK instala el suyo para informar de las promesas rechazadas sin controlar, así que un tracker que instales directamente en `HermesInternal` (o que Sentry o Crashlytics instalen por defecto) y el del SDK se sustituyen entre sí: solo el último instalado recibe el rechazo.

Para usar los dos, registra tu tracker a través del SDK. Él llama al tuyo desde el suyo, antes o después de `init()`:

```ts
import { enablePromiseRejectionTracking } from '@magicfeedback/popup-sdk/react-native';

enablePromiseRejectionTracking({
  allRejections: true,
  onUnhandled: (id, error) => myReporter.captureException(error),
  onHandled: (id) => myReporter.markHandled(id),
});
```

Devuelve `false` donde no hay nada que registrar (web, JavaScriptCore). Si prefieres dejar tu tracker solo, pon `autoTrack: { errors: false }` y el SDK no instala ninguno.
