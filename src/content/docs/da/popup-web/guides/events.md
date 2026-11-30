---
title: Events
description: Events udsendt af SDK'et og payloaden som hosten modtager.
---

## Events

- `popup_shown`
- `popup_clicked`
- `survey_completed`
- `survey_error`

`popup_shown` udsendes kun, når popuppet faktisk tegnes.

## Basistype

```ts
interface DeepdotsEvent {
  type: 'popup_shown' | 'popup_clicked' | 'survey_completed' | 'survey_error';
  surveyId: string;
  timestamp: number;
  data?: Record<string, unknown>;
}
```

## Abonnement

```ts
const onShown = (event) => console.log(event);

popups.on('popup_shown', onShown);
popups.off('popup_shown', onShown);
```

## Hyppige felter i `data`

- `popupId`
- `action`
- `userId`

## Note om `popup_clicked`

`popup_clicked` betyder, at brugeren har gjort noget i popuppet. På web er `data.action` en af `start_survey`, `manual_send`, `back`, `complete`, `close_icon` eller `partial` (brugeren besvarede en side og gik videre; denne markerer også popuppet som `PARTIAL` i backenden).

Indlæsning af surveyen, start af en afsendelse og valideringsfejl eller afsendelsesfejl er ikke interaktioner og udsender den ikke. Tidligere versioner sendte også `loaded`, `before_submit`, `validation_error_required` og `submit_error`, og to `back`-hændelser for hvert tryk på Tilbage.

I React Native udsender broen den én gang pr. popup, med `action: 'partial'`, ved den første rigtige interaktion (sende et svar eller gå tilbage). Indlæsning af surveyen tæller ikke.

## `survey_error`

Udsendes, når en side i surveyen ikke kunne sendes. Popuppet viser sin generelle fejlbesked. `data` er `{ reason, message }`:

| `reason` | Betydning |
| --- | --- |
| `send_failed` | Svarene blev ikke gemt (HTTP-fejl eller netværksfejl). |
| `no_page` | Surveyen mistede styr på sin aktuelle side. |
| `unknown` | Enhver anden fejl fra survey-rendereren. `message` indeholder dens tekst, afkortet til 300 tegn. |

Et tomt obligatorisk spørgsmål er ikke en fejl, og det udsender den ikke. `survey_error` er ikke en interaktion, så den markerer ikke popuppet som `PARTIAL`. Med analytics slået til sendes den også som `deepdots_survey_error`.

```ts
popups.on('survey_error', (event) => {
  console.warn('Survey error', event.data?.reason, event.data?.message);
});
```

En survey, der slet ikke kan indlæses, viser en kort besked med en knap til at annullere. Det registreres ikke som `popup_clicked`.
