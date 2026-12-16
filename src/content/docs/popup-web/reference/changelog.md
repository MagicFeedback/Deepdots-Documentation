---
title: Changelog
description: What changed for integrators in each release of the Popup Web SDK, newest first, from 1.8.2.
---

The changes that affect how you integrate or what your team sees. Current release: **1.27.3**. Releases before 1.8.2 are not listed here.

Each entry names the setting or behavior to check. Entries that need no action are still listed, so you know the behavior is there.

## 1.27.3

- **React Native: use your own promise rejection tracker next to the SDK's.** Hermes accepts one tracker only, so a tracker you install yourself (for example Sentry's) and the SDK's replaced each other. Register yours with `enablePromiseRejectionTracking({ onUnhandled, onHandled, allRejections })` and the SDK calls it from its own. See [React Native → Using your own promise rejection tracker](/popup-web/reference/react-native/#using-your-own-promise-rejection-tracker-from-1273). If you do nothing, the SDK keeps capturing rejections as before.

## 1.27.2

- **React Native: unhandled promise rejections are captured again on recent Hermes.** On React Native 0.89 the SDK could not hook the rejection tracker, so rejections without `catch` were never reported as `deepdots_app_crash`. **Action:** upgrade to 1.27.2 or later if you rely on this; a rejection with a `catch` is still not reported.

## 1.27.0

