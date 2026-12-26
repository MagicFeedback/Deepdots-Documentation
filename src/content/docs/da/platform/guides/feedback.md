---
title: Feedback
description: Læs og søg i alle de svar, du modtager, filtrer dem, og se, hvad analysen fandt i hvert enkelt.
sidebar:
  order: 19
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Siden Feedback viser alle de svar, du modtager, fra alle kilder, ét ad gangen. Ved siden af hvert svar ser du, hvad analysen fandt i det: problemer, ros, emner og metrikker.

Hvor: **Menu › Datakilder › Feedback** ([app.deepdots.com/feedback](https://app.deepdots.com/feedback))

Hvem kan gøre det: alle, der kan se feedback.

## Hvad der er på siden

* Kort med totalerne for dine filtre: **Feedback**, **Problemer**, **Ros** og din vigtigste KPI, hver med ændringen over de seneste 30 dage.
* En **Tidslinje** over de tre over tid. Skift mellem **Total** og **Efter datakilde**.
* Listen i tre faner: **Feedback** (svarene), **Problemer** og **Ros** (det, analysen fandt i dem). Hver fane viser sit antal.

Produktet øverst til højre på siden bestemmer, hvilken feedback du ser. Se [Projekter, produkter og filtre](/da/platform/guides/filters-and-selectors/).

## Læs listen

På fanen **Feedback** er hver række ét svar:

| Kolonne | Hvad den viser |
|---|---|
| **Dato** | Hvornår kunden gav feedbacken. |
| **Kilde** | Den undersøgelse eller integration, den kom fra. |
| **Status** | Hvor langt analysen er: **I kø**, **Behandles**, **Færdig**, **Delvis** eller **Fejl**. |
| **Kvalitet** | Hvor brugbart svaret er: lav, middel eller høj. Hold musen over for at se hvorfor. |
| **Resumé** | Et kort resumé af svaret. |
| **Problemer**, **Ros**, **Metrikker** | Hvor mange af hver analysen fandt i det. |

På fanerne **Problemer** og **Ros** er hver række ét problem eller én ros med **Dato**, navn, det **Kundecitat**, det kommer fra, og **Kilde**.

**Delvis** betyder, at analysen er færdig, men at en del af den mangler, fx resuméet eller problemerne. Brug **Regenerer** til at gøre den færdig.

## Søg og filtrer

1. Skriv i søgefeltet. På **Feedback** søger det i titlen, resuméet og det, kunden skrev (svar på undersøgelser, transskriptioner af opkald og anmeldelser; ikke supporttickets). Uden datoer søger det i de seneste 90 dage frem til i dag; ryd datoerne for at søge i alt. På **Problemer** og **Ros** søger det i navn og årsag.
2. Angiv datointerval, **Datakilde** og **Metrikker** i filterlinjen. Favoritmetrikker vises også som deres egne filtre.
3. Vil du have flere, så åbn menuen **⋯**, og klik på **Flere filtre**: **Status**, **Kvalitet** og på fanen **Feedback** også **Færdiggjort** (kun færdige svar på undersøgelser) og et minimum og maksimum antal **Problemer** og **Ros**. Klik på **Gem** for at anvende dem.

Menuen **⋯** har også **Gemte filtre**, **Nulstil**, **Kopiér link** og **Eksportér tabel**.

## Hvad analysen tilføjer til hvert svar

Hvert svar læses, når det kommer ind. Analysen tilføjer:

* **Problemer**: hvad der gik galt for kunden, hver med en årsag og kundens egne ord.
* **Ros**: hvad kunden kunne lide, på samme måde.
* **Emner**: hvert problem og hver ros placeres under ét eller flere emner i dit [emnetræ](/da/platform/guides/topic-tree/).
* **Metrikker**: de værdier, der læses ud af svaret eller sendes af kilden, fx en butik, et abonnement eller en score. Se [Metrikker og KPI'er](/da/platform/guides/metrics-and-kpis/).
* Et **Resumé** og et niveau for **Kvalitet**.

Det er dem, [Udforsker](/da/platform/guides/explorer/), dashboards, [Signaler](/da/platform/guides/signals/) og [Muligheder](/da/platform/guides/opportunities/) tæller.

## Åbn én besvarelse

Klik på en række på en hvilken som helst fane. Besvarelsen åbner i et panel til højre:

1. Øverst: kilden og **Original kilde**, et link til svaret i det værktøj, det kom fra, når der er et.
2. **Detaljer**: **Status**, **Kvalitet** og datoerne. Klik for at åbne det.
3. **Resumé** og **Originaltekst**: svaret, som kunden skrev det. For en undersøgelse hvert spørgsmål med sit svar. For et opkald **Transskription**.
4. Faner med det, der blev fundet: **Problemer**, **Ros**, **Metrikker**, **Metadata** (de ekstra data, der blev sendt med svaret) og **Profil** eller **Rejse**, når kilden sender dem.

Hvert problem og hver ros viser sine emner og kundens citat. **Se originalen** viser citatet på kundens sprog. Tommelfingrene ved siden af fortæller os, om analysen ramte rigtigt eller forkert.

Når en besvarelse er åben, giver **Kopiér link** et link, der åbner den samme besvarelse.

## Eksportér

1. Åbn menuen **⋯**, og klik på **Eksportér tabel**.
2. Vælg formatet:
   * **CSV Excel**: vælg **Feedback**, **Problemer**, **Ros** eller flere. Du får en Excel-fil med ét ark for hver.
   * **PDF**: siden, som du ser den.
3. Klik på **Eksportér**.

Excel-filen følger filtrene på siden. For at eksportere alle svar fra én kilde, se [Eksporter](/da/platform/guides/exports/).

## Godt at vide

* Nye svar viser **I kø** eller **Behandles**, indtil analysen er færdig. Deres problemer og ros vises, når status er **Færdig**.
* Svar kan være på et hvilket som helst sprog. Problemer, ros og resuméer vises på dit produkts sprog.
* Gemte filtre gemmes i din browser. De følger ikke med dig til en anden computer.
* Under **Detaljer** ser personer, der kan redigere feedback, **Regenerer**, og personer, der kan slette feedback, ser **Slet**. **Regenerer** analyserer svaret igen uden ekstra omkostning og uden at tælle med i din månedlige analysegrænse. Sletning kan ikke fortrydes.
