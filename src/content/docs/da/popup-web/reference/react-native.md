---
title: React Native
description: Sådan integrerer du Deepdots Popup SDK i en React Native-applikation via det dedikerede /react-native entry point.
---

SDK'et leveres med et **dedikeret React Native entry point**, `@magicfeedback/popup-sdk/react-native`, som klarer hele integrationen for dig: persistent storage, device info, platform, app-livscyklus, fejlopsamling og rendering af surveys i en `Modal` + `WebView`.

I de fleste apps er integrationen én komponent: pak din app ind i `<DeepdotsProvider>`. Fra **1.27.0** tilføjer du én linje for at følge dine React Navigation-skærme, og SDK'et registrerer selv skærme, path-segmenter og `exit`-triggers. Se [Skærme, scroll og klik](#skærme-scroll-og-klik).

## Installation

```bash
npm install @magicfeedback/popup-sdk react-native-webview
```

:::caution[Brug 1.21.1 eller nyere]
Version 1.20.0 får appen til at gå ned ved import på nyere Hermes (Expo SDK 58, React Native 0.88). Brug **1.21.1** eller nyere, og installer den aktuelle udgivelse med `npm install @magicfeedback/popup-sdk@^1.26.1`.
:::

Understøttede versioner: React Native 0.70 eller nyere, `react-native-webview` 11 eller nyere, `react-native-mmkv` 2 eller nyere og `react-native-device-info` 10 eller nyere.

To valgfrie pakker låser resten af funktionerne op. Installer begge, medmindre du har en grund til ikke at gøre det:

```bash
npm install react-native-mmkv react-native-device-info
```

```bash
cd ios && pod install
```

Pakken indeholder også et lille iOS-modul, der beder iOS om baggrundstid, mens analytics-anmodninger er i gang, så anmodningen der lukker en session ikke går tabt, når appen går til baggrunden. Det linkes via autolinking ved `pod install`, så kør det efter hver opdatering. Expo Go inkluderer det ikke: der gemmes det afsluttende batch og sendes ved næste start.

| Pakke | Påkrævet | Hvad den giver |
| --- | --- | --- |
| `react-native-webview` | ✅ | Renderer surveyens UI |
| `react-native-mmkv` | Anbefalet | Gemmer `user_id` mellem app-genstarter (tilbagevendende brugere) |
| `react-native-device-info` | Anbefalet | Enhedstype, OS-version, model og app-version (Technology-målinger) |

Alle er angivet som **valgfrie peer dependencies**. Send MMKV og device info til Provideren som props (se hurtig start nedenfor). Uden MMKV lever `user_id` kun i hukommelsen, og der genereres et nyt ved hver start. Uden `react-native-device-info` udelades enhedskonteksten.

:::tip
På nyere React Native-versioner (React 19) kan `npm install` rapportere peer-konflikter for de valgfrie pakker. Installer dem med `--legacy-peer-deps`.
:::

## Kom hurtigt i gang

```tsx
// App.tsx
import * as MMKV from 'react-native-mmkv';            // v2, v3 or v4
import DeviceInfo from 'react-native-device-info';
import { DeepdotsProvider } from '@magicfeedback/popup-sdk/react-native';

export default function App() {
  return (
    <DeepdotsProvider
      config={{
        key: 'YOUR_APP_KEY',          // the SDK key from your app's settings in Deepdots
        nodeEnv: __DEV__ ? 'development' : 'production',
        userId: 'customer-123',
        appVersion: '1.4.0',
      }}
      mmkv={MMKV}
      deviceInfo={DeviceInfo}
    >
      <YourNavigation />
    </DeepdotsProvider>
  );
}
```

`key` er din app-nøgle: i Deepdots skal du åbne **Integrations**, åbne din app, åbne dens indstillinger og kopiere **SDK key**. Den sender analytics, henter appens popups og kobler loggede brugere til som kontakter. Den kræver **1.25.0** eller nyere. Ældre versioner tager `apiKey` plus `analytics: { publicKey, integration }`. De virker stadig, og sender du dem, vinder de over `key`, så fjern dem, når du skifter.

