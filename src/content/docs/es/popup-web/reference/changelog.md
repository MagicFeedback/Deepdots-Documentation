---
title: Registro de cambios
description: Qué ha cambiado para quien integra el SDK web de popups en cada versión, de la más reciente a la más antigua, desde la 1.8.2.
---

Los cambios que afectan a cómo se integra el SDK o a lo que ve tu equipo. Versión actual: **1.27.3**. Las versiones anteriores a la 1.8.2 no aparecen aquí.

Cada entrada indica el ajuste o el comportamiento que conviene revisar. Las entradas que no requieren acción también aparecen, para que sepas que ese comportamiento existe.

## 1.27.3

- **React Native: usa tu propio tracker de promesas rechazadas junto al del SDK.** Hermes admite un solo tracker, así que uno instalado por ti (por ejemplo el de Sentry) y el del SDK se sustituían entre sí. Registra el tuyo con `enablePromiseRejectionTracking({ onUnhandled, onHandled, allRejections })` y el SDK lo llama desde el suyo. Consulta [React Native → Usar tu propio tracker de promesas rechazadas](/es/popup-web/reference/react-native/#usar-tu-propio-tracker-de-promesas-rechazadas-desde-1273). Si no haces nada, el SDK sigue capturando los rechazos como antes.

## 1.27.2

- **React Native: las promesas rechazadas sin controlar se capturan de nuevo en Hermes reciente.** En React Native 0.89 el SDK no podía engancharse al tracker, así que los rechazos sin `catch` nunca se informaban como `deepdots_app_crash`. **Acción:** actualiza a 1.27.2 o posterior si dependes de esto; un rechazo con `catch` sigue sin informarse.

## 1.27.0

- **React Native: pantallas, segmentos de path, triggers de scroll y clic sin código del host.** `useDeepdotsNavigation(ref)` (o `trackNavigation(ref)`) sigue un contenedor de React Navigation, así que ya no llamas a `setScreen`. `init({ screenName })` renombra las rutas detectadas. Ver [React Native → Pantallas, scroll y clics](/es/popup-web/reference/react-native/#pantallas-scroll-y-clics).
- **React Native: `segments.path`, `segments.excludedPaths` y los triggers `exit` ya funcionan.** Usan la pantalla actual (`Cart` → `/Cart`), desde el helper de navegación o `setScreen`. **Revisa tus popups:** antes un popup con path coincidía con todas las pantallas en React Native, y ahora solo coincide con sus rutas.
- **React Native: triggers `scroll` y `click`.** Usa `DeepdotsScrollView`, `useDeepdotsScroll()` o `onScroll(percentage)` para el scroll, y `triggerClick(id)` para los clics. Scroll, clic y `exit` esperan al Delay configurado en Deepdots; un cambio de pantalla cancela un popup que sigue esperando.
- **`autoTrack` gana `screens`, `scroll` y `clicks`**, todos activos. Llamar a `setScreen`, `onScroll` o `triggerClick` desactiva la detección correspondiente en esa instancia, así que nada se cuenta dos veces.
- React Native: `autoLaunch()` ya no lanza error con los triggers `exit` y `scroll`.

## 1.26.1 (10 de diciembre de 2026)

- **Un widget de chat ya no tapa el botón de cerrar.** Widgets de chat como Intercom o Zendesk pueden quedar por encima de un popup en la esquina inferior derecha, y la X podía quedar oculta bajo la burbuja. Ahora el popup usa el `z-index` máximo y se mueve al final de `<body>` cada vez que se abre, así que también gana a un widget con el mismo nivel. No cambia nada para quien integra.
- **El id anónimo ya no crea un contacto.** Cuando el host no pasa `userId` (en `init()` o `setUserId()`), la petición de popups lleva `anonymous=true`. La API sirve entonces los popups sin crear un contacto para ese visitante; el contacto se crea con el primer evento del popup. Antes, cada visitante que cargaba la página se convertía en contacto, aunque nunca se mostrara un popup. Una API anterior ignora el parámetro.

## 1.26.0 (9 de diciembre de 2026)

- **`stopTriggers()` quita los triggers de lanzamiento automático.** Deshace lo que configuró `autoLaunch()`: los listeners de scroll, clic y navegación, los triggers de tiempo pendientes y los hooks del historial de los triggers de salida. Llámalo antes de descartar una instancia, por ejemplo cuando se desmonta una SPA. Un segundo `autoLaunch()` en la misma instancia tampoco configura nada dos veces.
- **Interruptor "Collect analytics" por app.** La API indica al SDK si la app recoge analítica. Cuando está desactivado, el SDK no envía nada de analítica (sesiones, pantallas y páginas, eventos, métricas, fallos) y omite la búsqueda de geolocalización por IP. Los popups, sus respuestas y los contactos siguen funcionando. El valor se recuerda, así que al arrancar de nuevo no se envía nada hasta que la API lo confirma; si el interruptor vuelve a activarse, se envía lo que estaba retenido. Las APIs anteriores que no envían el interruptor mantienen la analítica activada.

## 1.25.0 (3 de diciembre de 2026)

- **Una sola app key: `init({ key })`.** La SDK key de los ajustes de tu app en Deepdots sustituye a `apiKey` y a `analytics: { publicKey, integration }`: una clave para popups, analítica y contactos. Las claves antiguas siguen funcionando y ganan si las pasas, así que elimínalas al cambiar. Consulta [Quickstart](/es/popup-web/getting-started/quickstart/#cambiar-desde-las-claves-antiguas).
- **React Native: pasa `mmkv` y `deviceInfo` a `DeepdotsProvider`.** El Provider ya no carga estos módulos por sí mismo, lo que hacía caer las builds de Release al arrancar en Expo 58 / React Native 0.88. **Revisa tu Provider:** sin la prop `mmkv`, el estado se guarda solo en memoria. Consulta [React Native](/es/popup-web/reference/react-native/#inicio-rápido).
- Un popup respondido tras `setUserId()` (login después de `init()`) ahora cuenta su impresión y empieza el cooldown. `setUserId()` vuelve a pedir los popups para el nuevo usuario.

## 1.24.1 (1 de diciembre de 2026)

- React Native: el `page_view` de una pantalla incluye el mini-servicio que estaba activo al entrar en ella.

## 1.24.0 (30 de noviembre de 2026)

- **Encuesta mostrada y completada en la analítica.** Con la analítica activa, un popup mostrado envía `deepdots_survey_shown` y una encuesta terminada envía `deepdots_survey_completed`, ambos con `survey_id` y `popup_id`.
- React Native con `react-native-mmkv` v4: la cola de fallos y la analítica pendiente se vacían después de enviarse.
- El `storage` que pases debe ser síncrono y escribir en disco al momento (MMKV). Un adaptador de AsyncStorage pierde los fallos fatales.

## 1.23.1 (30 de noviembre de 2026)

- **Sin llamadas a la API desde rastreadores y navegadores automatizados.** En bots (Googlebot, Bingbot y otros) y en navegadores controlados por automatización (`navigator.webdriver`), `init()` no hace ninguna llamada a la API en hosts que no sean de desarrollo o de pruebas. **Revisa tus tests end-to-end:** pasa `allowAutomatedBrowsers: true` en las versiones de prueba. Consulta [API](/es/popup-web/reference/api/#initconfig).

## 1.23.0 (26 de noviembre de 2026)

- **Sin analítica desde localhost por defecto.** En `localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0` y `::1`, la analítica se queda en modo de prueba (dry-run) salvo que pases `trackLocalhost: true`. Los popups no se ven afectados.
- **Tamaño del popup y bloqueo de la página.** `style.size` (`small` o `regular`) y `style.blockPage` (por defecto `false`). Consulta [Definición del popup](/es/popup-web/reference/popup-definition/).
- **La barra de progreso puede contar las preguntas respondidas.** Pon `progressMode: 'completed'` en el Style de la encuesta. Consulta [API](/es/popup-web/reference/api/#barra-de-progreso).
- **SDK de encuestas 2.2.47.** Las reglas de salto de una página se comprueban en el orden definido en el Admin, con "Otherwise" al final.
- El registro de errores ignora el ruido del navegador (los mensajes de `ResizeObserver loop`). Los fallos de red o de almacenamiento se registran como advertencias no fatales.
- Se corrigieron las exclusiones de popups por email, dominio o atributo en la primera página de un usuario. Cuando los atributos de contacto son nuevos o han cambiado, la petición del popup espera hasta 1,5 segundos a que se guarde el contacto.

## 1.22.1 (19 de noviembre de 2026)

- El texto por defecto de "Gracias" se lee bien en una tarjeta de encuesta oscura.

## 1.22.0 (18 de noviembre de 2026)

- **Modo claro y oscuro desde tu app.** `init({ appearance: 'system' | 'light' | 'dark' })`, `setAppearance()` y `getAppearance()`. Sin esta opción no cambia nada. Consulta [Modo claro y oscuro](/es/popup-web/guides/dark-mode/).
- Un Style de encuesta oscuro hace que el texto del popup sea claro, sin cambiar el código.
- SDK de encuestas 2.2.44, con la paleta oscura de la encuesta.

## 1.21.1 (18 de noviembre de 2026)

- **React Native:** importar el SDK ya no bloquea la app en versiones recientes de Hermes (Expo SDK 58, React Native 0.88).

## 1.21.0 (13 de noviembre de 2026)

- **React Native:** volver a la app en menos de 5 minutos continúa la misma sesión, así que salir de la app para iniciar sesión en otro sitio ya no cuenta como dos sesiones. Tras actualizar, verás menos sesiones y más largas.
- **Web:** cerrar una pestaña que llevaba mucho tiempo oculta ya no reabre una sesión que el backend ya había cerrado.

## 1.20.0 (11 de noviembre de 2026)

- **React Native:** las promesas rechazadas sin `catch` se registran con Hermes. Para desactivar la captura automática de errores, usa `autoTrack: { errors: false }`.
- **Al iniciar sesión, el visitante anónimo queda vinculado al usuario.** Un login después de empezar como anónimo cuenta como una sola persona, y se conserva el historial de popups.
- Textos del popup en catalán.

## 1.19.0 (6 de noviembre de 2026)

- **Los popups siguen la versión de encuesta asignada en el Admin**, con el SDK de encuestas correspondiente cuando este SDK de popup lo soporta. Consulta [Compatibilidad de versiones de encuesta](/es/popup-web/reference/survey-compatibility/).
- Los textos propios del popup están traducidos a las 24 lenguas oficiales de la UE, además de las anteriores.
- Cada respuesta del popup y cada lote de analítica identifican el SDK y su versión.
- Una encuesta con un email mal escrito muestra el aviso "Introduce una dirección de correo electrónico válida." en lugar de pedir otra vez una respuesta ya dada.
- **El retardo se respeta en todos los triggers.** El Delay configurado en Deepdots se aplica a `event`, `click`, `scroll`, `time_on_page` y `exit`. Antes se ignoraba en la mayoría.
- **React Native:** el ciclo de vida es automático (`autoTrack.lifecycle`, activado por defecto). En iOS, un pequeño módulo nativo mantiene vivo el envío de analítica que cierra la sesión cuando la app pasa a segundo plano. Ejecuta `pod install` tras actualizar.
- La opción `backgroundTask` sustituye a ese módulo.

## 1.18.0 (30 de octubre de 2026)

- **Nuevo evento `survey_error`**, que se emite cuando una página de la encuesta no se puede enviar. También se envía a la analítica como `deepdots_survey_error`. Consulta [Eventos](/es/popup-web/guides/events/#survey_error).
- Una página que la API no guardó muestra el mensaje de error al guardar, no el de pregunta obligatoria.

## 1.17.2 (29 de octubre de 2026)

- Un popup que no se dibuja ya no cuenta como mostrado, y su cooldown no empieza.
- Un popup en una esquina ya no bloquea la página que queda debajo.
- El SDK se recupera si el renderizador del popup no se descarga, e interna de nuevo en el siguiente trigger.

## 1.17.0 (26 de octubre de 2026)

- El id de sesión de analítica lo crea el SDK cuando se abre la sesión, así que una respuesta perdida ya no divide una visita.
- Un lote que falla se reintenta dentro de su propia sesión.
- **React Native:** un lote de cierre que no se pudo enviar se recupera en el siguiente arranque.
- La captura de errores empieza cuando se concede el consentimiento después de `init()`, y en apps que llaman a `init()` directamente.

## 1.16.1 y 1.16.0 (23 de octubre de 2026)

- `setContactAttributes()` reintenta tras un envío fallido, y resuelve a `false` cuando el envío falla.
- Los atributos de contacto se envían para cada usuario de un dispositivo compartido.
- Una encuesta que no se puede cargar muestra el aviso "No hemos podido cargar esta encuesta." con un botón de cancelar, en lugar de un formulario vacío con un botón de enviar.

## 1.15.0 (21 de octubre de 2026)

- **Opción `cspNonce`** para páginas con una Content-Security-Policy estricta. Consulta [Angular](/es/popup-web/reference/angular/#content-security-policy).
- En la página solo se crea un contenedor de popup.

## 1.14.0 (20 de octubre de 2026)

- SDK de encuestas 2.2.33: las preguntas de seguimiento usan las respuestas anteriores de la encuesta. Tu integración no cambia.

## 1.13.0 (16 de octubre de 2026)

- Los eventos de actividad llevan la pantalla en la que está el usuario, así que no se pierde la última pantalla de una visita.

## 1.12.0 (15 de octubre de 2026)

- `deepdots_session_start` incluye un parámetro `reason`. Consulta [Analítica → Sesiones](/es/popup-web/guides/analytics/#sesiones).

## 1.11.0 (13 de octubre de 2026)

- **`popup_clicked` solo registra interacción del usuario.** El SDK ya no lo emite al cargar la encuesta, al iniciar un envío, ni con errores de validación o de envío. Un toque en Back emite un solo `back`. Actualiza cualquier listener que dependiera de los antiguos `loaded` o de las acciones de error.
- **Recargar no corta la sesión de analítica.** Al recargar la página o navegar a otra con recarga completa, la sesión se suspende y la misma visita continúa si vuelves en un minuto.
- Los eventos disparados antes de cargar los popups se conservan y se evalúan cuando llegan.
- El foco pasa a un campo de texto cuando es la primera pregunta de la página.
- **React Native:** cargar una encuesta ya no cuenta como interacción.

## 1.10.0 (8 de octubre de 2026)

- **Encuestas multilingües.** El idioma resuelto en `init()` se pasa a la encuesta, y los textos del popup siguen el idioma que comunica la encuesta.

## 1.9.0 (6 de octubre de 2026)

- `getFeedbackSessionId()` y `init({ onFeedbackSession })` vinculan tu backend con el feedback en el que se convierte una sesión. Consulta [Analítica](/es/popup-web/guides/analytics/#vincular-tu-backend-a-una-sesión).
- Las respuestas que llegan después de cerrarse una sesión ya no la reabren.
- Las opciones de la encuesta ya no parecen seleccionadas en pantallas táctiles antes de tocarlas.

## 1.8.5 (30 de septiembre de 2026)

- `deepdots_page_view` incluye el `path` real junto al `screen` normalizado.
- Pasar de un elemento a otro de la misma pantalla cuenta como una nueva vista de página.

## 1.8.4 (30 de septiembre de 2026)

- El registro de la analítica en modo de prueba solo aparece con `debug: true`.

## 1.8.3 (29 de septiembre de 2026)

- Una pestaña visible envía su actividad al menos cada 5 minutos, así las sesiones no se cierran como abandonadas mientras el usuario lee.
- Una pestaña oculta durante 30 minutos o más inicia una sesión nueva al volver.
- Nueva opción `geolocation`. La búsqueda de país y ciudad solo se ejecuta cuando su resultado se envía, y como máximo una vez por instancia del SDK.

## 1.8.2 (25 de septiembre de 2026)

- **Las sesiones de analítica se cierran de forma fiable.** Los lotes se envían con `fetch`, y el lote de cierre también con `keepalive`. Antes, las sesiones que terminaban al cerrar la pestaña podían perderse.
- Volver a una página desde la caché de adelante/atrás reanuda el seguimiento.
- Varias pestañas ya no se sobrescriben el historial de popups.
- `FeedbackSinkOptions.sendBeaconImpl` se ignora y solo se mantiene por compatibilidad de tipos.
