---
title: Analytics
description: Automatisk adfærdsanalytics og tracking af egne events med Deepdots Popup SDK til web.
---

Deepdots Popup SDK til web har et indbygget analytics-lag, der indsamler adfærdsdata fra dine brugere og sender dem til en dedikeret integration i dit Deepdots-workspace. Så kan du måle engagement, navigationsmønstre og forretningskritiske events uden at tilføje et separat analyseværktøj.

## Opsætning

Send din app-`key` til `init()` (1.25.0 eller nyere). Den samme nøgle, der henter popups, sender også analytics. Du finder den i Deepdots: åbn **Integrations**, åbn din app, åbn dens indstillinger og kopiér **SDK key**.

```ts
import { DeepdotsPopups } from '@magicfeedback/popup-sdk';

const popups = new DeepdotsPopups();
popups.init({ key: 'YOUR_APP_KEY' });
```

Uden `key` (eller de gamle `analytics`-nøgler) kører SDK'et i **dry-run-tilstand**: intet sendes, og med `debug: true` logges hver event-payload i konsollen.

Før 1.25.0 havde analytics sine egne nøgler. De virker stadig, og hvis du sender dem, vinder de over `key`, så fjern dem, når du skifter:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: {
    publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY',
    integration: 'YOUR_INTEGRATION_ID',
  },
});
```

:::tip
At udelade `key` og `analytics` er sikkert under udvikling. Med `debug: true` logger dry-run-tilstanden hver event-payload i konsollen, præcis som den ville blive sendt, så du kan kontrollere dataene, før du går live.
:::

:::note[Analytics sendes ikke fra localhost som standard]
På `localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0` og `::1` forbliver analytics i dry-run, selvom `analytics` er sat (fra **1.23.0**). Dine lokale tests havner ikke i dit produktionsprojekt. Popups, surveys og svar virker som normalt. Hvis du vil sende analytics fra localhost, for eksempel for at teste integrationen mod DEV, så send `trackLocalhost: true`.
:::

---

## Automatiske data

Følgende data indsamles **uden ekstra kode**, så længe SDK'et er initialiseret:

| Data | Hvordan | Hvor det vises |
| --- | --- | --- |
| Skærmvisninger (`deepdots_page_view`) | History API (pushState / popstate / hashchange) | Events |
| Aktiv engagement-tid (`deepdots_user_engagement`) | `visibilitychange`-lytter | Events |
| Vedvarende brugeridentitet (`user_id`) | Genereres ved første besøg, gemmes i `localStorage` | Metadata |
| Enhedstype | Udledt af User-Agent (mobile / tablet / desktop) | Kontekst |
| User agent | `navigator.userAgent` | Kontekst |
| Sprog (`deepdots_language`) | Registreres automatisk (se [Sprogdetektion](#sprogdetektion)) | Kontekst |
| App-version | `appVersion` sendt til `init()` | Kontekst |

Hver flush (fanen skjules, siden lukkes eller manuel `flushAnalytics()`) sender de samlede events som ét batch. Backenden grupperer batches efter session, så du ser én tidslinje pr. brugerbesøg i stedet for én post pr. flush.

:::note[React Native]
I React Native findes History API ikke. Fra **NEXT_WEB** følger `useDeepdotsNavigation(ref)` React Navigation for dig; ellers bruger du [`setScreen(name)`](#react-native) til at rapportere navigation manuelt. SDK'et følger selv appens `AppState`, så der er intet at koble på for livscyklussen (se [React Native](#react-native)).
:::

### Sprogdetektion

Sproget, der rapporteres i analytics-konteksten, sendes som `deepdots_language` i feedbackens metadata, og det bestemmes **automatisk** i denne rækkefølge:

1. Det `language`, der sendes til `init()`: et eksplicit [BCP-47](https://www.rfc-editor.org/info/bcp47)-sprogmærke som `'es-ES'`. Brug det, når din app har sin egen i18n, og du vil fastlægge det rapporterede sprog.
2. `navigator.language`: browserens sprog (web).
3. `Intl`-locale (`Intl.DateTimeFormat().resolvedOptions().locale`): reserveløsningen, når `navigator.language` ikke findes. Det er det, der gør detektionen virkende i **React Native med Hermes**, hvor `navigator.language` ikke findes.
4. Hvis ingen af disse giver et resultat, udelades feltet.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
  language: 'es-ES', // valgfri: tvinger analytics-sproget; detekteres, hvis den udelades
});
```

