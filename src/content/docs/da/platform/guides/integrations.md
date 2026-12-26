---
title: Integrationer
description: Forbind en kilde, der bringer feedback ind i dit produkt, se dens resultater, rediger den, eller sæt dens analyse eller import på pause.
sidebar:
  order: 8
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

En integration er en kilde, der bringer feedback ind i et produkt: din app eller dit website, et supportværktøj, et anmeldelsessite, en filoverførsel eller et datavarehus. Undersøgelser har deres egen side: se [Undersøgelser](/da/platform/guides/surveys/).

Hvor: **Menu › Datakilder › Integrationer** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Hvem kan gøre det: alle, hvis rolle har **Integrationer og undersøgelser**, kan se listen. For at tilføje skal du have **Opret**, for at redigere og sætte på pause **Redigér** og for at slette **Slet** i den række i rollen.

## Tilføj en kilde

1. Klik på **Ny integration**. Siden **Tilføj data** åbner.
2. Find kilden med **Søg i kilder**.
3. På dens kort:
   * **Forbind** logger dig først ind på den tjeneste. Når den er forbundet, klikker du på **Tilføj data**. **Genopret forbindelse** fornyer login.
   * **Tilføj data** åbner opsætningsformularen direkte.
4. Udfyld formularen: **Navn**, **Beskrivelse**, produktet og kildens egne felter.
5. Klik på **Gem**.

Kortene kommer fra de kilder, der er tilgængelige for dit projekt. De omfatter:

* **App eller website**: dit site, din webapp eller din mobilapp. Den tilføjer analyse, popups, kontakter og mål.
* Helpdesks, CRM'er og andre værktøjer: Zendesk, Dixa, Puzzel, Herodesk, ServiceNow, Salesforce, HubSpot, Gong, Outlook, Email, Slack og Power BI. Microsoft Teams forbinder assistenten med Teams og indsamler ingen feedback: dens kort viser **Installationstrin**.
* Opkald: opkald fra Zendesk og Dixa og dine egne lydfiler.
* Anmeldelser og sociale medier: Trustpilot, Google Maps, Apple App Store, Google Play, G2, Booking.com, Opiniones Verificadas, Steam, Reddit, YouTube, TikTok samt Facebook-grupper og sider.
* Undersøgelser fra andre værktøjer: Qualtrics.
* Filer og data: CSV-filer, Google Cloud Storage, Amazon S3, SFTP, BigQuery, Snowflake, Databricks og Amplitude (kun målgrupper).
* Eksporter: Medallia og Sprinklr modtager din analyserede feedback. De indsamler ingen feedback.

## Se en integration

Klik på rækken eller på **Se resultater**. De fleste integrationer har disse faner:

* **Resultater**: svar pr. spørgsmål, når kilden har spørgsmål.
* **Feedback**: alle besvarelser. Åbn én for at se dens detaljer og **Metadata**.
* **Metrikker**: de metrikker, kilden giver, og de KPI'er, der bruger dem.

En **App eller website** har sine egne faner: **Oversigt**, **Målgrupper**, **Mål**, **Feedback**, **Popups**, **Kontakter** og **Udforsk**. Integrationer med Storage, SFTP og Amplitude har deres egen side.

## Rediger en integration

1. Klik på **Rediger integration** på rækken.
2. Ret felterne, og klik på **Gem**.

Under **⋯** knytter **Tildel** metrikker til integrationen.

## Sæt på pause eller slå fra

1. Åbn **⋯** på rækken, og klik på **Sæt analyse på pause**.
2. Bekræft under **Sæt analysen på pause?**.

Ny feedback gemmes stadig, men analyseres ikke. Rækken viser **Analyse sat på pause**. Klik på **Genoptag analyse** for at starte igen. Hvis der kom feedback ind under pausen, kan du sætte flueben i **Analysér dem** for også at analysere den. Det tæller med i din månedlige analysegrænse.

For Google Cloud Storage og Amazon S3 stopper **Sæt på pause** importen af filer: de venter i bucketen og importeres, når du genoptager. For Amplitude stopper den importen af målgrupper.

### Stop importen

Kilder, der importeres hver dag (fx anmeldelsessites, appbutikker, helpdesks og CRM'er), har også **Sæt synkronisering på pause** under **⋯**. Den daglige import stopper, og rækken viser **Synkronisering sat på pause**. Intet slettes. Klik på **Genoptag synkronisering** for at importere igen fra næste daglige kørsel. **Sæt analyse på pause** og **Sæt synkronisering på pause** virker hver for sig.

For at fjerne en kilde klikker du på **Slet** under **⋯**.

## Godt at vide

* Feedback, der gemmes, mens analysen er sat på pause, analyseres kun, hvis du sætter flueben i **Analysér dem**, når du genoptager.
* Når du sætter en app eller et website på pause, stopper opdateringen af dens analyse også.
* **Kør analyse** under **⋯** starter en analysekørsel for en app eller et website. Det kræver en rolle, der også kan oprette research.
* For at eksportere en kildes feedback, se [Eksporter](/da/platform/guides/exports/).
