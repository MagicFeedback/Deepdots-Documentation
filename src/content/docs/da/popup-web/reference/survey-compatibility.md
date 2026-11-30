---
title: Survey version compatibility
description: Hvilket survey-SDK hvert popup-SDK tegner surveys med, og hvilke surveyversioner tildelt i Admin det følger.
sidebar:
  hidden: true
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Hver survey har en **surveyversion** i Admin (*Survey frontend version*: **latest** eller en fastlåst version). Hver surveyversion er en udgivelse af surveyappen bygget med én version af `@magicfeedback/native`, **survey-SDK'et**, som tegner spørgsmålene.

Fra **popup-SDK 1.19.0** tegner et popup sin survey med survey-SDK'et for den surveyversion, der er tildelt i Admin, ligesom surveysiden gør, så længe popup-SDK'et understøtter det survey-SDK. Ældre popup-SDK'er bruger altid det survey-SDK, de selv indeholder.

## Popup-SDK'er

| Popup-SDK | Medfølgende survey-SDK | Understøttede survey-SDK'er | Surveyversioner den følger |
|---|---|---|---|
| 1.23.1 og nyere | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.47, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| 1.23.0 | 2.2.47 | 2.2.38, 2.2.39, 2.2.44, 2.2.47 | 3.4.1, 3.6.0 |
| 1.22.0 og 1.22.1 | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| 1.19.0 til 1.21.1 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| 1.18.0 og ældre | 2.2.37 | Ingen | Ingen: altid det medfølgende survey-SDK |

Et survey-SDK, som ikke står på listen over understøttede, tegnes ikke af det popup-SDK, selvom versionsnummeret ligger mellem to understøttede versioner.

## Surveyversioner

| Surveyversion | Survey-SDK | Fulgt af popups (1.23.1) | Status |
|---|---|---|---|
| 3.14.2 | 2.2.48 | Ja | Stabil (latest) |
| 3.12.2 | 2.2.48 | Ja | Stabil |
| 3.12.1 | 2.2.45 | Nej: medfølgende survey-SDK | Stabil |
| 3.9.0 | 2.2.42 | Nej: medfølgende survey-SDK | Stabil |
| 3.8.0 | 2.2.41 | Nej: medfølgende survey-SDK | Stabil |
| 3.6.0 | 2.2.39 | Ja | Kandidat (kan fastlåses) |
| 3.4.1 | 2.2.39 | Ja | Kandidat (kan fastlåses) |
| 3.2.1 | 2.2.36 | Nej: medfølgende survey-SDK | Kandidat |
| 3.2.0 | 2.2.36 | Nej: medfølgende survey-SDK | Stabil |
| 3.1.0 | 2.2.35 | Nej: medfølgende survey-SDK | Stabil |
| 3.0.0 og ældre | Ikke registreret | Nej: medfølgende survey-SDK | Stabil eller udfaset |

Status pr. 30. november 2026, fra versionsregistret. Den aktuelle liste findes på `GET https://api.deepdots.com/sdk/survey-versions` (offentlig, skrivebeskyttet).

## Hvornår popuppet bruger sit medfølgende survey-SDK

Popuppet falder tilbage til det survey-SDK, det selv indeholder, når:

- surveyversionen tildelt i Admin bruger et survey-SDK, popup-SDK'et ikke understøtter (se tabellerne ovenfor);
- API'et ikke sender surveyversionen med popuppet (ældre API);
- det tildelte survey-SDK ikke kan hentes (intet netværk, eller en Content-Security-Policy, som blokerer `cdn.jsdelivr.net` og `unpkg.com`).

Surveyen virker stadig: den ser ud og opfører sig som med det medfølgende survey-SDK. JavaScript og stilarterne i et survey-SDK ændrer altid sig sammen.
