---
title: Dynamiske surveys
description: Vis AI-styrede surveys, hvor hvert spørgsmål skrives ud fra de tidligere svar, og reagér på hver tur.
---

I en dynamisk survey (AGENT-tilstand) skriver Deepdots' AI spørgsmålene ét ad gangen. Hvert svar sendes til API'et, og AI'en vælger det næste spørgsmål ud fra surveyens brief og alt, der er svaret indtil nu. Surveyen slutter, når AI'en har dækket briefet, når den når det maksimale antal spørgsmål, eller når et svar er krænkende.

Du opsætter en survey som dynamisk i Deepdots. SDK'et viser den med samme udseende og samme spørgsmålstyper som en statisk survey, ét spørgsmål pr. skærm.

:::note
Denne side beskriver 2.2.45 eller nyere (e-mail-tjek, eksklusive svar, `totalIsEstimate`).
:::

## Vis en dynamisk survey

Brug `agentForm()`. Den åbner sessionen med det samme, uden en ekstra forespørgsel:

```ts
import { magicfeedback } from "@magicfeedback/native";

magicfeedback.init({ env: "prod" });

const survey = magicfeedback.agentForm("INTEGRATION_ID", "PUBLIC_KEY");

await survey.generate("survey-root", {
  lang: "da",
  primaryColor: "#0f766e",
});
```

`form()` virker også: den opdager, at surveyen er dynamisk, og giver videre til den samme kode. Det koster én forespørgsel mere, men den læser også surveyens sprog, farver og introduktionstekst fra Deepdots, så du ikke behøver sende `lang` og `primaryColor`.

```ts
const form = magicfeedback.form("INTEGRATION_ID", "PUBLIC_KEY");
await form.generate("survey-root"); // dynamisk eller statisk, SDK'et afgør det
```

