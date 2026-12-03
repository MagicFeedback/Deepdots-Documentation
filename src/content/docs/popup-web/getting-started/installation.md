---
title: Installation
description: How to install the SDK, which browsers and frameworks it supports, and how to prepare the development environment.
---

The current release is **1.25.0**.

## Install the package

```bash
npm install @magicfeedback/popup-sdk
```

To pin the version your team has tested:

```bash
npm install @magicfeedback/popup-sdk@^1.25.0
```

The package ships TypeScript types. It has no runtime dependencies.

## Browsers

The SDK is built for ES2020. These are the minimum versions the SDK is meant to run on:

| Browser | Minimum | Tested |
| --- | --- | --- |
| Chrome | 90 | Yes (end-to-end suite runs on Chromium) |
| Edge | 90 | No |
| Firefox | 90 | No |
| Safari, iOS Safari | 14 | No |
| Samsung Internet | 15 | No |

The SDK also needs `fetch` and `sessionStorage`. `sessionStorage` is used for the exit popup queue and for keeping a session across page reloads.

## Frameworks

| Framework | Support | Notes |
| --- | --- | --- |
| Vanilla JavaScript or TypeScript | Supported | Import from `@magicfeedback/popup-sdk`. |
| React 17 and later | Supported | See [React](/popup-web/reference/react/). |
| Angular | Supported | See [Angular](/popup-web/reference/angular/). Use `cspNonce` with a strict Content-Security-Policy. |
| React Native | Supported | Import from `@magicfeedback/popup-sdk/react-native`. See [React Native](/popup-web/reference/react-native/). |
| Vue | Best effort | Works in the browser like any vanilla integration. Not tested in CI. |
| React Native Web | Not supported | Use the main entry point in the browser instead. |

## Environments

- `nodeEnv: 'production'` uses `https://api.deepdots.com`.
- `nodeEnv: 'development'` uses `https://api-dev.deepdots.com`.

## Content-Security-Policy

The SDK loads the survey's JavaScript and CSS from `cdn.jsdelivr.net` and `unpkg.com` when a popup is drawn with a survey version that is not bundled. Allow both in `script-src` and `style-src`, and the API host in `connect-src`. See [Angular](/popup-web/reference/angular/#content-security-policy) for the full list and the `cspNonce` option.

## Note on SSR

In environments without `window` or `document`, the SDK falls back to a no-op renderer so the host render does not break. Create the instance only in the browser (see [React](/popup-web/reference/react/) and [Angular](/popup-web/reference/angular/)).
