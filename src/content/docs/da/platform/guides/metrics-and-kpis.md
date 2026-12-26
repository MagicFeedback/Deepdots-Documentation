---
title: Metrikker og KPI'er
description: Opret de metrikker, der læses ud af hver feedback, byg KPI'er af dem, og vælg, hvor de vises.
sidebar:
  order: 13
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

En metrik er noget, der måles i hver feedback, fx en butik, et brand eller en vurdering. En KPI er en score, der beregnes ud fra metrikværdier, fx CSAT eller NPS.

Hvor: **Menu › Indstillinger › Metrikker** ([app.deepdots.com/metrics](https://app.deepdots.com/metrics)) og **Menu › Indstillinger › KPI** ([app.deepdots.com/kpis](https://app.deepdots.com/kpis))

Hvem kan gøre det: personer, hvis rolle har tilladelserne til **Målinger**. Oprettelse, redigering og sletning er separate tilladelser.

## Typer af metrikker

Filteret **Type** på siden Metrikker viser tre slags:

- **Automatisk** (**Auto** i kolonnen **Type**): oprettes for dig ud fra et felt, din kilde allerede sender, fx en kolonne eller et spørgsmål i en undersøgelse. Den holdes ude af filtre og dashboards, indtil du slår den til.
- **Manuel**: oprettet af dig, som regel læst ud af feedbackteksten efter metrikkens **Forespørgsel**.
- **KPI**: en score, der beregnes ud fra andre metrikker. De administreres på siden KPI.


## Opret en metrik

1. Klik på **Ny måling** på siden Metrikker.
2. Klik på **Brug skabeloner** for at starte fra en færdig metrik, eller udfyld selv formularen.
3. Udfyld **Navn**, **Beskrivelse**, **Metriknavn**, **Produkt**, **Type** og **Mål**.
4. Tilføj de **Værdier**, den kan have, **Forespørgsel** (hvad der skal ledes efter i feedbacken) og nogle **Eksempler**.
5. Vælg **Brug som filter** og **Begrænset**, og klik derefter på **Send**.

## Rediger eller slet en metrik

Åbn menuen **⋯** på metrikkens række:

- **Rediger** åbner den samme formular. Klik på **Opdater** for at gemme.
- **Tildel** knytter metrikken til de kilder, den skal læses fra.
- **Slet** fjerner den, når du har bekræftet.

På en **AUTO**-metrik er de fleste felter låst, fordi kilden bestemmer dem.

## Favoritter, dashboards og filtre

Ikonerne på hver metriks række slår disse til og fra:

- **Favorit** (hjertet): metrikken vises som sit eget filter i filterlinjen på **Dashboards** og **Udforsker**.
- **Vis i dashboards** / **Skjul fra dashboards**: om dashboards kan bruge den.
- **Brug som filter** / **Stop med at bruge som filter**: om den kan vælges som filter.

## Opret en KPI

1. Klik på **Ny KPI** på siden KPI.
2. Indtast et **Navn**, og vælg **Produkt**.
3. Vælg typen: **CSAT**, **NPS** eller **Nettoscore**, og om **Højere er bedre**.
4. Under **Metrikker og hvordan hver værdi tæller** klikker du på **Tilføj en metrik**. Placer hver værdi som **Positiv**, **Neutral**, **Negativ** eller **Tæller ikke**.
5. Tjek **Forhåndsvisning**, og klik derefter på **Gem**.

## Rediger en KPI

Klik på KPI'en i listen. I menuen **⋯** på en række finder du også:

- **Gør til standard**: den KPI, der bruges, når et dashboard eller Muligheder ikke har valgt nogen.
- **Slet**.

## Godt at vide

- Alle værdier skal være placeret, før en KPI kan gemmes. Værdier, der står som **Tæller ikke**, holdes ude af totalen.
- **Forhåndsvisning** tæller alle besvarelser indtil nu. Intet gemmes, før du klikker på **Gem**.
- En begrænset metrik er kun synlig for roller, der må se begrænsede metrikker.
- Hvis du ændrer en metriks spørgsmål, påvirker det kun ny feedback. Hvis du ændrer, hvordan en KPI tæller værdierne, ændres tidligere resultater også.
- Når du ikke har valgt en KPI, viser dashboards og Muligheder standard KPI'en.
