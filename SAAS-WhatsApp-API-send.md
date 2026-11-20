# Send WhatsApp Messages

Send existing standard templates or Direct Send (DS) messages through the same legacy endpoint. The sender and target environment must support the requested capability.

## Endpoint and Shared Authentication
- Hong Kong: `https://api-hk.nxlink.ai/saas/wa/send`
- Indonesia: `https://api-idn.nxlink.ai/saas/wa/send`
- Chile: `https://chl-api.nxlink.ai/saas/wa/send`
- Method: `POST`
- Content-Type: `application/json`
- Requires authentication: `Yes`

### Header Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| accessKey | String | Yes | fme2na3kdi3ki | User identity key |
| ts | String | Yes | 1655710885431 | Timestamp in milliseconds. Max allowed time drift is 60 seconds. |
| bizType | String | Yes | 2 | WhatsApp business type, fixed value "2" |
| action | String | Yes | mt | WhatsApp action, fixed value "mt" |
| sign | String | Yes | 6e9506557d1f289501d333ee2c365826 | Signature, see common auth rules |

### Signature Notes

Find AccessKey / AccessSecret under Third-party Integration → API Overview & Settings → API Authentication. Find appkey in the WhatsApp application card under Application Information. They are different credentials.

The default algorithm remains MD5 as defined in the common authentication rules. Construct the following UTF-8 string in this order and use its lowercase hexadecimal MD5 digest as sign. Sign the exact JSON body you send. Do not URL-encode it or change its whitespace, line breaks, field order, or content afterward.

```text
accessKey=<AccessKey>&action=mt&bizType=2&ts=<timestamp-in-milliseconds>&body=<raw-JSON-body>&accessSecret=<AccessSecret>
```

## Send WhatsApp Standard Template Messages

Omit category and set type=template to send an existing template by name, language, and variables. Existing recipient rules still apply: provide at least one of to or recipient; to takes precedence when both are supplied.

### Request Parameters

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| tenant_id | Long | Yes | 1 | Tenant ID |
| appkey | String | Yes | pem28kje | Application appkey |
| business_phone | String | Yes | 86158xxxx1795 | WhatsApp sender number with country code |
| messaging_product | String | Yes | whatsapp | Must be "whatsapp" |
| recipient_type | String | Yes | individual | Must be "individual" |
| to | String | No | 86158xxxx1795 | Recipient WhatsApp number with country code. You can include either to (phone number) or recipient (BSUID or parent BSUID) in the request. If both are included, to (phone number) takes precedence. |
| recipient | String | No | HK.73374xxxx5265 | Recipient BSUID, for example HK.73374xxxx5265. You can include either to (phone number) or recipient (BSUID or parent BSUID) in the request. If both are included, to (phone number) takes precedence. |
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
| type | String | Yes | - | For header: text, image, video, document; for body: text; for button URL: text; for COPY_CODE: coupon_code; for button with sub_type=flow: action |
| text | String | No | - | Required when type=text |
| image | JsonObject | No | - | Required when type=image |
| video | JsonObject | No | - | Video content for a template header when type=video; see video object below |
| document | JsonObject | No | - | Document content for a template header when type=document; see document object below |
| coupon_code | String | No | - | Required when type=coupon_code |
| action | JsonObject | No | - | Required when the button component has `sub_type=flow` and this parameter has `type=action`; see action object below |

- image object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| link | String | Yes | - | Image URL (HTTP/HTTPS) |

- video object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| link | String | Yes | https://example.com/video.mp4 | HTTP/HTTPS video URL; follows the same handling as image.link |

- document object:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| link | String | Yes | https://example.com/document.pdf | HTTP/HTTPS document URL; follows the same handling as image.link |
| filename | String | No | document.pdf | Document filename; may be omitted |

The image, video, and document objects support link only; media id is not supported. Marking link as required means a valid media request should provide a URL; it does not indicate new local required-field validation. Missing/null media objects, empty objects, and null/empty links follow the existing image sending behavior without falling back to template samples. Acceptance is determined downstream, and error handling remains unchanged.

