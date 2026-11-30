---
title: Encuestas dinámicas
description: Pinta encuestas guiadas por IA, donde cada pregunta se escribe a partir de las respuestas anteriores, y reacciona a cada turno.
---

En una encuesta dinámica (modo AGENT) la IA de Deepdots escribe las preguntas de una en una. Cada respuesta va a la API, y la IA elige la siguiente pregunta según el brief de la encuesta y todo lo respondido hasta ese momento. La encuesta termina cuando la IA ha cubierto el brief, cuando llega al máximo de preguntas permitido o cuando una respuesta es ofensiva.

La encuesta se configura como dinámica en Deepdots. El SDK la pinta con el mismo aspecto y los mismos tipos de pregunta que una encuesta estática, una pregunta por pantalla.

:::note
Esta página describe la 2.2.45 o posterior (validación de email, respuestas exclusivas, `totalIsEstimate`).
:::

## Pintar una encuesta dinámica

Usa `agentForm()`. Abre la sesión directamente, sin ninguna petición previa:

```ts
import { magicfeedback } from "@magicfeedback/native";

magicfeedback.init({ env: "prod" });

const survey = magicfeedback.agentForm("INTEGRATION_ID", "PUBLIC_KEY");

await survey.generate("survey-root", {
  lang: "es",
  primaryColor: "#0f766e",
});
```

`form()` también sirve: detecta que la encuesta es dinámica y pasa al mismo código. Cuesta una petición más, pero además lee de Deepdots el idioma, los colores y el texto de introducción de la encuesta, así que no hace falta pasar `lang` ni `primaryColor`.

```ts
const form = magicfeedback.form("INTEGRATION_ID", "PUBLIC_KEY");
await form.generate("survey-root"); // dinámica o estática, decide el SDK
```

Usa `form()` cuando el mismo código tenga que pintar cualquier encuesta (es lo que hacen los SDK de popups). Usa `agentForm()` cuando sepas que la encuesta es dinámica y quieras la primera pregunta antes.

## Opciones