:::note
Det er sproget i **analytics-integrationens** metadata, ikke surveyens identitetsmetadata. I modsætning til navigation og livscyklus kræver sprogdetektion ingen værtsopsætning i React Native: `Intl`-reserveløsningen klarer det.
:::

Det opløste sprog er også det, som sprogmålretning af popups (`segments.lang`) sammenlignes med. Hvis du sætter `language` eksplicit, låser du derfor begge dele samtidig. I React Native kræves **1.1.8 eller nyere**: se [React Native → Sprogsegmenter](/da/popup-web/reference/react-native/#sprogsegmenter).

---

## Sessioner

En session er et sammenhængende besøg. SDK'et laver et session-ID, når sessionen åbnes, og sender det med hvert batch. Backenden grupperer batches efter det ID, så et besøg vises som én tidslinje i stedet for én post pr. flush. Hver session bliver til ét feedback i Deepdots.

Begge ender af en session signaleres eksplicit:

- **`deepdots_session_start`**: hver gang en session åbnes, med en parameter `reason`, der siger hvorfor: `cold_start` (`init()`, sideindlæsning eller app-start), `foreground` (appen kommer tilbage, efter sessionen blev lukket), `tracking_enabled` (samtykke givet), `user_change` (login eller logout) og `idle_timeout` (en fane ses igen efter mere end 30 minutter skjult). `bfcache_restore` bruges, når en side kommer tilbage fra browserens back/forward-cache. Hvis du initialiserer med `trackingEnabled: false`, åbnes første session, når samtykke gives.
- **`deepdots_session_end`**: ved lukning, med en `reason`. Det afsluttende batch sendes med `completed: true`, og det fortæller backenden, at posten er færdig.

Det afsluttende batch tømmer alt, der stadig er åbent, i rækkefølge: den aktuelle skærms `deepdots_page_view`, eventuelle ventende `deepdots_mini_service_exit`, den samlede `deepdots_user_engagement` og til sidst `deepdots_session_end`. Intet efterlades til en flush, der aldrig kommer.

| `reason` | Hvornår |
| --- | --- |
| `page_hide` | Siden lukkes, og sessionen kan ikke suspenderes, eller backenden lukker en suspenderet session. Web (se nedenfor) |
| `background` | Appen går til baggrunden. React Native. Hvis den kommer tilbage inden for 5 minutter, fortsætter samme session |
| `idle_timeout` | En fane, der har været skjult i mere end 30 minutter, ses igen. Den gamle session lukkes, og en ny starter |
| `user_change` | `setUserId()` skiftede bruger |
| `tracking_disabled` | `setTrackingEnabled(false)` |
| `manual` | `endSession()` |

### Anonym besøgende, der logger ind

Hvis appen starter uden `userId` og sætter det ved login, behandles besøgende som den samme person. Den nye session registrerer det anonyme ID som `previous_user_id`, og popup-historikken bevares, så brugeren ikke ser det samme popup igen. At skifte fra én bruger til en anden, eller logge ud, er et almindeligt brugerskift uden kobling.

### Genindlæsning bevarer sessionen

Fra **1.11.0** lukker `pagehide` ikke længere sessionen på web. Browseren udsender `pagehide` på samme måde ved genindlæsning (Cmd+R / F5) eller fuld sidenavigation som ved lukning af fanen, så lukning der delte hver genindlæsning i to poster. Nu **suspenderes** sessionen:

1. Det sidste batch på siden sender det, der er ventet (den aktuelle `deepdots_page_view`, mini-service-udgange og engagement), med et `deepdots_session_suspend`-event og **uden** `completed`.
2. Post-ID'et gemmes i `sessionStorage`, som overlever en genindlæsning og forsvinder med fanen.
3. Hvis siden indlæses igen i samme fane inden for **1 minut**, fortsætter SDK'et i samme post. Dets første batch har et `deepdots_session_resume`-event (med `suspended_ms`) i stedet for `deepdots_session_start`, så det tæller ikke som en ny session.
4. Hvis fanen blev lukket, lukker backenden sessionen nogle minutter senere og tilføjer `deepdots_session_end` med `reason: page_hide`.

En anden fane, en anden bruger eller en anden analytics-integration arver aldrig en suspenderet session. Hvis posten ikke er kendt endnu, når siden skjules (første batch er stadig på vej), eller hvis `sessionStorage` ikke er tilgængelig, lukkes sessionen som før.

### Forbind din backend til en session

Hver analytics-session bliver til ét feedback i Deepdots, og API'et gemmer sessionens ID på det som `sdkSessionId`. Send det ID til din backend, så kan den finde feedbacket (`GET /feedbacks?filter={"where":{"sdkSessionId":"<id>"}}`) og tilføje data senere, for eksempel push-leverancer, som appen ikke ser.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
  onFeedbackSession: ({ sessionId, status }) => {
    // 'open': API'et accepterede første batch. 'closed': feedbacket findes inden for sekunder.
    myBackend.reportSession(sessionId, status);
  },
});
```

- `open` kommer, når API'et accepterer sessionens første batch, og `closed`, når det accepterer det afsluttende. En session, hvis eneste batch er det afsluttende, melder kun `closed`.
- `closed` kommer ikke, hvis siden lukkes, før den afsluttende anmodning er returneret, hvis en session droppes efter at have været skjult i 30 minutter, eller hvis den afsluttende anmodning fejler. I de tilfælde kom ID'et allerede med `open`, og API'et lukker selv posten senere.
- Gem efter `sessionId`, ikke efter ankomstrækkefølge. Den næste sessions `open` kan komme før den forrige sessions `closed`.
- `getFeedbackSessionId()` returnerer den åbne sessions ID, eller `null`, før dens første batch er accepteret, og efter den er lukket.
- Det er ikke det samme som `getSessionId()`, som er SDK'ets eget session-ID og ikke kan bruges til at slå feedbacket op.

### `endSession()`

Lukker sessionen eksplicit. Brug det ved logout eller ved afslutningen af et selvstændigt flow, hvor besøget er forbi, men siden eller appen ikke er det:

```ts
popups.endSession();
```

Den næste sporede handling åbner en ny session.

### `setUserId(userId?)`

Rapporterer et brugerskift: login, logout eller kontoskift. Det lukker den forrige brugers session med `reason: 'user_change'`, skifter identiteten og åbner en ny session, så de to brugere aldrig deler en tidslinje:

```ts
// Login: tilskriv det følgende til dit eget bruger-ID
popups.setUserId('customer-123');

