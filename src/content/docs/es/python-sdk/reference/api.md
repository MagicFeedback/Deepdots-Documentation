---
title: Referencia de la API
description: Referencia completa de cada clase y método público del SDK Python de Deepdots.
---

## Deepdots

El punto de entrada principal. Importa e instancia una vez; reutiliza el cliente en toda tu aplicación.

```python
from deepdots_sdk import Deepdots

client = Deepdots(
    user="tu@ejemplo.com",
    password="tu-contraseña",
    base_url="https://api.deepdots.com",  # opcional
)
```

### Parámetros del constructor

| Parámetro | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `user` | string | — | Email del usuario de API |
| `password` | string | — | Contraseña del usuario de API |
| `base_url` | string | `"https://api.magicfeedback.io"` | URL raíz de la API (producción) |
| `auth_source` | string | `"datastore"` | De dónde sale el token. Pasa `"identity"` para iniciar sesión con `user` y `password` a través de la API (`POST /auth/token`), que es lo que necesitas fuera del propio Google Cloud de Deepdots. El valor por defecto busca primero un token cacheado en el Google Cloud Datastore de Deepdots e inicia sesión con `user` y `password` cuando no lo hay |
| `timeout` | tupla o número | `(10, 600)` | Segundos `(connect, read)` de cada llamada a la API, o un número para ambos (SDK 1.0.27). La API termina cualquier request a los 10 minutos, así que el valor por defecto solo evita que una conexión muerta se quede colgada para siempre. `None` espera sin límite, como hasta la 1.0.26 |
| `pool_maxsize` | int | `10` | Conexiones keep-alive que el cliente guarda por host y por hilo (SDK 1.0.27) |

El constructor inicia sesión de inmediato. Si falla, lanza `requests.HTTPError` (SDK 1.0.25): `401` si el email o la contraseña son incorrectos, `403` si la cuenta de inicio de sesión está deshabilitada, `429` tras demasiados intentos fallidos, `502` si no se puede contactar con el proveedor de identidad. Los tokens de inicio de sesión duran una hora.

### Propiedades

| Propiedad | Tipo | Descripción |
|---|---|---|
| `feedbacks` | `FeedbackAPI` | Operaciones de submissions de feedback |
| `contacts` | `ContactsAPI` | Operaciones de contactos CRM |
| `campaigns` | `CampaignsAPI` | Operaciones de campañas y sesiones |
| `products` | `ProductsAPI` | Listado de productos |
| `metrics` | `MetricsAPI` | Recuperación de métricas |
| `dashboards` | `DashboardsAPI` | Tus dashboards con sus datos (SDK 1.0.26) |
| `integrations_questions` | `IntegrationsQuestionsAPI` | Preguntas para una integración |
| `reports` | `ReportsAPI` | Endpoints de reportes |
| `crm` | `CrmAPI` | Objetos CRM (SDK 1.0.25) |
| `companies` | `CompaniesAPI` | Listado de empresas |
| `requests` | `RequestsAPI` | Solicitudes de investigación |
| `signals` | `SignalsAPI` | Signals |

### Métodos

#### `set_logging(level)`

Configura el logger interno del SDK.

```python
import logging
client.set_logging(logging.DEBUG)
```

#### `refresh_token()`

Renueva el token y lo actualiza en todos los clientes de sub-API. Con `auth_source="identity"` usa el token de refresco del último inicio de sesión (`POST /auth/token/refresh`) y solo vuelve a iniciar sesión si se rechaza; con el `auth_source` por defecto obtiene el token de nuevo igual que el constructor. Llámalo cuando una request falle con `401` en un proceso de larga duración. `client.crm` lo hace por sí solo.

```python
client.refresh_token()
```

#### `close()`

Cierra las conexiones del cliente (SDK 1.0.27). El cliente reutiliza sus conexiones entre llamadas, una por hilo, así que un proceso de larga duración puede cerrarlo al terminar; llamarlo después lanza `RuntimeError`. Un cliente usado como context manager se cierra solo. Un cliente que nunca se cierra sigue funcionando como antes.