- **React Native: screens, path segments, scroll and click triggers without host code.** `useDeepdotsNavigation(ref)` (or `trackNavigation(ref)`) follows a React Navigation container, so you no longer call `setScreen`. `init({ screenName })` renames detected routes. See [React Native → Screens, scroll and clicks](/popup-web/reference/react-native/#screens-scroll-and-clicks).
- **React Native: `segments.path`, `segments.excludedPaths` and `exit` triggers now work.** They use the current screen (`Cart` → `/Cart`), from the navigation helper or `setScreen`. **Check your popups:** a path-scoped popup used to match every screen in React Native, and now only matches its paths.
- **React Native: `scroll` and `click` triggers.** Use `DeepdotsScrollView`, `useDeepdotsScroll()` or `onScroll(percentage)` for scroll, and `triggerClick(id)` for clicks. Scroll, click and `exit` wait for the Delay set in Deepdots; a screen change cancels a popup still waiting.
- **`autoTrack` gains `screens`, `scroll` and `clicks`**, all on. Calling `setScreen`, `onScroll` or `triggerClick` turns the matching detection off for that instance, so nothing is counted twice.
- React Native: `autoLaunch()` no longer throws on `exit` and `scroll` triggers.

## 1.26.1 (10 December 2026)

- **A chat widget no longer covers the close button.** Chat widgets such as Intercom or Zendesk can sit above a popup at the bottom right, so the X could be hidden under the bubble. The popup now uses the highest `z-index` and moves to the end of `<body>` each time it opens, so it also wins against a widget at the same level. Nothing changes for hosts.
- **The anonymous id no longer creates a contact.** When the host passes no `userId` (in `init()` or `setUserId()`), the popups request carries `anonymous=true`. The API then serves the popups without creating a contact for that visitor; the contact is created on the first popup event. Before, every visitor that loaded the page became a contact, even if no popup was shown. An older API ignores the parameter.

## 1.26.0 (9 December 2026)

- **`stopTriggers()` removes the auto-launch triggers.** It undoes what `autoLaunch()` set up: the scroll, click and navigation listeners, pending time triggers and the history hooks of exit triggers. Call it before you drop an instance, for example when a single-page app unmounts. A second `autoLaunch()` on the same instance still sets nothing up twice.
- **"Collect analytics" switch per app.** The API tells the SDK whether the app collects analytics. When it is off, the SDK sends nothing for analytics (sessions, screens and pages, events, metrics, crashes) and skips the IP geolocation lookup. Popups, their answers and contacts keep working. The value is remembered, so the next start sends nothing until the API confirms it; when the switch is turned on again, what was held is sent. Older APIs that do not send the switch keep analytics on.

## 1.25.0 (3 December 2026)

- **One app key: `init({ key })`.** The SDK key from your app's settings in Deepdots replaces `apiKey` and `analytics: { publicKey, integration }`: one key for popups, analytics and contacts. The old keys keep working and win when passed, so remove them when you switch. See [Quickstart](/popup-web/getting-started/quickstart/#moving-from-the-old-keys).
- **React Native: pass `mmkv` and `deviceInfo` to `DeepdotsProvider`.** The Provider no longer loads these modules by itself, which crashed Release builds at startup on Expo 58 / React Native 0.88. **Check your Provider:** without the `mmkv` prop, state is kept in memory only. See [React Native](/popup-web/reference/react-native/#quick-start).
- A popup answered after `setUserId()` (login after `init()`) now counts its impression and starts the cooldown. `setUserId()` fetches the popups again for the new user.

## 1.24.1 (1 December 2026)

- React Native: a screen's `page_view` carries the mini-service that was active when the screen was entered.

## 1.24.0 (30 November 2026)

- **Survey shown and completed in analytics.** With analytics on, a shown popup sends `deepdots_survey_shown` and a finished survey sends `deepdots_survey_completed`, both with `survey_id` and `popup_id`.
- React Native with `react-native-mmkv` v4: the crash queue and pending analytics are cleared after they are sent.
- The `storage` you pass must be synchronous and write to disk at once (MMKV). An AsyncStorage adapter loses fatal crashes.

## 1.23.1 (30 November 2026)

- **No API calls from crawlers and automated browsers.** In bots (Googlebot, Bingbot and others) and in browsers driven by automation (`navigator.webdriver`), `init()` makes no API call on hosts other than dev and test hosts. **Check your end-to-end tests:** pass `allowAutomatedBrowsers: true` in test builds. See [API](/popup-web/reference/api/#initconfig).

## 1.23.0 (26 November 2026)

- **No analytics from localhost by default.** On `localhost`, `*.localhost`, `127.x.x.x`, `0.0.0.0` and `::1`, analytics stays in dry-run unless you pass `trackLocalhost: true`. Popups are not affected.
- **Popup size and page blocking.** `style.size` (`small` or `regular`) and `style.blockPage` (default `false`). See [Popup definition](/popup-web/reference/popup-definition/).
- **Progress bar can count answered questions.** Set `progressMode: 'completed'` in the survey Style. See [API](/popup-web/reference/api/#progress-bar).
- **Survey SDK 2.2.47.** A page's jump rules are checked in the order set in the Admin, with "Otherwise" last.
- Crash reports skip browser noise (`ResizeObserver loop` messages). Network and storage blips are reported as non-fatal warnings.
- Fixed popup exclusions by email, domain or attribute on a user's first page. When contact attributes are new or changed, the popup request waits up to 1.5 seconds for the contact to be saved first.

## 1.22.1 (19 November 2026)

- The default "Thank you" text is readable on a dark survey card.

## 1.22.0 (18 November 2026)

- **Light and dark mode from your app.** `init({ appearance: 'system' | 'light' | 'dark' })`, `setAppearance()` and `getAppearance()`. Without it nothing changes. See [Light and dark mode](/popup-web/guides/dark-mode/).
- A dark survey Style makes the popup text light, with no code change.
- Survey SDK 2.2.44, with the survey's dark palette.

## 1.21.1 (18 November 2026)

- **React Native:** importing the SDK no longer crashes the app on recent Hermes (Expo SDK 58, React Native 0.88).

## 1.21.0 (13 November 2026)

- **React Native:** returning to the app within 5 minutes continues the same session, so leaving the app to sign in elsewhere no longer counts as two sessions. Expect fewer, longer sessions after upgrading.
- **Web:** closing a tab that was hidden for a long time no longer reopens a session the backend already closed.

## 1.20.0 (11 November 2026)

- **React Native:** promise rejections without `catch` are collected under Hermes. Turn automatic error capture off with `autoTrack: { errors: false }`.
- **Logging in links the anonymous visitor to the user.** A login after an anonymous start is one person, not two, and the popup history is kept.
- Catalan popup texts.

## 1.19.0 (6 November 2026)

- **Popups follow the survey version assigned in the Admin**, with the matching survey SDK when this popup SDK supports it. See [Survey version compatibility](/popup-web/reference/survey-compatibility/).
- The popup's own texts are translated into the 24 official EU languages, in addition to the earlier ones.
- Every popup response and analytics batch identifies the SDK and its version.
- A survey with an email typo shows "Please enter a valid email address."
- **Delay honored for every trigger.** The Delay set in Deepdots applies to `event`, `click`, `scroll`, `time_on_page` and `exit`. Before, it was ignored for most of them.
- **React Native:** the lifecycle is automatic (`autoTrack.lifecycle`, on by default). On iOS a small native module keeps the closing analytics request alive after the app goes to the background. Run `pod install` after updating.
- `backgroundTask` option to replace that module.

## 1.18.0 (30 October 2026)

- **New `survey_error` event**, emitted when a page of the survey cannot be sent. It is also sent to analytics as `deepdots_survey_error`. See [Events](/popup-web/guides/events/#survey_error).
- A page the API did not save shows the save-error message, not the required-question message.

## 1.17.2 (29 October 2026)

- A popup that is not drawn is no longer counted as shown, and its cooldown does not start.
- A popup in a corner no longer blocks the page underneath it.
- The SDK recovers when the popup renderer fails to download, and tries again on the next trigger.

## 1.17.0 (26 October 2026)

- The analytics session id is created by the SDK when the session opens, so a lost response no longer splits a visit.
- A batch that fails is retried in its own session.
- **React Native:** a closing batch that could not be sent is recovered on the next launch.
- Crash capture starts when consent is granted after `init()`, and in apps that call `init()` directly.

## 1.16.1 and 1.16.0 (23 October 2026)

- `setContactAttributes()` retries after a failed send, and resolves to `false` when the send fails.
- Contact attributes are sent for each user on a shared device.
- A survey that cannot be loaded shows "We couldn't load this survey." with a Cancel button, instead of an empty form with a Send button.

## 1.15.0 (21 October 2026)

- **`cspNonce` option** for pages with a strict Content-Security-Policy. See [Angular](/popup-web/reference/angular/#content-security-policy).
- Only one popup container is created in the page.

## 1.14.0 (20 October 2026)

- Survey SDK 2.2.33: follow-up questions use the survey's earlier answers. No change for your integration.

## 1.13.0 (16 October 2026)

- Heartbeat events carry the screen the user is on, so the last screen of a visit is not lost.

## 1.12.0 (15 October 2026)

- `deepdots_session_start` carries a `reason` parameter. See [Analytics → Sessions](/popup-web/guides/analytics/#sessions).

## 1.11.0 (13 October 2026)

- **`popup_clicked` is user interaction only.** The SDK no longer emits it for loading the survey, submit starts, validation errors or submit errors. One tap on Back emits one `back`. Update any listener that relied on the old `loaded` or error actions.
- **Reloads keep the analytics session.** A reload or full-page navigation suspends the session and the same visit continues within one minute.
- Events fired before the popups load are kept and evaluated once they arrive.
- Focus goes to a text question when it is the first question of a page.
- **React Native:** loading a survey no longer counts as an interaction.

## 1.10.0 (8 October 2026)

- **Multi-language surveys.** The language resolved at `init()` is passed to the survey, and the popup's texts follow the language the survey reports.

## 1.9.0 (6 October 2026)

- `getFeedbackSessionId()` and `init({ onFeedbackSession })` link your backend to the feedback a session becomes. See [Analytics](/popup-web/guides/analytics/#linking-your-backend-to-a-session).
- Responses that arrive after a session closed no longer reopen it.
- Survey options no longer look selected on touch screens before they are tapped.

## 1.8.5 (30 September 2026)

- `deepdots_page_view` carries the real `path` next to the normalized `screen`.
- Moving from one item to another item on the same screen is a new page view.

## 1.8.4 (30 September 2026)

- The analytics dry-run log appears only with `debug: true`.

## 1.8.3 (29 September 2026)

- A visible tab sends its engagement at least every 5 minutes, so sessions are not closed as abandoned while the user reads.
- A tab hidden for 30 minutes or more starts a new session when it comes back.
- New `geolocation` option. The country and city lookup runs only when its result is sent, and at most once per page.

## 1.8.2 (25 September 2026)

- **Analytics sessions close reliably.** Batches are sent with `fetch`, and the closing batch is also sent with `keepalive`. Before, sessions ending in a tab close could be lost.
- Returning to a page from the back/forward cache resumes tracking.
- Several tabs no longer overwrite each other's popup history.
- `FeedbackSinkOptions.sendBeaconImpl` is ignored and kept only for type compatibility.