// Logout: tilbage til SDK'ets anonyme ID
popups.setUserId();
```

:::caution
Brugerattributter og målinger, der sættes med [`setUserAttributes`](#brugerattributter) og [`setMetric`](#målinger), **kasseres** ved et brugerskift, fordi de hørte til den forrige bruger. Sæt dem igen efter skiftet.
:::

:::note
`setUserId()` er til et skift *under* sessionen. Hvis du kender brugeren ved opstart, skal du sende `userId` til `init()`.
:::

---

## Egne events

Brug `track(name, params?)` til at registrere enhver forretningshændelse. Eventnavne er frie tekststrenge. Brug små bogstaver med snake_case for at holde dem i tråd med de automatiske events.

```ts
popups.track('add_to_cart', { product_id: 'p-123', value: 49.9, currency: 'EUR' });
popups.track('checkout_started');
popups.track('plan_upgraded', { plan: 'pro', billing: 'annual' });
```

### Søgning

`trackSearch` registrerer en søgning sammen med antallet af resultater. SDK'et tilføjer automatisk `has_results: boolean` ud fra antallet.

```ts
popups.trackSearch('running shoes', 0);   // ingen resultater: has_results: false
popups.trackSearch('t-shirt', 142);       // has_results: true
```

### Friktion ved at finde

Registrer øjeblikke, hvor brugere har svært ved at finde det, de har brug for:

```ts
popups.trackFindabilityFriction('checkout_address');
popups.trackFindabilityFriction('plan_comparison');
```

### Trin i en tragt

Registrer trin inde i en navngivet tragt. Gruppér relaterede trin under samme `funnel` og `taskId`, så backenden kan beregne konverteringsrater:

```ts
popups.trackFunnelStep('onboarding', 'account_created', 'task-42');
popups.trackFunnelStep('onboarding', 'profile_completed', 'task-42');
popups.trackFunnelStep('onboarding', 'first_popup_seen', 'task-42');
```

### Meningsfulde interaktioner

Registrer en meningsfuld interaktion: et øjeblik, der viser, at brugeren fik reel værdi ud af din app. `interactionType` er grupperingsdimensionen, så hold et lille, stabilt sæt navne (`get_help`, `homepage`, `contact_support`):

```ts
popups.trackMeaningfulInteraction('get_help');
popups.trackMeaningfulInteraction('homepage', { screen: '/home' });
```

Hvert kald udsender et `deepdots_meaningful_interaction`-event, som driver dashboardet **Effectiveness**.

:::caution
Brug denne helper i stedet for `track('meaningful_interaction')`. Et eget event sendes med navneområdet `deepdots_event_meaningful_interaction`, som Effectiveness-rapporterne ikke læser, så dataene havner i integrationen, men vises aldrig på den side. Et kald med tom `interactionType` kasseres med en konsoladvarsel.
:::

---

## Tracking af mini-tjenester

En mini-tjeneste er et afgrænset forløb i din app (checkout, onboarding-guide, supportchat). SDK'et sporer indgang, udgang og varighed automatisk, når du markerer grænserne:

```ts
// Brugeren går ind i checkout-forløbet
popups.enterMiniService('checkout', 'home_banner');