```python
with Deepdots(user="you@example.com", password="your-password") as client:
    client.feedbacks.get()
```

---

## FeedbackAPI

Acceso via `client.feedbacks`.

### `create(feedback)`

Comprueba que las claves requeridas estén presentes (lanza `ValueError` si falta alguna). A partir del SDK 1.0.25, un `companyId` o `productId` que falte o esté vacío se copia de la integración, que el SDK lee una vez por cada `integrationId` y cliente (`GET /integrations/{id}`; una integración sin empresa o sin producto se lee en cada llamada). Si la API rechaza la lectura, se lanza `requests.exceptions.HTTPError`; si la integración no tiene empresa, no tiene producto y no pasaste `productId`, o pertenece a una empresa distinta del `companyId` que pasaste, `ValueError` (ver [Campos requeridos](/es/python-sdk/guides/feedback/#campos-requeridos)). En ninguno de los dos casos se crea nada. Después envuelve en una lista cada `value` que no sea una lista (ver [Envoltura de valores de respuesta](/es/python-sdk/guides/feedback/#envoltura-de-valores-de-respuesta)) y envía `feedback` como cuerpo JSON de `POST /feedbacks` con tus claves sin cambios. Retorna el objeto de feedback creado. Si `external_id` coincide con un feedback que ya existe para la misma empresa, producto e integración y que no se ha eliminado, retorna en su lugar ese feedback existente, sin cambios. Ver [Gestión de Feedback](/es/python-sdk/guides/feedback/).

### `get(filter=None)`

Retorna una lista de objetos de feedback.

### `get_id(feedback_id, filter=None)`

Retorna un único objeto de feedback.

### `update(feedback_id, feedback)`

Envía `PATCH /feedbacks/{feedback_id}` solo con los campos que pasas. Retorna un dict vacío (`{}`), porque la API responde `204 No Content`. Incluye `"status": "REGISTERED"` para que el feedback se analice de nuevo (ver [Volver a ejecutar el análisis](/es/python-sdk/guides/feedback/#volver-a-ejecutar-el-análisis)).

### `update_metadata_batch(items, mode=None)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `items` | list | `[{"feedbackId": str, "metadata": [{"key": str, "value": [str]}]}]` |
| `mode` | string \| None | `"append"` agrega los valores a los que ya tiene una clave; por defecto se reemplazan (SDK 1.0.22) |

Agrega o sobrescribe las claves de metadatos que envías en muchos feedbacks con un solo request, conserva todas las demás claves y pone cada feedback en cola para un nuevo análisis. Retorna `{"feedbacks", "triggered", "failed"}`. Lanza `HTTPError` (404) y no escribe nada si algún feedback no existe o no es accesible. Ver [Agregar metadatos a muchos feedbacks a la vez](/es/python-sdk/guides/feedback/#agregar-metadatos-a-muchos-feedbacks-a-la-vez). SDK 1.0.21.

### `delete(feedback_id)`

Retira el feedback (su estado pasa a ser `DEPRECATED`, y se oculta de los reportes y de las lecturas que no filtren por `status`). Retorna un dict vacío (`{}`).

### `upload_attachment(feedback_id, file_path, filename=None, extra_data=None, max_attachments=3, check_duplicate_content=True)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `feedback_id` | string | ID del feedback al que adjuntar el archivo |
| `file_path` | string | Ruta al archivo en disco |
| `filename` | string \| None | Nombre de visualización — por defecto el nombre del archivo |
| `extra_data` | dict \| None | Dict JSON-serializable almacenado junto al adjunto |
| `max_attachments` | int | Número máximo de adjuntos que puede tener un feedback (SDK 1.0.20) |
| `check_duplicate_content` | bool | Rechaza un archivo cuyo contenido ya está adjunto (SDK 1.0.20) |

Sube el archivo como una solicitud multipart. Retorna el objeto de adjunto creado. Lanza `ValueError` sin subir nada cuando el feedback ya tiene `max_attachments` archivos, cuando el mismo contenido ya está adjunto o cuando no se pueden leer sus adjuntos.

---

## ContactsAPI

Acceso via `client.contacts`.

### `create(contact)`

Retorna el objeto de contacto creado. Si la empresa ya tiene un contacto con el `externalId` que envías, no se agrega ningún contacto: se actualiza ese contacto con los campos que envías y se retorna. Ver [Crear un contacto](/es/python-sdk/guides/contacts/#crear-un-contacto).

### `get(filter=None)`

Retorna una lista de objetos de contacto: solo los activos, salvo que el `where` de tu filtro tenga una clave `status` en su primer nivel.

### `update(contact_id, contact)`

Retorna un dict vacío (`{}`), porque la API responde `204 No Content`.

### `upsert(contact)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `contact` | dict | Payload del contacto; `name`, `email` y `companyId` son obligatorios |

Actualiza el contacto activo de la empresa que tenga el mismo email; si no hay ninguno, el contacto con el `externalId` que envías; si tampoco lo hay, crea uno. En una actualización, los campos que envías se sobrescriben y `customFields` se fusiona. Retorna el contacto. Ver [Crear o actualizar por email](/es/python-sdk/guides/contacts/#crear-o-actualizar-por-email). SDK 1.0.22.

### `upsert_batch(items, chunk_size=500)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `items` | list | Contactos, cada uno como los de `upsert()` |
| `chunk_size` | int | Contactos por request, de 1 a 500 |

Hace upsert de una lista de cualquier longitud, en requests de 500 contactos. Retorna `{"contacts", "created", "updated", "failed"}`; el `index` de cada entrada de `failed` indica su posición en `items`. SDK 1.0.22.

### `update_fields(contact_id, custom_fields=None, **native_fields)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `contact_id` | string | ID del contacto |
| `custom_fields` | dict \| None | Campos personalizados a agregar o cambiar; `None` como valor elimina ese campo |
| `**native_fields` | | Cualquiera de `name`, `lastname`, `phone`, `address`, `city`, `state`, `postalCode` |

Agrega o cambia los campos personalizados que envías y conserva los demás. Retorna `{"id", "customFields"}`. Ver [Actualizar campos personalizados](/es/python-sdk/guides/contacts/#actualizar-campos-personalizados). SDK 1.0.22.

### `delete(contact_id)`

Retorna un dict vacío (`{}`). El estado del contacto pasa a ser `DEPRECATED`.

---

## CrmAPI

Acceso via `client.crm`. SDK 1.0.25. Ver [Objetos CRM](/es/python-sdk/guides/crm-objects/).

Cada método envía 500 registros por request, reenvía hasta 3 veces un request que falla de forma temporal (502, 503, 504, un error de conexión o un timeout de 300 segundos) y renueva el token una vez, como hace `refresh_token()`, si ha caducado. Si un request sigue fallando, lanza una `requests.RequestException`. Los métodos de escritura retornan totales de todos los requests, y el `index` de cada entrada de `failed` indica su posición en la lista que pasaste.

### `upsert_objects(object_type, items, company_id=None, chunk_size=500)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `object_type` | string | Letras minúsculas, dígitos y `_`, ej. `"match"` |
| `items` | list | Objetos; cada uno necesita un `externalId` (ver [Guardar objetos](/es/python-sdk/guides/crm-objects/#guardar-objetos)) |
| `company_id` | string \| None | Obligatorio para cuentas de administrador (sin él, la API responde 400). Los demás usuarios escriben por defecto en su propia empresa; también pueden indicar otra empresa a la que pertenezcan, y cualquier otra empresa se rechaza con 403. Lo mismo se aplica a los demás métodos de `CrmAPI` |
| `chunk_size` | int | Registros por request, de 1 a 500 |

Retorna `{"count", "created", "updated", "failed"}`; una entrada de `failed` es `{"index", "externalId", "error"}`.

### `get_objects(object_type, company_id=None, external_id=None, status=None, parent_type=None, parent_key=None, contact_key=None, limit=None, after=None)`

Retorna una lista de objetos de un tipo, ordenados por `externalId`. Los filtros buscan coincidencias exactas. `limit` es 100 por defecto (como máximo 1000); pasa el último `externalId` que recibiste como `after` para obtener la página siguiente.

---

## CampaignsAPI

Acceso via `client.campaigns`.

### `create(campaign)`

Retorna el objeto de campaña creado. Ver [Campañas](/es/python-sdk/guides/campaigns/).

### `get(filter=None)`

Retorna una lista de objetos de campaña.

### `create_session(campaign_id, session)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `campaign_id` | string | ID de la campaña a la que agregar una sesión |
| `session` | dict | Payload de sesión — debe incluir `crmContactId` (string[]) |

Retorna el objeto de sesión creado.

### `get_sessions(campaign_id, filter=None)`

Retorna una lista de objetos de sesión.

### `get_sessions_feedbacks(campaign_id, filter=None)`

Retorna una lista de objetos de feedback vinculados a las sesiones de esta campaña.

---

## ProductsAPI

Acceso via `client.products`.

### `get(filter=None)`

Retorna una lista de productos registrados en tu cuenta.

---

## MetricsAPI

Acceso via `client.metrics`.

### `get(filter=None)`

Retorna una lista de objetos de métricas.

### `kpi_ranking(company_id, dimension, formulas, start_date=None, end_date=None, integrations=None, products=None, min_responses=None, limit=None, filters=None, breakdown=None, compare_start_date=None, compare_end_date=None)`

SDK 1.0.26. Retorna los KPIs que muestran tus dashboards, por cada valor de una métrica: un elemento por agente, equipo, tienda... con cada KPI y el KPI de todos juntos.

```python
agents = client.metrics.kpi_ranking(
    "YOUR_COMPANY_ID",
    dimension="agent",
    formulas=["csat", "nps"],
    start_date="2026-11-17",
    end_date="2026-11-17",
)
for agent in agents:
    csat, nps = agent["kpis"]
    print(agent["value"], agent["total"], csat["kpi"], nps["kpi"])
```

| Parámetro | Tipo | Descripción |
|---|---|---|
| `company_id` | string | El ID de tu empresa |
| `dimension` | string | Nombre de la métrica cuyos valores se comparan, ej. `"agent"` |
| `formulas` | list \| string | Nombres de las métricas KPI, ej. `["csat", "nps"]` |
| `start_date`, `end_date` | string \| date \| None | Primer y último día, ambos incluidos (`"YYYY-MM-DD"`), en UTC, según la fecha en que ocurrió el feedback (`externalGeneratedAt`). Sin ellos, todas las fechas |
| `integrations`, `products` | list \| None | IDs de las integraciones y de los productos a incluir |
| `min_responses` | int \| None | Omite los valores con menos respuestas en el KPI por el que se ordena la lista. Siguen contando en el KPI global |
| `limit` | int \| None | Retorna solo los primeros N elementos |
| `filters` | list \| None | Incluye solo el feedback con estos valores de métrica, ej. `[{"name": "team", "values": ["north", "south"]}]`. Un feedback debe cumplir todos los bloques y, dentro de un bloque, cualquiera de sus valores. No distingue mayúsculas de minúsculas |
| `breakdown` | string \| None | `"integration"` añade los KPIs de cada elemento por integración (`breakdown`) |
| `compare_start_date`, `compare_end_date` | string \| date \| None | Un segundo periodo con el que comparar (ambos o ninguno). Añade `prev_kpi`, `prev_total` y `change` a cada KPI |

`dimension` y `formulas` son nombres de métricas: usa el `metricName` de las métricas que retorna `client.metrics.get()`. Los KPIs son las que tienen `type` `FORMULA`.

Retorna una lista, de mejor a peor según el primer KPI de `formulas` que tenga respuestas. Cada elemento tiene:

| Campo | Descripción |
|---|---|
| `value` | El agente, equipo, tienda... en minúsculas, tal como está guardado |
| `total` | Sus respuestas con alguno de los KPIs, cada una contada una vez |
| `kpis` | Una entrada por fórmula, en tu orden |
| `kpis[].kpi` | El KPI de este valor; `None` si no hay respuestas |
| `kpis[].total`, `promoters`, `detractors` | Sus respuestas en este KPI, y cuántas fueron positivas y negativas |
| `kpis[].team_kpi`, `team_total` | El KPI y las respuestas de todos los valores juntos, con cada feedback contado una vez |
| `kpis[].delta` | `kpi - team_kpi` |
| `kpis[].impact` | `delta * total / team_total`: cuánto mueve este valor el KPI global |
| `kpis[].higher_is_better` | `False` en los KPIs en los que un número más bajo es mejor |

Las cifras son las de los widgets del dashboard, y cambian cuando se actualizan los datos de los dashboards. Si falta `company_id`, `dimension` o `formulas`, o si solo se indica una fecha de comparación, lanza `ValueError` antes de enviar ningún request; una empresa que no es la tuya responde `403` (`requests.HTTPError`).

---

## DashboardsAPI

Acceso via `client.dashboards`. SDK 1.0.26.

### `get_data(dashboard_id, start_date=None, end_date=None)`

Retorna un dashboard con lo que muestra cada uno de sus widgets, en un solo dict: las mismas cifras que ve tu equipo en pantalla, para el periodo y los filtros con los que se abre el dashboard.

```python
doc = client.dashboards.get_data("YOUR_DASHBOARD_ID")
for widget in doc["widgets"]:
    print(widget["title"], widget["type"], widget["data"])
```

| Parámetro | Tipo | Descripción |
|---|---|---|
| `dashboard_id` | string | El ID del dashboard: el valor de `dashboard=` en su dirección en Deepdots |
| `start_date`, `end_date` | string \| date \| None | Otro periodo en lugar del del dashboard: primer y último día, ambos incluidos (`"YYYY-MM-DD"`), en UTC. Ambos o ninguno |

El dict tiene `dashboard` (`id`, `name`, `description`, `companyId`), `period` (`name`, `startDate`, `endDate`), `filters`, `generatedAt` y `widgets`, de arriba abajo. Cada widget tiene `id`, `title`, `type`, `layout`, `config` y `data`, que es `None` en un widget cuyos datos no están disponibles por esta vía. Los widgets de KPI dan:

| `type` del widget | `data` |
|---|---|
| `prefab.counter-kpi` | `formula`, `label`, `unit`, `dimension`, `kpi` y `total` (sus respuestas) |
| `prefab.kpi-ranking` | `dimension`, `kpis`, `reference` (todos los valores juntos: `kpi` y `total` por fórmula) y `rows`: cada valor con `rank`, `value`, `total`, `shown` (si el dashboard lo muestra, p. ej. el top 3) y sus `kpis` (`kpi`, `delta` frente a la referencia, `total`, `promoters`, `detractors`) |
| `prefab.kpi-graph` | `formula`, `label`, `unit`, `dimension`, `average` y `rows` (`value`, `kpi`, `total`), en el orden del gráfico |

Valores como los nombres de agentes vienen en minúsculas, tal como están guardados. Se aplican las restricciones de métricas de tu usuario, igual que en Deepdots. Un dashboard que no existe o que no puedes ver responde `404`, y el de otra empresa `403` (`requests.HTTPError`).

---

## IntegrationsQuestionsAPI

Acceso via `client.integrations_questions`.

### `get(integration_id, filter=None)`

Retorna la lista de preguntas configuradas para la integración indicada. Úsalo para consultar las claves de respuesta válidas antes de crear feedback: el `ref` de cada pregunta es la `key` que debes usar en `answers`.

```python
questions = client.integrations_questions.get("TU_INTEGRATION_ID")
for q in questions:
    print(q["ref"], q["type"], q["title"])
```

---

## ReportsAPI

Acceso via `client.reports`.

### `get(filter=None)`

Retorna datos de reportes generales.

### `get_newsletter(filter=None)`

Retorna datos de reportes específicos de newsletter.

### `update(report_id, report)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `report_id` | string | ID del reporte a actualizar |
| `report` | dict | Campos a cambiar |

Retorna el objeto de reporte actualizado.

### `regenerate(report_id, body=None)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `report_id` | string | ID del reporte a regenerar |
| `body` | dict \| None | Configuración de publicación opcional |

Vuelve a publicar el reporte llamando a `POST /reporting/report/{report_id}/publish`. Retorna la respuesta del endpoint de publicación.

---

## Manejo de errores

Todos los errores HTTP lanzan `requests.exceptions.HTTPError`. Envuelve las llamadas en un try/except cuando necesites manejar códigos de estado específicos:

```python
import requests

try:
    feedback = client.feedbacks.create({…})
except requests.exceptions.HTTPError as e:
    print(e.response.status_code, e.response.text)
```

La validación del lado del cliente (campos requeridos faltantes) lanza `ValueError` antes de que se envíe el request.

Los métodos de `client.crm` reenvían por sí mismos los fallos temporales (ver [CrmAPI](#crmapi)). Si siguen fallando, también pueden lanzar `requests.ConnectionError` o `requests.Timeout`, así que captura `requests.RequestException` al llamarlos.

Códigos de estado que puedes recibir:

| Código | Significado |
|---|---|
| `400` | El request está mal formado o no está permitido — por ejemplo, un valor de filtro que contiene `&` o `#` (ver [Consultas](/es/python-sdk/guides/querying/)), o un `crmContactId` de una empresa distinta a la del feedback, cuando tu usuario tiene acceso a ambas empresas (un contacto de una empresa a la que no tienes acceso retorna `404`) |
| `401` | El token falta, no es válido o ha caducado, o tu usuario está desactivado. Los tokens caducan después de aproximadamente una hora: en procesos largos, como una importación, crea un nuevo cliente (o, a partir del SDK 1.0.17, llama a `client.refresh_token()`) y vuelve a intentarlo |
| `403` | Filtraste por una empresa a la que tu usuario no tiene acceso, por ejemplo con un `companyId` incorrecto en `where` |
| `404` | Algo a lo que hace referencia el request no existe o no es visible para ti — por ejemplo, un `crmContactId` que no es un contacto activo que puedas ver, una campaña o un reporte |
| `405` | El rol de tu usuario no permite esta operación (ej. actualizar feedback, o leer la integración cuando `feedbacks.create()` tiene que obtener `companyId`/`productId`) |
| `406` | El registro no existe, fue eliminado o pertenece a una empresa a la que no tienes acceso — por ejemplo, `feedbacks.get_id()`, `update()` o `delete()` sobre un feedback así (estas llamadas retornan 406, no 404), `contacts.update()`, `update_fields()` o `delete()` sobre un contacto que no está activo (dado de baja o eliminado), o la integración que `feedbacks.create()` tiene que consultar |
| `422` | El cuerpo del request no es válido — un campo desconocido o mal escrito, un tipo incorrecto o un valor fuera de la lista permitida |

Una respuesta `422` lista todos los problemas en `details`; con el SDK, léelo desde la excepción como `e.response.json()["error"]["details"]`. Por ejemplo, enviar `externalId` en lugar de `external_id` retorna:

```json
{
  "error": {
    "statusCode": 422,
    "name": "UnprocessableEntityError",
    "message": "The request body is invalid. See error object `details` property for more info.",
    "code": "VALIDATION_FAILED",
    "details": [
      {
        "path": "",
        "code": "additionalProperties",
        "message": "must NOT have additional properties",
        "info": {"additionalProperty": "externalId"}
      }
    ]
  }
}
```
