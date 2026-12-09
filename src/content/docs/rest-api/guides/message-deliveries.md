---
title: Message delivery counts
description: Send daily delivery totals for your in-app messages and tasks from your backend, so Deepdots can build one funnel per message.
sidebar:
  order: 4
---

If your app shows in-app messages or tasks, your backend knows how many people each one reached. Send those totals to Deepdots once a day with `PUT /messaging/deliveries`. Deepdots joins them with the opens and conversions your app tracks through the Popup SDK (`trackMessage`), and shows one funnel per message.

## Authentication

This endpoint takes a **server API key** only: `dd_live_…` in production, `dd_test_…` in development. Never put it in your app. Your Deepdots contact issues the key for your company; it can only write to integrations your company owns.

```bash
-H "Authorization: Bearer $DEEPDOTS_API_KEY"
```

## Send a day's counts

```bash
curl -X PUT "https://api.deepdots.com/messaging/deliveries" \
  -H "Authorization: Bearer $DEEPDOTS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "integration": "YOUR_INTEGRATION_ID",
    "reportDate": "2026-12-10",
    "items": [
      {
        "id": "MSG001",
        "kind": "message",
        "audience": "generic",
        "title": "Update your contact number",
        "category": "Account",
        "publishedAt": "2026-12-08T02:00:00Z",
        "expiresAt": "2026-12-12T15:59:59Z",
        "delivered": 10200,
        "pushDelivered": 8000
      },
      {
        "id": "TSK045",
        "kind": "task",
        "audience": "personalised",
        "title": "Renew your membership",
        "category": "Membership",
        "publishedAt": "2026-12-08T02:00:00Z",
        "expiresAt": "2026-12-31T15:59:59Z",
        "delivered": 10000,
        "deliveredRegistered": 6050,
        "pushDelivered": 5000
      }
    ]
  }'
```

Send it once a day for each active message or task, and a last time when it expires. Up to **500 items** per call; split bigger loads into several calls.

| Field | Required | Notes |
|---|---|---|
| `integration` | yes | The integration the messages belong to. |
| `reportDate` | yes | The day the counts are for, `YYYY-MM-DD`. |
| `items[].id` | yes | Your message or task id. Unique per `kind`. |
| `items[].kind` | yes | `message` or `task`. |
| `items[].audience` | yes | `generic` (everyone) or `personalised` (chosen recipients). |
| `items[].title`, `items[].category` | yes | The latest value wins. |
| `items[].publishedAt`, `items[].expiresAt` | yes | ISO 8601 date-time. `expiresAt` cannot be before `publishedAt`. |
| `items[].delivered` | yes | Whole number, 0 or more. |
| `items[].deliveredRegistered` | personalised only | Recipients who have signed in. At most `delivered`. Ignored on generic items. |
| `items[].pushDelivered` | yes | Push notifications sent (0 if none). |
| `items[].groupKey` | no | Groups messages whose titles differ slightly. |

## Retries are safe

Each call **replaces** the counts stored for that message and day; nothing is added up. Sending the same `reportDate` again, for example after a timeout, leaves the totals as they were. A later call for the same day corrects them.

Deepdots keeps one snapshot per day. A report for a past date range uses the counts as they were on the last day of that range.

## Response

`200` with how many items were stored and which were not:

```json
{
  "accepted": 1,
  "rejected": [
    { "id": "TSK045", "index": 1, "reason": "deliveredRegistered cannot be more than delivered" }
  ]
}
```

A bad item doesn't block the others. Fix it and send it again. If the same `kind` and `id` appear twice in one call, the last one is stored.

| Status | When |
|---|---|
| `400` | `integration`, `reportDate` or `items` is missing or invalid, or there are more than 500 items. |
| `401` | The API key is missing, unknown, revoked or expired. |
| `403` | Not a server API key, or the integration doesn't belong to your company. |
