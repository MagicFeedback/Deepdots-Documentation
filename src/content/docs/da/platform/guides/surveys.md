---
title: Undersøgelser og URL-parametre
description: Opret, rediger og del en undersøgelse, og send værdier som et kundenummer med i undersøgelsens link.
sidebar:
  order: 6
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Undersøgelser indsamler svar med dine egne spørgsmål. Du bygger dem i editoren, deler et link eller viser dem i en popup, og alle svar havner i din feedback.

Hvor: **Menu › Datakilder › Spørgeskemaer** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Hvem kan gøre det: alle, hvis rolle har **Integrationer og undersøgelser**, kan se listen. For at oprette skal du have **Opret** og for at redigere **Redigér** i den række i rollen (**Menu › Indstillinger › Brugere**).

## Opret en undersøgelse

1. Klik på **Ny undersøgelse**.
2. Skriv **Undersøgelsesnavn**, og klik på **Opret**. Editoren åbner.
3. Under **Spørgsmål** tilføjer du spørgsmål. Vælgeren grupperer typerne: **Tekst og billede** (**Kort tekst**, **Lang tekst**), **Valg** (**Enkelt valg**, **Flere valgmuligheder**, **Dropdown**, **Ja / Nej**, **Billede**), **Vurderinger** (**Emoji-vurdering**, **Vurderingsnummer**, **Stjernevurdering**, **Skyder**), **Andet** (**Nummer**, **Dato**, **E-mail**, **Samtykke**, **Kontakt**, **Infoside**) og **Rangeringer** (**Prioriteringsliste**, **MaxDiff**, **Pointsystem**, **Matrix**).
4. Brug **Workflow** til betinget logik mellem sider.
5. Klik på **Gem**. **Flere gemmemuligheder** har **Gem og afslut** og **Gem og test**.

**Hjælp mig med at oprette en undersøgelse med AI** skriver spørgsmål ud fra en kort beskrivelse.

## Indstillinger og temaer

Fanen **Indstillinger** har **Spørgeskema detaljer** (navn, beskrivelse, **Undersøgelsens sprog**), **Spørgeskema styling**, **Fremskridt**, **Besvarelser**, **Spørgeskema links og omdirigeringer** og **Browserfanen styling**.

For at genbruge et udseende vælger du et gemt tema under **Spørgeskema styling** (**Tema:**). Administrer temaer med **Temaer** på siden Spørgeskemaer.

## Del undersøgelsen

Åbn **⋯** på undersøgelsens række i listen:

* **Kopiér link** kopierer undersøgelsens link.
* **Del** viser linket og lader dig udfylde svar på forhånd (se nedenfor).
* **Opsætning** viser koden til at indlejre undersøgelsen. For udviklere, se [Surveys SDK](/da/surveys/).

**Forhåndsvisning** åbner undersøgelsen i demotilstand: svar der gemmes ikke. For at vise undersøgelsen på dit site eller i din app bruger du en [popup](/da/platform/guides/popups/).

Linket tager imod svar, så snart du gemmer undersøgelsen.

## URL-parametre og skjulte metadata

Tilføj dine egne værdier til slutningen af undersøgelsens link, fx `?customer=12345&store=north`. Den, der svarer, ser dem ikke.

* Hver parameter gemmes sammen med svaret som metadata med navnet `query-` plus parameterens navn, fx `query-customer` med værdien `12345`.
* For at se den åbner du undersøgelsen, går til **Feedback**, åbner en besvarelse og klikker på dens fane **Metadata**.
* En parameter med samme navn som et spørgsmåls reference udfylder spørgsmålet på forhånd. Under **Del** vælger du spørgsmålet under **Spørgsmål**, vælger en **Værdi** og klikker på **Tilføj**: linket opdateres.
* `?lang=` med en sprogkode åbner undersøgelsen på det sprog.

For kun at tage imod ét svar pr. kunde slår du **Én besvarelse pr. link** til under **Indstillinger › Besvarelser** og indtaster parameteren under **URL-parameter**, fx `orderId`. Hver værdi af den parameter kan svare én gang.

## Rediger, sæt på pause eller slet

Fra rækken: **Rediger undersøgelse**, **Se resultater** og under **⋯**: **Duplikér**, **Sæt analyse på pause**, **Slet**.

## Godt at vide

* Svar, der sendes, mens analysen er sat på pause, gemmes, men analyseres ikke. Når du genoptager, kan du sætte flueben i **Analysér dem** for også at analysere dem. Det tæller med i din månedlige analysegrænse.
* **Én besvarelse pr. link** tæller kun svar, der er afsluttet, efter du har slået det til. Der skelnes ikke mellem store og små bogstaver i parameterens navn.
* Parameterværdier kan tilføjes som kolonner i eksporter fra panelet: vælg dem under **Metadata, der skal tilføjes som kolonner** (kun Rækker eller Kolonner).
* Det kopierede link indeholder allerede `?project=...`. Tilføj dine egne parametre med `&`.
