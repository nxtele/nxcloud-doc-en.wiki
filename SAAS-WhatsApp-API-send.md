# Send Message
Initiate WhatsApp message sending via API.
- URL: `https://api-hk.nxlink.ai/saas/wa/send`
- Method: `POST`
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

### Body Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| tenant_id | Long | Yes | 1 | Tenant ID |
| appkey | String | Yes | pem28kje | Application appkey |
| business_phone | String | Yes | 86158xxxx1795 | WhatsApp sender number with country code |
| messaging_product | String | Yes | whatsapp | Must be "whatsapp" |
| recipient_type | String | Yes | individual | Must be "individual" |
| to | String | Yes | 86158xxxx1795 | Recipient WhatsApp number with country code |
| type | String | Yes | template | Supported type: template |
| template | JsonObject | Yes | - | Template content, required when type=template |

#### Template Message Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| template | JsonObject | Yes | - | Template content |

- template object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| name | String | Yes | - | Template name |
| language | JsonObject | Yes | - | Template language |
| components | array[component] | No | - | Component variable list |

- language object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| code | String | Yes | - | Language code |
| policy | String | Yes | - | Fixed value: deterministic |

- component object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| type | String | Yes | - | Component type: header, body, button |
| parameters | array[parameter] | No | - | Parameters list |

- parameter object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| type | String | Yes | - | For header: image; for body: text; for button URL: text; for COPY_CODE: coupon_code |
| sub_type | String | No | - | Button type when component type=button: URL, COPY_CODE |
| text | String | No | - | Required when type=text |
| image | JsonObject | No | - | Required when type=image |
| coupon_code | String | No | - | Required when type=coupon_code |

- image object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| link | String | Yes | - | Image URL (HTTP/HTTPS) |

- component additional:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| index | int | No | - | Required when type=button and sub_type=URL with variables in URL; must match template position |

## Request Examples

### Template Message Example
Template Message 1 (template variables)
![template-1](https://user-images.githubusercontent.com/38368633/229672634-ffae93c0-f9e0-475e-a710-9873262d0af8.png)
```json
{
    "tenant_id" : 1,
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
        "name": "text_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "image",
                        "image": {
                            "link": "https://imglink"
                        }
                    }
                ]
            },
            {
                "type": "body",
                "parameters": [
                    {"type": "text", "text": "David"},
                    {"type": "text", "text": "China"}
                ]
            }
        ]
    }
}
```

Template Message 2 (button variables)
![template-2](https://github.com/user-attachments/assets/9e807632-4029-4e7a-afd4-4344f8c2bd1e)
```json
{
    "tenant_id": 1,
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
        "name": "test_00045",
        "language": {
            "code": "pt_BR",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "button",
                "sub_type": "url",
                "index": 0,
                "parameters": [
                    {
                        "type": "text",
                        "text": "85xxxx"
                    }
                ]
            },
            {
                "type": "button",
                "sub_type": "url",
                "index": 1,
                "parameters": [
                    {
                        "type": "text",
                        "text": "Firstxxxx"
                    }
                ]
            }
        ]
    }
}
```

Template Message 3
```json
{
  "tenant_id": 123,
  "appkey": "8exxxxyos",
  "business_phone": "852xxxx867",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx759",
  "type": "template",
  "template": {
    "name": "template_name",
    "language": {
      "code": "en_US",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "David"
          },
          {
            "type": "text",
            "text": "China"
          },
          {
            "type": "text",
            "text": "China"
          },
          {
            "type": "text",
            "text": "86138XXX"
          }
        ]
      }
    ]
  }
}
```

## Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| code | Integer | Result code |
| data | JsonObject | Result data |
| message | String | Message |
| traceId | String | Trace ID |

### data object

| Parameter | Type | Description |
| --- | --- | --- |
| message_id | String | Message ID |

## Response Example

```json
{
    "code": 0,
    "message": "",
    "data": {
        "message_id": "xxxx"
    },
    "traceId": "xxxx"
}
```

## Language Codes

Language | Code | Language | Code | Language | Code
Afrikaans | af | Greek | el | Portuguese (BR) | pt_BR
Albanian | sq | Gujarati | gu | Portuguese (POR) | pt_PT
Arabic | ar | Hebrew | he | Punjabi | pa
Azerbaijani | az | Hindi | hi | Romanian | ro
Bengali | bn | Hungarian | hu | Russian | ru
Bulgarian | bg | Indonesian | id | Serbian | sr
Catalan | ca | Irish | ga | Slovak | sk
Chinese (CHN) | zh_CN | Italian | it | Slovenian | sl
Chinese (HKG) | zh_HK | Japanese | ja | Spanish | es
Chinese (TAI) | zh_TW | Kannada | kn | Spanish (ARG) | es_AR
Croatian | hr | Kazakh | kk | Spanish (SPA) | es_ES
Czech | cs | Korean | ko | Spanish (MEX) | es_MX
Danish | da | Lao | lo | Swahili | sw
Dutch | nl | Latvian | lv | Swedish | sv
English | en | Lithuanian | lt | Tamil | ta
English (UK) | en_GB | Macedonian | mk | Telugu | te
English (US) | en_US | Malay | ms | Thai | th
Estonian | et | Marathi | mr | Turkish | tr
Filipino | fil | Norwegian | nb | Ukrainian | uk
Finnish | fi | Persian | fa | Urdu | ur
French | fr | Polish | pl | Uzbek | uz
German | de | Vietnamese | vi | - | -
