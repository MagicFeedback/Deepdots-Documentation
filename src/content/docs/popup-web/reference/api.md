---
title: API
description: Public methods you will use from your application code.
---

These are the public methods of the `DeepdotsPopups` class. They cover everything a host application needs to mount the SDK, react to popups, and fire business events.

## `init(config)`

Initializes the SDK and fetches the popup definitions from Deepdots.

```ts
popups.init({
  key: 'YOUR_APP_KEY',
  userId: 'customer-123', // optional
});
```

| Field    | Required | Description                                              |
| -------- | -------- | -------------------------------------------------------- |
| `key` | yes (or `apiKey`) | Your app key, from the app's settings in Deepdots (**SDK key**). One key for popups, analytics and contacts. Since **1.25.0**. See [Quickstart](/popup-web/getting-started/quickstart/#moving-from-the-old-keys). |
| `apiKey` | no | Old popup key. Still works. If you pass it, it wins over `key` for popups and contacts. |
| `userId` | no       | Identifier sent with every popup event.                  |
| `language` | no     | BCP-47 language tag (e.g. `es-ES`). Drives both the analytics context and popup [language targeting](/popup-web/reference/popup-definition/#fields-that-affect-behavior) (`segments.lang`). Auto-detected from the browser (or `Intl` on React Native) when omitted. See [Analytics → Language detection](/popup-web/guides/analytics/#language-detection). |
| `contactAttributes` | no | Internal user attributes to send to the Contact (requires `userId`). See [`setContactAttributes`](#setcontactattributesattributes). |
| `nodeEnv` | no | `'production'` (default) or `'development'`. Chooses the API host. See [Installation](/popup-web/getting-started/installation/#environments). |
| `trackingEnabled` | no | Analytics on (default) or off. Use `false` until the user gives consent, then call `setTrackingEnabled(true)`. |
| `appVersion` | no | Your app's version, reported in the analytics device context. |
| `analytics` | no | Old analytics keys, `{ publicKey, integration }`. Not needed with `key`. If you pass them, they win over `key` for analytics. Without `key` or `analytics`, analytics stays in dry-run: nothing is sent. See [Analytics](/popup-web/guides/analytics/). |
| `trackLocalhost` | no | Default `false`. On a local dev host (`localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0`, `::1`) analytics stays in dry-run, so local work does not reach your production project. `true` sends from localhost anyway. Popups are not affected. |
| `allowAutomatedBrowsers` | no | Default `false`. See the caution below. Web only. |
| `appearance` | no | `'system'`, `'light'` or `'dark'`. See [Light and dark mode](/popup-web/guides/dark-mode/). |
| `geolocation` | no | Default `true`. `false` stops the country and city lookup. |
| `onFeedbackSession` | no | Called with `{ sessionId, status }` when an analytics session opens or closes. See [Linking your backend to a session](/popup-web/guides/analytics/#linking-your-backend-to-a-session). |
| `autoTrack` | no | What the SDK detects on its own: `{ lifecycle?, screens?, scroll?, clicks?, errors? }`, all on by default. `screens` is React Native; `screens`, `scroll` and `clicks` from NEXT_WEB. A manual `setScreen`, `onScroll` or `triggerClick` turns off that signal for the instance. See [React Native](/popup-web/reference/react-native/#screens-scroll-and-clicks). |
| `screenName` | no | React Native, from NEXT_WEB. `(route) => string \| null`: renames the screens the navigation helper detects (`route` is `{ name, params }`). `null` keeps the route name. Not applied to `setScreen`. |
| `backgroundTask` | no | React Native on iOS. Replaces the built-in background task for analytics requests. Usually not needed. |
| `debug`  | no       | Enables the SDK's debug output. Off by default.           |
| `logger` | no       | Custom destination for that debug output. See [Custom logger](#custom-logger). |
| `renderChrome` | no | **React Native only** (from 1.4.0). Default `true`. Set `false` when you mount your own decorated container so the survey WebView renders without the SDK's own card and backdrop. See [React Native → renderChrome](/popup-web/reference/react-native/#rendering-the-survey-without-the-sdks-card-renderchrome). |
| `showProgressBar` | no | From 1.5.0. Shows a `Question X of Y` label and a progress bar in the popup header. Omit it to respect whatever the platform configured for the survey. See [Progress bar](#progress-bar). |
| `surveyCss` | no | From 1.5.0. Your own CSS, injected as the last stylesheet so it wins the cascade. The way to restyle the question area per integration. See [Custom CSS](#custom-css). |
| `cspNonce` | no | From 1.15.0. The nonce of your page's Content-Security-Policy, for strict CSPs (`style-src 'nonce-…'` without `'unsafe-inline'`). The popup puts it on every `<style>` it injects; without it the survey renders unstyled. Web only. See [Angular → Content Security Policy](/popup-web/reference/angular/#content-security-policy). |

:::caution[Automated browsers get no popups]
From **1.23.1** the SDK makes no API call in a crawler or in a browser driven by automation (`navigator.webdriver`: Playwright, Selenium, Puppeteer). That means no popups, no contact and no analytics, and no error. This stops bots from becoming contacts and using up a popup's daily viewer quota.

Dev and test hosts are not affected: `localhost`, `127.x`, `::1`, `*.localhost`, `*.test`, `*.local`, `*.internal`, `*.example`, `app.deepdots.com` and `app-dev.deepdots.com` keep receiving popups from automated browsers.

On any other host, end-to-end tests that drive a real browser need `allowAutomatedBrowsers: true`, or they get no popups and no error:

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  allowAutomatedBrowsers: true, // only in your own end-to-end test builds
});
```

In-app webviews (Android `; wv`, Capacitor, Electron, Facebook in-app) are not treated as automated browsers.
:::

### Progress bar

The popup header can show how far along the survey is: a `Question 2 of 3` label, the number in bold, the rest muted, above a thin progress bar.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  showProgressBar: true,
});
```

The flag has three states:

| Value | Behavior |
| --- | --- |
| `true` | Always shown. |
| `false` | Never shown. |
| omitted | Follows the `showProgressBar` setting configured for the survey in the platform. |

The bar only appears when there is more than one page, once past the start screen, and before the completion screen. It also honors the survey's own `progressUnit` (`fraction` → `Question 2 of 3`, `percentage` → `66%`), `showProgressUnit`, and `loadingBarColor`.

:::note
Dynamic follow-up questions are not part of the page graph: they advance the bar by half a step but do not change the total. The label rounds down, so a follow-up under question 2 still reads `Question 2` while the bar moves forward.
:::

The label text is localized in the same languages as the popup's other texts. If you need your own wording, turn the unit off with `showProgressUnit` in the platform and render your own header.

The survey's Style in Deepdots also sets what the bar counts, through `progressMode`:

- `current` (default): the bar shows the current question.
- `completed`: the bar starts at 0%, shows `2 of 5 answered` on question 3, does not move while an AI follow-up is open, and shows 100% on the thank-you screen.

This is set in the survey Style, not in `init()`.

### Custom CSS

The question area, wording, options, rating scales, is rendered by the Surveys SDK with a stylesheet shared by every Deepdots customer. `surveyCss` lets you restyle it for your integration alone: the string is injected as the **last** stylesheet in the popup, so it wins the cascade without anyone having to change the shared defaults.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  surveyCss: `
    /* Question wording: smaller and tighter than the default */
    .magicfeedback-label {
      font-size: 15px; font-weight: 600; color: #1a1a1a;
      display: block; margin-bottom: 12px; line-height: 1.4;
    }
    .magicfeedback-sublabel {
      font-size: 13px; font-weight: 400; color: #6b7280;
      display: block; margin-bottom: 12px;
    }
    /* Options as plain rows instead of cards */
    .magicfeedback-radio-container {
      box-shadow: none !important; border: none !important;
      background: transparent !important; border-radius: 0 !important;
      padding: 6px 0 !important; margin: 0 !important;
    }
    .magicfeedback-radio-container label { font-size: 14px; font-weight: 400; color: #1a1a1a; }
  `,
});
```

It applies to both the web DOM popup and the React Native survey WebView.

:::note
The string is injected verbatim, with no sanitizing, it is your own code, like any stylesheet you ship. Do not build it from user input or third-party data.
:::

The class names come from `@magicfeedback/native`, and they are not always the obvious ones. The ones you are most likely to want:

| Element | Selector |
| --- | --- |
| Question wording | `label.magicfeedback-label` |
| Secondary line under the question | `label.magicfeedback-sublabel` |
| Radio / checkbox option row | `.magicfeedback-radio-container`, `.magicfeedback-checkbox-container` |
| Numeric rating scale | `.magicfeedback-rating-number-container`, `.magicfeedback-rating-number-option` |
| Free-text input | `.magicfeedback-input` |

:::caution
The box around an option row is a `box-shadow`, not a `border`. Removing only the border leaves the card visible, reset `box-shadow`, `background`, and `border-radius` together.

```css
.magicfeedback-radio-container {
  box-shadow: none !important;
  background: transparent !important;
  border-radius: 0 !important;
}
```
:::

:::note
Inspect the live DOM before writing rules: open the popup in a browser (or the WebView inspector on React Native) and read the actual class names. Guessing them is the most common reason a rule appears to do nothing.
:::

#### Reaching the popup frame

`surveyCss` is injected last, so it also reaches the SDK's own chrome: header, progress bar, footer, completion screen. From 1.5.0 every hook below exists in **both** the web popup and the React Native survey, so one stylesheet covers both.

| Part | Selector |
| --- | --- |
| Popup container | `#dd-popup` · `.deepdots-popup` |
| Header row | `.deepdots-popup-header` |
| Header title | `#dd-title` · `.deepdots-popup-title` |
| Close icon | `#dd-close` |
| Progress block | `#dd-progress` · `.deepdots-progress` |
| Progress label | `#dd-progress-label` (`#dd-progress-current`, `#dd-progress-total`) |
| Progress bar | `.deepdots-progress-track` · `#dd-progress-bar` |
| Scrollable question area | `#dd-main` · `.deepdots-popup-main` |
| Footer | `#dd-footer` · `.deepdots-popup-footer` |
| All navigation buttons | `.dd-nav-btn` |
| Individual buttons | `#dd-submit` · `#dd-back` · `#dd-start` · `#dd-complete` |
| Completion screen | `.deepdots-success` |
| Validation banner | `#dd-error` · `.deepdots-error-hint` |

:::caution[Values the SDK applies inline need `!important`]
The colors that come from the survey's style, `buttonPrimaryColor`, `buttonSecondaryColor`, `loadingBarColor`, `boxBackgroundColor`, are set as inline styles once the survey loads, and an inline style beats an id selector. To override one of those from `surveyCss`, mark the declaration:

```css
#dd-progress-bar { background: #0b5cd5 !important; }
```

Everything the SDK styles through its own stylesheet (sizes, spacing, radii, typography) needs no `!important`.
:::

For colors, prefer the platform settings over CSS: the popup's `theme`, `position` and `font`, and the survey's own `buttonPrimaryColor`, `buttonSecondaryColor` and `loadingBarColor`. Those apply on both platforms and change without an app release. On React Native you can also hand the whole frame to your app with [`renderChrome: false`](/popup-web/reference/react-native/#rendering-the-survey-without-the-sdks-card-renderchrome).

### Custom logger

By default the SDK writes its debug output to `console`. Pass a `logger` to route it somewhere else, a log file, a remote logging service, your own buffer, which is useful on React Native, where the Metro console is not available in production builds.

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

Only `log` is required, `warn`, `error`, and `info` fall back to `log` when omitted. `console` itself satisfies the shape, so `logger: console` is valid and is the default.

```ts
interface DeepdotsLogger {
  log: (...args: unknown[]) => void;
  warn?: (...args: unknown[]) => void;
  error?: (...args: unknown[]) => void;
  info?: (...args: unknown[]) => void;
}
```

:::note
`logger` only changes **where** the output goes, not how much of it there is: the SDK's debug messages still require `debug: true`. Errors the SDK reports regardless of `debug` (a throwing event listener, a renderer warning) also go through the logger once it is set.
:::

## `autoLaunch()`

Starts the triggers derived from the definitions loaded during `init()`. Call once after `init()`.

```ts
popups.autoLaunch();
```

## `trackNavigation(ref)` / `setScreen(name)` / `onScroll(percentage)` / `triggerClick(id)`

React Native helpers, from **NEXT_WEB**. See [React Native → Screens, scroll and clicks](/popup-web/reference/react-native/#screens-scroll-and-clicks).

- `trackNavigation(ref)`: follows a React Navigation container. Returns a function that stops it. `useDeepdotsNavigation(ref)` in `/react-native` is the hook version.
- `setScreen(name)`: reports the current screen by hand. It feeds `page_view`, path segments and `exit` triggers, and turns off `autoTrack.screens`.
- `onScroll(percentage)`: reports scroll depth (0 to 100) by hand and turns off `autoTrack.scroll`. `DeepdotsScrollView` and `useDeepdotsScroll()` call it for you.
- `triggerClick(id)`: shows the popups whose `click` trigger has that id. It turns off `autoTrack.clicks`; on web that is the DOM click listener.

## `triggerEvent(eventName)`

Fires a custom business event. Any popup in Deepdots configured with an event trigger that matches `eventName` will be shown (subject to cooldowns and targeting).

```ts
popups.triggerEvent('checkout_completed');
```

See [Triggers → event](/popup-web/guides/triggers/#event) for details.

## `triggerSurvey(surveyId, popupId?, options?)`

Opens a survey directly, skipping the trigger evaluation. `options.delaySeconds` waits before showing it. Segments, cooldowns and the one-popup-at-a-time rule still apply.

```ts
popups.triggerSurvey('survey-home-001');
popups.triggerSurvey('survey-home-001', 'popup-42', { delaySeconds: 10 });
```

## `setAppearance(appearance?)` / `getAppearance()`

Changes light or dark mode from your app. It applies to the next popup that opens. See [Light and dark mode](/popup-web/guides/dark-mode/).

```ts
popups.setAppearance('dark');
popups.getAppearance(); // 'dark'
```

## `setUserId(userId?)` and `endSession()`

`setUserId()` reports a login, logout or account switch. It closes the previous user's analytics session and starts a new one. Call it without an argument on logout. `endSession()` closes the current analytics session, for example at the end of a self-contained flow. See [Analytics → Sessions](/popup-web/guides/analytics/#sessions).

```ts
popups.setUserId('customer-123'); // after login
popups.setUserId();               // after logout
popups.endSession();
```

## `getFeedbackSessionId()`

Returns the id that the open analytics session will be stored under on the Deepdots feedback, or `null`. Use `onFeedbackSession` if you need to be told when it changes. See [Linking your backend to a session](/popup-web/guides/analytics/#linking-your-backend-to-a-session).

## `on(event, listener)` / `off(event, listener)`

Subscribe to the SDK events: `popup_shown`, `popup_clicked`, `survey_completed` and `survey_error`.

```ts
const onShown = (event) => analytics.track('popup_shown', event);

popups.on('popup_shown', onShown);
popups.off('popup_shown', onShown);
```

See [Events](/popup-web/guides/events/) for the full payload shape.

## `setUserAttributes(attributes)`

Attaches business-level attributes to the user's **analytics context**: the dimensions you break your reports down by (plan, sector, registration status). They travel in the `metadata` of every analytics batch, next to the events.

```ts
popups.setUserAttributes({
  plan: 'pro',
  registration_status: 'registered',
  sector: 'retail',
});
```

Values must be `string`, `number`, or `boolean`. They are coerced to string on the wire (`34` is sent as `"34"`), and empty keys are ignored.

:::caution[They do not survive a reload]
Attributes are held in memory by the SDK instance. A page reload (or an app restart on React Native) clears them, so set them again after every `init()`. That is the difference with [`setContactAttributes`](#setcontactattributesattributes) below, which persists a diff in storage and writes to the user's Contact.
:::

Other behavior worth knowing:

- **Cumulative**, each call merges with what is already set, and repeating a key overwrites its value.
- **Sent with the next batch**, a flush only leaves when there are pending events, so attributes set without any later activity travel with the first batch that has content.
- **Cleared on a user change**, `setUserId()` discards them along with the metrics, because they belonged to the previous user.
- **Respects the kill-switch**, it is a no-op while tracking is disabled.

For measurable values (cart total, item count) use [`setMetric`](#setmetrickey-value) instead, which fills the dedicated `metrics` field. See [Analytics → User attributes](/popup-web/guides/analytics/#user-attributes).

## `setMetric(key, value)`

Records a **measurable value** to report alongside the user's analytics context: cart total, number of items, a score. Metrics fill a dedicated `metrics` field of the analytics payload, kept apart from the `metadata` where events and [user attributes](#setuserattributesattributes) travel.

```ts
popups.setMetric('cart_value', 49.99);
popups.setMetric('items_in_cart', 3);
```

Signature: `setMetric(key: string, value: string | number | boolean): void`.

- **Re-sent on every flush**, once set, the value rides along in every batch until it changes.
- **Overwrites by key**, calling it again with the same key replaces the previous value.
- **Coerced to string**, `49.99` is sent as `"49.99"`, and empty keys are ignored.
- **In memory only**, like user attributes, a page reload clears them, and `setUserId()` discards them along with the previous user's data.
- **Respects the kill-switch**, it is a no-op while tracking is disabled.

Use [`setUserAttributes`](#setuserattributesattributes) for the dimensions you group by and `setMetric` for the quantities you measure. See [Analytics → Metrics](/popup-web/guides/analytics/#metrics).

## `setContactAttributes(attributes)`

Sends internal user attributes that only your application knows, language, age, plan, segment, etc., to the user's **Contact** in Deepdots, so they can be used for popup targeting and segmentation.

Requires a `userId` in `init()`: the attributes are tied to that identity (the same id from your own system). Attribute values must be `string`, `number`, or `boolean`.

```ts
const sent = await popups.setContactAttributes({
  language: 'es',
  age: 34,
  plan: 'premium',
});
```

The SDK only sends when the attributes **changed** since the last send, it keeps a diff in persistent storage, so you can call this on every user identification without generating extra requests. The returned promise resolves to:

- `true`, the attributes were sent to the backend.
- `false`, nothing changed since the last send (or tracking is disabled, or there is no `userId`).

Under the hood it performs `POST /sdk/popups/contact` with the body `{ publicKey, userId, userAttributes }`. The Contact is created automatically on the first popup fetch, so no ordering is required.

You can also provide the initial attributes directly in `init()` via `contactAttributes` (equivalent to calling `setContactAttributes` right after init):

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'customer-123',
  contactAttributes: { language: 'es', plan: 'premium' },
});
```

### Contact fields and custom fields

Most keys are stored as **custom fields** on the contact. A few reserved keys fill the contact's own fields instead (keys are case-sensitive):

| Key | Contact field |
| --- | --- |
| `name` | Name |
| `lastname` | Last name |
| `email` | Email |
| `phone` | Phone |
| `address`, `city`, `state`, `postalCode` | Address |

- The contact is always matched by `userId`. The email never links the user to another contact, so use the id of the logged-in **user**, not a customer or account number shared by several users.
- A contact created before you send a name or email shows `Contact <userId>` and `contact_<userId>@example.com`. They are replaced as soon as real values arrive, and a real value is never replaced by those placeholders.
- An invalid email does not fail the call: it is kept as the custom field `email`, and the contact's email stays as it was.
- `null` removes a custom field, or clears `lastname`, `phone` and the address fields. `name` and `email` can't be cleared.
- Other values are stored as sent (`string`, `number` or `boolean`).

Example: B2B customer data sent when the user logs in.

```ts
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  userId: 'user-8841',                   // the logged-in user's id in your system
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

`name` and `email` go to the contact's fields; `kundenavn`, `kundenummer`, the segments and `brugerprofil` become custom fields you can segment popups on.