// … brugeren fuldfører eller opgiver forløbet …

// Brugeren forlader: send det samme navn; varigheden beregnes automatisk
popups.exitMiniService('checkout');
```

Flere mini-tjenester kan være aktive samtidig (for eksempel en supportchat, der åbnes under checkout). Luk altid hver enkelt med **navnet**, så det rigtige forløb får sit `deepdots_mini_service_exit` og sin varighed:

```ts
popups.enterMiniService('checkout', 'home_banner');
popups.enterMiniService('support_chat', 'fab');   // begge aktive nu
popups.exitMiniService('checkout');               // lukker checkout; support_chat er stadig åben
```

Enhver survey, der vises, mens en mini-tjeneste er aktiv, får automatisk et `mini_service`-metadatamærke (den senest startede), så du kan filtrere CSAT-resultater efter forløbskonteksten i Deepdots.

---

## Brugerattributter

Kald `setUserAttributes` for at knytte forretningsattributter til brugerens analytics-kontekst. De medtages i hver efterfølgende flush.

```ts
popups.setUserAttributes({
  plan: 'pro',
  registration_status: 'registered',
  sector: 'retail',
});
```

Attributter er kumulative: hvert kald lægges sammen med de tidligere.

:::caution[De overlever ikke en genindlæsning]
Attributterne holdes i hukommelsen i SDK-instansen: en genindlæsning af siden (eller en genstart af appen i React Native) rydder dem. Sæt dem igen efter hver `init()`. [`setContactAttributes`](#kontaktpost) nedenfor er den vedvarende modpart.
:::

De følger de samme regler som [målinger](#målinger): værdier konverteres til tekst, tomme nøgler ignoreres, og kaldet er en no-op, mens tracking er slået fra. Et batch sendes kun, når der er ventende events, så attributter, der sættes uden senere aktivitet, følger med det første batch, der har indhold.

### Kontaktpost

`setContactAttributes` sender attributterne til `POST /sdk/popups/contact` og opretter eller opdaterer brugerens kontaktpost i Deepdots. Endpointet kaldes kun, når der er sendt et `userId` til `init()`, og tracking er slået til.

```ts
const sent = await popups.setContactAttributes({ language: 'en', age: 34, plan: 'premium' });
// sent: true, hvis et POST blev sendt; false, hvis attributterne ikke er ændret (deduplikering)
```

Du kan også sende `contactAttributes` direkte til `init()` for at udløse kontaktopdateringen ved opstart:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'user-123',
  contactAttributes: { plan: 'premium', language: 'en' },
});
```

---

## Målinger

Kald `setMetric(key, value)` for at registrere en **målbar værdi**: en mængde, du vil rapportere sammen med brugerens analytics-kontekst, for eksempel kurvens værdi eller antallet af varer i kurven.

```ts
popups.setMetric('cart_value', 49.99);
popups.setMetric('items_in_cart', 3);
```

Signaturen er:

```ts
setMetric(key: string, value: string | number | boolean): void
```