`generate(containerId, options)` acepta las [opciones habituales de `generate()`](/es/surveys/reference/api/#formgeneratecontainerid-options) (`addButton`, `sendButtonText`, `successMessage`, `mode`, los callbacks del ciclo de vida...) y además estas:

| Opción | Por defecto | Descripción |
|---|---|---|
| `lang` | `"en"` | Idioma de los textos propios del SDK (placeholders, botones, mensajes). `agentForm()` no descarga la encuesta, así que no puede deducirlo. |
| `primaryColor` | ninguno | Color de marca de la encuesta. `agentForm()` no lee el Style de la encuesta, así que pásalo aquí. |
| `resume` | `true` | Si el visitante recarga la página, la sesión sigue donde estaba (se guarda en `localStorage` durante 30 minutos). |
| `allowBack` | `false` | Muestra un botón Atrás. Las respuestas se guardan antes de que la IA escriba la siguiente pregunta, así que volver a responder guarda una segunda respuesta para la misma pregunta. |
| `answerDelimiter` | `", "` | Une las opciones de una respuesta múltiple en el texto que lee la IA. |
| `emptyAnswerText` | `""` | Se envía cuando una pregunta opcional se deja vacía. |
| `requiredMessage` | traducido | Aparece bajo el campo cuando una pregunta obligatoria está vacía. |
| `invalidEmailMessage` | traducido | Aparece bajo un campo de email que no contiene un email válido. |
| `blockedMessage` | traducido | Pantalla final cuando la encuesta se para por una respuesta ofensiva. |
| `rateLimitMessage` | traducido | Aparece mientras el SDK espera tras demasiadas peticiones. `{seconds}` se sustituye por la cuenta atrás. |
| `onAgentTurnEvent` | ninguno | Se llama tras cada pregunta nueva. Ver [Eventos](#eventos). |

Los textos que pases siempre ganan a las traducciones.

Si la encuesta tiene texto de introducción, se muestra primero y la sesión de IA solo se abre cuando el visitante pulsa Empezar. Con `addButton: false`, llama a `survey.startForm()` desde tu propio botón.

## Eventos

Los callbacks del ciclo de vida funcionan como en una encuesta estática, con una diferencia: `total` es el **máximo** de preguntas que la IA puede hacer, no cuántas hará. Una encuesta puede mostrar "de 11" y terminar en la pregunta 8. Todos los eventos que llevan `total` llevan también `totalIsEstimate: true` e `isDynamic: true`, para que puedas ocultar el total o mostrar el progreso sin él:

```ts
await survey.generate("survey-root", {
  afterSubmitEvent: ({ progress, total, totalIsEstimate, completed }) => {
    counter.textContent = totalIsEstimate ? `Pregunta ${progress + 1}` : `${progress + 1} de ${total}`;
  },
});
```

Hay dos callbacks que solo existen en las encuestas dinámicas.

### `onAgentTurnEvent`

Se llama cada vez que la IA hace una pregunta nueva.

| Campo | Descripción |
|---|---|
| `turn`, `maxTurns` | Turno actual y máximo de turnos permitido. |
| `question` | La pregunta mostrada, en el formato de pregunta del SDK. |
| `isFromBase` | `true` si es una de las preguntas escritas en la encuesta, `false` si la ha escrito la IA. |
| `topic` | Tema que está cubriendo la IA, cuando la API lo envía. |
| `coverageGaps`, `coverageSummary` | Lo que la IA aún quiere saber y lo que ya ha cubierto, cuando la API lo envía. |
| `conversation` | Todas las preguntas y respuestas hasta ahora (`{ role, content, questionType?, questionRef? }`). |

### `onFinishEvent`

Se llama una vez cuando termina la encuesta.

| Campo | Descripción |
|---|---|
| `sessionId` | Id del feedback que ha creado la encuesta. |
| `reason` | Por qué terminó (ver abajo). |
| `turns`, `maxTurns` | Turnos usados y máximo permitido. |
| `conversation` | La conversación completa. |
| `coverageSummary` | El resumen de la IA de lo que ha cubierto, cuando la API lo envía. |
| `timeToCompleted` | Milisegundos desde la primera pregunta hasta el final. |

| `reason` | Significado |
|---|---|
| `SHOULD_END` | La IA decide que ya tiene suficiente. |
| `NO_QUESTION` | La API no envió siguiente pregunta. |
| `TYPE_NONE` | La IA terminó la encuesta con un tipo de pregunta vacío. |
| `BLOCKED` | La última respuesta era ofensiva o estaba fuera de límites. La pantalla final muestra `blockedMessage`. |
| `MAX_TURNS` | Se alcanzó el máximo de turnos permitido. |

## Respuestas y finalización

No llamas a `send()`. La API guarda cada respuesta según llega y marca el feedback como completado cuando termina la encuesta. Las validaciones son las mismas que en una encuesta estática: una pregunta obligatoria no se puede dejar vacía, un campo de email necesita una dirección válida y una respuesta exclusiva ("Ninguna de estas") desmarca las demás.

Con `init({ dryRun: true })` la IA sigue escribiendo las preguntas, pero no se guarda nada y una recarga no retoma la sesión.

## Errores

| Situación | Qué ve el visitante |
|---|---|
| Demasiadas peticiones (HTTP 429) | La pregunta sigue en pantalla con una cuenta atrás (`rateLimitMessage`) y luego se puede enviar la misma respuesta. No se pierde nada. |
| La IA no consigue escribir la primera pregunta | El SDK reintenta una vez a los 1,5 segundos y luego muestra un error. |
| Public key incorrecta, encuesta no encontrada o no dinámica | Un mensaje de error. `onLoadedEvent` (primera pregunta) o `afterSubmitEvent` (turnos siguientes) recibe el error. |
| Sin conexión | Un mensaje de error. El visitante puede enviar la misma respuesta otra vez. |

El error que reciben tus callbacks es un `AgentApiError` con un `kind` (`RATE_LIMITED`, `AUTH`, `NOT_FOUND`, `BAD_CONFIG`, `AI_UNAVAILABLE`, `NETWORK` o `MALFORMED`), el `status` HTTP y `retryable`:

```ts
await survey.generate("survey-root", {
  onLoadedEvent: ({ error }) => {
    if (error?.kind === "AUTH") console.error("Revisa la public key");
  },
});
```

## Métodos

| Método | Descripción |
|---|---|
| `generate(containerId, options?)` | Pinta la encuesta y abre la sesión (tras la introducción, si la hay). |
| `startForm()` | Sale de la introducción y abre la sesión. Solo hace falta con tu propio botón Empezar. |
| `next()` | Envía la respuesta actual y pide la siguiente pregunta. Solo hace falta con `addButton: false`. |
| `answer()` | Las respuestas en pantalla, en el formato de respuesta del SDK. |
| `getConversation()` | Todas las preguntas y respuestas hasta ahora. |
| `getSessionId()` | Id del feedback que se está escribiendo. |
| `reset()` | Borra la sesión, incluida la copia guardada para `resume`. |