- action object (Flow button only):

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| flow_token | String | Yes | customer-order-20261022-001 | Caller-generated correlation token. UUID is not required; length, format, uniqueness, and lifecycle are not validated. Valid values are passed through as-is without trimming. Missing, null, empty, or blank-only values return business code 23029 before external lookups. |

- component additional:

| Parameter | Type | Required | Example | Description |
| --- | --- | --- | --- | --- |
| sub_type | String | Required for a supplied button component | url, COPY_CODE, flow | A component-level field alongside type and index, not a field inside a parameters item. Use `flow` for Flow buttons (case-insensitive). |
| index | Integer | Required for Flow; optional for other buttons as needed | 0 | Zero-based position by the template buttons order (first button = 0, second = 1, and so on). For Flow, the platform only checks that index is present and `>= 0`; it does **not** verify the index against the template. A wrong position may still pass local validation but fail downstream at Meta (observed: `131009 Components sub_type invalid`). |

Local validation is added only when a component explicitly sets `sub_type=flow` (case-insensitive): `type` must be `button`; `index` is required and `>= 0`; `parameters` must be non-empty, every item non-null with `type=action`; `action` and `action.flow_token` are required, and the token must not be null, empty, or whitespace-only. Failures return business code `23029` before number-config, customer, or send lookups. Non-Flow components are unchanged. The platform does not auto-generate tokens, detect Flow bindings on the template, append Flow components, or rewrite caller-provided index / type / sub_type / flow_token (valid values are passed through as-is, without trimming). Valid Flow fields are passed through the existing `template.components` structure.

### Request Examples

