---
title: Entregas de mensajes
description: Envía desde tu backend el total diario de entregas de tus mensajes y tareas in-app, para que Deepdots muestre un embudo por mensaje.
sidebar:
  order: 4
---

Si tu app muestra mensajes o tareas in-app, tu backend sabe a cuántas personas llegó cada uno. Envía esos totales a Deepdots una vez al día con `PUT /messaging/deliveries`. Deepdots los une con las aperturas y conversiones que tu app registra con el Popup SDK (`trackMessage`) y muestra un embudo por mensaje.

## Autenticación

Este endpoint solo acepta una **API key de servidor**: `dd_live_…` en producción, `dd_test_…` en desarrollo. Nunca la pongas en tu app. Tu contacto en Deepdots emite la key para tu compañía; solo puede escribir en integraciones de tu compañía.

```bash
-H "Authorization: Bearer $DEEPDOTS_API_KEY"
```

## Enviar los totales de un día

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

Envíalo una vez al día por cada mensaje o tarea activo, y una última vez cuando caduque. Hasta **500 elementos** por llamada; divide las cargas mayores en varias llamadas.

| Campo | Obligatorio | Notas |
|---|---|---|
| `integration` | sí | La integración a la que pertenecen los mensajes. |
| `reportDate` | sí | El día de los totales, `YYYY-MM-DD`. |
| `items[].id` | sí | El id de tu mensaje o tarea. Único por `kind`. |
| `items[].kind` | sí | `message` o `task`. |
| `items[].audience` | sí | `generic` (todos) o `personalised` (destinatarios elegidos). |
| `items[].title`, `items[].category` | sí | Gana el último valor. |
| `items[].publishedAt`, `items[].expiresAt` | sí | Fecha y hora ISO 8601. `expiresAt` no puede ser anterior a `publishedAt`. |
| `items[].delivered` | sí | Número entero, 0 o más. |
| `items[].deliveredRegistered` | solo personalised | Destinatarios que han iniciado sesión. Como mucho `delivered`. Se ignora en los generic. |
| `items[].pushDelivered` | sí | Notificaciones push enviadas (0 si ninguna). |
| `items[].groupKey` | no | Agrupa mensajes cuyos títulos difieren un poco. |

## Los reintentos son seguros

Cada llamada **reemplaza** los totales guardados de ese mensaje y día; nada se suma. Volver a enviar el mismo `reportDate`, por ejemplo tras un timeout, deja los totales como estaban. Una llamada posterior del mismo día los corrige.

Deepdots guarda una foto por día. Un informe de un rango pasado usa los totales tal como estaban el último día de ese rango.

## Respuesta

`200` con cuántos elementos se guardaron y cuáles no:

```json
{
  "accepted": 1,
  "rejected": [
    { "id": "TSK045", "index": 1, "reason": "deliveredRegistered cannot be more than delivered" }
  ]
}
```

Un elemento erróneo no bloquea los demás. Corrígelo y vuelve a enviarlo. Si el mismo `kind` e `id` aparecen dos veces en una llamada, se guarda el último.

| Estado | Cuándo |
|---|---|
| `400` | Falta `integration`, `reportDate` o `items`, o no son válidos, o hay más de 500 elementos. |
| `401` | La API key falta, no existe, está revocada o caducada. |
| `403` | No es una API key de servidor, o la integración no es de tu compañía. |
