# Query Chat Records
Query chat records via API.
- URL: `https://chl-api.nxlink.ai/saas/openapi/chat/records?page_number={page_number}&page_size={page_size}&tenant_id={tenant_id}&appkey={appkey}&saas_conversation_id={dimension}&channel={channel}`
- Method: `GET`
- Content-Type: `application/json`
- Requires authentication: `Yes` (AI Hub)

## Request Parameters

### Header Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| accessKey | String | Yes | fme2****di3ki | User identity key |
| ts | String | Yes | 1655710885431 | Timestamp in milliseconds. Max allowed time drift is 60 seconds. |
| bizType | String | Yes | 2 | WhatsApp business type, fixed value "2" |
| action | String | Yes | mt | WhatsApp action, fixed value "mt" |
| sign | String | Yes | 6e9506****1f289501d3****2c365826 | Signature, see common auth rules |

### Query Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| tenant_id | Long | Yes | 1 | Tenant ID |
| appkey | String | Yes | pem2****kje | Application appkey |
| channel | integer | Yes | 2 | Channel. 2 = WhatsApp (only 2 is supported) |
| page_number | integer | Yes | 1 | Page number |
| page_size | integer | Yes | 10 | Page size, max 100 |
| business_channel_id | String | No | 10086 | Business channel ID |
| customer_id | String | No | 1 | Customer ID |
| saas_conversation_id | String | No | - | Conversation ID |
| agent_account | String | No | 10086@qq.com | Agent account |
| start_time | String | No | 2025-01-01 00:00:00 | Start time, format: yyyy-MM-dd HH:mm:ss |
| end_time | String | No | 2025-01-01 23:59:59 | End time, format: yyyy-MM-dd HH:mm:ss |
| order_by | String | No | desc | Sort order: asc/desc (default desc) |

## Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| code | Integer | Result code |
| data | JsonObject | Result data |
| message | String | Message |
| traceId | String | Trace ID |

## Response Example

```json
{
  "code": 0,
  "message": null,
  "data": {
    "list": [],
    "total": 0
  },
  "traceId": "xxxx"
}
```
