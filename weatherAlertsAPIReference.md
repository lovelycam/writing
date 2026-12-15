# Weather Alerts API Reference

Use this API to create, list, and cancel alerts that notify you about weather in a location.

This is a fictional API, written as a documentation sample, so the requests don't run. It's based on an [OpenAPI description](weatherAlertsOpenAPI.yaml).

**Base URL:** `https://api.example.com/v1`

## Authentication
Send your API key in the `X-API-Key` header with every request. The examples read it from an environment variable so that the key doesn't appear in your code:

```bash
export WEATHER_API_KEY="your-api-key"
```

## Endpoints

| Method and path | What it does |
| --- | --- |
| [`POST /alerts`](#create-an-alert) | Create an alert |
| [`GET /alerts`](#list-alerts) | List your alerts |
| [`DELETE /alerts/{alertId}`](#cancel-an-alert) | Cancel an alert |

## Create an Alert
`POST /alerts`

Creates an alert for one weather condition in one location.

### Headers

| Name | Required | Description |
| --- | --- | --- |
| `Content-Type` | Yes | `application/json` |
| `Idempotency-Key` | No | A unique value, up to 255 characters, that makes it [safe to retry](#retrying-safely) |

### Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | Yes | City name or ZIP Code |
| `condition` | string | Yes | `rain`, `snow`, `high_wind`, or `extreme_heat` |
| `notifyBy` | string | Yes | `email` or `sms` |

The API rejects any other fields.

### Example Request

```bash
curl https://api.example.com/v1/alerts \
  -H "X-API-Key: $WEATHER_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: picnic-saturday-001" \
  -d '{"location": "San Francisco", "condition": "rain", "notifyBy": "email"}'
```

### Response
`201 Created`

```json
{
  "id": "alert_123",
  "location": "San Francisco",
  "condition": "rain",
  "notifyBy": "email",
  "createdAt": "2026-12-14T17:30:00Z"
}
```

Save the `id`. You need it to cancel the alert.

### Retrying Safely
An *idempotency key* is a unique value that identifies one intended action. The API uses it to recognize a repeated request, so that retrying doesn't perform the action twice.

If a request times out, you don't know whether the alert was created. Send it again with the same `Idempotency-Key` and body, and you get the original result instead of a second alert. The API remembers a key for 24 hours.

## List Alerts
`GET /alerts`

Returns your alerts, newest first, one page at a time.

### Query Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | No | Alerts per page, from 1 to 100. The default is 20. |
| `cursor` | string | No | The `nextCursor` value from the previous page |

### Example Request

```bash
curl "https://api.example.com/v1/alerts?limit=1" \
  -H "X-API-Key: $WEATHER_API_KEY"
```

### Response
`200 OK`

```json
{
  "alerts": [
    {
      "id": "alert_123",
      "location": "San Francisco",
      "condition": "rain",
      "notifyBy": "email",
      "createdAt": "2026-12-14T17:30:00Z"
    }
  ],
  "nextCursor": "page_2"
}
```

To get the next page, send `cursor=page_2`. On the last page, `nextCursor` is `null`.

## Cancel an Alert
`DELETE /alerts/{alertId}`

Permanently deletes an alert. You can't undo this.

### Path Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `alertId` | string | Yes | The `id` of the alert |

### Example Request

```bash
curl -X DELETE https://api.example.com/v1/alerts/alert_123 \
  -H "X-API-Key: $WEATHER_API_KEY"
```

### Response
`204 No Content`

The response has no body.

## Errors
Error responses have this shape:

```json
{
  "error": {
    "code": "invalid_request",
    "message": "condition must be one of: rain, snow, high_wind, extreme_heat"
  }
}
```

| Status | Meaning | What to do |
| --- | --- | --- |
| `400 Bad Request` | The request is invalid. | Read `message`, correct the request, and send it again. |
| `401 Unauthorized` | The API key is missing or invalid. | Check the `X-API-Key` header. |
| `404 Not Found` | You have no alert with this `id`. | List your alerts to find the correct `id`. |
| `409 Conflict` | The `Idempotency-Key` was already used with a different body. | Use a new key for a new request. |
| `429 Too Many Requests` | You sent too many requests. | Wait the number of seconds in the `Retry-After` header, and then retry. |

## Use This API From an AI Agent
An AI agent can reach an endpoint through a *tool*. Here, a `cancel_weather_alert` tool on an MCP server maps to [`DELETE /alerts/{alertId}`](#cancel-an-alert).
The tool definition doesn't mention the endpoint. The MCP server's code makes the connection: when it receives a call to `cancel_weather_alert`, it puts `alertId` into the path and sends the `DELETE` request.

The model sees only the tool definition:

```json
{
  "name": "cancel_weather_alert",
  "description": "Permanently cancel one of the user's weather alerts. Use it only when the user asks to cancel an alert.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "alertId": { "type": "string", "description": "The id of the alert, such as alert_123" }
    },
    "required": ["alertId"]
  }
}
```

When the model asks for this tool, the server sends the request and adds the API key, which the model never sees. It then translates the response into a tool result:

| API response | Tool result | `isError` |
| --- | --- | --- |
| `204 No Content` | "Alert canceled." | `false` |
| `404 Not Found` | "No alert with that ID. List the alerts to find the correct one." | `true` |

Because canceling can't be undone, the application should ask the user to confirm before it runs the tool.
