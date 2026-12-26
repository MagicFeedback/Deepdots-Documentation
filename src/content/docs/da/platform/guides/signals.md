---
title: Signaler
description: Se, hvad der har ændret sig til det værre, hvor meget det kan koste, hvis intet ændrer sig, og hvorfor det skete.
sidebar:
  order: 17
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Signaler viser, hvad du risikerer at miste. Hver nat sammenligner analysen en nylig periode med perioden før og markerer det, der har flyttet sig: flere klager, mindre ros, en KPI, der bliver dårligere, en kilde, der er blevet stille.

Hvor: **Menu › Signaler** ([app.deepdots.com/signals](https://app.deepdots.com/signals))

Hvem kan gøre det: alle, hvis rolle omfatter Signaler. Alle brugere kan slå deres egne e-mails om signaler til eller fra. **Dybdeanalyse** vises kun for personer, der kan spørge assistenten.

## Læs oversigten

Kortet øverst, **Hvad kræver din opmærksomhed**, opsummerer alarmerne i den aktuelle visning.

* Overskriften er en prognose for, hvad du mister, hvis intet ændrer sig, fx "+2.078 problemer mere de næste 4 uger, hvis intet ændrer sig" eller "−3 point af din samlede NPS, hvis intet ændrer sig". Det er et skøn, ikke et løfte.
* Linjen under tæller alarmerne og siger, hvor du skal starte.
* Niveauerne deler alarmerne op efter, hvor meget de vejer i din total: **Kritisk** (den flytter tydeligt totalen), **Høj** (den kan ses i totalen) og **Hold øje** (en reel ændring, der vejer lidt). Klik på et niveau for kun at se dem. **Alle** viser dem alle igen.
* Grafen viser de seneste uger. Den stiplede linje er de næste 4 uger, hvis alarmerne holder tempoet.

## Vælg, hvad du vil holde øje med

Den første vælger i filterlinjen bestemmer, hvad signalerne handler om (**Gruppér signaler efter**):

* **Volumen**: hvor meget folk taler. Efter **Emne**, efter **Integrationer** (hver kilde) eller efter **Metrik** (hver værdi i en metrik, fx én butik).
* **Påvirkning**: hvordan en KPI bevæger sig. Efter **Emne**, **Integration** eller **Metrik**. Vælg KPI'en i filteret **KPI**.

Afgræns derefter listen:

* **Type**: **Omtaler** (al feedback), **Problemer** eller **Ros**. For en kilde står der **Svar** i stedet for **Omtaler**.
* **Periode**: **Seneste dag**, **Seneste 7 dage**, **Seneste 30 dage** eller **Seneste 90 dage**. Hver af dem sammenligner de dage med det samme antal dage før.
* De typer af signaler, der står nedenfor, vist i linjen. Klik på én for kun at se den type.

## Typer af signaler

| Signal | Visninger for volumen | Visninger for påvirkning |
|---|---|---|
| **Spike** | Op med 50 % eller mere i forhold til forrige periode | Op med 10 point eller mere |
| **Stigning** | Op med 20 % eller mere | Op med 3 point eller mere |
| **Styrtdyk** | Ned med 50 % eller mere | Ned med 10 point eller mere |
| **Fald** | Ned med 20 % eller mere | Ned med 3 point eller mere |
| **Opadgående trend** | Op 4 perioder i træk | Op 4 perioder i træk |
| **Nedadgående trend** | Ned 4 perioder i træk | Ned 4 perioder i træk |
| **Ingen data** | Kilden har ikke sendt feedback de seneste dage | Samme |

Om en ændring er dårligt nyt, afhænger af, hvad den tæller: flere problemer er dårligt, mindre ros er dårligt, en lavere KPI er dårligt.

## Alarmer og andre ændringer

Som standard viser listen kun alarmer: stigende klager eller KPI'er, der bliver dårligere, med middel eller høj sikkerhed.

* Klik på **Vis alle · +N** for også at se de andre ændringer. **Kun alarmer** går tilbage.
* Hvert signal har en sikkerhed: **Høj sikkerhed** (95 % eller mere), **Middel sikkerhed** (80 % til 95 %) eller **Lav sikkerhed** (under 80 %, baseret på få besvarelser). Signaler med lav sikkerhed er aldrig alarmer.

## Læs en række

Hver række viser emnet, kilden eller værdien med mærker under navnet: typen eller KPI'en, **Ny** (fundet første gang i den seneste analyse), **Prognose** og perioden. Derefter:

* **Signal**: typen af ændring.
* **Før** og **Nu**: de to perioder. Hold musen over et tal for at se dets datoer.
* **Ændring**: forskellen i sin egen enhed, fx "+38 problemer (+45 %)" eller "−2,1 point".
* **Prognose**: en forudsigelse af de næste 4 uger, hvis intet ændrer sig. Vises kun, når den samme metode ramte de seneste 4 virkelige uger rigtigt; ellers viser cellen en streg.
* **Relevans**: **Kritisk**, **Høj** eller **Hold øje**.

## Åbn et signal

Klik på en række. Et panel åbner med perioden, **Ændring** og **Signal** og en rapport i korte sektioner: **Hvad skete der**, hvordan det ser ud i forhold til resten (andre kilder, andre værdier eller alle besvarelser), **Hvad forklarer det** med kundecitater i kundernes egne ord, **Siden hvornår?** og **Hvad skal der gøres**. **Åbn feedback** under et citat åbner hele svaret.

En ændring, der ikke er en alarm, har endnu ingen rapport. Klik på **Lav rapport**: det tager et par minutter, du kan lukke panelet og komme tilbage, og rapporten gemmes for alle.

* **Dybdeanalyse** åbner en ny chat med et spørgsmål om dette signal, der allerede er skrevet. Du kan ændre det, før du sender det. Se [Spørg assistenten](/da/platform/guides/requests/).
* **Eksportér** downloader signalet og dets rapport som PDF, når rapporten er skrevet.

## Få nye signaler på e-mail

1. Vælg produktet i toppen.
2. Klik på klokkeknappen (**Send mig nye signaler på mail**). Du får én e-mail om dagen med de nye signaler af typen **Kritisk**. Der sendes ingen e-mail på en dag uden et nyt kritisk signal. Klik på den igen for at stoppe.

Se [E-mails du får](/da/platform/guides/notification-emails/).

## Søg, gem og del

* Søgefeltet finder et signal ud fra navnet. Filterknappen afgrænser efter datakilde og metrik.
* Menuen **⋯** har **Gemte filtre**, **Nulstil**, **Kopiér link** og **Eksportér PDF** (hele visningen). Se [Projekter, produkter og filtre](/da/platform/guides/filters-and-selectors/).

## Godt at vide

* Signaler bygges pr. produkt hver nat. Hvis dagens signaler ikke er klar endnu, siger siden det: kom tilbage senere.
* Når en kilde bliver stille, vises dens fald som ét signal af typen **Ingen data** i stedet for mange.
* I en visning for påvirkning advarer "Svar ændret" om, at antallet af svar har flyttet sig meget, så KPI'en kan have ændret sig, fordi andre kunder har svaret.
* "Signaler er slået fra for dette produkt" betyder, at produktet ikke opretter signaler. "Signaler opdateres ikke automatisk for dette produkt" betyder, at du ser de seneste, der blev oprettet. Begge dele indstilles på produktet under fanen **Behandling**. Se [Produkter og kontekst](/da/platform/guides/products-and-context/).
* For gevinster (hvad du skal rette for at vinde), se [Muligheder](/da/platform/guides/opportunities/). For at læse feedbacken bag et emne, se [Udforsker](/da/platform/guides/explorer/).
