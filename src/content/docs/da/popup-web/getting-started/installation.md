---
title: Installation
description: Sådan installeres SDK'et, hvilke browsere og frameworks det understøtter, og hvordan udviklingsmiljøet klargøres.
---

Den aktuelle version er **1.23.1**.

## Installer pakken

```bash
npm install @magicfeedback/popup-sdk
```

Sådan låses versionen til den, dit team har testet:

```bash
npm install @magicfeedback/popup-sdk@^1.23.1
```

Pakken indeholder TypeScript-typer. Den har ingen afhængigheder ved kørsel.

## Browsere

SDK'et er bygget til ES2020. Disse er de mindste versioner, SDK'et er beregnet til at køre på:

| Browser | Minimum | Testet |
| --- | --- | --- |
| Chrome | 90 | Ja (end-to-end-testene kører i Chromium) |
| Edge | 90 | Nej |
| Firefox | 90 | Nej |
| Safari, Safari på iOS | 14 | Nej |
| Samsung Internet | 15 | Nej |

SDK'et kræver også `fetch` og `sessionStorage`. `sessionStorage` bruges til køen for exit-popups og til at holde en session i gang, når siden genindlæses.

## Frameworks

| Framework | Support | Noter |
| --- | --- | --- |
| JavaScript eller TypeScript uden framework | Understøttet | Importer fra `@magicfeedback/popup-sdk`. |
| React 17 og nyere | Understøttet | Se [React](/da/popup-web/reference/react/). |
| Angular | Understøttet | Se [Angular](/da/popup-web/reference/angular/). Brug `cspNonce` ved en streng Content-Security-Policy. |
| React Native | Understøttet | Importer fra `@magicfeedback/popup-sdk/react-native`. Se [React Native](/da/popup-web/reference/react-native/). |
| Vue | Best effort | Virker i browseren som enhver integration uden framework. Testes ikke i CI. |
| React Native Web | Ikke understøttet | Brug hovedindgangspunktet i browseren i stedet. |

## Miljøer

- `nodeEnv: 'production'` bruger `https://api.deepdots.com`.
- `nodeEnv: 'development'` bruger `https://api-dev.deepdots.com`.

## Content-Security-Policy

SDK'et henter surveyens JavaScript og CSS fra `cdn.jsdelivr.net` og `unpkg.com`, når en popup tegnes med en surveyversion, som ikke er med i pakken. Tillad begge domæner i `script-src` og `style-src`, og API-værten i `connect-src`. Se [Angular](/da/popup-web/reference/angular/#content-security-policy) for den fulde liste og indstillingen `cspNonce`.

## Note om SSR

I miljøer uden `window` og `document` bruger SDK'et en no-op-renderer, så hostens rendering ikke går i stykker. Opret kun instansen i browseren (se [React](/da/popup-web/reference/react/) og [Angular](/da/popup-web/reference/angular/)).
