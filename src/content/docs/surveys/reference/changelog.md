---
title: Changelog
description: What changed in @magicfeedback/native since 2.2.31, with the changes that may need action on your side.
---

These docs cover **2.2.48**, the latest version on npm. This page lists the changes an integrator can see, from 2.2.32 to 2.2.48. Versions before that are in the [2.2.31 docs](https://www.npmjs.com/package/@magicfeedback/native?activeTab=versions).

## Changes that may need action

- **2.2.43:** the stylesheet no longer restyles your page. Bare `h2`, `p` and `input` rules only apply inside the survey. If your own markup relied on them, add your own styles.
- **2.2.41:** question subtitles are left-aligned by default. Before, they took the alignment of the host page.
- **2.2.37 and 2.2.39:** submit errors carry a `code`. An invalid email now reports `INVALID_EMAIL` instead of `"No response"`. See [Lifecycle events](/surveys/guides/events/#error-codes).
- **2.2.47:** jump rules are checked in the order set in the Admin, not by creation date.
- **2.2.32:** follow ups need an API that accepts the previous answers and upcoming questions. An older API answers `422` and the survey continues without a follow up.

## 2.2.48 (26 Nov 2026)

- Follow up requests carry `lang`, the language the survey is shown in, so the AI follow up is written in that language.
- A matrix shows its rows in the survey language when the API serves translated rows. Answers still use the default-language rows.

## 2.2.47 (26 Nov 2026)

- Jump rules are checked in the order set in the Admin. The "Always" / "Otherwise" rule is still last.
- Long words and URLs wrap inside the card instead of running off it.

## 2.2.46 (24 Nov 2026)

- The follow up to an open question is requested while the respondent types. Next no longer waits for it, so there is no pause of about a second.

## 2.2.45 (23 Nov 2026), dynamic surveys

- An email field in a dynamic survey rejects text that is not an email address. The message comes from the new `invalidEmailMessage` option.
- `total` is the most questions the agent may ask, not how many it will ask. Counter events carry `totalIsEstimate: true` and `isDynamic: true`, so you can hide the total.

## 2.2.44 (18 Nov 2026), dark mode

- A Style with a dark background renders with a dark palette. Light Styles look as before.
- New `mode` option: `"light"`, `"dark"` or `"auto"`, on `generate()` and `previewQuestion()`. See [Light and dark mode](/surveys/guides/dark-mode/).
- The colours are now `--mf-*` tokens, so you can override them. See [Customization](/surveys/guides/customization/#default-values-shipped-with-the-sdk).

## 2.2.43 (17 Nov 2026)

- The default stylesheet is scoped to the survey. See the first point under "Changes that may need action".

## 2.2.42 (13 Nov 2026), end screens

- A survey can have more than one end screen. `afterSubmitEvent` carries `endScreen` (`{id, message}` or `null`).

## 2.2.41 (11 Nov 2026)

- Subtitle alignment can be set per question in the Admin. Subtitles are left-aligned by default.

## 2.2.40 (10 Nov 2026)

- Star ratings can use the survey's primary colour instead of yellow.
- Catalan (`ca`) is supported. A Yes/No route saved with a translated option now matches.

## 2.2.39 (4 Nov 2026), languages

- Every string the SDK renders is translated into the 24 official EU languages. See [Languages](/surveys/guides/customization/#languages).
- Email fields report `INVALID_EMAIL` on submit when the text is not an email address.

## 2.2.38 (3 Nov 2026), email

- In an email field, Option/Alt + 2 types `@`, on every keyboard layout.
- An optional @ button can sit next to or inside the field. It is set per question in the Admin.

## 2.2.37 (30 Oct 2026)

- Errors from `send()` and `finish()` are `SubmitError` objects with a `code`: `REQUIRED`, `INVALID_EMAIL`, `SEND_FAILED` or `NO_PAGE`. The messages did not change.

## 2.2.36 (27 Oct 2026)

- A single-choice question can show its options as one row of equal boxes (`direction: "row"`, set in the Admin).
- Numeric rating scales can show a text above each number. The position of the min/max text can be set.

## 2.2.34 and 2.2.33 (19 and 20 Oct 2026), links

- `?autoadvance=true` on a survey link sends a prefilled first question on its own. See [Auto-advance](/surveys/guides/customization/#auto-advance).
- In `onLoadedEvent`, `autoAdvancing` is `true` while that first page is being sent.
- A star rating prefilled from the URL shows the chosen score.

## 2.2.32 (16 Oct 2026), follow ups

- The follow up request sends the previous answers and the questions still to come, so the follow up does not repeat or overlap them. This needs the API change described above, and no code change on your side.
