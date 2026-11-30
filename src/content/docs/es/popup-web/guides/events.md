---
title: Eventos
description: Eventos emitidos por el SDK y el payload que recibe el host.
---

## Eventos

- `popup_shown`
- `popup_clicked`
- `survey_completed`
- `survey_error`

`popup_shown` solo se emite cuando el popup se dibuja de verdad.

## Tipo base

```ts
interface DeepdotsEvent {
  type: 'popup_shown' | 'popup_clicked' | 'survey_completed' | 'survey_error';
  surveyId: string;
  timestamp: number;
  data?: Record<string, unknown>;
}
```

## Suscripción

```ts
const onShown = (event) => console.log(event);

popups.on('popup_shown', onShown);
popups.off('popup_shown', onShown);
```

## Datos frecuentes en `data`

- `popupId`
- `action`
- `userId`

## Nota sobre `popup_clicked`

`popup_clicked` significa que el usuario ha hecho algo en el popup. En web, `data.action` es uno de `start_survey`, `manual_send`, `back`, `complete`, `close_icon` o `partial` (el usuario respondió una página y avanzó; este además marca el popup como `PARTIAL` en el backend).

Cargar el survey, el inicio de un envío y los errores de validación o de envío no son interacción y no lo emiten. Las versiones anteriores también enviaban `loaded`, `before_submit`, `validation_error_required` y `submit_error`, y dos eventos `back` por cada toque en Volver.

En React Native el puente lo emite una vez por popup, con `action: 'partial'`, en la primera interacción real (enviar una respuesta o volver atrás). Cargar el survey no cuenta.

## `survey_error`

Se emite cuando una página del survey no se pudo enviar. El popup muestra su mensaje de error genérico. `data` es `{ reason, message }`:

| `reason` | Significado |
| --- | --- |
| `send_failed` | Las respuestas no se guardaron (error HTTP o de red). |
| `no_page` | El survey perdió la referencia de su página actual. |
| `unknown` | Cualquier otro error del renderizador del survey. `message` contiene su texto, recortado a 300 caracteres. |

Una pregunta obligatoria vacía no es un error y no lo emite. `survey_error` no es una interacción, así que no marca el popup como `PARTIAL`. Con la analítica activada, también se envía como `deepdots_survey_error`.

```ts
popups.on('survey_error', (event) => {
  console.warn('Survey error', event.data?.reason, event.data?.message);
});
```

Un survey que no se puede cargar en absoluto muestra un aviso breve con un botón de cancelar. Eso no se registra como `popup_clicked`.
