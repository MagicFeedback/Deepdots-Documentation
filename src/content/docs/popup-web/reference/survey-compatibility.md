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

From **popup SDK 1.19.0**, a popup draws its survey with the survey SDK of the survey version assigned in the Admin, like the survey page does, as long as the popup SDK supports that survey SDK. Older popup SDKs always use the survey SDK they ship with.

## Popup SDKs

| Popup SDK | Bundled survey SDK | Supported survey SDKs | Survey versions it follows |
|---|---|---|---|
| 1.23.1 and later | 2.2.48 | 2.2.38, 2.2.39, 2.2.44, 2.2.47, 2.2.48 | 3.4.1, 3.6.0, 3.12.2, 3.14.2 |
| 1.23.0 | 2.2.47 | 2.2.38, 2.2.39, 2.2.44, 2.2.47 | 3.4.1, 3.6.0 |
| 1.22.0 and 1.22.1 | 2.2.44 | 2.2.38, 2.2.39, 2.2.44 | 3.4.1, 3.6.0 |
| 1.19.0 to 1.21.1 | 2.2.39 | 2.2.38, 2.2.39 | 3.4.1, 3.6.0 |
| 1.18.0 and earlier | 2.2.37 | None | None: always the bundled survey SDK |

Survey SDKs that are not in the supported list are not drawn by that popup SDK, even when they fall between two supported versions.

## Survey versions

| Survey version | Survey SDK | Followed by popups (1.23.1) | Status |
|---|---|---|---|
| 3.14.2 | 2.2.48 | Yes | Stable (latest) |
| 3.12.2 | 2.2.48 | Yes | Stable |
| 3.12.1 | 2.2.45 | No: bundled survey SDK | Stable |
| 3.9.0 | 2.2.42 | No: bundled survey SDK | Stable |
| 3.8.0 | 2.2.41 | No: bundled survey SDK | Stable |
| 3.6.0 | 2.2.39 | Yes | Candidate (can be pinned) |
| 3.4.1 | 2.2.39 | Yes | Candidate (can be pinned) |
| 3.2.1 | 2.2.36 | No: bundled survey SDK | Candidate |
| 3.2.0 | 2.2.36 | No: bundled survey SDK | Stable |
| 3.1.0 | 2.2.35 | No: bundled survey SDK | Stable |
| 3.0.0 and earlier | Not recorded | No: bundled survey SDK | Stable or deprecated |

Status as of 30 November 2026, from the version registry. The current list is at `GET https://api.deepdots.com/sdk/survey-versions` (public, read-only).

## When the popup uses its bundled survey SDK

The popup falls back to the survey SDK it ships with when:

- the survey version assigned in the Admin uses a survey SDK the popup SDK does not support (see the tables above);
- the API does not send the survey version with the popup (older API);
- the assigned survey SDK cannot be downloaded (no network, or a Content-Security-Policy that blocks `cdn.jsdelivr.net` and `unpkg.com`).

The survey still works: it looks and behaves like the bundled survey SDK. The JavaScript and the styles of a survey SDK always change together.
