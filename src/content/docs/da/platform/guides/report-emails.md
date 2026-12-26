---
title: Rapportmails
description: Send en rapport som PDF på e-mail, hver gang den er klar, skift hvem der modtager den, eller stop e-mailen.
sidebar:
  order: 3
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

En rapport sendes på e-mail af en handling: en automatisering, der sender rapporten som PDF, hver gang den er klar. Du ser og administrerer disse handlinger fra selve rapporten eller fra siden Handlinger.

Hvor: **Menu › Rapporter** ([app.deepdots.com/insights/reporting](https://app.deepdots.com/insights/reporting)) og **Menu › Indstillinger › Handlinger** ([app.deepdots.com/actions](https://app.deepdots.com/actions))

Hvem kan gøre det: alle, der kan åbne rapporter, kan se, hvilke handlinger der sender en rapport. For at oprette eller ændre disse handlinger skal din rolle have adgang til Handlinger.

## Se, hvem der modtager en rapport

1. Åbn rapporten fra **Menu › Rapporter**.
2. Klik på knappen for handlinger øverst (**Handlinger** eller fx **2 handlinger**).
3. Panelet **Handlinger for denne rapport** viser under **Sender denne rapport** hver handling med dens modtagere, om den er **Til** eller **Fra**, og dens seneste kørsel.

I listen Rapporter viser en rapport, der sendes på e-mail, et mærke som **1 via e-mail**.

## Send en rapport på e-mail

1. Åbn rapporten, og klik på dens knap for handlinger.
2. Klik på **Send denne rapport**. En ny handling åbner ud fra skabelonen **Rapport klar** med rapporten allerede valgt.
3. Under **Hvem modtager den** skriver du e-mailadresserne adskilt med komma.
4. Skift **E-mailemne**, hvis du vil. Du kan tilføje datoer som `{{ monthName }}`, `{{ week }}` eller `{{ previousMonthName }}`.
5. Klik på **Opret**.

Fra nu af sendes rapporten som PDF, hver gang den er klar. Vil du have den hver uge eller hver måned, så giv rapporten en tidsplan: se [Rapporter og tidsplaner](/da/platform/guides/reports-and-schedules/).

## Tilføj eller fjern modtagere

1. Åbn rapportens panel med handlinger, og klik på handlingen, eller find den under **Menu › Indstillinger › Handlinger**.
2. Åbn trinnet **Send e-mail**, og ret **Modtagere**.
3. Klik på **Gem**.

## Stop e-mailen

1. Åbn handlingen.
2. Klik på **Slå fra** og derefter på **Deaktiver**. Handlingen holder op med at køre, og du kan slå den til igen når som helst.

Du kan også åbne handlingens menu under **Menu › Indstillinger › Handlinger** og vælge **Udfas handling**. Vælg kun **Slet**, hvis du aldrig vil have den tilbage.

## Godt at vide

* E-mailen sendes, når rapporten bliver genereret. En rapport, der kører **Én gang, nu**, sendes kun på e-mail den ene gang.
* En rapport med **Ingen data** i sin periode bliver ikke genereret, så der sendes ingen e-mail.
* En handling kan også sende alle rapporter af en type eller alle rapporter. Panelet viser det under hver handling, fx **Alle rapporter af denne type**.
* **Send en test** tilbydes ikke for rapportmails.
* Et spørgsmål, der gentages efter en tidsplan i Research, har sin egen e-mail: den person, der spurgte, får hver kørsel, og det samme gør alle under **Cc**. Se [Research](/da/platform/guides/requests/).
* Når en rapport genereres igen, sendes den kun igen på e-mail til modtagerne, hvis du sætter flueben i **Send den igen på e-mail til modtagerne**. Feltet er slået fra som standard. Planlagte kørsler sender altid e-mailen.
