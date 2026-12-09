---
title: Kompatibilitet med undersøgelsesversioner
description: Hvilket survey-SDK hver popup-SDK tegner surveys med, og hvilke undersøgelsesversioner tildelt i Admin den følger.
sidebar:
  hidden: true
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Hver undersøgelse har en **undersøgelsesversion** i Admin (*Survey frontend version*: **latest** eller en fastlåst version). Hver undersøgelsesversion er en udgivelse af survey-appen, bygget med én version af `@magicfeedback/native`, **survey-SDK'et**, som tegner spørgsmålene.

Fra **native 0.7.11** tegner en popup sin survey med survey-SDK'et fra den undersøgelsesversion, der er tildelt i Admin, ligesom undersøgelsessiden gør, så længe popup-SDK'et understøtter det survey-SDK. Ældre popup-SDK'er bruger altid det survey-SDK, de selv indeholder.

:::note
Native 0.7.10 blev tagget, men aldrig udgivet. Opdater native-apps fra 0.7.9 direkte til 0.7.11.
:::

## Popup-SDK'er

| Popup-SDK | Medfølgende survey-SDK | Understøttede survey-SDK'er | Undersøgelsesversioner, den følger |
|---|---|---|---|
| Native 0.7.15 og 0.8.0 (Android, iOS) | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| Native 0.7.14 (Android, iOS) | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| Native 0.7.13 | 2.2.44 | 2.2.38 til 2.2.44 | 3.4.1, 3.6.0 |
| Native 0.7.11 og 0.7.12 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| Native 0.7.9 og ældre | 2.2.31 (0.7.9) | Fast | Ingen: altid det medfølgende survey-SDK |

Stylesheetet til surveyen, som webviewet indlæser i native 0.7.14, kommer fra `@magicfeedback/popup-sdk` 1.22.0.

## Undersøgelsesversioner

| Undersøgelsesversion | Survey-SDK | Følges af native 0.7.14-popups | Status |
|---|---|---|---|
| 3.14.2 | 2.2.48 | Nej: medfølgende survey-SDK | Stabil (latest) |
| 3.12.2 | 2.2.48 | Nej: medfølgende survey-SDK | Stabil |
| 3.12.1 | 2.2.45 | Nej: medfølgende survey-SDK | Stabil |
| 3.9.0 | 2.2.42 | Nej: medfølgende survey-SDK | Stabil |
| 3.8.0 | 2.2.41 | Nej: medfølgende survey-SDK | Stabil |
| 3.6.0 | 2.2.39 | Ja | Kandidat (kan fastlåses) |
| 3.4.1 | 2.2.39 | Ja | Kandidat (kan fastlåses) |
| 3.2.1 | 2.2.36 | Nej: medfølgende survey-SDK | Kandidat |
| 3.2.0 | 2.2.36 | Nej: medfølgende survey-SDK | Stabil |
| 3.1.0 | 2.2.35 | Nej: medfølgende survey-SDK | Stabil |
| 3.0.0 og ældre | Ikke registreret | Nej: medfølgende survey-SDK | Stabil eller udfaset |

Status fra versionsregistret den 30. november 2026. Den aktuelle liste, med status for hver undersøgelsesversion, findes på `GET https://api.deepdots.com/sdk/survey-versions` (offentlig, skrivebeskyttet).

Undersøgelsesversioner, der bruger survey-SDK 2.2.45 eller nyere, som den seneste, understøttes ikke af native 0.7.14. Popups for disse undersøgelser bruger det medfølgende survey-SDK 2.2.44. Surveyen virker stadig, men med ændringerne fra den medfølgende version, ikke fra den tildelte.

## Hvornår popuppen bruger sit medfølgende survey-SDK

Popuppen falder tilbage til det survey-SDK, den selv indeholder, når:

- den undersøgelsesversion, der er tildelt i Admin, bruger et survey-SDK, popup-SDK'et ikke understøtter (se tabellen ovenfor);
- API'et ikke sender undersøgelsesversionen med popuppen (ældre API);
- det tildelte survey-SDK ikke kan hentes (ingen netforbindelse, eller en Content-Security-Policy, der blokerer `cdn.jsdelivr.net` og `unpkg.com`).

Surveyen virker stadig: den ser ud og opfører sig som det medfølgende survey-SDK. JavaScript og stilarter i et survey-SDK ændrer sig altid sammen.