#### Standard Template Message Example
Template Message 1 (template variables)
![template-1](https://github.com/user-attachments/assets/47df0404-7c8d-4fed-b341-e2ea47b1857a)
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
![template-2](https://github.com/user-attachments/assets/1263bc58-cdf1-4188-8db6-71aecd8850bd)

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

#### Video Template Message

The following is a complete request body. Use the authentication headers described above. Replace the tenant, app key, sender, recipient, template name, language, and media URL with actual values. The template and any other component parameters should correspond to the template being sent.

```json
{
    "tenant_id": 1,
    "appkey": "YOUR_APP_KEY",
    "business_phone": "YOUR_BUSINESS_PHONE",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "RECIPIENT_PHONE",
    "type": "template",
    "template": {
        "name": "video_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "video",
                        "video": {
                            "link": "https://example.com/video.mp4"
                        }
                    }
                ]
            }
        ]
    }
}
```

#### Document Template Message

The following is a complete request body using the same authentication and placeholder replacement rules. The filename is optional; remove the field to omit it.

```json
{
    "tenant_id": 1,
    "appkey": "YOUR_APP_KEY",
    "business_phone": "YOUR_BUSINESS_PHONE",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "RECIPIENT_PHONE",
    "type": "template",
    "template": {
        "name": "document_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "document",
                        "document": {
                            "link": "https://example.com/document.pdf",
                            "filename": "document.pdf"
                        }
                    }
                ]
            }
        ]
    }
}
```

#### Flow Template Message

Pass Flow button parameters inside ordinary template `components`. Provide the real button `index` by the template buttons order (starting at 0) and your own `flow_token`; the platform passes them through the existing components structure and does not add a top-level token field. The example below includes an image header with the **Flow button as the first button (`index=0`)**; change the index if Flow is later in the buttons list. Replace account, template, media URL, and token values as needed.

```json
{
    "tenant_id": 1,
    "appkey": "YOUR_APP_KEY",
    "business_phone": "YOUR_BUSINESS_PHONE",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "RECIPIENT_PHONE",
    "type": "template",
    "template": {
        "name": "image_flow_template",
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
                            "link": "https://example.com/image.png"
                        }
                    }
                ]
            },
            {
                "type": "button",
                "sub_type": "flow",
                "index": 0,
                "parameters": [
                    {
                        "type": "action",
                        "action": {
                            "flow_token": "customer-order-20261022-001"
                        }
                    }
                ]
            }
        ]
    }
}
```

## Send WhatsApp Direct Send (DS) Messages

DS uses the same endpoint, common authentication headers, and signature rules as existing templates, not X-API-Key. Submit complete content and NXCloud/Meta creates or reuses a remote auto-generated template to send it. You do not need to create a template in NXLINK. The auto-generated template is not saved to the NXLINK template library and cannot be sent by ordinary template ID.

### Request Parameters and Sending Modes

| Parameter | Type | Required when | Description |
| --- | --- | --- | --- |
| tenant_id | Long | Always | Must match the tenant that owns the signing credentials. Do not supply a separate tenant header |
| appkey | String | Always | Valid application appkey for this tenant and sender, not AccessKey |
| business_phone | String | Always | This tenant's WhatsApp sender number with country code |
| messaging_product | String | Optional | Must be whatsapp if supplied; explicit inclusion is recommended |
| recipient_type | String | Optional | Must be individual if supplied; explicit inclusion is recommended |
| to | String | Exactly one of to/recipient | Recipient phone with country code; required for Authentication |
| recipient | String | Exactly one of to/recipient | Utility only. Upstream recipient identifier, not an NXLINK customer database ID |
| category | String | Sending DS | Lowercase utility or authentication; marketing is not supported |
| type | String | Always | Utility supports text and interactive; Authentication supports text only |
| text | Object | type=text | Contains only body, with the complete message of 1 to 1024 characters |
| interactive | Object | type=interactive | Utility only; see the structures below |
| ttl_seconds | Integer | Optional | Utility: 30 to 43200 seconds; Authentication: 30 to 900. Decimals and numeric strings are rejected |
| direct_send_config | Object | Optional, Utility only | If provided, contains only template_name: 1 to 512 lowercase letters, digits, or underscores |
| dr_webhook | String | Optional | HTTP/HTTPS status callback URL for this message, up to 700 characters. Blank values are treated as omitted |

Do not include the ordinary template object in a DS request or supply text and interactive together. Existing templates continue to use type=template without DS parameters. Do not send internal source, cus_message_id, WABA overrides, api_type, or unlisted fields; arbitrary JSON passthrough is not supported.

Unlike standard templates, DS requests must not contain both to and recipient. Authentication requires to; omit recipient and direct_send_config entirely, including null-valued fields. The caller provides the verification code in text.body; NXLINK does not generate it.

### Notification Messages (Utility)

Set category=utility. Text messages use type=text and text.body. Do not include text.preview_url, even when false.

Set type=interactive for interactive messages. The interactive object contains type, body, action, and optional header/footer:

| interactive.type | action structure | Limits |
| --- | --- | --- |
| button | buttons array; each item contains type=reply, reply.id, and reply.title | 1 to 3 buttons. id: 1 to 256 characters; title: 1 to 20. IDs and titles must each be unique |
| cta_url | name=cta_url; parameters contains display_text and an HTTP/HTTPS url | display_text: 1 to 20 characters |
| voice_call | name=voice_call; optional parameters contains display_text and ttl_minutes | display_text: 1 to 20 characters; ttl_minutes: integer from 1 to 43200. No footer or media header. Calling and the required account permissions must be enabled |

interactive.body.text must contain 1 to 1024 characters. Text headers and footers each have a 60-character limit. For button/cta_url, the header may be text, image, video, or document. A media object must contain exactly one of id or an HTTP/HTTPS link. Media headers and voice-call buttons depend on account access. Mixed CTA/reply button structures are not accepted by this endpoint.

### Identity Verification Messages (Authentication)

Set category=authentication. Only type=text with text.body is supported. Supply a phone number in to; do not send recipient, interactive, or direct_send_config. There is no separate otp/code field. Do not reuse parameters from a different OTP endpoint.

The sender must have access to Authentication. Utility access does not imply Authentication access. The upstream platform and WhatsApp client determine the final presentation.

### Expiration

If ttl_seconds is omitted, the upstream default applies; NXLINK does not supply a local default. Explicit values must fall within the ranges above. An accepted request can still fail asynchronously because of expiration, account access, or content rules. Check the status callback for the outcome.

### Request Examples

#### Notification (Utility) Text Example

This is a complete request body. Replace the tenant, appkey, sender, and recipient. Sign the exact JSON string you will send.

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "text",
  "ttl_seconds": 300,
  "text": {"body": "Your requested order update is ready."},
  "dr_webhook": "https://example.com/webhook"
}
```

#### Identity Verification (Authentication) Text Example

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "authentication",
  "type": "text",
  "ttl_seconds": 600,
  "text": {"body": "Your verification code is 123456."}
}
```

#### Notification (Utility) Reply Button Example

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {"text": "Your order update is ready. Confirm receipt?"},
    "action": {
      "buttons": [
        {"type": "reply", "reply": {"id": "order_received", "title": "Received"}}
      ]
    }
  }
}
```

#### Notification (Utility) URL Button Example

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "cta_url",
    "body": {
      "text": "Your requested order update is ready."
    },
    "action": {
      "name": "cta_url",
      "parameters": {
        "display_text": "View order",
        "url": "https://example.com/orders/123"
      }
    }
  }
}
```

