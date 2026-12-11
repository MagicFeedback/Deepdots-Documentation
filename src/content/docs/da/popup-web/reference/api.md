---
title: API
description: Offentlige metoder du vil bruge fra din applikation.
---

Dette er de offentlige metoder på `DeepdotsPopups`-klassen. De dækker alt, hvad en host-applikation har brug for til at montere SDK'et, reagere på popups og udløse forretnings-events.

## `init(config)`

Initialiserer SDK'et og henter popup-definitionerne fra Deepdots.

```ts
popups.init({
  key: 'YOUR_APP_KEY',
  userId: 'customer-123', // valgfrit
});
```

| Felt     | Påkrævet | Beskrivelse                                                  |
| -------- | -------- | ------------------------------------------------------------ |
| `key` | ja (eller `apiKey`) | Din app-nøgle fra appens indstillinger i Deepdots (**SDK key**). Én nøgle til popups, analytics og kontakter. Fra **1.25.0**. Se [Quickstart](/da/popup-web/getting-started/quickstart/#flyt-fra-de-gamle-nøgler). |
| `apiKey` | nej | Gammel popup-nøgle. Virker stadig. Sender du den, vinder den over `key` for popups og kontakter. |
| `userId` | nej      | Identifikator sendt med hver popup-event.                    |
| `language` | nej    | BCP-47-sprogtag (f.eks. `es-ES`). Styrer både analytics-konteksten og popup-[sprogmålretningen](/da/popup-web/reference/popup-definition/#felter-der-påvirker-adfærd) (`segments.lang`). Registreres automatisk fra browseren (eller `Intl` på React Native), hvis den udelades. Se [Analytics → Sprogregistrering](/da/popup-web/guides/analytics/#sprogdetektion). |
| `contactAttributes` | nej | Interne brugerattributter der skal sendes til Contact (kræver `userId`). Se [`setContactAttributes`](#setcontactattributesattributes). |
| `nodeEnv` | nej | `'production'` (standard) eller `'development'`. Vælger API-værten. Se [Installation](/da/popup-web/getting-started/installation/#miljøer). |
| `trackingEnabled` | nej | Analytics til (standard) eller fra. Brug `false`, indtil brugeren giver samtykke, og kald derefter `setTrackingEnabled(true)`. |
| `appVersion` | nej | Din apps version, som vises i analytics' enhedskontekst. |
| `analytics` | nej | Gamle analytics-nøgler, `{ publicKey, integration }`. Ikke nødvendige med `key`. Sender du dem, vinder de over `key` for analytics. Uden `key` eller `analytics` er analytics i dry-run: der sendes intet. Se [Analytics](/da/popup-web/guides/analytics/). |
| `trackLocalhost` | nej | Standard `false`. På en lokal udviklingsvært (`localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0`, `::1`) er analytics i dry-run, så lokalt arbejde ikke når dit produktionsprojekt. `true` sender alligevel fra localhost. Popups påvirkes ikke. |
| `allowAutomatedBrowsers` | nej | Standard `false`. Se advarslen nedenfor. Kun web. |
| `appearance` | nej | `'system'`, `'light'` eller `'dark'`. Se [Lys og mørk tilstand](/da/popup-web/guides/dark-mode/). |
| `geolocation` | nej | Standard `true`. `false` stopper opslaget af land og by. |
| `onFeedbackSession` | nej | Kaldes med `{ sessionId, status }`, når en analytics-session åbnes eller lukkes. Se [Forbind din backend til en session](/da/popup-web/guides/analytics/#forbind-din-backend-til-en-session). |
| `autoTrack` | nej | Det SDK registrerer selv: `{ lifecycle?, screens?, scroll?, clicks?, errors? }`, alle slået til som standard. `screens` er React Native; `screens`, `scroll` og `clicks` fra NEXT_WEB. Et manuelt `setScreen`, `onScroll` eller `triggerClick` slår det signal fra for instansen. Se [React Native](/da/popup-web/reference/react-native/#skærme-scroll-og-klik). |
| `screenName` | nej | React Native, fra NEXT_WEB. `(route) => string \| null`: omdøber de skærme, navigationshjælperen registrerer (`route` er `{ name, params }`). `null` beholder rutenavnet. Gælder ikke for `setScreen`. |
| `backgroundTask` | nej | React Native på iOS. Erstatter den indbyggede baggrundsopgave for analytics-kald. Normalt ikke nødvendig. |
| `debug`  | nej      | Slår SDK'ets debug-output til. Slået fra som standard.        |
| `logger` | nej      | Tilpasset destination for dette debug-output. Se [Tilpasset logger](#tilpasset-logger). |
| `renderChrome` | nej | **Kun React Native** (fra 1.4.0). Standard `true`. Sæt `false`, når du monterer din egen dekorerede container, så survey-WebView'en renderes uden SDK'ets eget kort og backdrop. Se [React Native → renderChrome](/da/popup-web/reference/react-native/#render-surveyen-uden-sdkets-kort-renderchrome). |
| `showProgressBar` | nej | Fra 1.5.0. Viser en `Question X of Y`-etiket og en fremdriftslinje i popup-headeren. Udelad den for at følge det, platformen har konfigureret for surveyen. Se [Fremdriftslinje](#fremdriftslinje). |
| `surveyCss` | nej | Fra 1.5.0. Din egen CSS, indsat som det sidste stylesheet, så den vinder i kaskaden. Måden at omstyle spørgsmålsområdet på pr. integration. Se [Tilpasset CSS](#tilpasset-css). |
| `cspNonce` | nej | Fra 1.15.0. Noncen fra din sides Content-Security-Policy, til strikse CSP'er (`style-src 'nonce-…'` uden `'unsafe-inline'`). Popuppen sætter den på hvert `<style>`, den indsætter; uden den vises surveyen uden styling. Kun web. Se [Angular → Content Security Policy](/da/popup-web/reference/angular/#content-security-policy). |

:::caution[Automatiserede browsere får ingen popups]
Fra **1.23.1** laver SDK'et ingen API-kald i en crawler eller i en browser styret af automatisering (`navigator.webdriver`: Playwright, Selenium, Puppeteer) på andre værter end dev- og testværter. Det betyder ingen popups, ingen kontakt og ingen analytics, og ingen fejl. Det forhindrer bots i at blive til kontakter og i at bruge et popups daglige visningskvote.

Dev- og testværter påvirkes ikke: `localhost`, `127.x`, `::1`, `*.localhost`, `*.test`, `*.local`, `*.internal`, `*.example`, `app.deepdots.com` og `app-dev.deepdots.com` modtager fortsat popups fra automatiserede browsere.

På andre værter har end-to-end-tests, der styrer en rigtig browser, brug for `allowAutomatedBrowsers: true`, ellers får de ingen popups og ingen fejl:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  allowAutomatedBrowsers: true, // kun i dine egne end-to-end-testbuilds
});
```

Webviews i apps (Android `; wv`, Capacitor, Electron, Facebook in-app) behandles ikke som automatiserede browsere.
:::

### Fremdriftslinje

Popup-headeren kan vise, hvor langt surveyen er nået: en `Question 2 of 3`-etiket, tallet i fed, resten dæmpet, over en tynd fremdriftslinje.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  showProgressBar: true,
});
```

Flaget har tre tilstande:

| Værdi | Adfærd |
| --- | --- |
| `true` | Vises altid. |
| `false` | Vises aldrig. |
| udeladt | Følger den `showProgressBar`-indstilling, der er konfigureret for surveyen i platformen. |

Linjen vises kun, når der er mere end én side, efter startskærmen og før afslutningsskærmen. Den respekterer også surveyens egen `progressUnit` (`fraction` → `Question 2 of 3`, `percentage` → `66%`), `showProgressUnit` og `loadingBarColor`.

:::note
Dynamiske opfølgende spørgsmål er ikke en del af sidegrafen: de rykker linjen et halvt trin frem, men ændrer ikke totalen. Etiketten runder ned, så en opfølgning under spørgsmål 2 står stadig som `Question 2`, mens linjen rykker frem.
:::

Etikettens tekst oversættes til de samme sprog som popuppets øvrige tekster. Hvis du vil have din egen formulering, slå enheden fra med `showProgressUnit` i platformen og render din egen header.

Surveyens Style i Deepdots bestemmer også, hvad linjen tæller, med `progressMode`:

- `current` (standard): linjen viser det aktuelle spørgsmål.
- `completed`: linjen starter på 0 %, viser `2 of 5 answered` ved spørgsmål 3, bevæger sig ikke, mens et opfølgningsspørgsmål er åbent, og viser 100 % på takkeskærmen.

Dette sættes i surveyens Style, ikke i `init()`.

### Tilpasset CSS

Spørgsmålsområdet, formuleringer, svarmuligheder, vurderingsskalaer, renderes af Surveys-SDK'et med et stylesheet, som alle Deepdots-kunder deler. `surveyCss` lader dig omstyle det for din integration alene: strengen indsættes som det **sidste** stylesheet i popuppen, så den vinder i kaskaden, uden at nogen skal ændre de fælles standardværdier.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  surveyCss: `
    /* Spørgsmålets formulering: mindre og strammere end standarden */
    .magicfeedback-label {
      font-size: 15px; font-weight: 600; color: #1a1a1a;
      display: block; margin-bottom: 12px; line-height: 1.4;
    }
    .magicfeedback-sublabel {
      font-size: 13px; font-weight: 400; color: #6b7280;
      display: block; margin-bottom: 12px;
    }
    /* Svarmuligheder som flade rækker i stedet for kort */
    .magicfeedback-radio-container {
      box-shadow: none !important; border: none !important;
      background: transparent !important; border-radius: 0 !important;
      padding: 6px 0 !important; margin: 0 !important;
    }
    .magicfeedback-radio-container label { font-size: 14px; font-weight: 400; color: #1a1a1a; }
  `,
});
```

Den gælder både web-DOM-popuppen og survey-WebView'en i React Native.

:::note
Strengen indsættes ordret, uden sanering, det er din egen kode, som ethvert andet stylesheet du udgiver. Byg den ikke ud fra brugerinput eller tredjepartsdata.
:::

Klassenavnene kommer fra `@magicfeedback/native`, og de er ikke altid de oplagte. Dem du oftest får brug for:

| Element | Selektor |
| --- | --- |
| Spørgsmålets formulering | `label.magicfeedback-label` |
| Sekundær linje under spørgsmålet | `label.magicfeedback-sublabel` |
| Radio-/checkbox-række | `.magicfeedback-radio-container`, `.magicfeedback-checkbox-container` |
| Numerisk vurderingsskala | `.magicfeedback-rating-number-container`, `.magicfeedback-rating-number-option` |
| Fritekstfelt | `.magicfeedback-input` |

:::caution
Rammen om en svarmulighed er en `box-shadow`, ikke en `border`. Fjerner du kun kanten, bliver kortet stående, nulstil `box-shadow`, `background` og `border-radius` samlet.

```css
.magicfeedback-radio-container {
  box-shadow: none !important;
  background: transparent !important;
  border-radius: 0 !important;
}
```
:::

:::note
Inspicér den levende DOM, før du skriver regler: åbn popuppen i en browser (eller WebView-inspektøren på React Native) og læs de faktiske klassenavne. At gætte dem er den hyppigste årsag til, at en regel tilsyneladende ikke gør noget.
:::

#### Sådan når du popuppens ramme

`surveyCss` indsættes sidst, så den når også SDK'ets eget chrome: header, fremdriftslinje, footer og afslutningsskærm. Fra 1.5.0 findes hver krog nedenfor i **både** web-popuppen og React Native-surveyen, så ét stylesheet dækker begge.

| Del | Selektor |
| --- | --- |
| Popup-container | `#dd-popup` · `.deepdots-popup` |
| Header-række | `.deepdots-popup-header` |
| Header-titel | `#dd-title` · `.deepdots-popup-title` |
| Luk-ikon | `#dd-close` |
| Fremdriftsblok | `#dd-progress` · `.deepdots-progress` |
| Fremdriftsetiket | `#dd-progress-label` (`#dd-progress-current`, `#dd-progress-total`) |
| Fremdriftslinje | `.deepdots-progress-track` · `#dd-progress-bar` |
| Spørgsmålsområde med scroll | `#dd-main` · `.deepdots-popup-main` |
| Footer | `#dd-footer` · `.deepdots-popup-footer` |
| Alle navigationsknapper | `.dd-nav-btn` |
| Enkelte knapper | `#dd-submit` · `#dd-back` · `#dd-start` · `#dd-complete` |
| Afslutningsskærm | `.deepdots-success` |
| Valideringsbanner | `#dd-error` · `.deepdots-error-hint` |

:::caution[Værdier SDK'et sætter inline kræver `!important`]
Farverne, der kommer fra surveyens stil, `buttonPrimaryColor`, `buttonSecondaryColor`, `loadingBarColor`, `boxBackgroundColor`, sættes som inline styles, så snart surveyen indlæses, og en inline style slår en id-selektor. Vil du overskrive en af dem fra `surveyCss`, så markér deklarationen:

```css
#dd-progress-bar { background: #0b5cd5 !important; }
```

Alt, hvad SDK'et styler via sit eget stylesheet (størrelser, afstande, radier, typografi), kræver ikke `!important`.
:::

Til farver er platformens indstillinger et bedre valg end CSS: popuppens `theme`, `position` og `font` samt surveyens egen `buttonPrimaryColor`, `buttonSecondaryColor` og `loadingBarColor`. De gælder på begge platforme og kan ændres uden en app-udgivelse. På React Native kan du også overlade hele rammen til din app med [`renderChrome: false`](/da/popup-web/reference/react-native/#render-surveyen-uden-sdkets-kort-renderchrome).

### Tilpasset logger

Som standard skriver SDK'et sit debug-output til `console`. Send en `logger` for at dirigere det et andet sted hen, en logfil, en fjern-logtjeneste, din egen buffer, hvilket er nyttigt på React Native, hvor Metro-konsollen ikke er tilgængelig i produktionsbuilds.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  debug: true,
  logger: {
    log: (...args) => myLogger.info(...args),
    warn: (...args) => myLogger.warn(...args),
    error: (...args) => myLogger.error(...args),
  },
});
```

Kun `log` er påkrævet, `warn`, `error` og `info` falder tilbage til `log`, når de udelades. `console` opfylder selv formen, så `logger: console` er gyldig og er standardværdien.

```ts
interface DeepdotsLogger {
  log: (...args: unknown[]) => void;
  warn?: (...args: unknown[]) => void;
  error?: (...args: unknown[]) => void;
  info?: (...args: unknown[]) => void;
}
```

:::note
`logger` ændrer kun **hvor** outputtet havner, ikke hvor meget der er: SDK'ets debug-beskeder kræver stadig `debug: true`. Fejl, som SDK'et rapporterer uanset `debug` (en event-listener der kaster, en advarsel fra rendereren), går også gennem loggeren, når den først er sat.
:::

## `autoLaunch()`

Starter de triggers, der er afledt af definitionerne indlæst under `init()`. Kald én gang efter `init()`.

```ts
popups.autoLaunch();
```

## `trackNavigation(ref)` / `setScreen(name)` / `onScroll(percentage)` / `triggerClick(id)`

React Native-hjælpere, fra **NEXT_WEB**. Se [React Native → Skærme, scroll og klik](/da/popup-web/reference/react-native/#skærme-scroll-og-klik).

- `trackNavigation(ref)`: følger en React Navigation-container. Returnerer en funktion, der stopper det. `useDeepdotsNavigation(ref)` i `/react-native` er hook-versionen.
- `setScreen(name)`: rapporterer den aktuelle skærm manuelt. Den driver `page_view`, path-segmenter og `exit`-triggers, og slår `autoTrack.screens` fra.
- `onScroll(percentage)`: rapporterer scroll-dybde (0 til 100) manuelt og slår `autoTrack.scroll` fra. `DeepdotsScrollView` og `useDeepdotsScroll()` kalder den for dig.
- `triggerClick(id)`: viser de popups, hvis `click`-trigger har det id. Det slår `autoTrack.clicks` fra; på web er det DOM-klik-lytteren.

## `triggerEvent(eventName)`

Udløser en brugerdefineret forretnings-event. Enhver popup i Deepdots konfigureret med en event-trigger, der matcher `eventName`, vises (med forbehold for cooldowns og targeting).

```ts
popups.triggerEvent('checkout_completed');
```

Se [Triggers → event](/da/popup-web/guides/triggers/#event) for detaljer.

## `triggerSurvey(surveyId, popupId?, options?)`

Åbner en survey direkte og springer triggerevalueringen over. `options.delaySeconds` venter, før den vises. Segmenter, cooldowns og reglen om ét popup ad gangen gælder stadig.

```ts
popups.triggerSurvey('survey-home-001');
popups.triggerSurvey('survey-home-001', 'popup-42', { delaySeconds: 10 });
```

## `setAppearance(appearance?)` / `getAppearance()`

Skifter lys eller mørk tilstand fra din app. Det gælder for det næste popup, der åbnes. Se [Lys og mørk tilstand](/da/popup-web/guides/dark-mode/).

```ts
popups.setAppearance('dark');
popups.getAppearance(); // 'dark'
```

## `setUserId(userId?)` og `endSession()`

`setUserId()` registrerer et login, et logout eller et skift af konto. Det lukker den forrige brugers analytics-session og åbner en ny. Kald den uden argument ved logout. `endSession()` lukker den aktuelle analytics-session, for eksempel ved afslutningen af et selvstændigt flow. Se [Analytics → Sessioner](/da/popup-web/guides/analytics/#sessioner).

```ts
popups.setUserId('customer-123'); // efter login
popups.setUserId();               // efter logout
popups.endSession();
```

## `getFeedbackSessionId()`

Returnerer det id, den åbne analytics-session får på sit feedback i Deepdots, eller `null`. Brug `onFeedbackSession`, hvis du skal have besked, når den ændrer sig. Se [Forbind din backend til en session](/da/popup-web/guides/analytics/#forbind-din-backend-til-en-session).

## `on(event, listener)` / `off(event, listener)`

Abonnér på SDK-events: `popup_shown`, `popup_clicked`, `survey_completed` og `survey_error`.

```ts
const onShown = (event) => analytics.track('popup_shown', event);

popups.on('popup_shown', onShown);
popups.off('popup_shown', onShown);
```

Se [Events](/da/popup-web/guides/events/) for den fulde payload-form.

## `setUserAttributes(attributes)`

Knytter forretningsattributter til brugerens **analytics-kontekst**: de dimensioner, du opdeler dine rapporter efter (plan, sektor, registreringsstatus). De sendes med i `metadata` på hvert analytics-batch, side om side med events.

```ts
popups.setUserAttributes({
  plan: 'pro',
  registration_status: 'registered',
  sector: 'retail',
});
```

Værdier skal være `string`, `number` eller `boolean`. De konverteres til tekst, når de sendes (`34` sendes som `"34"`), og tomme nøgler ignoreres.

:::caution[De overlever ikke en genindlæsning]
Attributterne ligger i hukommelsen i SDK-instansen. En genindlæsning af siden (eller en genstart af appen i React Native) rydder dem, så sæt dem igen efter hvert `init()`. Det er forskellen fra [`setContactAttributes`](#setcontactattributesattributes) nedenfor, som gemmer en diff i storage og skriver til brugerens Contact.
:::

Anden adfærd, der er værd at kende:

- **Kumulative**, hvert kald flettes med det, der allerede er sat, og gentagelse af en nøgle overskriver værdien.
- **Sendes med næste batch**, et flush afsendes kun, når der er ventende events, så attributter, der sættes uden efterfølgende aktivitet, følger med det første batch med indhold.
- **Ryddes ved brugerskift**, `setUserId()` kasserer dem sammen med metrikkerne, fordi de tilhørte den forrige bruger.
- **Respekterer kill-switch**, kaldet er en no-op, mens tracking er deaktiveret.

Til målbare værdier (kurvens total, antal varer) skal du bruge [`setMetric`](#setmetrickey-value), som udfylder det dedikerede `metrics`-felt. Se [Analytics → Brugerattributter](/da/popup-web/guides/analytics/#brugerattributter).

## `setMetric(key, value)`

Registrerer en **målbar værdi**, der skal rapporteres sammen med brugerens analytics-kontekst: kurvens total, antal varer, en score. Metrikker udfylder et dedikeret `metrics`-felt i analytics-payloaden, adskilt fra den `metadata`, hvor events og [brugerattributter](#setuserattributesattributes) sendes.

```ts
popups.setMetric('cart_value', 49.99);
popups.setMetric('items_in_cart', 3);
```

Signatur: `setMetric(key: string, value: string | number | boolean): void`.

- **Sendes igen ved hvert flush**, når værdien først er sat, følger den med i hvert batch, indtil den ændres.
- **Overskriver pr. nøgle**, et nyt kald med samme nøgle erstatter den tidligere værdi.
- **Konverteres til tekst**, `49.99` sendes som `"49.99"`, og tomme nøgler ignoreres.
- **Kun i hukommelsen**, ligesom brugerattributter rydder en genindlæsning af siden dem, og `setUserId()` kasserer dem sammen med den forrige brugers data.
- **Respekterer kill-switch**, kaldet er en no-op, mens tracking er deaktiveret.

Brug [`setUserAttributes`](#setuserattributesattributes) til de dimensioner, du grupperer efter, og `setMetric` til de mængder, du måler. Se [Analytics → Metrikker](/da/popup-web/guides/analytics/#målinger).

## `setContactAttributes(attributes)`

Sender interne brugerattributter, som kun din applikation kender, sprog, alder, plan, segment osv., til brugerens **Contact** i Deepdots, så de kan bruges til targeting og segmentering af popups.

Kræver et `userId` i `init()`: attributterne knyttes til den identitet (det samme id fra dit eget system). Attributværdier skal være `string`, `number` eller `boolean`.

```ts
const sent = await popups.setContactAttributes({
  language: 'es',
  age: 34,
  plan: 'premium',
});
```

SDK'et sender kun, når attributterne er **ændret** siden sidste afsendelse, det gemmer en diff i vedvarende lagring, så du kan kalde dette ved hver brugeridentifikation uden at generere ekstra requests. Den returnerede promise resolver til:

- `true`, attributterne blev sendt til backenden.
- `false`, intet ændret siden sidste afsendelse (eller tracking er deaktiveret, eller der er intet `userId`).

Under motorhjelmen udfører det `POST /sdk/popups/contact` med body'en `{ publicKey, userId, userAttributes }`. Contacten oprettes automatisk ved den første popup-hentning, så ingen rækkefølge er påkrævet.

Du kan også angive de indledende attributter direkte i `init()` via `contactAttributes` (svarer til at kalde `setContactAttributes` lige efter init):

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'customer-123',
  contactAttributes: { language: 'es', plan: 'premium' },
});
```

### Kontaktfelter og brugerdefinerede felter

De fleste nøgler gemmes som **brugerdefinerede felter** på kontakten. Nogle få reserverede nøgler udfylder i stedet kontaktens egne felter (der skelnes mellem store og små bogstaver):

| Nøgle | Kontaktfelt |
| --- | --- |
| `name` | Navn |
| `lastname` | Efternavn |
| `email` | E-mail |
| `phone` | Telefon |
| `address`, `city`, `state`, `postalCode` | Adresse |

- Kontakten matches altid på `userId`. E-mailen knytter aldrig brugeren til en anden kontakt, så brug id'et for den indloggede **bruger**, ikke et kunde- eller kontonummer, som flere brugere deler.
- En kontakt, der oprettes før du sender navn eller e-mail, vises som `Contact <userId>` og `contact_<userId>@example.com`. De erstattes, så snart rigtige værdier kommer, og en rigtig værdi erstattes aldrig af dem.
- En ugyldig e-mail får ikke kaldet til at fejle: den gemmes som det brugerdefinerede felt `email`, og kontaktens e-mail forbliver uændret.
- `null` fjerner et brugerdefineret felt eller rydder `lastname`, `phone` og adressefelterne. `name` og `email` kan ikke ryddes.
- Andre værdier gemmes som de sendes (`string`, `number` eller `boolean`).

Eksempel: B2B-kundedata sendt, når brugeren logger ind.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'user-8841',                   // den indloggede brugers id i dit system
  contactAttributes: {
    name: 'Jens Hansen',                 // contact person
    email: 'jens.hansen@example.dk',
    kundenavn: 'Hansen Byg ApS',
    kundenummer: '100234',
    hovedmarkedssegment: 'Byggeri',
    markedssegment: 'Renovering',
    kundesegment: 'A',
    brugerprofil: 'admin',               // inactive | user | admin
  },
});
```

`name` og `email` går til kontaktens felter; `kundenavn`, `kundenummer`, segmenterne og `brugerprofil` bliver brugerdefinerede felter, som popups kan segmenteres på.