Til user id, kontaktfelter og analytics-attributter, se [Quickstart → Fortæl Deepdots, hvem brugeren er](/da/popup-web/getting-started/quickstart/#4-valgfrit-fortæl-deepdots-hvem-brugeren-er). De fungerer på samme måde i React Native.

:::caution[Send `mmkv` og `deviceInfo` (1.25.0)]
Fra 1.25.0 henter Provideren ikke længere `react-native-mmkv` og `react-native-device-info` selv: Metro kan ikke finde et modul ved navn under kørsel, og det fik Release-builds til at gå ned ved opstart. Send dem som props. `mmkv` tager modulet (SDK'et laver sin egen `deepdots-sdk`-instans) eller en instans, du selv har oprettet. Uden `mmkv` holder SDK'et sin tilstand i hukommelsen: user id, ventende analytics og fatale crashes går tabt, når appen lukkes. Uden `deviceInfo` har analytics ingen enhedsdata.
:::

`config` accepterer det samme objekt som [`init(config)`](/da/popup-web/reference/api/#initconfig). Provideren udfylder de React Native-specifikke felter (`storage`, `device`, `platform`) for dig.

### Hvad Provideren tilslutter automatisk

| Forhold | Sådan |
| --- | --- |
| Vedvarende identitet | MMKV fra `mmkv`-proppen (dens egen `deepdots-sdk`-instans, når du sender modulet) |
| Device info | `react-native-device-info` fra `deviceInfo`-proppen |
| Platform | `Platform.OS` → `'ios'` / `'android'` i analytics-konteksten |
| Session og engagement | `AppState`: `active` åbner en session, `inactive` sender det ventende, `background` lukker den. Kommer appen tilbage inden for 5 minutter, fortsætter samme session. Sæt `autoTrack: { lifecycle: false }` for at slå det fra |
| Fangst af fejl | `global.ErrorUtils` og promise-afvisninger uden `catch` (under Hermes) → uhåndterede JS-fejl som `deepdots_app_crash`. Sæt `autoTrack: { errors: false }` for at slå det fra |
| Skærme (fra 1.27.0) | `useDeepdotsNavigation(ref)` følger din React Navigation-container: `page_view`, path-segmenter og `exit`-triggers. Sæt `autoTrack: { screens: false }` for at slå det fra |
| Scroll (fra 1.27.0) | `DeepdotsScrollView` eller `useDeepdotsScroll()` leverer data til `scroll`-triggers. Sæt `autoTrack: { scroll: false }` for at slå det fra |
| Udseende | `appearance: 'system' \| 'light' \| 'dark'` sendes til survey-WebView'et (se [Lys og mørk tilstand](/da/popup-web/guides/dark-mode/)) |
| Rendering af surveys | `ReactNativePopupRenderer` + en `Modal` med en `WebView`, monteret efter behov |

To ting kræver en linje fra dig: [send din navigation-ref](#skærme-scroll-og-klik) (fra 1.27.0; før det rapporterer du hver skærm selv) og [start time- og event-triggers](#visning-af-popups) med `autoLaunch()`.

## Adgang til SDK'et

`useDeepdots()` returnerer den delte `DeepdotsPopups`-instans fra hvor som helst under Provideren. Hele analytics-API'et er tilgængeligt. Se [Analytics-guiden](/da/popup-web/guides/analytics/).

```tsx
import { useDeepdots } from '@magicfeedback/popup-sdk/react-native';

function ProductScreen() {
  const dd = useDeepdots();

  return (
    <Button
      title="Add to cart"
      onPress={() => {
        dd.track('add_to_cart', { product_id: 'p-123', value: 49.9 });
        dd.triggerEvent('added_to_cart');
      }}
    />
  );
}
```

## Visning af popups

Provideren initialiserer SDK'et og henter popup-definitionerne, men den **starter ikke** `time_on_page`- og `event`-triggers. Kald `autoLaunch()` én gang fra en komponent inde i Provideren. Fra 1.27.0 virker `exit`-, `scroll`- og `click`-triggers uden det:

```tsx
function DeepdotsBootstrap() {
  const dd = useDeepdots();

  useEffect(() => {
    dd.autoLaunch();
  }, [dd]);

  return null;
}
```

Alternativt kan du springe `autoLaunch()` over og vise popups imperativt med `dd.triggerEvent('some_event')`. Matchende `event`-triggers udløses med det samme.

:::note[Hvilke triggers virker i React Native]
`time_on_page` og `event` virker som dokumenteret, inklusive Delay sat i Deepdots. `lang`-segmenter virker også: se nedenfor.

Fra **1.27.0** virker `exit`-, `scroll`- og `click`-triggers og `path`-segmenter også. De bruger den aktuelle skærm, `DeepdotsScrollView` og `triggerClick(id)`. Se [Skærme, scroll og klik](#skærme-scroll-og-klik). Før 1.27.0 udløses de aldrig i React Native, og et popup begrænset til en sti matcher overalt.
:::

### Sprogsegmenter

Et popup, der er begrænset til bestemte sprog (`segments.lang`), vurderes ud fra det sprog, SDK'et bestemte ved `init()`: dit eksplicitte `language`, ellers `navigator.language`, ellers `Intl`-lokalet. Den sidste reserve er det, der gør det virkende under Hermes, hvor `navigator.language` ikke findes. Matchning sker på præfiks, så et segment `en` matcher `en-US`.

Hvis du vil styre målretningen eksplicit i stedet for at stole på detektion, hvilket anbefales, når din app har sin egen i18n, så send sproget i konfigurationen:

```tsx
<DeepdotsProvider config={{ key: 'YOUR_APP_KEY', language: 'es-ES' }}>
```

:::caution
I **1.1.7 og tidligere** læste denne vej `navigator.language` direkte. I React Native findes `navigator`, men har ikke `language`, så ethvert popup med et sprogsegment kastede en fejl, mens triggeren blev evalueret. Det afbrød evalueringen af **alle** popups for det event, ikke kun det ene. Rettet i 1.1.8. Hvis du ser triggers, der stille og roligt ikke gør noget i RN, så tjek din installerede version først.
:::

Når et popup vises, monterer Provideren et fuldskærms-`Modal` med en `WebView` og surveyen. Survey-HTML'en er selvstændig, men henter `@magicfeedback/native` fra et CDN, så **rendering af en survey kræver netværksadgang**. Popup-status (`SHOWED` / `PARTIAL` / `COMPLETED`) rapporteres automatisk til `POST /sdk/popups`, og det vedvarende `user_id`, `session_id` og det aktive `mini_service` indsættes i surveyens identitetsmetadata.

## Skærme, scroll og klik

React Native har ingen `window.location`, ingen History API og ingen DOM. Fra **1.27.0** henter SDK'et den aktuelle skærm, scroll-dybden og klikkene fra din app:

```tsx
import { createNavigationContainerRef, NavigationContainer } from '@react-navigation/native';
import { DeepdotsScrollView, useDeepdotsNavigation, useDeepdots } from '@magicfeedback/popup-sdk/react-native';

const navigationRef = createNavigationContainerRef();

function Navigation() {
  useDeepdotsNavigation(navigationRef); // screens: no setScreen calls
  return <NavigationContainer ref={navigationRef}>{/* … */}</NavigationContainer>;
}

function Article() {
  const dd = useDeepdots();
  return (
    <DeepdotsScrollView>{/* same props as ScrollView; feeds scroll triggers */}
      <Button title="Buy" onPress={() => dd.triggerClick('buy-button')} />
    </DeepdotsScrollView>
  );
}
```

- **Skærme.** `useDeepdotsNavigation(ref)` følger hver rute-ændring i `NavigationContainer`. Brug den i en komponent under Provideren. Den aktuelle skærm sender `page_view`, og SDK'et bruger den til `segments.path`, `segments.excludedPaths` og `exit`-triggeren. Når brugeren forlader en skærm, sættes dens exit-popups i kø til den næste. Med hovedindgangspunktet gør `dd.trackNavigation(ref)` det samme og returnerer en funktion, der stopper det.
- **Skærmstier.** Stien er rutenavnet med et foranstillet `/` (`Cart` → `/Cart`). Konfigurér popuppen med stien, eller map ruter med `screenName` i konfigurationen: `screenName: (route) => route.name === 'Cart' ? '/cart' : null`. `null` beholder rutenavnet. Før en skærm er kendt, blokerer path-segmenter ikke et popup.
- **Scroll.** `DeepdotsScrollView` er en `ScrollView`, der rapporterer hvor langt indholdet er scrollet. Til en `FlatList` eller `SectionList` sender du `onScroll={useDeepdotsScroll()}`. Hvert `scroll`-popup vises højst én gang pr. skærm.
- **Klik.** Kald `dd.triggerClick(id)` i elementets `onPress`. Det viser popups, hvis `click`-trigger har det id.
- **Delay.** Scroll-, klik- og `exit`-triggers venter på Delay sat i Deepdots. Et skærmskift annullerer et popup, der stadig venter.

Med hovedindgangspunktet (`import { DeepdotsPopups } from '@magicfeedback/popup-sdk'`) tager komponenterne og hooks SDK-instansen som prop eller argument: `<DeepdotsScrollView sdk={dd}>`, `useDeepdotsNavigation(ref, dd)`.

### Slå et signal fra, eller rapportér det selv

Hvert signal kan slås fra i konfigurationen: `autoTrack: { screens: false, scroll: false, clicks: false }`. Alle er slået til som standard.

Du kan også blive ved med at rapportere dem selv. Det første manuelle kald slår registreringen af det signal fra for instansen, så intet tælles to gange:

| Manuelt kald | Slår fra |
| --- | --- |
| `setScreen(name)` | `autoTrack.screens` |
| `onScroll(percentage)` | `autoTrack.scroll` |
| `triggerClick(id)` | `autoTrack.clicks` (på web, DOM-klik-lytteren) |

### Rapportér skærme manuelt

Før 1.27.0, og for andre navigatorer end React Navigation, rapporterer du skærme med `setScreen(name)`. SDK'et udsender et `deepdots_page_view`-event med varigheden af den **forrige** skærm, når du rapporterer den næste. Fra 1.27.0 driver `setScreen` også path-segmenter og `exit`-triggers.

```tsx
import { NavigationContainer, createNavigationContainerRef } from '@react-navigation/native';
import { useDeepdots } from '@magicfeedback/popup-sdk/react-native';

const navRef = createNavigationContainerRef();

function Navigation() {
  const dd = useDeepdots();

  const report = () => {
    const route = navRef.getCurrentRoute();
    if (route) dd.setScreen(route.name);
  };

  return (
    <NavigationContainer ref={navRef} onReady={report} onStateChange={report}>
      <YourStack />
    </NavigationContainer>
  );
}
```

Skærmnavne normaliseres på samme måde som web-stier: forespørgselsstrenge fjernes, og numeriske segmenter og UUID'er samles til `:id`, så `/product/123` og `/product/456` rapporteres begge som `/product/:id`.

## Avanceret: manuel opsætning uden Provideren

Hvis du har brug for din egen flade (et bottom sheet, en dedikeret skærm) eller dit eget React-træ, så brug `setupReactNative()` og `ReactNativePopupRenderer` direkte. Begge kommer fra **hovedindgangspunktet**.

```tsx
import { useEffect, useRef, useState } from 'react';
import { AppState, Modal, Platform, View } from 'react-native';
import { WebView } from 'react-native-webview';
import { MMKV } from 'react-native-mmkv';
import DeviceInfo from 'react-native-device-info';
import {
  DeepdotsPopups,
  ReactNativePopupRenderer,
  setupReactNative,
  type ReactNativeSurveyPayload,
} from '@magicfeedback/popup-sdk';

const sdk = new DeepdotsPopups();

export function DeepdotsHost({ children }: { children: React.ReactNode }) {
  const [survey, setSurvey] = useState<ReactNativeSurveyPayload | null>(null);
  const rendererRef = useRef<ReactNativePopupRenderer | null>(null);

  useEffect(() => {
    const renderer = new ReactNativePopupRenderer({
      onShow: (payload) => setSurvey(payload),
      onHide: () => setSurvey(null),
    });
    rendererRef.current = renderer;

    // Sætter renderer, injicerer storage/device/platform, kalder init()
    // og kobler AppState → onForeground/onBackground. Returnerer en oprydningsfunktion.
    return setupReactNative(
      sdk,
      { key: 'YOUR_APP_KEY', nodeEnv: __DEV__ ? 'development' : 'production' },
      {
        mmkv: new MMKV({ id: 'deepdots-sdk' }),
        deviceInfo: DeviceInfo,
        appState: AppState,
        platform: Platform.OS === 'ios' ? 'ios' : 'android',
        renderer,
      },
    );
  }, []);

  return (
    <>
      {children}
      {survey ? (
        <Modal visible transparent animationType="slide">
          <View style={{ flex: 1 }}>
            <WebView
              style={{ flex: 1 }}
              originWhitelist={['*']}
              javaScriptEnabled
              source={{ html: survey.html, baseUrl: 'https://sdk.deepdots.com/' }}
              onMessage={(e) => rendererRef.current?.handleMessage(e.nativeEvent.data)}
            />
          </View>
        </Modal>
      ) : null}
    </>
  );
}
```

Renderen er en **bro**, ikke en stub: `onShow` giver dig `{ surveyId, productId, html }`, klar til `<WebView source={{ html }}>`, og `handleMessage` oversætter WebView-beskederne til SDK-events: første interaktion → `popup_clicked` (`PARTIAL`), færdiggørelse → `survey_completed` (`COMPLETED`), og en side, der ikke kunne sendes → `survey_error`.

Hvis surveyen ikke kan indlæses, viser WebView'et en kort besked med en knap til at annullere og sender en `error:*`-besked. Behandl enhver `error:*`-besked som "klar", så containeren stadig åbnes. Den mislykkede indlæsning rapporteres ikke som et klik.

På iOS ignorerer WebView'et fokus sat fra JavaScript, medmindre tastaturet må åbne uden et direkte tryk. Provideren gør allerede dette. Hvis du selv monterer WebView'et, så tilføj `keyboardDisplayRequiresUserAction={false}`, så et tekstspørgsmål som første spørgsmål på en side får markøren.

:::caution[`survey_completed` lukker ikke længere popuppet (1.5.0)]
Op til 1.4.0 afmonterede rendereren WebView'et, så snart surveyen var gennemført. Det skjulte surveyens egen takkeskærm, som lige var blevet renderet. Fra 1.5.0 rapporterer `survey_completed` kun `COMPLETED`-status, og `onHide` kaldes senere, når brugeren trykker på færdig-knappen, og WebView'et sender `popup_close`.

Hvis din app antog, at `survey_completed` var slutningen på flowet, så flyt den logik til `onHide`. `survey_completed` udsendes stadig præcis én gang pr. gennemført survey, så det er stadig det rigtige sted at registrere færdiggørelsen. Bare ikke for at nedtage UI'et.
:::

:::caution[Sæt `baseUrl` på WebView'et]
Send altid `source={{ html, baseUrl: 'https://sdk.deepdots.com/' }}`. Uden `baseUrl` kører WebView'et på en uigennemsigtig oprindelse, og surveyens interne hentning af `@magicfeedback/native` blokeres i WKWebView (iOS): surveyen vises aldrig. Giv også `WebView`'et en reel størrelse (`style={{ flex: 1 }}`), for afhængigt af dit layout kan det kollapse til nul højde.
:::

### Render surveyen uden SDK'ets kort (`renderChrome`)

Fra **1.4.0**, når du monterer din egen indrammede container (en `Modal`, et bottom sheet eller en skærm med eget kort, baggrund, runde hjørner eller slør), så send `renderChrome: false` i konfigurationen:

```tsx
setupReactNative(
  sdk,
  { key: 'YOUR_APP_KEY', renderChrome: false },
  { /* deps */ },
);
```

Fra **1.3.0** tegner survey-HTML'en sit eget kort og slør (header med lukkeknap, footer med navigationsknapperne, afrundet kort, dæmpet baggrund). Hvis din egen container også er indrammet, stables de to til et **"dobbelt modal"**: et kort inde i et kort. `renderChrome: false` gør WebView-HTML'en gennemsigtig og kant-til-kant, så den fylder din container, mens surveyen forbliver fuldt funktionel (beskedbroen, formularen, knapperne tilbage, start, afslut og send, og lukkeknappen). Du ejer den ydre ramme; SDK'et ejer surveyen.

Flaget påvirker kun React Native (survey-WebView-HTML'en). Det har ingen effekt på web-DOM-popuppet, og det ignoreres af den indbyggede `<DeepdotsProvider>`, hvis `Modal` allerede er gennemsigtigt og fuldskærm (så den indbyggede vej viser ét kort). Brug det på den manuelle vej vist ovenfor.

### Omstyling af selve surveyen

`renderChrome` bestemmer, hvem der tegner rammen. For at omstyle det, der er **inde i** den, som spørgsmålsformuleringer, svarmuligheder, skalaer og SDK'ets egen header, fremdriftslinje og footer, send dit eget stylesheet i [`surveyCss`](/da/popup-web/reference/api/#tilpasset-css). Det indsættes som sidste stylesheet i WebView'et, så det vinder i kaskaden uden at ændre standardværdierne, som alle Deepdots-kunder deler.

Siden angiver også klassenavnene, du kan sigte mod. Fra 1.5.0 eksponerer SDK'et de samme hooks i både web-popuppet og dette WebView, så ét stylesheet dækker begge platforme.

### `setupReactNative(sdk, config, deps)`

| Dep | Type | Standard, når den udelades |
| --- | --- | --- |
| `mmkv` | MMKV-instans | `config.storage`, ellers i hukommelsen |
| `deviceInfo` | `react-native-device-info`-modul | `config.device`, ellers udeladt |
| `appState` | `AppState` | Ingen livscykluskobling |
| `platform` | `'ios'` / `'android'` / `'web'` | `config.platform`, ellers `Platform.OS` |
| `renderer` | `PopupRenderer` | SDK'ets standardrenderer |
| `errorUtils` | `global.ErrorUtils` | `globalThis.ErrorUtils`, hvis den findes |

Alle deps er valgfrie. Lavere niveau-hjælpere eksporteres også, hvis du vil bygge delene selv: `mmkvStorage(mmkv)` (en synkron `KeyValueStorage`-adapter), `collectRnDevice(deviceInfo)` og `buildSurveyHtml(options)`.

## Typiske faldgruber

:::caution
Monter `<DeepdotsProvider>` **én gang**, over din navigator. Montering inde i en skærm afmonterer modalen ved navigation og mister surveys, der er i gang.
:::

:::caution
Importér Provideren fra `@magicfeedback/popup-sdk/react-native`. Det almindelige entry point er browserorienteret: det virker i RN (survey-rendereren indlæses dovent), men du skulle selv koble storage, device info, livscyklus og WebView'et op.
:::

:::caution
Uden `react-native-mmkv` gemmes `user_id` ikke: hver start ser ud som en ny bruger, og cooldowns ("vis ikke igen i N dage") nulstilles med appen.
:::

:::caution
Native iOS/Android-crashes fanges ikke, kun uhåndterede **JS**-fejl via `global.ErrorUtils`. Hvis du bruger Crashlytics eller Sentry, så videresend deres rapporter til `reportError()`.
:::

### Brug din egen tracker til afviste promises (fra 1.27.3)

Hermes accepterer kun én tracker til afviste promises, og en React Native-app kan hverken læse eller pakke den, der er installeret. SDK'et installerer sin egen for at rapportere uhåndterede afviste promises, så en tracker, du installerer direkte på `HermesInternal` (eller som Sentry eller Crashlytics installerer som standard), og SDK'ets erstatter hinanden: kun den sidst installerede modtager afvisningen.

Vil du bruge begge, så registrer din tracker via SDK'et. Det kalder din fra sin egen, før eller efter `init()`:

```ts
import { enablePromiseRejectionTracking } from '@magicfeedback/popup-sdk/react-native';

enablePromiseRejectionTracking({
  allRejections: true,
  onUnhandled: (id, error) => myReporter.captureException(error),
  onHandled: (id) => myReporter.markHandled(id),
});
```

Den returnerer `false`, hvor der intet er at registrere (web, JavaScriptCore). Vil du beholde din egen tracker alene, så sæt `autoTrack: { errors: false }`, og SDK'et installerer ingen.
