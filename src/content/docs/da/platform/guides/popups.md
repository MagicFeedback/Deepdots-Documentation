---
title: Popups
description: Vis en undersøgelse som popup på dit website eller i din app, vælg hvem der ser den og hvornår, og slå den til eller fra.
sidebar:
  order: 7
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

En popup viser en af dine undersøgelser på dit website eller i din app. Popups hører til en integration af typen **App eller website**: du sætter dem op på dens fane **Popups**.

Hvor: **Menu › Datakilder › Integrationer**, derefter din app eller dit website, fanen **Popups** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Hvem kan gøre det: alle, hvis rolle har **Integrationer og undersøgelser**, kan åbne appens side. For at ændre popups skal du have **Redigér** på **Popups** i rollen.

Før din første popup tilføjer dine udviklere popup SDK'et til sitet eller appen: se [Popup Web SDK](/da/popup-web/) eller [Popup Native SDK](/da/popup-native/). For at tilføje selve appen, se [Integrationer](/da/platform/guides/integrations/).

## Tilføj en popup

1. Åbn appens fane **Popups**.
2. Klik på **Tilføj ny popup**.
3. Under **Undersøgelse** vælger du den undersøgelse, der skal vises.
4. Udfyld de sektioner, du har brug for (se nedenfor).
5. Klik på **Gem** eller **Gem og afslut**.

For at starte fra en eksisterende popup bruger du **Klon** på dens kort.

## Vælg hvornår og til hvem

* **Udløser**: **Efter tid på siden**, **Ved rulning**, **Ved exit-intent**, **Ved klik** eller **EVENT**. Værdien siger, hvornår den udløses; **Forsinkelse** venter det antal sekunder ekstra. Brug **Tilføj trigger** til mere end én.
* **Målgruppe segmentering**: afgræns efter **Sprog**, **Stier** og **Ekskluderede stier**.
* **Målgruppe**: vis kun popuppen for personer i en af disse målgrupper. Tom betyder alle. Administrer målgrupper under **Menu › Indstillinger › Målgrupper**.
* **Begrænsning**: **Tilføj grænse** for at sætte et loft over, hvor mange personer der ser den, eller hvor mange svar den indsamler.
* **Regler for genvisning**: undgå at vise popuppen igen for hurtigt.
* **Udelukkelser**: personer, der aldrig ser denne popup, ud fra bruger-ID, e-mail eller `@domæne`, ud fra en attribut, eller fordi de for nylig har set eller besvaret en popup.
* **Stil**: titel, placering og skrifttype. **Brugerdefinerede handlingsknapper** ændrer knapperne.

## Slå en popup til eller fra

Hvert popupkort viser **Live** eller **Kladde**.

* For at stoppe den klikker du på **Flyt til kladde**. Ingen ser den, før du aktiverer den igen.
* For at starte den klikker du på **Aktivér** og bekræfter under **Aktivér denne popup?**.

Begge dele træder i kraft med det samme uden **Gem**.

## Resultater og projektets regler

På appens fane Popups viser **Resultater**, hvordan popupperne klarer sig, og **Udelukkelser** indeholder projektets egne regler for alle popups. Fanen **Kontakter** viser, hvem der har set popupperne.

## Godt at vide

* En popup, du tilføjer her, er live, så snart du gemmer den. En popup, som assistenten opretter for dig, starter som **Kladde**.
* Uden grænse kan popuppen vises, hver gang dens udløser går i gang.
* Anonyme besøgende matcher aldrig en målgruppe.
* Udelukkelser efter e-mail, domæne eller attribut virker kun, hvis sitet sender dem som kontaktattributter sammen med bruger-ID'et.
* Når man skifter side, annulleres en udløsers **Forsinkelse**.
* **Menu › Datakilder › Spørgeskemaer** kan også vise en knap **Popups** til popups, der ikke er knyttet til en app. De virker på samme måde.
