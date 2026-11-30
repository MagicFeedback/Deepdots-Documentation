---
title: Dynamic surveys
description: Render AI-driven surveys, where each question is written from the previous answers, and react to every turn.
---

In a dynamic survey (AGENT mode) Deepdots' AI writes the questions one at a time. Each answer goes to the API, and the AI picks the next question from the survey's brief and everything answered so far. The survey ends when the AI has covered the brief, when it reaches the most questions allowed, or when an answer is abusive.

You set a survey up as dynamic in Deepdots. The SDK renders it with the same look and question types as a static survey, one question per screen.

:::note
This page describes 2.2.45 or later (email check, exclusive answers, `totalIsEstimate`).
:::

## Render a dynamic survey

Use `agentForm()`. It opens the session straight away, with no extra request:

```ts
import { magicfeedback } from "@magicfeedback/native";

magicfeedback.init({ env: "prod" });

const survey = magicfeedback.agentForm("INTEGRATION_ID", "PUBLIC_KEY");

await survey.generate("survey-root", {
  lang: "en",
  primaryColor: "#0f766e",
});
```

`form()` works too: it detects that the survey is dynamic and hands over to the same code. It costs one more request, but it also reads the survey's language, colours and introduction text from Deepdots, so you do not have to pass `lang` and `primaryColor`.

```ts
const form = magicfeedback.form("INTEGRATION_ID", "PUBLIC_KEY");
await form.generate("survey-root"); // dynamic or static, the SDK decides
```

Use `form()` when the same code must render any survey (that is what the popup SDKs do). Use `agentForm()` when you know the survey is dynamic and want the first question sooner.

## Options

`generate(containerId, options)` takes the usual [`generate()` options](/surveys/reference/api/#formgeneratecontainerid-options) (`addButton`, `sendButtonText`, `successMessage`, `mode`, the lifecycle callbacks...) plus these:

| Option | Default | Description |
|---|---|---|
| `lang` | `"en"` | Language of the SDK's own texts (placeholders, buttons, messages). `agentForm()` does not fetch the survey, so it cannot guess it. |
| `primaryColor` | none | Brand colour of the survey. `agentForm()` does not read the survey Style, so pass it here. |
| `resume` | `true` | If the visitor reloads the page, the session continues where it was (kept in `localStorage` for 30 minutes). |
| `allowBack` | `false` | Shows a Back button. Answers are stored before the AI writes the next question, so answering again stores a second answer for the same question. |
| `answerDelimiter` | `", "` | Joins the options of a multiple-choice answer into the text the AI reads. |
| `emptyAnswerText` | `""` | Sent when an optional question is left empty. |
| `requiredMessage` | translated | Shown under the field when a required question is empty. |
| `invalidEmailMessage` | translated | Shown under an email field that does not hold an email address. |
| `blockedMessage` | translated | End screen when the survey stops because of an abusive answer. |
| `rateLimitMessage` | translated | Shown while the SDK waits after too many requests. `{seconds}` is replaced by the countdown. |
| `onAgentTurnEvent` | none | Called after each new question. See [Events](#events). |

Explicit texts always win over the translations.

If the survey has an introduction text, it shows first and the AI session only opens when the visitor presses Start. With `addButton: false`, call `survey.startForm()` from your own button.

## Events

The lifecycle callbacks work as in a static survey, with one difference: `total` is the **most** questions the AI may ask, not how many it will ask. A survey can show "of 11" and end at question 8. Every event that carries `total` also carries `totalIsEstimate: true` and `isDynamic: true`, so you can hide the total or show progress without it:

```ts
await survey.generate("survey-root", {
  afterSubmitEvent: ({ progress, total, totalIsEstimate, completed }) => {
    counter.textContent = totalIsEstimate ? `Question ${progress + 1}` : `${progress + 1} of ${total}`;
  },
});
```

Two callbacks exist only for dynamic surveys.

### `onAgentTurnEvent`

Called each time the AI asks a new question.

| Field | Description |
|---|---|
| `turn`, `maxTurns` | Current turn and the most turns allowed. |
| `question` | The question shown, in the SDK's question format. |
| `isFromBase` | `true` when it is one of the questions written in the survey, `false` when the AI wrote it. |
| `topic` | Topic the AI is covering, when the API sends it. |
| `coverageGaps`, `coverageSummary` | What the AI still wants to learn and what it has covered so far, when the API sends them. |
| `conversation` | Every question and answer so far (`{ role, content, questionType?, questionRef? }`). |

### `onFinishEvent`

Called once when the survey ends.

| Field | Description |
|---|---|
| `sessionId` | Id of the feedback the survey created. |
| `reason` | Why it ended (see below). |
| `turns`, `maxTurns` | Turns used and the most allowed. |
| `conversation` | The whole conversation. |
| `coverageSummary` | The AI's summary of what it covered, when the API sends it. |
| `timeToCompleted` | Milliseconds from the first question to the end. |

| `reason` | Meaning |
|---|---|
| `SHOULD_END` | The AI decided it has enough. |
| `NO_QUESTION` | The API sent no next question. |
| `TYPE_NONE` | The AI ended the survey with an empty question type. |
| `BLOCKED` | The last answer was abusive or off-limits. The end screen shows `blockedMessage`. |
| `MAX_TURNS` | The most turns allowed were reached. |

## Answers and completion

You do not call `send()`. The API stores each answer as it arrives and marks the feedback completed when the survey ends. The visitor's checks are the same as in a static survey: a required question cannot be left empty, an email field needs a valid address, and an exclusive answer ("None of these") unchecks the others.

With `init({ dryRun: true })` the AI still writes the questions, but nothing is stored, and a reload does not resume the session.

## Errors

| Situation | What the visitor sees |
|---|---|
| Too many requests (HTTP 429) | The question stays on screen with a countdown (`rateLimitMessage`), then the same answer can be sent again. Nothing is lost. |
| The AI fails to write the first question | The SDK retries once after 1.5 seconds, then shows an error. |
| Wrong public key, survey not found or not dynamic | An error message. `onLoadedEvent` (first question) or `afterSubmitEvent` (later turns) receives the error. |
| No connection | An error message. The visitor can send the same answer again. |

The error passed to your callbacks is an `AgentApiError` with a `kind` (`RATE_LIMITED`, `AUTH`, `NOT_FOUND`, `BAD_CONFIG`, `AI_UNAVAILABLE`, `NETWORK` or `MALFORMED`), the HTTP `status` and `retryable`:

```ts
await survey.generate("survey-root", {
  onLoadedEvent: ({ error }) => {
    if (error?.kind === "AUTH") console.error("Check the public key");
  },
});
```

## Methods

| Method | Description |
|---|---|
| `generate(containerId, options?)` | Renders the survey and opens the session (after the introduction, if there is one). |
| `startForm()` | Leaves the introduction and opens the session. Only needed with your own Start button. |
| `next()` | Sends the current answer and asks for the next question. Only needed with `addButton: false`. |
| `answer()` | The answers on screen, in the SDK's answer format. |
| `getConversation()` | Every question and answer so far. |
| `getSessionId()` | Id of the feedback being written. |
| `reset()` | Clears the session, including the copy kept for `resume`. |