#### Notification (Utility) Call Button Example

WhatsApp Calling and the required account permissions must be enabled first. Displaying the button does not guarantee a connected call; the outcome also depends on account configuration and client support.

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "ttl_seconds": 300,
  "interactive": {
    "type": "voice_call",
    "body": {
      "text": "You can call us about your requested update."
    },
    "action": {
      "name": "voice_call",
      "parameters": {
        "display_text": "Call us",
        "ttl_minutes": 60
      }
    }
  }
}
```

#### Notification (Utility) Media Header Example

This example uses a video header with a reply button. Use image, video, or document for the corresponding header type. A media object must contain exactly one of id or link; extra fields such as filename and caption are not allowed. These DS rules do not replace the standard-template media parameters above.

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "header": {
      "type": "video",
      "video": {
        "link": "https://example.com/video.mp4"
      }
    },
    "body": {
      "text": "Your requested video confirmation is ready."
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "video_received",
            "title": "Video received"
          }
        }
      ]
    }
  }
}
```


## Responses and Callbacks

### Direct Send Responses, Callbacks, and Retries

code=0 means the submission was accepted, not that it is sent, delivered, or read. The DS data.message_id is an NXLINK business correlation ID, not necessarily a wamid. Do not replace it with a remote template ID.

Explicit rejections return a business error. Code 24060 indicates an invalid DS request. Code 24061 means the submission outcome is unknown, not confirmed failure. The response retains the correlation ID, and subsequent status callbacks continue to update the record:

```json
{
  "code": 24061,
  "message": "Direct Send submission outcome is unknown; await the status callback",
  "data": {
    "message_id": "NX_AI_SOURCE_DS-example",
    "status": "send_unknown"
  },
  "traceId": "<TRACE_ID>"
}
```

Callbacks use the existing WhatsApp Webhook structure and authentication/subscription conventions. The request's dr_webhook takes priority. If omitted, the service uses the tenant's Webhook under Third-party Integration → API Overview & Settings → Application Information → the WhatsApp application card. If neither is configured, no external HTTP status notification is sent, but internal status processing continues.

NXLINK does not automatically resubmit DS requests with uncertain outcomes. Repeating a request may send another message. Remote auto-template reuse does not prevent duplicate sends. After a timeout or code 24061, check callbacks instead of automatically resending. If callbacks are not configured, ask support to investigate using message_id/traceId.

Sending DS does not itself create, assign, or reopen a conversation under Interaction → Digital Channels. Customer replies follow the existing conversation flow.

