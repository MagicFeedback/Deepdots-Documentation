---
title: Eksporter
description: Download besvarelserne fra en undersøgelse eller integration som CSV eller Google Sheets, eller gem en side som PDF.
sidebar:
  order: 9
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Du kan tage dine besvarelser ud af platformen som en CSV-fil eller et Google Sheet og gemme resultatsider som PDF.

Hvor: **Menu › Datakilder › Spørgeskemaer** eller **Menu › Datakilder › Integrationer** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Hvem kan gøre det: alle, hvis rolle kan se **Integrationer og undersøgelser**.

## Eksportér alt fra en kilde

1. Åbn **⋯** på rækken for undersøgelsen eller integrationen, og klik på **Eksportér**.
2. Under **Eksporter data** angiver du **Navn** og **Format**: **CSV Excel** eller **Google Sheets**.
3. Under **Sådan vises spørgsmål og svar** vælger du **Rækker** eller **Kolonner**. Google Sheets tilbyder også **Pivot (spørgsmål i kolonner og svar i rækker)**.
4. Valgfrit: vælg metrikker, der skal tilføjes som kolonner, under **Hvilke metrikker vil du gerne vise?**, og sæt flueben ved **Brug kun fuldførte feedbacks**.
5. Klik på **Eksportér**.

Denne eksport tager alle besvarelser fra kilden uden datofilter.

## Eksportér en periode eller en filtreret visning

1. Åbn undersøgelsen eller integrationen, og gå til **Resultater**.
2. Angiv periode og svarfiltre på siden.
3. Klik på **Eksportér resultater**, og vælg **PDF**, **CSV Excel** eller **Google Sheets**.
4. For CSV giver **Resultater** totalerne pr. svar i stedet for én linje pr. besvarelse.
5. Klik på **Eksportér**.

CSV- og Google Sheets-filerne følger sidens periode og filtre. PDF'en er siden Resultater, som du ser den.

## Hvad du får

* **CSV Excel** downloader en CSV-fil, der kan åbnes i Excel.
* **Google Sheets** opretter et nyt ark, deler det med din e-mail og åbner det i en ny fane. Med **Pivot** har arket en ekstra fane med de numeriske værdier.
* **PDF** gemmer siden, som du ser den.

## Andre PDF-eksporter

**Udforsker** og **Dashboards** har **Eksportér PDF** i deres menu. **Signaler** og **Muligheder** kan også eksporteres som PDF.

## Godt at vide

* **Rækker**, **Kolonner** og **Pivot** indeholder kun besvarelser, hvis analyse er færdig. En besvarelse, der blev sendt for få minutter siden, kan mangle. Besvarelser, der modtages, mens analysen af en integration er sat på pause, vises hverken i panelet eller i eksporter, medmindre du vælger at analysere dem, når du genoptager.
* En CSV fra rækkemenuen, eller med **Resultater** valgt, kommer fra et downloadlink, der virker i 24 timer.
* Værdier, der sendes med i undersøgelseslinket (URL-parametre), kan tilføjes som kolonner i **Rækker** og **Kolonner**: vælg dem under **Metadata, der skal tilføjes som kolonner**. Hver af dem tilføjer to kolonner, navnet og værdien. Muligheden vises kun, når undersøgelsen har dem. Du kan også se dem under fanen **Metadata** på hver besvarelse.
* Kilder uden feedback, fx Google Cloud Storage, Amazon S3 og Amplitude, har ingen **Eksportér**.
* Siden **Feedback** under **Menu › Datakilder** eksporterer fra **⋯** › **Eksportér tabel**: se [Feedback](/da/platform/guides/feedback/).