Målinger havner i et **dedikeret `metrics`-felt** i analytics-payloaden (`POST /sdk/feedback`), adskilt fra `metadata` og fra [brugerattributter](#brugerattributter).

### Adfærd

- **Vedvarende**: når værdien er sat, sendes den igen i hver flush, indtil den ændres.
- **Overskrives efter nøgle**: et nyt kald til `setMetric` med samme nøgle erstatter den tidligere værdi.
- **Konverteres til tekst**: værdien gemmes som tekst på wire'en (`49.99` → `"49.99"`).
- **Tomme nøgler ignoreres**: et kald med tom `key` er en no-op.
- **Respekterer kill-switchen**: det er en no-op, mens tracking er slået fra (se [Privatliv og samtykke](#privatliv-og-samtykke)).

### Målinger vs. brugerattributter

Begge knytter kontekst til brugeren, men de besvarer forskellige spørgsmål:

| | [`setUserAttributes`](#brugerattributter) | `setMetric` |
| --- | --- | --- |
| Repræsenterer | Dimensioner at **opdele** efter | Målbare **værdier** at rapportere |
| Eksempel | `plan: 'pro'`, `sector: 'retail'` | `cart_value: 49.99`, `items_in_cart: 3` |
| Payload-felt | `metadata` | `metrics` |

Brug attributter til *hvem*: de kategorier, du filtrerer og grupperer efter. Brug målinger til *hvor meget*: de mængder, du måler.

---

## Beskeder

Spor livscyklussen for dine app-notifikationer (push og in-app), så Deepdots kan måle levering, klik og konvertering for hver besked. Brug en enkelt metode, `trackMessage(stage, options)`, på hvert trin i beskedtragten:

```ts
// Notifikationen blev leveret (push modtaget, eller in-app-besked vist)
popups.trackMessage('delivered', { id: 'msg-42', title: 'Summer Sale', channel: 'push', campaign: 'summer_sale' });

// Brugeren trykkede på eller klikkede på den
popups.trackMessage('clicked', { id: 'msg-42', title: 'Summer Sale', channel: 'push' });

// Brugeren fuldførte den tiltænkte handling (f.eks. købte)
popups.trackMessage('converted', { id: 'msg-42', title: 'Summer Sale', channel: 'push', value: 49.9, currency: 'EUR' });
```

| Felt | Type | Beskrivelse |
| --- | --- | --- |
| `stage` (1. argument) | `'delivered'` / `'clicked'` / `'converted'` | Trin i beskedtragten |
| `id` | string | Kobler trinene for den samme besked |
| `title` | string | Grupperingsdimension for beskedmålingerne |
| `channel` | `'push'` / `'in_app'` | Leveringskanal |
| `campaign` | string? | Kampagnenavn (valgfrit) |
| `value` / `currency` | number / string | Konverteringsværdi (typisk på `converted`) |
| `params` | object? | Eventuelle ekstra nøgle/værdi-par |

Hvert kald udsender ét `deepdots_message`-event. Backenden grupperer efter `title` (og opdeler efter registreringsstatus / kanal) for at beregne leverancer, CTR, unikke brugere der klikker, konverteringsrate og brugere der handler.

:::note
Beskeder instrumenteres af værten. SDK'et kan ikke selv se dit notifikationssystem, så du kalder `trackMessage` fra dine egne push- og in-app-handlere.
:::

### Regler for en korrekt tragt

CTR og konverteringsrate er forhold beregnet ud fra `delivered`. Hvis trinene ikke stemmer overens, bliver målingerne forkerte, og et manglende `delivered` giver umulige værdier, fordi nævneren er nul.

1. **Send alle tre trin.** `delivered` sendes, når beskeden når enheden, *før* brugeren åbner den. For in-app-beskeder sendes den, når den vises.
2. **Brug samme `id` i alle tre trin.** Det er det, der kobler tragten, og det skal være unikt pr. udsendelse, ikke pr. kampagne.
3. **Ét `id`, én kanal.** Hvis en kampagne sendes både som push og som in-app-besked, så brug to forskellige `id`-værdier, der deler samme `campaign`.
4. **Ét kald pr. trin.** Hvis din klikhåndtering kan gå to veje (åbn notifikationen og et deep link), så sørg for, at kun den ene udsender `clicked`.

### Validering

Fra **1.2.0** kasserer SDK'et kald, der bryder disse regler, i stedet for at videresende dem, og advarer i konsollen:

```
[DeepdotsPopups] trackMessage discarded (channel_conflict): message_id "msg-42" was already reported on channel "push"; discarding "in_app"
```

| Regel | Hvad der kasseres | `reason` |
| --- | --- | --- |
| `channel` skal være `push` eller `in_app` | Enhver anden værdi | `invalid_channel` |
| Hvert `(id, stage)`-par sendes én gang | Det 2. kald til samme trin for samme besked | `duplicate_stage` |
| Et `id` beholder sin kanal | Events på en anden kanal end den første, der blev set | `channel_conflict` |

Kontrollerne gælder for sessionen og er pr. enhed, og de holder op til 500 besked-ID'er (den ældste fjernes først). Et afvist kald bruger ingen tilstand: efter en `channel_conflict` på `in_app` sendes det samme trin på den rigtige kanal stadig.

Hvis disse advarsler dukker op, mens du integrerer, peger de på en reel dobbelttælling. Ret kaldestedet i stedet for at ignorere dem.

:::caution[`delivered` på push har en strukturel grænse]
På enheden kan levering kun observeres, hvis din appproces modtager notifikationen: et *data*-push på Android eller en `UNNotificationServiceExtension` med `mutable-content` på iOS. Notifikationer, der ankommer, mens appen er lukket, eller med begrænsede tilladelser, udløser det aldrig. Et `delivered`-antal målt i appen ligger derfor under det reelle, og CTR bliver for høj.

Til en pålidelig nævner skal du tage `delivered` fra din udsendelsesudbyder (FCM/APNs eller din kampagneplatform) og kun betragte SDK'ets `delivered` som et sekundært signal og som sandhedskilde for `in_app`.
:::

---

## Fejl- og crashrapportering

SDK'et fanger applikationsfejl og sender dem som `deepdots_app_crash`-events, som driver stabilitetsmålingerne (crash-fri brugere, crashes pr. release og enhed). Et `deepdots_session_start`-event sendes ved hver [sessionsåbning](#sessioner), så backenden kan beregne crash-fri rater.

### Automatisk indsamling

Uhåndterede fejl indsamles automatisk: på web via `window.onerror` / `unhandledrejection`, og i React Native via `global.ErrorUtils` og under Hermes også promises, der afvises uden `catch` (fra **1.20.0**). Indsamlede crashes gemmes lokalt og afspilles ved næste start, fordi processen kan dø, før næste flush sker, så crashet der afsluttede en session også når Deepdots. Sæt `autoTrack: { errors: false }` for at slå den automatiske indsamling fra. Handlere, andre værktøjer har installeret, modtager fortsat alle fejl.

Noget browserstøj rapporteres aldrig: meddelelserne "ResizeObserver loop". Netværks- og lagerfejl, for eksempel en mislykket autentificeringsanmodning eller en IndexedDB-forbindelse, der lukkes, rapporteres som ikke-fatale advarsler og tæller ikke mod crash-fri brugere (fra **1.23.0**).

### Rapporter fejl manuelt

Brug `reportError` til håndterede fejl, med en valgfri alvorlighedsgrad og fri kontekst:

```ts
try {
  await checkout();
} catch (e) {
  popups.reportError(e, { severity: 'error', context: { screen: 'Checkout', order_id: 'o-42' } });
}
```

| Option | Værdier | Standard |
| --- | --- | --- |
| `severity` | `'fatal'` / `'error'` / `'warning'` | `'error'` |
| `handled` | `boolean` | `true` |
| `context` | fri nøgle/værdi-map (præfikset `ctx_` i payloaden) |, |

Crashkonteksten (app-version, OS, enhed) fanges i det øjeblik, crashet sker, så et crash i en ældre release angiver den version, det skete i.

:::caution
Dækningen gælder **håndterede JS-fejl**: uhåndterede fejl på web (`window.onerror` / `unhandledrejection`) og i React Native (`global.ErrorUtils`), plus alt du sender via `reportError`. **Native** crashes i React Native (iOS / Android) fanges **ikke**. Hvis du allerede bruger en native crashrapportering (Crashlytics, Sentry), så videresend dens rapporter til `reportError`.
:::

Crashrapportering respekterer samme samtykke-kill-switch som resten af analytics (`trackingEnabled` / `setTrackingEnabled`).

---

## Privatliv og samtykke

Sæt `trackingEnabled: false` i `init()` for at starte med al analytics og kontakt-tracking slået fra. Det er nyttigt, når du har brug for eksplicit brugersamtykke, før du indsamler data.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  trackingEnabled: false,
});

// Senere, når brugeren giver samtykke:
popups.setTrackingEnabled(true);
```

`setTrackingEnabled(false)` lukker den aktuelle [session](#sessioner) med `reason: 'tracking_disabled'` og suspenderer alle udgående kald (analytics og kontakt). Data indsamlet før fravalget sendes stadig, i stedet for at blive kasseret. `setTrackingEnabled(true)` genoptager dem, tildeler et vedvarende `user_id`, hvis der ikke allerede er ét gemt, og åbner en ny session.

Hvis du helt vil stoppe opslaget af land og by, så sæt `geolocation: false`. Opslaget kalder tredjepartstjenester, så slå det fra, hvis dine samtykkevilkår ikke dækker det.

---

## React Native

### Navigationstracking

History API er ikke tilgængelig i React Native. Fra **NEXT_WEB** sender du din React Navigation-ref til `useDeepdotsNavigation(ref)`, og SDK'et rapporterer hver skærm (se [React Native → Skærme, scroll og klik](/da/popup-web/reference/react-native/#skærme-scroll-og-klik)). Før det, eller med en anden navigator, rapporterer du skærmskift manuelt efter hver navigationshændelse. Et manuelt `setScreen` slår den automatiske registrering fra for instansen:

```ts
// I React Navigations onStateChange-callback:
popups.setScreen(route.name);
```

### Livscyklus (engagement-tid)

SDK'et lytter selv til `AppState` (`autoTrack.lifecycle`, slået til som standard fra **1.19.0**): `active` åbner en session, `inactive` sender det ventende, og `background` lukker den. Du behøver ikke kalde noget. Hvis du selv kalder `onForeground()`, `onInactive()` eller `onBackground()`, er det uskadeligt, fordi intet sendes to gange.

Hvis appen åbnes igen inden for 5 minutter, fortsætter samme session (fra **1.21.0**). Derefter starter en ny session.

:::tip
`<DeepdotsProvider>` fra `@magicfeedback/popup-sdk/react-native` (og `setupReactNative()` under den) kobler livscyklussen for dig. Navigation kræver `useDeepdotsNavigation(ref)` (fra NEXT_WEB) eller `setScreen`-kald fra din navigator. Se [React Native-referencen](/da/popup-web/reference/react-native/) for hele opsætningen.
:::

---

## Forhåndsvisning af events før afsendelse

Under udvikling kan du inspicere eventbufferen uden at flushe:

```ts
const preview = popups.previewAnalytics();
console.log(preview.events);   // alle events i kø siden sidste flush
```

For at tvinge en manuel flush (nyttigt til test):

```ts
popups.flushAnalytics();
```

## Leveringsgarantier

Flushes sker automatisk: hvert 30. sekund, når siden eller appen er synlig, når bufferen fyldes, når fanen skjules, og når siden eller appen lukkes. Du behøver sjældent selv at kalde `flushAnalytics()`. Kanalen er bygget, så det sidste batch af et besøg, det med det afsluttende `deepdots_page_view` og `deepdots_user_engagement`, ikke går tabt:

- **Overlever navigation og lukning**: hvert batch sendes med `fetch`, og det afsluttende også med `keepalive`, så browseren ikke afbryder det midt i.
- **Forsøger igen ved midlertidige fejl**: en netværksfejl, en timeout eller en `5xx` / `408` / `429` beholder batchet, som det blev bygget, med sin session, og sendes igen før næste batch.
- **Rapporterer permanente fejl**: en `4xx` logges med sin status og svarets indhold, og batchet kasseres, i stedet for at fejle stille.
- **Holder én post pr. besøg**: hvert batch bærer det session-ID, der blev lavet, da sessionen åbnede, så et sent svar ikke kan dele besøget i to.
- **React Native**: et afsluttende batch, der ikke kunne sendes, gemmes og sendes ved næste start (ventende batches ældre end 24 timer kasseres).

:::note
Gentagelse gør leveringen **mindst én gang**: hvis et svar går tabt, efter backenden allerede har behandlet et batch, sendes de events igen. Et event identificeres entydigt af bruger + eventnavn + tidsstempel, så hvis du bygger rapportering på de rå integrationsdata, så dedupliker på den tredobbelte værdi.
:::

`flushAnalytics()` tager et `final`-flag, som SDK'et bruger internt ved sidelukning. Send det kun, hvis du selv implementerer en lukkeprocedure. Den venter ikke på svaret:

```ts
popups.flushAnalytics({ final: true });
```
