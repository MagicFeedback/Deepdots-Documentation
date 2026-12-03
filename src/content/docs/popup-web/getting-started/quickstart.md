---
title: Quickstart
description: Get the SDK running in your product in three steps.
---

Your popups, triggers, and targeting live in Deepdots and are fetched at runtime. You only need to mount the SDK, hand it your app key, and start it.

## 1. Get your app key

In Deepdots, open **Integrations**, open your app and open its settings. Copy the **SDK key** shown under Install.

This one key does three jobs: it sends analytics, loads the app's popups, and links signed-in users as contacts.

## 2. Install

```bash
npm install @magicfeedback/popup-sdk@^1.25.0
```

`key` needs version **1.25.0** or later. Older versions only accept the [old keys](#moving-from-the-old-keys).

## 3. Initialize and auto-launch

```ts
import { DeepdotsPopups } from '@magicfeedback/popup-sdk';

const popups = new DeepdotsPopups();

popups.init({
  key: 'YOUR_APP_KEY',     // the SDK key from your app's settings
  userId: 'customer-123',  // optional, your id for the signed-in user
});

popups.autoLaunch();
```

That's enough for popups to appear at the moments configured in Deepdots. Using React Native? See [React Native](/popup-web/reference/react-native/): same package, same `key`.

## 4. (Optional) Tell Deepdots who the user is

There are three kinds of user information. Use only what you need.

| What | How | What it does |
| --- | --- | --- |
| User id | `userId` in `init()`, or [`setUserId(id)`](/popup-web/reference/api/#setuseriduserid-and-endsession) at login. `setUserId()` with no id at logout. | Links the person's sessions across devices and makes them a contact of the app. Without it the SDK uses an anonymous id per device. |
| Contact fields | `contactAttributes` in `init()`, or [`setContactAttributes(attributes)`](/popup-web/reference/api/#setcontactattributesattributes). Needs a user id. | Fills the user's contact in Deepdots. `name`, `lastname`, `email`, `phone`, `address`, `city`, `state` and `postalCode` go to the contact's own fields; any other key becomes a custom field. Kept on the Deepdots side, so popups can target or exclude by them. See [Contact fields and custom fields](/popup-web/reference/api/#contact-fields-and-custom-fields). |
| Analytics attributes | [`setUserAttributes(attributes)`](/popup-web/reference/api/#setuserattributesattributes) after `init()`. | Dimensions to split your analytics by, like plan or sector. Held in memory only: set them again after every start and after `setUserId()`. |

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

Send personal data only when your privacy policy and the user's consent allow it. `setTrackingEnabled(false)` stops all sending.

## 5. (Optional) Subscribe to events

If you want to track popup interactions in your analytics, subscribe to the SDK events.

```ts
popups.on('popup_shown', (event) => analytics.track('popup_shown', event));
popups.on('survey_completed', (event) => analytics.track('survey_completed', event));
```

## 6. (Optional) Fire a business event

If any of your popups in Deepdots are configured with an **event trigger**, fire that event from your code whenever the business condition is met.

```ts
popups.triggerEvent('checkout_completed');
```

See [Triggers](/popup-web/guides/triggers/) for the full list of trigger types and code examples.

## Moving from the old keys

Before 1.25.0 the SDK took two sets of keys: `apiKey` for popups and contacts, and `analytics: { publicKey, integration }` for analytics. They keep working, so you don't have to change anything.

When you switch to `key`, **remove `apiKey` and `analytics`**. If you leave them in, each old key wins over `key` for its part, and the app keeps using its old setup.

```ts
// Before
popups.init({
  apiKey: 'YOUR_PUBLIC_API_KEY',
  analytics: { publicKey: 'YOUR_ANALYTICS_PUBLIC_KEY', integration: 'YOUR_INTEGRATION_ID' },
});

// After
popups.init({ key: 'YOUR_APP_KEY' });
```

## That's it

You should not need to define popup payloads in code. Popups, copy, triggers, cooldowns, and route targeting are all managed in Deepdots.