Brug `form()`, når den samme kode skal vise alle slags surveys (det gør popup-SDK'erne). Brug `agentForm()`, når du ved, at surveyen er dynamisk, og vil have det første spørgsmål hurtigere.

## Options

`generate(containerId, options)` tager de sædvanlige [`generate()`-options](/da/surveys/reference/api/#formgeneratecontainerid-options) (`addButton`, `sendButtonText`, `successMessage`, `mode`, livscyklus-callbacks...) og derudover disse:

| Option | Standard | Beskrivelse |
|---|---|---|
| `lang` | `"en"` | Sprog for SDK'ets egne tekster (pladsholdere, knapper, beskeder). `agentForm()` henter ikke surveyen, så den kan ikke gætte det. |
| `primaryColor` | ingen | Surveyens brandfarve. `agentForm()` læser ikke surveyens Style, så angiv den her. |
| `resume` | `true` | Hvis den besøgende genindlæser siden, fortsætter sessionen, hvor den var (gemmes i `localStorage` i 30 minutter). |
| `allowBack` | `false` | Viser en Tilbage-knap. Svar gemmes, før AI'en skriver det næste spørgsmål, så et nyt svar gemmer et ekstra svar på det samme spørgsmål. |
| `answerDelimiter` | `", "` | Samler valgmulighederne i et svar med flere valg til den tekst, AI'en læser. |
| `emptyAnswerText` | `""` | Sendes, når et valgfrit spørgsmål står tomt. |
| `requiredMessage` | oversat | Vises under feltet, når et obligatorisk spørgsmål er tomt. |
| `invalidEmailMessage` | oversat | Vises under et e-mail-felt, der ikke indeholder en gyldig e-mailadresse. |
| `blockedMessage` | oversat | Slutskærm, når surveyen stopper på grund af et krænkende svar. |
| `rateLimitMessage` | oversat | Vises, mens SDK'et venter efter for mange forespørgsler. `{seconds}` erstattes af nedtællingen. |
| `onAgentTurnEvent` | ingen | Kaldes efter hvert nyt spørgsmål. Se [Events](#events). |

Tekster, du angiver, vinder altid over oversættelserne.

Hvis surveyen har en introduktionstekst, vises den først, og AI-sessionen åbner først, når den besøgende trykker Start. Med `addButton: false` kalder du `survey.startForm()` fra din egen knap.

## Events

Livscyklus-callbacks virker som i en statisk survey, med én forskel: `total` er det **højeste** antal spørgsmål, AI'en må stille, ikke hvor mange den vil stille. En survey kan vise "af 11" og slutte ved spørgsmål 8. Alle events med `total` har også `totalIsEstimate: true` og `isDynamic: true`, så du kan skjule totalen eller vise fremskridt uden den:

```ts
await survey.generate("survey-root", {
  afterSubmitEvent: ({ progress, total, totalIsEstimate, completed }) => {
    counter.textContent = totalIsEstimate ? `Spørgsmål ${progress + 1}` : `${progress + 1} af ${total}`;
  },
});
```

To callbacks findes kun for dynamiske surveys.

### `onAgentTurnEvent`

Kaldes hver gang AI'en stiller et nyt spørgsmål.

| Felt | Beskrivelse |
|---|---|
| `turn`, `maxTurns` | Nuværende tur og det højeste antal ture. |
| `question` | Det viste spørgsmål i SDK'ets spørgsmålsformat. |
| `isFromBase` | `true`, når det er et af de spørgsmål, der er skrevet i surveyen, `false`, når AI'en har skrevet det. |
| `topic` | Emne, AI'en dækker, når API'et sender det. |
| `coverageGaps`, `coverageSummary` | Hvad AI'en stadig vil vide, og hvad den har dækket, når API'et sender det. |
| `conversation` | Alle spørgsmål og svar indtil nu (`{ role, content, questionType?, questionRef? }`). |

### `onFinishEvent`

Kaldes én gang, når surveyen slutter.

| Felt | Beskrivelse |
|---|---|
| `sessionId` | Id på den feedback, surveyen har oprettet. |
| `reason` | Hvorfor den sluttede (se nedenfor). |
| `turns`, `maxTurns` | Brugte ture og det højeste antal. |
| `conversation` | Hele samtalen. |
| `coverageSummary` | AI'ens opsummering af, hvad den har dækket, når API'et sender den. |
| `timeToCompleted` | Millisekunder fra første spørgsmål til slut. |

| `reason` | Betydning |
|---|---|
| `SHOULD_END` | AI'en vurderer, at den har nok. |
| `NO_QUESTION` | API'et sendte intet næste spørgsmål. |
| `TYPE_NONE` | AI'en afsluttede surveyen med en tom spørgsmålstype. |
| `BLOCKED` | Det sidste svar var krænkende eller uden for rammerne. Slutskærmen viser `blockedMessage`. |
| `MAX_TURNS` | Det højeste antal ture blev nået. |

## Svar og afslutning

Du kalder ikke `send()`. API'et gemmer hvert svar, når det kommer, og markerer feedbacken som gennemført, når surveyen slutter. Tjekkene er de samme som i en statisk survey: et obligatorisk spørgsmål kan ikke stå tomt, et e-mail-felt kræver en gyldig adresse, og et eksklusivt svar ("Ingen af disse") fjerner markeringen fra de andre.

Med `init({ dryRun: true })` skriver AI'en stadig spørgsmålene, men intet gemmes, og en genindlæsning genoptager ikke sessionen.

## Fejl

| Situation | Hvad den besøgende ser |
|---|---|
| For mange forespørgsler (HTTP 429) | Spørgsmålet bliver på skærmen med en nedtælling (`rateLimitMessage`), og derefter kan det samme svar sendes igen. Intet går tabt. |
| AI'en kan ikke skrive det første spørgsmål | SDK'et prøver igen én gang efter 1,5 sekunder og viser derefter en fejl. |
| Forkert public key, survey ikke fundet eller ikke dynamisk | En fejlbesked. `onLoadedEvent` (første spørgsmål) eller `afterSubmitEvent` (senere ture) modtager fejlen. |
| Ingen forbindelse | En fejlbesked. Den besøgende kan sende det samme svar igen. |

Fejlen, dine callbacks modtager, er en `AgentApiError` med en `kind` (`RATE_LIMITED`, `AUTH`, `NOT_FOUND`, `BAD_CONFIG`, `AI_UNAVAILABLE`, `NETWORK` eller `MALFORMED`), HTTP-`status` og `retryable`:

```ts
await survey.generate("survey-root", {
  onLoadedEvent: ({ error }) => {
    if (error?.kind === "AUTH") console.error("Tjek din public key");
  },
});
```

## Metoder

| Metode | Beskrivelse |
|---|---|
| `generate(containerId, options?)` | Viser surveyen og åbner sessionen (efter introduktionen, hvis der er en). |
| `startForm()` | Forlader introduktionen og åbner sessionen. Kun nødvendig med din egen Start-knap. |
| `next()` | Sender det nuværende svar og beder om det næste spørgsmål. Kun nødvendig med `addButton: false`. |
| `answer()` | Svarene på skærmen i SDK'ets svarformat. |
| `getConversation()` | Alle spørgsmål og svar indtil nu. |
| `getSessionId()` | Id på den feedback, der skrives. |
| `reset()` | Rydder sessionen, inklusive kopien, der gemmes til `resume`. |
