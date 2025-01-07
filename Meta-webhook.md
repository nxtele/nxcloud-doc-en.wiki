# Message Callback Service
For the provided webhook address, push Meta business-related information (currently supports pushing [Message Replies](#message-replies))

## Message Replies
When end users respond to customer-sent messages, the end user's reply content is pushed (currently only supports user replies to sent messages)
- URL: `/api/meta/callback/msg`
- Method: `POST`
- Content-Type: `application/json`

### Reply Parameters

- body parameters:

| Parameter Name | Type | Description |
|---------------|------|-------------|
| object | String | Message source platform (messenger/instagram) |
| entry | Array | Message content array |

- entry parameters:

| Parameter Name | Type | Description |
|---------------|------|-------------|
| time | Long | Message timestamp |
| id | String | Page ID |
| messaging | Array | Message details array |

- messaging parameters:

| Parameter Name | Type | Description |
|---------------|------|-------------|
| sender | Object | Sender information |
| recipient | Object | Recipient information |
| timestamp | Long | Message sending timestamp |
| message | Object | Message content |

- message parameters:

| Parameter Name | Type | Description |
|---------------|------|-------------|
| mid | String | Message unique ID |
| text | String | Text message content (present for text messages) |
| attachments | Array | Media message content (present for media messages) |

### Message Reply Examples
#### Text Message
```json
{
    "object": "messenger",
    "entry": [{
        "time": 1234567890123,
        "id": "your_page_id",
        "messaging": [{
            "sender": {
                "id": "sender_user_id"
            },
            "recipient": {
                "id": "recipient_page_id"
            },
            "timestamp": 1234567890123,
            "message": {
                "mid": "message_id",
                "text": "Text message content sent by user"
            }
        }]
    }]
}
```

#### GIF Message
```json
{
    "object": "messenger",
    "entry": [{
        "time": 1234567890123,
        "id": "your_page_id",
        "messaging": [{
            "sender": {
                "id": "sender_user_id"
            },
            "recipient": {
                "id": "recipient_page_id"
            },
            "timestamp": 1234567890123,
            "message": {
                "mid": "message_id",
                "attachments": [{
                    "type": "gif",
                    "payload": {
                        "url": "gif_media_url"
                    }
                }]
            }
        }]
    }]
}
```