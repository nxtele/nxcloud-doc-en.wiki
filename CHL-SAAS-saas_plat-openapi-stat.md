# Conversation Analysis
Retrieve conversation analysis data via API.
- URL: `https://chl-api.nxlink.ai/saas/openapi/stat/query?page_number={page_number}&page_size={page_size}&start_date={start_date}&end_date={end_date}&tenant_id={tenant_id}&appkey={appkey}&dimension={dimension}&user_name={user_name}&user_group_name={user_group_name}&type={type}&response_type={response_type}`
- Method: `GET`
- Content-Type: `application/json`
- Requires authentication: `Yes`

## Request Parameters

### Header Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| accessKey | String | Yes | fme2na3kdi3ki | User identity key |
| ts | String | Yes | 1655710885431 | Timestamp in milliseconds. Max allowed time drift is 60 seconds. |
| bizType | String | Yes | 2 | WhatsApp business type, fixed value "2" |
| action | String | Yes | mt | WhatsApp action, fixed value "mt" |
| sign | String | Yes | 6e9506557d1f289501d333ee2c365826 | Signature, see common auth rules |

### Query Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| tenant_id | Long | Yes | 1 | Tenant ID |
| appkey | String | Yes | pem28kje | Application appkey |
| page_number | integer | Yes | 1 | Page number |
| page_size | integer | Yes | 10 | Page size |
| start_date | String | Yes | 2024-05-01 | Start date, format yyyy-MM-dd |
| end_date | String | Yes | 2024-05-31 | End date, format yyyy-MM-dd. Range must not exceed 6 months |
| dimension | integer | Yes | 0 | Dimension: 0 agent, 1 agent group, 2 bot, 3 country |
| type | integer | Yes | 0 | Time granularity: 0 day, 1 hour |
| user_name | String | No | alice | Filter by user name |
| user_group_name | String | No | group-a | Filter by group name |
| response_type | integer | No | 2 | Response time bucket: 1=5 minutes, 2=1 hour, 3=12 hours, 4=24 hours (default 1 hour) |
| country_iso2 | String | No | CN | Country ISO2 code, used when dimension=3 |

### Response Fields

| Field | Type | Description |
| --- | --- | --- |
| list | array[data JsonObject] | Result list |
| message | string | Message |
| code | integer | Result code |
| total | integer | Total count |
| page_number | integer | Page number |
| page_size | integer | Page size |

**data**

| Field | Type | Description |
| --- | --- | --- |
| id | Long | Conversation analysis ID |
| user_id | Long | User ID |
| user_name | String | User name |
| user_email | String | User email |
| user_group_id | Long | Group ID |
| user_group_name | String | Group name |
| created_at | String | Created time |
| conversation_count | Long | Total conversations |
| conversation_end_count | Long | Ended conversations |
| message_count | Long | Total messages |
| message_user_count | Long | Agent messages |
| message_customer_count | Long | Customer messages |
| single_conversation_max_count | Long | Max messages per conversation |
| single_conversation_avg_count | Long | Avg messages per conversation |
| conversation_max_duration | Double | Max conversation duration |
| conversation_avg_duration | Double | Avg conversation duration |
| intera_count | Long | Interactions handled |
| first_response_count | Long | First response count |
| first_response_duration | Double | First response duration |
| first_response_rate | Double | First response rate |
| response_count | Long | Response count |
| response_duration | Long | Response duration |
| response_rate | Double | Response rate |
| country | String | Country |

#### Response Example
```json
{
    "code": 0,
    "message": null,
    "traceId": "ee0e74276ff14dd58c43512c92ed9958.315.17223186559662193",
    "total": 19,
    "page_number": 1,
    "page_size": 10,
    "list": [
        {
            "id": 1310899,
            "user_id": 123445,
            "user_name": "",
            "user_email": "",
            "user_group_id": 0,
            "user_group_name": "",
            "created_at": "2024-07-26",
            "conversation_count": 0,
            "conversation_end_count": 1,
            "message_count": 0,
            "message_user_count": 0,
            "message_customer_count": 0,
            "single_conversation_max_count": 1,
            "single_conversation_avg_count": 1,
            "conversation_max_duration": 1216047.00,
            "conversation_avg_duration": 1216047.00,
            "conversation_first_response_avg_duration": 1216047.00,
            "intera_count": 0,
            "first_response_count": 0,
            "first_response_duration": 0,
            "first_response_rate": 0,
            "response_count": 0,
            "response_duration": 0,
            "response_rate": 0,
            "country": "CHINA"
        }
    ],
    "ext": null,
    "empty": false,
    "notEmpty": true,
    "totalPages": 19
}
```
