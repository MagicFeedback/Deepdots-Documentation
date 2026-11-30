---
title: Lys og mørk tilstand
description: Mørke Styles og survey-links, der følger den besøgendes enhed.
---

Surveys henter deres farver fra **Style** (Admin › survey › Settings › **Survey styling**).

## Mørke Styles

Når Style-farverne er mørke (boksens baggrund, eller sidens baggrund uden boksfarve), skifter surveyen selv til lys tekst: spørgsmål, svar, felter, knapper og slutskærm. En lys brand-knap på et mørkt kort får mørk tekst.

## Valgfrie mørke farver

Under **Survey styling** har farvefelterne to faner, **Light** og **Dark (optional)**. Udfyld Dark-fanen, når surveyen vises i begge tilstande:

- Et tomt mørkt felt bruger den lyse farve.
- En lys farve i et mørkt felt ignoreres (en standard mørk bruges), og Admin advarer om det.

Hvem vælger tilstanden:

| Hvor | Tilstand |
|---|---|
| Survey-link | Den besøgendes enhed (`prefers-color-scheme`). Tilføj `?mode=dark` eller `?mode=light` til linket for at tvinge en. |
| SDK for popups | Dens egen `appearance`-mulighed. Popup-SDK'et sender den videre til dette SDK. |

## I SDK'et

Siden 2.2.44 vælger SDK'et paletten for hver survey-container:

- En Style med mørk baggrund (`boxBackgroundColor`, eller `backgroundColor` når der ikke er nogen boks) vises med en mørk palette. Lyse Styles ser ud, som de gjorde før.
- Containeren får `data-mf-mode="dark"` (eller `"light"`), og standard-stylesheettet skifter hvert `--mf-*`-farvetoken til sin mørke version.
- Style'ens valgfri `dark`-blok (de samme nøgler som Style'en) sætter kort, svarbokse og brandfarver i mørk tilstand. Uden den bruges standardens mørke tokens.

Tving paletten med muligheden `mode`. Den virker på `generate()` og `previewQuestion()`:

```ts
await form.generate("survey-root", {
  mode: "dark", // "light" | "dark" | "auto" (standard: følg Style'en)
});
```

Brug `mode`, når din app har sit eget lyse og mørke tema, og surveyen skal følge det.

Hvis du vil ændre farverne, så overskriv tokens på survey-containeren, ikke på `:root`. De mørke tokens sættes på containeren, så en ændring på `:root` når dem ikke. Se [Standardværdier](/da/surveys/guides/customization/#standardværdier-leveret-med-sdket).

Uden mørke farver tvinges intet: Style bestemmer, som før.
