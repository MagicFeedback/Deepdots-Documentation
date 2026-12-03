---
title: Survey version compatibility
description: Which survey SDK each popup SDK draws surveys with, and which survey versions assigned in the Admin it follows.
sidebar:
  hidden: true
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Every survey has a **survey version** in the Admin (*Survey frontend version*: **latest** or a pinned version). Each survey version is a release of the survey app built with one version of `@magicfeedback/native`, the **survey SDK** that draws the questions.

From **native 0.7.11**, a popup draws its survey with the survey SDK of the survey version assigned in the Admin, like the survey page does, as long as the popup SDK supports that survey SDK. Older popup SDKs always use the survey SDK they ship with.

:::note
Native 0.7.10 was tagged but never published. Update native apps from 0.7.9 straight to 0.7.11.
:::

## Popup SDKs

| Popup SDK | Bundled survey SDK | Supported survey SDKs | Survey versions it follows |
|---|---|---|---|
| Native 0.7.15 and 0.8.0 (Android, iOS) | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| Native 0.7.14 | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| Native 0.7.13 | 2.2.44 | 2.2.38 to 2.2.44 | 3.4.1, 3.6.0 |
| Native 0.7.11 and 0.7.12 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| Native 0.7.9 and earlier | 2.2.31 (0.7.9) | Fixed | None: always the bundled survey SDK |

The survey stylesheet that popups load on the web view comes from popup SDK 1.22.0 (`@magicfeedback/popup-sdk`) in native 0.7.14.

## Survey versions

| Survey version | Survey SDK | Followed by native 0.7.14 popups | Status |
|---|---|---|---|
| 3.14.2 | 2.2.48 | No: bundled survey SDK | Stable (latest) |
| 3.12.2 | 2.2.48 | No: bundled survey SDK | Stable |
| 3.12.1 | 2.2.45 | No: bundled survey SDK | Stable |
| 3.9.0 | 2.2.42 | No: bundled survey SDK | Stable |
| 3.8.0 | 2.2.41 | No: bundled survey SDK | Stable |
| 3.6.0 | 2.2.39 | Yes | Candidate (can be pinned) |
| 3.4.1 | 2.2.39 | Yes | Candidate (can be pinned) |
| 3.2.1 | 2.2.36 | No: bundled survey SDK | Candidate |
| 3.2.0 | 2.2.36 | No: bundled survey SDK | Stable |
| 3.1.0 | 2.2.35 | No: bundled survey SDK | Stable |
| 3.0.0 and earlier | Not recorded | No: bundled survey SDK | Stable or deprecated |

Status from the version registry on 30 November 2026. The current list, with the status of each survey version, is at `GET https://api.deepdots.com/sdk/survey-versions` (public, read-only).

Survey versions that use survey SDK 2.2.45 or later, such as the latest one, are not supported by native 0.7.14. Popups for those surveys use the bundled survey SDK 2.2.44. The survey still works, but it has the changes of the bundled version, not of the assigned one.

## When the popup uses its bundled survey SDK

The popup falls back to the survey SDK it ships with when:

- the survey version assigned in the Admin uses a survey SDK the popup SDK does not support (see the table above);
- the API does not send the survey version with the popup (older API);
- the assigned survey SDK cannot be downloaded (no network, or a Content-Security-Policy that blocks `cdn.jsdelivr.net` and `unpkg.com`).

The survey still works: it looks and behaves like the bundled survey SDK. The JavaScript and the styles of a survey SDK always change together.
