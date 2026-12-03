---
title: Quickstart
description: Få SDK'et i gang i dit produkt i tre trin.
---

Dine popups, triggers og targeting lever i Deepdots og hentes i runtime. Du skal kun montere SDK'et, give det din app-nøgle og starte det.

## 1. Hent din app-nøgle

I Deepdots skal du åbne **Integrations**, åbne din app og åbne dens indstillinger. Kopiér **SDK key**, der vises under Install.

Denne ene nøgle klarer tre opgaver: den sender analytics, henter appens popups og kobler loggede brugere til som kontakter.

## 2. Installation

```bash
npm install @magicfeedback/popup-sdk@^1.25.0
```

`key` kræver version **1.25.0** eller nyere. Ældre versioner accepterer kun de [gamle nøgler](#flyt-fra-de-gamle-nøgler).

## 3. Initialisér og auto-launch

```ts
import { DeepdotsPopups } from '@magicfeedback/popup-sdk';

const popups = new DeepdotsPopups();

popups.init({
  key: 'YOUR_APP_KEY',     // the SDK key from your app's settings
  userId: 'customer-123',  // optional, your id for the signed-in user
});

popups.autoLaunch();
```

Det er nok til, at popups dukker op på de tidspunkter, der er konfigureret i Deepdots. Bruger du React Native? Se [React Native](/da/popup-web/reference/react-native/): samme pakke, samme `key`.

## 4. (Valgfrit) Fortæl Deepdots, hvem brugeren er

Der er tre slags brugerinformation. Brug kun det, du har brug for.

| Hvad | Hvordan | Hvad det gør |
| --- | --- | --- |
| User id | `userId` i `init()`, eller [`setUserId(id)`](/da/popup-web/reference/api/#setuseriduserid-og-endsession) ved login. `setUserId()` uden id ved logout. | Kobler personens sessioner på tværs af enheder og gør dem til en kontakt i appen. Uden det bruger SDK'et et anonymt id pr. enhed. |
| Kontaktfelter | `contactAttributes` i `init()`, eller [`setContactAttributes(attributes)`](/da/popup-web/reference/api/#setcontactattributesattributes). Kræver et user id. | Udfylder brugerens kontakt i Deepdots. `name`, `lastname`, `email`, `phone`, `address`, `city`, `state` og `postalCode` går til kontaktens egne felter; enhver anden nøgle bliver et brugerdefineret felt. Gemmes på Deepdots-siden, så popups kan målrette eller udelukke efter dem. Se [Kontaktfelter og brugerdefinerede felter](/da/popup-web/reference/api/#kontaktfelter-og-brugerdefinerede-felter). |
| Analytics-attributter | [`setUserAttributes(attributes)`](/da/popup-web/reference/api/#setuserattributesattributes) efter `init()`. | Dimensioner, du kan opdele dine analytics efter, fx plan eller branche. Holdes kun i hukommelsen: sæt dem igen efter hver start og efter `setUserId()`. |

```ts
popups.init({
  key: 'YOUR_APP_KEY',
  userId: 'customer-123',
  contactAttributes: { email: 'ana@example.com', name: 'Ana', plan: 'premium' },
});
popups.setUserAttributes({ plan: 'premium', sector: 'retail' });

// Later, on login and logout
popups.setUserId('customer-123');
popups.setUserId();
```

Send kun personlige data, når din privatlivspolitik og brugerens samtykke tillader det. `setTrackingEnabled(false)` stopper al afsendelse.

## 5. (Valgfrit) Abonnér på events

Hvis du vil registrere popup-interaktioner i din analytics, så abonnér på SDK-events.

```ts
popups.on('popup_shown', (event) => analytics.track('popup_shown', event));
popups.on('survey_completed', (event) => analytics.track('survey_completed', event));
```

## 6. (Valgfrit) Udløs en forretnings-event

Hvis nogle af dine popups i Deepdots er konfigureret med en **event-trigger**, så udløs den event fra din kode, når forretningsbetingelsen er opfyldt.

```ts
popups.triggerEvent('checkout_completed');
```

Se [Triggers](/da/popup-web/guides/triggers/) for den fulde liste over trigger-typer og kodeeksempler.

## Flyt fra de gamle nøgler

Før 1.25.0 tog SDK'et to sæt nøgler: `apiKey` til popups og kontakter, og `analytics: { publicKey, integration }` til analytics. De virker stadig, så du behøver ikke ændre noget.

Når du skifter til `key`, **fjern `apiKey` og `analytics`**. Lader du dem stå, vinder hver gammel nøgle over `key` for sin del, og appen bliver ved med sit gamle setup.

```ts
// Before
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
});

// After
popups.init({ key: 'YOUR_APP_KEY' });
```

## Det er det

Du skulle ikke have brug for at definere popup-payloads i kode. Popups, tekster, triggers, cooldowns og rute-targeting styres alle i Deepdots.
