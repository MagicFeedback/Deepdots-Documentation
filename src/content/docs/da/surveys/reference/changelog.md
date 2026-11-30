---
title: Changelog
description: Hvad der er ændret i @magicfeedback/native siden 2.2.31, med de ændringer der kan kræve en handling fra din side.
---

Denne dokumentation dækker **2.2.48**, den seneste version på npm. Denne side lister de ændringer, en integrator kan se, fra 2.2.32 til 2.2.48. Ældre versioner findes i [dokumentationen for 2.2.31](https://www.npmjs.com/package/@magicfeedback/native?activeTab=versions).

## Ændringer, der kan kræve handling

- **2.2.43:** stylesheettet style'r ikke længere din side. Generelle `h2`-, `p`- og `input`-regler gælder kun inde i surveyen. Hvis din egen markup var afhængig af dem, så tilføj dine egne styles.
- **2.2.41:** spørgsmålenes undertitler er venstrestillede som standard. Før tog de justeringen fra værtssiden.
- **2.2.37 og 2.2.39:** indsendelsesfejl har en `code`. En ugyldig e-mail rapporteres nu som `INVALID_EMAIL` i stedet for `"No response"`. Se [Livscyklus-events](/da/surveys/guides/events/).
- **2.2.47:** springregler kontrolleres i den rækkefølge, der er sat i Admin, ikke efter oprettelsesdato.
- **2.2.32:** opfølgningsspørgsmål kræver en API, der accepterer de tidligere svar og de kommende spørgsmål. En ældre API svarer `422`, og surveyen fortsætter uden opfølgning.

## 2.2.48 (26. nov. 2026)

- Opfølgningsanmodninger sender `lang`, det sprog surveyen vises på, så AI-opfølgningen skrives på det sprog.
- En matrix viser sine rækker på surveyens sprog, når API'et leverer oversatte rækker. Svarene bruger stadig rækkerne på standardsproget.

## 2.2.47 (26. nov. 2026)

- Springregler kontrolleres i den rækkefølge, der er sat i Admin. Reglen "Altid" / "Ellers" er stadig sidst.
- Lange ord og URL'er brydes over på næste linje i stedet for at løbe ud af kortet.

## 2.2.46 (24. nov. 2026)

- Opfølgningen på et åbent spørgsmål hentes, mens den besvarende skriver. Næste venter ikke længere, så der er ingen pause på omkring et sekund.

## 2.2.45 (23. nov. 2026), dynamiske undersøgelser

- Et e-mailfelt i en dynamisk undersøgelse afviser tekst, der ikke er en e-mailadresse. Beskeden kommer fra den nye mulighed `invalidEmailMessage`.
- `total` er det højeste antal spørgsmål, agenten må stille, ikke hvor mange den vil stille. Tællerens events sender `totalIsEstimate: true` og `isDynamic: true`, så du kan skjule totalen.

## 2.2.44 (18. nov. 2026), mørk tilstand

- En Style med mørk baggrund vises med en mørk palette. Lyse Styles ser ud, som de gjorde før.
- Ny mulighed `mode`: `"light"`, `"dark"` eller `"auto"`, på `generate()` og `previewQuestion()`. Se [Lys og mørk tilstand](/da/surveys/guides/dark-mode/).
- Farverne er nu `--mf-*`-tokens, så du kan overskrive dem. Se [Tilpasning](/da/surveys/guides/customization/#standardværdier-leveret-med-sdket).

## 2.2.43 (17. nov. 2026)

- Standard-stylesheettet er afgrænset til surveyen. Se første punkt under "Ændringer, der kan kræve handling".

## 2.2.42 (13. nov. 2026), slutskærme

- En undersøgelse kan have mere end én slutskærm. `afterSubmitEvent` indeholder `endScreen` (`{id, message}` eller `null`).

## 2.2.41 (11. nov. 2026)

- Undertitlens justering kan sættes pr. spørgsmål i Admin. Undertitler er venstrestillede som standard.

## 2.2.40 (10. nov. 2026)

- Stjerneratings kan bruge surveyens primære farve i stedet for gul.
- Katalansk (`ca`) understøttes. En Ja/Nej-rute gemt med en oversat valgmulighed matcher nu.

## 2.2.39 (4. nov. 2026), sprog

- Hver tekst SDK'et renderer, er oversat til de 24 officielle EU-sprog. Se [Sprog](/da/surveys/guides/customization/#sprog).
- E-mailfelter rapporterer `INVALID_EMAIL` ved indsendelse, når teksten ikke er en e-mailadresse.

## 2.2.38 (3. nov. 2026), e-mail

- I et e-mailfelt skriver Option/Alt + 2 `@`, på alle tastaturlayouts.
- En valgfri @-knap kan sidde ved siden af feltet eller inde i det. Den sættes pr. spørgsmål i Admin.

## 2.2.37 (30. okt. 2026)

- Fejl fra `send()` og `finish()` er `SubmitError`-objekter med en `code`: `REQUIRED`, `INVALID_EMAIL`, `SEND_FAILED` eller `NO_PAGE`. Beskederne er uændrede.

## 2.2.36 (27. okt. 2026)

- Et enkeltvalgsspørgsmål kan vise sine valgmuligheder som en række lige store bokse (`direction: "row"`, sættes i Admin).
- Numeriske ratingskalaer kan vise en tekst over hvert tal. Placeringen af min/maks-teksten kan sættes.

## 2.2.34 og 2.2.33 (19. og 20. okt. 2026), links

- `?autoadvance=true` på et survey-link sender et forududfyldt første spørgsmål automatisk. Se [Automatisk videre](/da/surveys/guides/customization/).
- I `onLoadedEvent` er `autoAdvancing` `true`, mens den første side sendes.
- En stjerne-rating, der forududfyldes fra URL'en, viser den valgte score.

## 2.2.32 (16. okt. 2026), opfølgningsspørgsmål

- Opfølgningsanmodningen sender de tidligere svar og de spørgsmål, der endnu kommer, så opfølgningen ikke gentager eller overlapper dem. Det kræver API-ændringen beskrevet ovenfor og ingen kodeændring fra din side.