For DS, dr_webhook takes priority for status notifications and button replies correlated with the original message. Plain-text replies continue through the existing inbound-message flow and do not automatically inherit a DS message-specific dr_webhook. URL clicks and calls are not reply-button responses and do not produce the same button-reply notification.

### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| code | Integer | Result code |
| data | JsonObject | Result data |
| message | String | Message |
| traceId | String | Trace ID |

### data object

| Parameter | Type | Description |
| --- | --- | --- |
| message_id | String | Message ID; DS returns an NXLINK correlation ID, not necessarily a wamid |
| status | String | send_unknown when the DS submission outcome is unknown; not guaranteed in a successful response |

### Standard Template Success Response Example

```json
{
    "code": 0,
    "message": "",
    "data": {
        "message_id": "wamid.edcf691d49c04b939c8e3331f07f9cd1"
    },
    "traceId": "xxxx"
}
```

### Response Codes

code | message | solution
-- | -- | --
0 | Success | -
-1 | Failure | Contact support
1000~100X | Authentication failed | See authentication section
21058 | Parameter error | tenant_id required
21059 | Parameter error | app_key required
21060 | Parameter error | business_phone required
21061 | Parameter error | Standard templates require at least one of to or recipient
21062 | Parameter error | Standard templates require type=template; see 24060 for DS validation errors
21063 | Parameter error | template required
22020 | Business error | Customer does not exist
22041 | Business error | Cloud platform send failed
22042 | Business error | WhatsApp send failed
22049 | Business error | business_phone={0} not found
22089 | Business error | Number unavailable (No Core App)
22090 | Business error | Invalid number
22091 | Business error | Not a WhatsApp user
22092 | Business error | Language pack not found: {0}
22093 | Business error | Template not found
22123 | Business error | Recipient phone error
22124 | Business error | App does not exist / unavailable
22122 | Business error | No country price for the app
22125 | Business error | Insufficient balance
22126 | Business error | WhatsApp number not bound to app
22141 | Business error | WhatsApp send failed, see message field
23025 | Business error | Template not found or low quality
23029 | Parameter error | Invalid Flow button parameters: when sub_type=flow, require type=button, index>=0, non-empty parameters with type=action, and a non-blank action.flow_token
24060 | Invalid DS request | Check category, message structure, recipient rules, and field limits
24061 | DS submission outcome unknown | Check callbacks using message_id and traceId; do not resend automatically

## Appendix: Supported Languages for Standard Templates

| Language | Code | Language | Code | Language | Code |
|---|---|---|---|---|---|
| Afrikaans | af | Greek | el | Portuguese (BR) | pt_BR |
| Albanian | sq | Gujarati | gu | Portuguese (POR) | pt_PT |
| Arabic | ar | Hebrew | he | Punjabi | pa |
| Azerbaijani | az | Hindi | hi | Romanian | ro |
| Bengali | bn | Hungarian | hu | Russian | ru |
| Bulgarian | bg | Indonesian | id | Serbian | sr |
| Catalan | ca | Irish | ga | Slovak | sk |
| Chinese (CHN) | zh_CN | Italian | it | Slovenian | sl |
| Chinese (HKG) | zh_HK | Japanese | ja | Spanish | es |
| Chinese (TAI) | zh_TW | Kannada | kn | Spanish (ARG) | es_AR |
| Croatian | hr | Kazakh | kk | Spanish (SPA) | es_ES |
| Czech | cs | Korean | ko | Spanish (MEX) | es_MX |
| Danish | da | Lao | lo | Swahili | sw |
| Dutch | nl | Latvian | lv | Swedish | sv |
| English | en | Lithuanian | lt | Tamil | ta |
| English (UK) | en_GB | Macedonian | mk | Telugu | te |
| English (US) | en_US | Malay | ms | Thai | th |
| Estonian | et | Marathi | mr | Turkish | tr |
| Filipino | fil | Norwegian | nb | Ukrainian | uk |
| Finnish | fi | Persian | fa | Urdu | ur |
| French | fr | Polish | pl | Uzbek | uz |
| German | de | Vietnamese | vi | - | - |
