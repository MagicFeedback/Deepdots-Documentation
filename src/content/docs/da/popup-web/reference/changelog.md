---
title: Changelog
description: Hvad der er ændret for integratorer i hver udgivelse af Popup Web SDK'et, nyeste først, fra 1.8.2.
---

De ændringer, der påvirker, hvordan du integrerer SDK'et, eller hvad dit team ser. Aktuel version: **1.27.3**. Udgivelser før 1.8.2 er ikke angivet her.

Hver post angiver den indstilling eller adfærd, du skal kontrollere. Poster, der ikke kræver handling, er stadig med, så du ved, at adfærden findes.

## 1.27.3

- **React Native: brug din egen tracker til afviste promises ved siden af SDK'ets.** Hermes accepterer kun én tracker, så en, du selv installerer (for eksempel Sentrys), og SDK'ets erstattede hinanden. Registrer din med `enablePromiseRejectionTracking({ onUnhandled, onHandled, allRejections })`, og SDK'et kalder den fra sin egen. Se [React Native → Brug din egen tracker til afviste promises](/da/popup-web/reference/react-native/#brug-din-egen-tracker-til-afviste-promises-fra-1273). Gør du ingenting, fanger SDK'et afvisninger som før.

## 1.27.2

- **React Native: uhåndterede afviste promises fanges igen på nyere Hermes.** På React Native 0.89 kunne SDK'et ikke koble sig på trackeren, så afvisninger uden `catch` aldrig blev rapporteret som `deepdots_app_crash`. **Handling:** opgrader til 1.27.2 eller nyere, hvis du bruger det; en afvisning med `catch` rapporteres stadig ikke.

## 1.27.0

