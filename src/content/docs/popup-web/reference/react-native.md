---
title: React Native
description: How to integrate the Deepdots Popup SDK in a React Native application using the dedicated /react-native entry point.
---

The SDK ships a **dedicated React Native entry point**, `@magicfeedback/popup-sdk/react-native`, that does the whole integration for you: persistent storage, device info, platform, app lifecycle, crash capture, and rendering surveys in a `Modal` + `WebView`.

For most apps the integration is one component: wrap your app in `<DeepdotsProvider>`. From **1.27.0**, add one line to follow your React Navigation screens, and the SDK detects screens, path segments and `exit` triggers by itself. See [Screens, scroll and clicks](#screens-scroll-and-clicks).

## Installation

```bash
npm install @magicfeedback/popup-sdk react-native-webview
```

:::caution[Use 1.21.1 or later]
Version 1.20.0 crashes the app at import on recent Hermes (Expo SDK 58, React Native 0.88). Use **1.21.1** or later, and install the current release with `npm install @magicfeedback/popup-sdk@^1.26.1`.
:::

Supported versions: React Native 0.70 and later, `react-native-webview` 11 and later, `react-native-mmkv` 2 and later, and `react-native-device-info` 10 and later.

Two optional packages unlock the rest of the feature set. Install both unless you have a reason not to:

```bash
npm install react-native-mmkv react-native-device-info
```

```bash
cd ios && pod install
```

The package also ships a small iOS module that asks iOS for background time while analytics requests are in flight, so the request that closes a session is not lost when the app goes to the background. It is linked by autolinking on `pod install`, so run it after every update. Expo Go does not include it: there the closing batch is stored and sent on the next launch.

| Package | Required | What it gives you |
| --- | --- | --- |
| `react-native-webview` | ✅ | Renders the survey UI |
| `react-native-mmkv` | Recommended | Persists the `user_id` across app restarts (returning users) |
| `react-native-device-info` | Recommended | Device type, OS version, model, app version (Technology metrics) |

All of them are declared as **optional peer dependencies**. Pass MMKV and device info to the Provider as props (see the quick start below). Without MMKV the `user_id` lives in memory only and a fresh one is generated on every launch; without `react-native-device-info` the device context is omitted.

:::tip
On recent React Native versions (React 19) `npm install` may report peer conflicts for the optional packages. Install them with `--legacy-peer-deps`.
:::

## Quick start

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

`key` is your app key: in Deepdots, open **Integrations**, open your app, open its settings and copy the **SDK key**. It sends analytics, loads the app's popups and links signed-in users as contacts. It needs **1.25.0** or later. Older versions take `apiKey` plus `analytics: { publicKey, integration }`. Those still work, and if you pass them they win over `key`, so remove them when you switch.

For the user id, contact fields and analytics attributes, see [Quickstart → Tell Deepdots who the user is](/popup-web/getting-started/quickstart/#4-optional-tell-deepdots-who-the-user-is). They work the same in React Native.

:::caution[Pass `mmkv` and `deviceInfo` (1.25.0)]
Since 1.25.0 the Provider no longer loads `react-native-mmkv` and `react-native-device-info` by itself: Metro cannot resolve a module by name at runtime, and that crashed Release builds at startup. Pass them as props. `mmkv` takes the module (the SDK creates its own `deepdots-sdk` instance) or an instance you created. Without `mmkv` the SDK keeps its state in memory: the user id, pending analytics and fatal crashes are lost when the app closes. Without `deviceInfo` analytics carry no device data.
:::

`config` accepts the same object as [`init(config)`](/popup-web/reference/api/#initconfig), the Provider fills in the React Native specific fields (`storage`, `device`, `platform`) for you.

### What the Provider wires automatically

| Concern | How |
| --- | --- |
| Persistent identity | MMKV from the `mmkv` prop (its own `deepdots-sdk` instance when you pass the module) |
| Device info | `react-native-device-info` from the `deviceInfo` prop |
| Platform | `Platform.OS` → `'ios'` / `'android'` in the analytics context |
| Session and engagement | `AppState`: `active` opens a session, `inactive` sends what is pending, `background` closes it. A return within 5 minutes continues the same session. Set `autoTrack: { lifecycle: false }` to turn this off |
| Crash capture | `global.ErrorUtils` and promise rejections without `catch` (under Hermes) → unhandled JS errors as `deepdots_app_crash`. Set `autoTrack: { errors: false }` to turn this off |
| Screens (from 1.27.0) | `useDeepdotsNavigation(ref)` follows your React Navigation container: `page_view`, path segments and `exit` triggers. Set `autoTrack: { screens: false }` to turn this off |
| Scroll (from 1.27.0) | `DeepdotsScrollView` or `useDeepdotsScroll()` feed `scroll` triggers. Set `autoTrack: { scroll: false }` to turn this off |
| Appearance | `appearance: 'system' \| 'light' \| 'dark'` is passed to the survey WebView (see [Light and dark mode](/popup-web/guides/dark-mode/)) |
| Survey rendering | `ReactNativePopupRenderer` + a `Modal` with a `WebView`, mounted on demand |

Two things need a line from you: [pass your navigation ref](#screens-scroll-and-clicks) (from 1.27.0, before that you report each screen yourself) and [start the time and event triggers](#showing-popups) with `autoLaunch()`.

## Accessing the SDK

`useDeepdots()` returns the shared `DeepdotsPopups` instance from anywhere under the Provider. The full analytics API is available, see the [Analytics guide](/popup-web/guides/analytics/).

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

## Showing popups

The Provider initializes the SDK and fetches the popup definitions, but it does **not** start the `time_on_page` and `event` triggers. Call `autoLaunch()` once from a component inside the Provider. From 1.27.0, `exit`, `scroll` and `click` triggers work without it:

```tsx
function DeepdotsBootstrap() {
  const dd = useDeepdots();

  useEffect(() => {
    dd.autoLaunch();
  }, [dd]);

  return null;
}
```

Alternatively, skip `autoLaunch()` and show popups imperatively with `dd.triggerEvent('some_event')`, matching `event` triggers fire immediately.

:::note[Which triggers work in React Native]
`time_on_page` and `event` work as documented, including the Delay set in Deepdots. `lang` segments work too, see below.

From **1.27.0**, `exit`, `scroll` and `click` triggers and `path` segments work as well. They use the current screen, `DeepdotsScrollView` and `triggerClick(id)`. See [Screens, scroll and clicks](#screens-scroll-and-clicks). Before 1.27.0 they never fire in React Native, and a path-scoped popup matches everywhere.
:::

### Language segments

A popup restricted to certain languages (`segments.lang`) is evaluated against the language the SDK resolved at `init()`: your explicit `language`, else `navigator.language`, else the `Intl` locale. That last fallback is what makes it work under Hermes, where `navigator.language` does not exist. Matching is by prefix, so a segment of `en` matches `en-US`.

If you want to control targeting explicitly instead of relying on detection, recommended when your app has its own i18n, pass the language in the config:

```tsx
<DeepdotsProvider config={{ key: 'YOUR_APP_KEY', language: 'es-ES' }}>
```

:::caution
On **1.1.7 and earlier** this path read `navigator.language` directly. In React Native `navigator` exists but has no `language`, so any popup with a language segment threw while the trigger was being evaluated, which aborted the evaluation of **every** popup for that event, not just that one. Fixed in 1.1.8; if you see triggers silently doing nothing in RN, check your installed version first.
:::

When a popup is shown, the Provider mounts a full-screen `Modal` containing a `WebView` with the survey. The survey HTML is self-contained but loads `@magicfeedback/native` from a CDN, so **rendering a survey requires network access**. Popup status (`SHOWED` / `PARTIAL` / `COMPLETED`) is reported to `POST /sdk/popups` automatically, and the persistent `user_id`, `session_id`, and active `mini_service` are injected into the survey's identity metadata.

## Screens, scroll and clicks

React Native has no `window.location`, no History API and no DOM. From **1.27.0** the SDK takes the current screen, the scroll depth and the clicks from your app:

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

- **Screens.** `useDeepdotsNavigation(ref)` follows every route change of the `NavigationContainer`. Use it in a component under the Provider. The current screen sends `page_view`, and the SDK uses it for `segments.path`, `segments.excludedPaths` and the `exit` trigger. Leaving a screen queues its exit popups for the next one. With the main entry, `dd.trackNavigation(ref)` does the same and returns a function that stops it.
- **Screen paths.** The path is the route name with a leading `/` (`Cart` → `/Cart`). Configure the popup with that path, or map routes with `screenName` in the config: `screenName: (route) => route.name === 'Cart' ? '/cart' : null`. `null` keeps the route name. Before any screen is known, path segments do not block a popup.
- **Scroll.** `DeepdotsScrollView` is a `ScrollView` that reports how far the content was scrolled. For a `FlatList` or `SectionList`, pass `onScroll={useDeepdotsScroll()}`. Each `scroll` popup fires at most once per screen.
- **Clicks.** Call `dd.triggerClick(id)` in the `onPress` of the element. It shows the popups whose `click` trigger has that id.
- **Delay.** Scroll, click and `exit` triggers wait for the Delay set in Deepdots. A screen change cancels a popup that is still waiting.

With the main entry (`import { DeepdotsPopups } from '@magicfeedback/popup-sdk'`) the components and hooks take the SDK instance as a prop or argument: `<DeepdotsScrollView sdk={dd}>`, `useDeepdotsNavigation(ref, dd)`.

### Turn a signal off, or report it yourself

Each signal can be turned off in the config: `autoTrack: { screens: false, scroll: false, clicks: false }`. All are on by default.

You can also keep reporting them yourself. The first manual call turns off that signal's detection for the instance, so nothing is counted twice:

| Manual call | Turns off |
| --- | --- |
| `setScreen(name)` | `autoTrack.screens` |
| `onScroll(percentage)` | `autoTrack.scroll` |
| `triggerClick(id)` | `autoTrack.clicks` (on web, the DOM click listener) |

### Report screens manually

Before 1.27.0, and for navigators other than React Navigation, report screens with `setScreen(name)`. The SDK emits a `deepdots_page_view` event with the duration of the **previous** screen when you report the next one. From 1.27.0, `setScreen` also feeds path segments and `exit` triggers.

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

Screen names are normalized the same way as web paths: query strings are dropped and numeric/UUID segments collapse to `:id`, so `/product/123` and `/product/456` both report as `/product/:id`.

## Advanced: manual setup without the Provider

If you need your own surface (a bottom sheet, a dedicated screen) or your own React tree, use `setupReactNative()` and the `ReactNativePopupRenderer` directly. Both come from the **main** entry point.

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

    // Sets the renderer, injects storage/device/platform, calls init()
    // and wires AppState → onForeground/onBackground. Returns a cleanup fn.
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

The renderer is a **bridge**, not a stub: `onShow` hands you `{ surveyId, productId, html }` ready for `<WebView source={{ html }}>`, and `handleMessage` translates the WebView messages into SDK events, first interaction → `popup_clicked` (`PARTIAL`), completion → `survey_completed` (`COMPLETED`), a page that could not be sent → `survey_error`.

If the survey cannot be loaded, the WebView shows a short notice with a Cancel button and sends an `error:*` message. Treat any `error:*` message as "ready", so the container still opens. The failed load is not reported as a click.

On iOS the WebView ignores focus set from JavaScript unless the keyboard may open without a direct tap. The Provider already sets this. If you mount the WebView yourself, add `keyboardDisplayRequiresUserAction={false}`, so a text question at the start of a page gets the cursor.

:::caution[`survey_completed` no longer closes the popup (1.5.0)]
Up to 1.4.0 the renderer unmounted the WebView as soon as the survey was completed. That hid the survey's own thank-you screen, which had just been rendered. From 1.5.0 `survey_completed` only reports the `COMPLETED` status; `onHide` fires later, when the user taps the completion button and the WebView sends `popup_close`.

If your app assumed that `survey_completed` was the end of the flow, move that logic to `onHide`. `survey_completed` still fires exactly once per completed survey, so it remains the right place to report the completion, just not to tear down the UI.
:::

:::caution[Set `baseUrl` on the WebView]
Always pass `source={{ html, baseUrl: 'https://sdk.deepdots.com/' }}`. Without a `baseUrl` the WebView runs on an opaque origin, and the survey's internal fetch to load `@magicfeedback/native` is blocked in WKWebView (iOS), the survey never appears. Also give the `WebView` a real size (`style={{ flex: 1 }}`); depending on your layout it can otherwise collapse to zero height.
:::

### Rendering the survey without the SDK's card (`renderChrome`)

From **1.4.0**, when you mount your own decorated container (a `Modal`, bottom sheet, or screen with its own card, background, rounded corners, or backdrop), pass `renderChrome: false` in the config:

```tsx
setupReactNative(
  sdk,
  { key: 'YOUR_APP_KEY', renderChrome: false },
  { /* deps */ },
);
```

Since **1.3.0** the survey HTML draws its own card and backdrop (header with a close button, footer with the navigation buttons, rounded card, dimmed background). If your own container is also decorated, the two stack into a **"double modal"**, a card inside a card. `renderChrome: false` makes the WebView HTML transparent and edge-to-edge so it fills your container, while keeping the survey fully functional (message bridge, form, back/start/complete/send buttons, and the close button). You own the outer frame; the SDK owns the survey.

The flag only affects React Native (the survey WebView HTML). It has no effect on the web DOM popup, and it is ignored by the default `<DeepdotsProvider>`, whose `Modal` is already transparent and full-screen (so the built-in path shows a single card). Use it on the manual path shown above.

### Restyling the survey itself

`renderChrome` decides who draws the frame. To restyle what is **inside** it, question wording, options, rating scales, and the SDK's own header, progress bar and footer, pass your own stylesheet in [`surveyCss`](/popup-web/reference/api/#custom-css). It is injected as the last stylesheet in the WebView, so it wins the cascade without touching the defaults shared by every Deepdots customer.

That page also lists the class names to target. From 1.5.0 the SDK exposes the same hooks in both the web popup and this WebView, so one stylesheet covers both platforms.

### `setupReactNative(sdk, config, deps)`

| Dep | Type | Default when omitted |
| --- | --- | --- |
| `mmkv` | MMKV instance | `config.storage`, else in-memory |
| `deviceInfo` | `react-native-device-info` module | `config.device`, else omitted |
| `appState` | `AppState` | No lifecycle wiring |
| `platform` | `'ios'` / `'android'` / `'web'` | `config.platform`, else `Platform.OS` |
| `renderer` | `PopupRenderer` | The SDK's default renderer |
| `errorUtils` | `global.ErrorUtils` | `globalThis.ErrorUtils` if present |

Every dep is optional. Lower-level helpers are exported too if you want to build the pieces yourself: `mmkvStorage(mmkv)` (a synchronous `KeyValueStorage` adapter), `collectRnDevice(deviceInfo)`, and `buildSurveyHtml(options)`.

## Common pitfalls

:::caution
Mount `<DeepdotsProvider>` **once**, above your navigator. Mounting it inside a screen unmounts the modal on navigation and loses in-flight surveys.
:::

:::caution
Import the Provider from `@magicfeedback/popup-sdk/react-native`. The default entry point is browser-oriented, it works in RN (the survey renderer is loaded lazily), but you would have to wire storage, device info, lifecycle, and the WebView yourself.
:::

:::caution
Without `react-native-mmkv` the `user_id` is not persisted: every launch looks like a new user, and cooldowns ("do not show again for N days") reset with the app.
:::

:::caution
Native iOS/Android crashes are not captured, only unhandled **JS** errors via `global.ErrorUtils`. If you run Crashlytics or Sentry, forward their reports to `reportError()`.
:::

### Using your own promise rejection tracker (from 1.27.3)

Hermes accepts only one promise rejection tracker, and a React Native app cannot read or wrap the one that is installed. The SDK installs its own to report unhandled promise rejections, so a tracker you install directly on `HermesInternal` (or that Sentry or Crashlytics installs by default) and the SDK's replace each other: only the last one installed receives the rejection.

To use both, register your tracker through the SDK. It calls yours from its own, before or after `init()`:

```ts
import { enablePromiseRejectionTracking } from '@magicfeedback/popup-sdk/react-native';

enablePromiseRejectionTracking({
  allRejections: true,
  onUnhandled: (id, error) => myReporter.captureException(error),
  onHandled: (id) => myReporter.markHandled(id),
});
```

It returns `false` where there is nothing to register (web, JavaScriptCore). If you prefer to keep your own tracker alone, set `autoTrack: { errors: false }` and the SDK does not install one.
