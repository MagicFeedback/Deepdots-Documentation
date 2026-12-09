---
title: Leveringstal for beskeder
description: Send daglige leveringstal for dine in-app-beskeder og opgaver fra din backend, så Deepdots kan vise en tragt pr. besked.
sidebar:
  order: 4
---

Hvis din app viser in-app-beskeder eller opgaver, ved din backend, hvor mange personer hver enkelt nåede. Send de tal til Deepdots én gang om dagen med `PUT /messaging/deliveries`. Deepdots kobler dem med de åbninger og konverteringer, din app sender via Popup SDK'et (`trackMessage`), og viser én tragt pr. besked.

## Godkendelse

Dette endpoint tager kun en **server-API-nøgle**: `dd_live_…` i produktion, `dd_test_…` i udvikling. Læg den aldrig i din app. Din kontakt hos Deepdots udsteder nøglen til din virksomhed; den kan kun skrive til integrationer, din virksomhed ejer.

```bash
-H "Authorization: Bearer $DEEPDOTS_API_KEY"
```

## Send en dags tal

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

Send det én gang om dagen for hver aktiv besked eller opgave, og en sidste gang, når den udløber. Op til **500 elementer** pr. kald; del større mængder op i flere kald.

| Felt | Påkrævet | Noter |
|---|---|---|
| `integration` | ja | Integrationen, beskederne hører til. |
| `reportDate` | ja | Dagen, tallene gælder, `YYYY-MM-DD`. |
| `items[].id` | ja | Dit besked- eller opgave-id. Unikt pr. `kind`. |
| `items[].kind` | ja | `message` eller `task`. |
| `items[].audience` | ja | `generic` (alle) eller `personalised` (udvalgte modtagere). |
| `items[].title`, `items[].category` | ja | Den seneste værdi gælder. |
| `items[].publishedAt`, `items[].expiresAt` | ja | ISO 8601-dato og -tid. `expiresAt` må ikke ligge før `publishedAt`. |
| `items[].delivered` | ja | Helt tal, 0 eller mere. |
| `items[].deliveredRegistered` | kun personalised | Modtagere, der har logget ind. Højst `delivered`. Ignoreres på generic. |
| `items[].pushDelivered` | ja | Sendte push-notifikationer (0 hvis ingen). |
| `items[].groupKey` | nej | Grupperer beskeder, hvis titler er lidt forskellige. |

## Gentagne kald er sikre

Hvert kald **erstatter** de gemte tal for den besked og dag; intet lægges sammen. Sender du samme `reportDate` igen, fx efter en timeout, er tallene de samme. Et senere kald for samme dag retter dem.

Deepdots gemmer ét øjebliksbillede pr. dag. En rapport for en tidligere periode bruger tallene, som de var på periodens sidste dag.

## Svar

`200` med, hvor mange elementer der blev gemt, og hvilke der ikke blev:

```json
{
  "accepted": 1,
  "rejected": [
    { "id": "TSK045", "index": 1, "reason": "deliveredRegistered cannot be more than delivered" }
  ]
}
```

Et forkert element stopper ikke de andre. Ret det, og send det igen. Optræder samme `kind` og `id` to gange i ét kald, gemmes det sidste.

| Status | Hvornår |
|---|---|
| `400` | `integration`, `reportDate` eller `items` mangler eller er ugyldige, eller der er over 500 elementer. |
| `401` | API-nøglen mangler, er ukendt, tilbagekaldt eller udløbet. |
| `403` | Ikke en server-API-nøgle, eller integrationen tilhører ikke din virksomhed. |