- **React Native: skærme, path-segmenter, scroll- og klik-triggers uden værtskode.** `useDeepdotsNavigation(ref)` (eller `trackNavigation(ref)`) følger en React Navigation-container, så du ikke længere kalder `setScreen`. `init({ screenName })` omdøber registrerede ruter. Se [React Native → Skærme, scroll og klik](/da/popup-web/reference/react-native/#skærme-scroll-og-klik).
- **React Native: `segments.path`, `segments.excludedPaths` og `exit`-triggers virker nu.** De bruger den aktuelle skærm (`Cart` → `/Cart`), fra navigationshjælperen eller `setScreen`. **Tjek dine popups:** et sti-begrænset popup matchede tidligere alle skærme i React Native, og nu matcher det kun sine stier.
- **React Native: `scroll`- og `click`-triggers.** Brug `DeepdotsScrollView`, `useDeepdotsScroll()` eller `onScroll(percentage)` til scroll, og `triggerClick(id)` til klik. Scroll-, klik- og `exit`-triggers venter på Delay sat i Deepdots; et skærmskift annullerer et popup, der stadig venter.
- **`autoTrack` får `screens`, `scroll` og `clicks`**, alle slået til. Kald af `setScreen`, `onScroll` eller `triggerClick` slår den tilsvarende registrering fra for instansen, så intet tælles to gange.
- React Native: `autoLaunch()` kaster ikke længere en fejl ved `exit`- og `scroll`-triggers.

## 1.26.1 (10. december 2026)

- **En chatwidget dækker ikke længere lukkeknappen.** Chatwidgets som Intercom eller Zendesk kan ligge over en popup nederst til højre, så X'et kunne være skjult under boblen. Popuppen bruger nu den højeste `z-index` og flyttes til slutningen af `<body>`, hver gang den åbnes, så den også vinder over en widget på samme niveau. Intet ændrer sig for dem, der integrerer.
- **Det anonyme id opretter ikke længere en kontakt.** Når værten ikke sender `userId` (i `init()` eller `setUserId()`), har popup-forespørgslen `anonymous=true`. API'et sender så popups uden at oprette en kontakt for den besøgende; kontakten oprettes ved den første popup-hændelse. Før blev hver besøgende, der indlæste siden, til en kontakt, selv når ingen popup blev vist. Et ældre API ignorerer parameteren.

## 1.26.0 (9. december 2026)

- **`stopTriggers()` fjerner de automatiske triggers.** Den fortryder det, `autoLaunch()` satte op: lyttere for scroll, klik og navigation, ventende tidstriggers og history-hooks for exit-triggers. Kald den, før du kasserer en instans, fx når en SPA afmonteres. Et nyt `autoLaunch()` på samme instans sætter stadig intet op to gange.
- **Til/fra-knap "Collect analytics" pr. app.** API'et fortæller SDK'et, om appen indsamler analytics. Når den er slået fra, sender SDK'et intet til analytics (sessioner, skærme og sider, hændelser, målinger, crashes) og springer IP-geolokaliseringen over. Popups, deres svar og kontakter virker fortsat. Værdien huskes, så næste start sender intet, før API'et bekræfter den; når knappen slås til igen, sendes det, der blev holdt tilbage. Ældre API'er, der ikke sender knappen, lader analytics være slået til.

## 1.25.0 (3. december 2026)

- **Én app-nøgle: `init({ key })`.** **SDK key** fra appens indstillinger i Deepdots erstatter `apiKey` og `analytics: { publicKey, integration }`: én nøgle til popups, analytics og kontakter. De gamle nøgler virker stadig og vinder, når de sendes, så fjern dem, når du skifter. Se [Quickstart](/da/popup-web/getting-started/quickstart/#flyt-fra-de-gamle-nøgler).
- **React Native: send `mmkv` og `deviceInfo` til `DeepdotsProvider`.** Provideren henter ikke længere disse moduler selv, hvilket fik Release-builds til at gå ned ved opstart på Expo 58 / React Native 0.88. **Tjek din Provider:** uden `mmkv`-proppen holdes tilstanden kun i hukommelsen. Se [React Native](/da/popup-web/reference/react-native/#kom-hurtigt-i-gang).
- En popup, der besvares efter `setUserId()` (login efter `init()`), tæller nu sit visningsindtryk og starter cooldown. `setUserId()` henter popups igen for den nye bruger.

## 1.24.1 (1. december 2026)

- React Native: en skærms `page_view` bærer den mini-service, der var aktiv, da skærmen blev åbnet.

## 1.24.0 (30. november 2026)

- **Survey vist og gennemført i analytics.** Med analytics slået til sender en vist popup `deepdots_survey_shown`, og en færdig survey sender `deepdots_survey_completed`, begge med `survey_id` og `popup_id`.
- React Native med `react-native-mmkv` v4: crash-køen og ventende analytics ryddes, når de er sendt.
- Den `storage`, du sender, skal være synkron og skrive til disk med det samme (MMKV). En AsyncStorage-adapter taber fatale crashes.

## 1.23.1 (30. november 2026)

- **Ingen API-kald fra crawlere og automatiserede browsere.** I bots (Googlebot, Bingbot og andre) og i browsere styret af automatisering (`navigator.webdriver`) laver `init()` ingen API-kald på andre værter end dev- og testværter. **Tjek dine end-to-end-tests:** send `allowAutomatedBrowsers: true` i testbuilds. Se [API](/da/popup-web/reference/api/#initconfig).

## 1.23.0 (26. november 2026)

- **Ingen analytics fra localhost som standard.** På `localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0` og `::1` forbliver analytics i dry-run, medmindre du sender `trackLocalhost: true`. Popups påvirkes ikke.
- **Popupstørrelse og sideblokering.** `style.size` (`small` eller `regular`) og `style.blockPage` (standard `false`). Se [Popup-definition](/da/popup-web/reference/popup-definition/).
- **Fremdriftsbjælken kan tælle besvarede spørgsmål.** Sæt `progressMode: 'completed'` i surveyens Style. Se [API](/da/popup-web/reference/api/#fremdriftslinje).
- **Survey-SDK 2.2.47.** En sides hoppregler tjekkes i den rækkefølge, der er sat i Admin, med "Otherwise" sidst.
- Fejlrapporter springer kendt browserstøj over (meddelelser om `ResizeObserver loop`). Netværks- og lagerfejl rapporteres som ikke-fatale advarsler.
- Rettet: popup-udelukkelser på e-mail, domæne eller attribut på en brugers første side. Når kontaktattributter er nye eller ændrede, venter popup-anmodningen op til 1,5 sekunder på, at kontakten gemmes.

## 1.22.1 (19. november 2026)

- Standardteksten "Thank you" er læselig på et mørkt surveykort.

## 1.22.0 (18. november 2026)

- **Lys og mørk tilstand fra din app.** `init({ appearance: 'system' | 'light' | 'dark' })`, `setAppearance()` og `getAppearance()`. Uden det ændres intet. Se [Lys og mørk tilstand](/da/popup-web/guides/dark-mode/).
- En mørk survey-Style gør popup-teksten lys, uden kodeændring.
- Survey-SDK 2.2.44, med surveyens mørke palet.

## 1.21.1 (18. november 2026)

- **React Native:** import af SDK'et går ikke længere ned i appen på nyere Hermes (Expo SDK 58, React Native 0.88).

## 1.21.0 (13. november 2026)

- **React Native:** hvis appen åbnes igen inden for 5 minutter, fortsætter samme session. At forlade appen for at logge ind et andet sted tæller derfor ikke som to sessioner. Forvent færre og længere sessioner efter opgraderingen.
- **Web:** at lukke en fane, der har været skjult længe, genåbner ikke længere en session, som backenden allerede har lukket.

## 1.20.0 (11. november 2026)

- **React Native:** promise-afvisninger uden `catch` indsamles under Hermes. Slå automatisk fejlindsamling fra med `autoTrack: { errors: false }`.
- **Login kobler den anonyme besøgende til brugeren.** Et login efter en anonym start tæller som én person, ikke to, og popup-historikken bevares.
- Katalanske popup-tekster.

## 1.19.0 (6. november 2026)

- **Popups følger surveyversionen, der er tildelt i Admin**, med det tilhørende survey-SDK, når dette popup-SDK understøtter det. Se [Survey version compatibility](/da/popup-web/reference/survey-compatibility/).
- Popuppens egne tekster er oversat til de 24 officielle EU-sprog, ud over de tidligere.
- Hvert popup-svar og hvert analytics-batch identificerer SDK'et og dets version.
- En survey med en skrivefejl i e-mailen viser en besked om ugyldig e-mailadresse.
- **Forsinkelsen respekteres for alle triggers.** Delay, der er sat i Deepdots, gælder for `event`, `click`, `scroll`, `time_on_page` og `exit`. Før blev den ignoreret for de fleste.
- **React Native:** livscyklussen er automatisk (`autoTrack.lifecycle`, slået til som standard). På iOS holder et lille native modul det afsluttende analytics-kald i live, når appen går til baggrunden. Kør `pod install` efter opdatering.
- Indstillingen `backgroundTask` erstatter dette modul.

## 1.18.0 (30. oktober 2026)

- **Ny hændelse `survey_error`**, der udsendes, når en side i surveyen ikke kan sendes. Den sendes også til analytics som `deepdots_survey_error`. Se [Events](/da/popup-web/guides/events/#survey_error).
- En side, som API'et ikke gemte, viser fejlteksten for gemning i stedet for teksten for et påkrævet spørgsmål.

## 1.17.2 (29. oktober 2026)

- Et popup, der ikke tegnes, tælles ikke længere som vist, og dets cooldown starter ikke.
- Et popup i et hjørne blokerer ikke længere siden under det.
- SDK'et kommer sig, hvis popup-rendereren ikke kan hentes, og prøver igen ved næste trigger.

## 1.17.0 (26. oktober 2026)

- Analytics-session-id'et oprettes af SDK'et, når sessionen åbnes, så et tabt svar ikke længere deler et besøg i to.
- Et batch, der fejler, forsøges igen i sin egen session.
- **React Native:** et afsluttende batch, der ikke kunne sendes, gendannes ved næste start.
- Fangst af fejl starter, når samtykke gives efter `init()`, og i apps, der kalder `init()` direkte.

## 1.16.1 og 1.16.0 (23. oktober 2026)

- `setContactAttributes()` forsøger igen efter et mislykket kald og giver `false`, når afsendelsen fejler.
- Kontaktattributter sendes for hver bruger på en delt enhed.
- En survey, der ikke kan indlæses, viser beskeden om, at surveyen ikke kunne indlæses, med en knap til at annullere, i stedet for en tom formular med en send-knap.

## 1.15.0 (21. oktober 2026)

- **Indstillingen `cspNonce`** til sider med en streng Content-Security-Policy. Se [Angular](/da/popup-web/reference/angular/#content-security-policy).
- Der oprettes kun én popup-container på siden.

## 1.14.0 (20. oktober 2026)

- Survey-SDK 2.2.33: opfølgningsspørgsmål bruger surveyens tidligere svar. Din integration ændres ikke.

## 1.13.0 (16. oktober 2026)

- Heartbeat-hændelser bærer den skærm, brugeren er på, så den sidste skærm i et besøg ikke går tabt.

## 1.12.0 (15. oktober 2026)

- `deepdots_session_start` har en parameter `reason`. Se [Analytics → Sessioner](/da/popup-web/guides/analytics/#sessioner).

## 1.11.0 (13. oktober 2026)

- **`popup_clicked` registrerer kun brugerinteraktion.** SDK'et udsender det ikke længere ved indlæsning af surveyen, ved start af afsendelse, ved valideringsfejl eller ved afsendelsesfejl. Ét tryk på Back udsender ét `back`. Opdater lyttere, der afhang af de gamle `loaded`- eller fejlhandlinger.
- **Genindlæsning afbryder ikke analytics-sessionen.** Ved genindlæsning eller fuld sidenavigation suspenderes sessionen, og samme besøg fortsætter, hvis du er tilbage inden for ét minut.
- Hændelser, der udløses før popups er indlæst, gemmes og evalueres, når de er kommet.
- Fokus flyttes til et tekstfelt, når det er det første spørgsmål på en side.
- **React Native:** indlæsning af en survey tæller ikke længere som interaktion.

## 1.10.0 (8. oktober 2026)

- **Surveys på flere sprog.** Sproget, der er resolved i `init()`, sendes til surveyen, og popuppens tekster følger det sprog, surveyen melder tilbage.

## 1.9.0 (6. oktober 2026)

- `getFeedbackSessionId()` og `init({ onFeedbackSession })` kobler din backend til det feedback, en session bliver til. Se [Analytics](/da/popup-web/guides/analytics/#forbind-din-backend-til-en-session).
- Svar, der kommer efter at en session er lukket, genåbner den ikke længere.
- Surveyens valgmuligheder virker ikke længere valgt på touchskærme, før brugeren har trykket på dem.

## 1.8.5 (30. september 2026)

- `deepdots_page_view` bærer den rigtige `path` ved siden af den normaliserede `screen`.
- At gå fra ét element til et andet på samme skærm tæller som en ny sidevisning.

## 1.8.4 (30. september 2026)

- Analytics-logningen i dry-run vises kun med `debug: true`.

## 1.8.3 (29. september 2026)

- En synlig fane sender sin aktivitet mindst hvert 5. minut, så sessioner ikke lukkes som opgivet, mens brugeren læser.
- En fane, der har været skjult i 30 minutter eller mere, starter en ny session, når den kommer tilbage.
- Ny indstilling `geolocation`. Opslag af land og by kører kun, når resultatet sendes, og højst én gang pr. SDK-instans.

## 1.8.2 (25. september 2026)

- **Analytics-sessioner lukkes pålideligt.** Batches sendes med `fetch`, og det afsluttende batch også med `keepalive`. Før kunne sessioner, der sluttede ved lukning af fanen, gå tabt.
- At vende tilbage til en side fra browserens tilbage/frem-cache genoptager sporingen.
- Flere faner overskriver ikke længere hinandens popup-historik.
- `FeedbackSinkOptions.sendBeaconImpl` ignoreres og beholdes kun for typekompatibilitet.
