---
title: Udforsker
description: Kryds emner, metrikker og segmenter i én tabel, og åbn svarene bag ethvert tal.
sidebar:
  order: 18
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Udforsker viser din feedback som en tabel, du kan skære op: efter emne, efter værdierne i en metrik eller efter et segment af kunder. Hvert tal åbner de problemer, den ros og de svar, der ligger bag.

Hvor: **Menu › Udforsker** ([app.deepdots.com/explorer](https://app.deepdots.com/explorer))

Hvem kan gøre det: alle, der kan se feedback.

## Vælg, hvad du vil se på

Filterlinjen øverst styrer hele siden.

1. I den første vælger vælger du **Emner** eller **Metrikker** og derefter den metrik, du vil have som rækker (fx en butik eller et abonnement). Favoritmetrikker står først.
2. Vælg den KPI, der giver hver række en score, fx NPS eller CSAT. Vælg **Antal feedback** for kun at se mængder.
3. Angiv datointervallet.
4. Brug **Datakilde** til kun at beholde nogle kilder og **Metrikker** til kun at beholde ét segment, fx kunderne i én butik. Favoritmetrikker vises også som deres egne filtre.
5. Skriv i søgefeltet for at finde et emne ud fra navnet eller en metrikværdi.

Produktet øverst til højre på siden bestemmer, hvilke kilder, KPI'er og hvilket emnetræ du ser. Se [Projekter, produkter og filtre](/da/platform/guides/filters-and-selectors/).

Kortene over tabellen viser totalerne for dine filtre: **Feedback**, **Problemer**, **Ros** og KPI'en, hver med ændringen i forhold til forrige periode.

## Læs emnetabellen

Når **Emner** er valgt, er hver række et emne fra dit [emnetræ](/da/platform/guides/topic-tree/). Klik på pilen ved en gruppe for at åbne emnerne i den.

| Kolonne | Hvad den viser |
|---|---|
| **Emneklassifikation** | Emnet og dets plads i træet. |
| **Feedback** | Hvor meget af din kundefeedback der nævner emnet. |
| **Problemer** | Hvor mange af disse omtaler der er problemer. |
| **Ros** | Hvor mange der er ros. |
| KPI (dens navn) | KPI'en for feedbacken om dette emne, og hvor langt den er fra din samlede KPI, fx "−3 point". |
| **Effekt** | Hvor meget din KPI ville stige, hvis problemerne bag dette emne blev løst, fx "+1,2 point". |

Under hvert tal ser du ændringen i forhold til forrige periode. Klik på en kolonneoverskrift for at sortere efter den.

## Læs en metrik

Når **Metrikker** er valgt, er hver række én værdi af den valgte metrik, fx hver butik. Kolonnerne er **Feedback**, **Problemer**, **Ros**, KPI'en og **Forskel** (afstanden til din samlede KPI). Med **Antal feedback** i stedet for en KPI er den sidste kolonne **% af feedback**.

## Kryds emner, metrikker og segmenter

Tre måder at kombinere dem på:

* **Emner for ét segment**: bliv på **Emner**, og vælg en værdi i **Metrikker**, fx én butik. Tabellen viser, hvad de kunder taler om.
* **Segmenter for ét emne**: åbn et emne (se nedenfor), og gå til fanen **Metrikker**. Den viser, hvordan emnet fordeler sig på hver metrik.
* **Emner for ét svar**: på **Metrikker** åbner du en værdi og går til fanen **Emner**. Den viser, hvad de kunder, der gav det svar, taler om. Klik på et emne for at afgrænse fanerne **Problemer**, **Ros** og **Feedback** til det.

## Åbn svarene bag et tal

1. Klik på en række. Et panel åbner til højre med emnet eller metrikværdien.
2. Toppen af panelet opsummerer det: en kort beskrivelse, KPI'en, **Forskel med global** KPI og **Indvirkning på** KPI'en.
3. **Oversigt** viser udviklingen over tid, de 3 vigtigste **Muligheder** for dette emne og **Citater**: de 10 mest relevante problemer, ros eller feedback. Klik på **Vis alle** for at se hele listen.
4. Fanerne **Problemer**, **Ros** og **Feedback** viser alt, hvad der er fundet, med et søgefelt og sortering efter **Nyeste** eller **Ældste**. Klik på **Indlæs flere** for at se flere.
5. Klik på et kort for at åbne hele den besvarelse, det kommer fra. Se [Feedback](/da/platform/guides/feedback/#åbn-én-besvarelse).

**Eksportér** øverst i panelet downloader emnet som en PDF-rapport.

## Se tidslinjen

Klik på grafknappen ved siden af søgefeltet (**Vis tidslinje**). En graf over rækkerne over tid åbner over tabellen. Den følger de grupper, du åbner i tabellen: åbn en gruppe, så viser grafen dens emner.

## Gem, del og eksportér

Menuen **⋯** i filterlinjen har:

* **Visningsindstillinger**: vis ændringer i forhold til **Seneste 7 dage** eller **Seneste 30 dage** eller ingen, og vis tal som **Procentdel** eller **Tal**.
* **Rediger træ**: ændr emnetræet, hvis din rolle tillader det. Se [Emnetræet](/da/platform/guides/topic-tree/).
* **Gemte filtre**: gem de aktuelle filtre under et navn, og brug dem senere.
* **Nulstil**: ryd filtrene.
* **Kopiér link**: et link til siden med de samme filtre til en kollega.
* **Eksportér PDF**: download siden som PDF.

## Godt at vide

* Ét svar kan nævne flere emner og indeholde flere problemer. Derfor kan **Problemer** være højere end **Feedback**, og emnerne giver ikke tilsammen den samlede feedback.
* Hvert problem og hver ros hører til mindst ét emne.
* **Effekt** er et skøn over, hvad du ville vinde, ikke et målt resultat.
* Gemte filtre gemmes i din browser. De følger ikke med dig til en anden computer.
* Efter en ændring i emnetræet siger et banner, at totalerne bliver opdateret. De er klar om få minutter.
