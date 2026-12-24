# 🚀 Sending Messages

The **Sending Messages** feature provides a comprehensive API for delivering traditional text messages, binary data messages, and multimedia (MMS) messages. This guide covers the API structure, request parameters, message processing flow, and best practices for reliable message delivery across different scenarios and priorities.

## 📱 Message Types

 SMSGate supports three main message types: text messages, data messages, and MMS messages, each with specific characteristics and use cases.

<div class="grid cards" style="width:100%" markdown>

- :material-message-text: **Text Messages**
    - Standard SMS text content
    - Auto-split for messages >160 chars
    - Supports Unicode characters

- :material-database: **Data Messages**
    - Binary data transmission
    - Base64 encoded content
    - Port-based delivery

- :material-multimedia: **MMS Messages**
    - Multimedia attachments (images, video, audio)
    - Optional subject and text body
    - See [MMS Support](./mms.md) for details and SDK examples

</div>

## ❌ Cancelling Messages

Cancelling allows you to abort a pending message before the device processes it. This is useful for scheduled messages or when you need to retract a message that hasn't been sent yet.

### Cancellation Flow

1. **Request cancellation**: `DELETE /3rdparty/v1/messages/{id}` with `messages:cancel` scope
2. **Server transition**: Message state changes from `Pending` → `Cancelling`
3. **Device notification**: Server sends a push/SSE event to the device
4. **Device confirmation**: Device marks the message as `Cancelled` (or sends it if already processed)

!!! note "Two-Phase Cancellation"
    If the device has already started sending the message, it will transition to `Sent`/`Delivered`/`Failed` instead of `Cancelled`. The cancellation only takes effect while the message is still `Pending`.

### Example

```bash
curl -X DELETE "https://api.sms-gate.app/3rdparty/v1/messages/zXDYfTmTVf3iMd16zzdBj" \
  -u "username:password"
```

### Response

If the message was successfully marked for cancellation:

```json
{
  "id": "zXDYfTmTVf3iMd16zzdBj",
  "state": "Cancelling"
}
```

If the message was not in `Pending` state, the API returns `409 Conflict` with an error message. A message that does not exist returns `404 Not Found`.

## 📤 API Request Structure

=== "Text Message"
    ```http title="Text Message Request Example"
    POST /3rdparty/v1/messages?skipPhoneValidation=true&deviceActiveWithin=12
    Content-Type: application/json
    Authorization: Basic <credentials>

    {
        "textMessage": {
            "text": "Your OTP is 1234"
        },
        "deviceId": "yVULogr4Y1ksRfnos1Dsw",
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100
    }
    ```

=== "Data Message (v1.40.0+)"
    ```http title="Data Message Request Example"
    POST /3rdparty/v1/messages?skipPhoneValidation=true&deviceActiveWithin=12
    Content-Type: application/json
    Authorization: Basic <credentials>

    {
        "dataMessage": {
            "data": "SGVsbG8gRGF0YSBXb3JsZCE=",
            "port": 53739
        },
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100
    }
    ```

=== "MMS Message"
    ```http title="MMS Message Request Example"
    POST /3rdparty/v1/messages?skipPhoneValidation=true&deviceActiveWithin=12
    Content-Type: application/json
    Authorization: Basic <credentials>

    {
        "mmsMessage": {
            "subject": "Hello",
            "text": "World",
            "attachments": [
                {
                    "contentType": "image/png",
                    "name": "picture.png",
                    "data": "BASE64DATA"
                }
            ]
        },
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100
    }
    ```

=== "Legacy Text Message (Deprecated)"
    ```http title="Legacy Message Request Example"
    POST /3rdparty/v1/messages
    Content-Type: application/json
    Authorization: Basic <credentials>

    {
        "id": "custom-id-123",
        "message": "Your OTP is 1234",
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "withDeliveryReport": true,
        "priority": 100,
        "isEncrypted": false
    }
    ```

### Query Parameters

| Parameter             | Type    | Description                                                      | Default | Example |
| --------------------- | ------- | ---------------------------------------------------------------- | ------- | ------- |
| `skipPhoneValidation` | boolean | Disable E.164 phone-number validation                            | `false` | `true`  |
| `deviceActiveWithin`  | integer | Only target devices active within the last *N* hours (`0` = off) | `0`     | `12`    |

### Request Fields

| Parameter                              | Type               | Description                                                      | Default                                      | Example                                 |
| -------------------------------------- | ------------------ | ---------------------------------------------------------------- | -------------------------------------------- | --------------------------------------- |
| `id`                                   | string             | :material-identifier: Optional unique message ID                 | auto-generated                               | "order-1234"                            |
| `deviceId`                             | string             | :material-target: Device ID                                      | `null`                                       | "dev_abc123"                            |
| `textMessage`                          | object             | Text message content                                             | `null`                                       | `{ "text": "Hello" }`                   |
| `textMessage.text`                     | string             | :material-message-text: Text content (auto-split if >160 chars)  | **required**                                 | "Hello World"                           |
| `dataMessage`                          | object             | Data message content                                             | `null`                                       | `{ "data": "SGVsbG8=", "port": 53739 }` |
| `dataMessage.data`                     | string             | :material-database: Base64-encoded data                          | **required**                                 | "SGVsbG8="                              |
| `dataMessage.port`                     | integer            | :material-usb-c-port: Destination port (0-65535)                 | **required**                                 | `53739`                                 |
| `mmsMessage`                           | object             | MMS message content (subject, text, attachments)                 | `null`                                       | see below                               |
| `mmsMessage.subject`                   | string             | MMS subject line                                                 | `null`                                       | "Hello"                                 |
| `mmsMessage.text`                      | string             | Text body (non-empty `text` or >= 1 attachment required)         | `null`                                       | "World"                                 |
| `mmsMessage.attachments`               | array              | Base64 attachments; omitted from the wire when empty             | `null`                                       | see below                               |
| `mmsMessage.attachments[].contentType` | string             | MIME type (no allowlist enforced)                                | **required**                                 | "image/png"                             |
| `mmsMessage.attachments[].data`        | string             | Base64-encoded attachment content                                | **required**                                 | "BASE64DATA"                            |
| `mmsMessage.attachments[].name`        | string             | Optional file name                                               | `null`                                       | "picture.png"                           |
| `phoneNumbers`                         | array              | :material-phone: Recipient numbers                               | **required**                                 | `["+1234567890"]`                       |
| `simNumber`                            | integer            | :material-sim: SIM card selection (1-3)                          | [see here](./multi-sim.md#sim-card-rotation) | `1`                                     |
| `ttl`/`validUntil`                     | integer/RFC3339    | :material-clock-alert: Message expiration (mutually exclusive)   | never                                        | `3600` or `"2026-12-31T23:59:59Z"`      |
| `scheduleAt`                           | RFC3339            | :material-calendar-clock: Schedule message for future delivery   | `null` (send immediately)                    | `"2026-12-31T09:00:00Z"`                |
| `withDeliveryReport`                   | boolean            | :material-checkbox-marked: Delivery confirmation                 | `true`                                       | `true`                                  |
| `priority`                             | integer (-128-127) | :material-priority-high: Send priority (-128 to 127)             | `0`                                          | `100`                                   |
| `isEncrypted`                          | boolean            | :material-lock: [Message is encrypted](../privacy/encryption.md) | `false`                                      | `true`                                  |

!!! warning "Mutual Exclusivity"
    Only one of `textMessage`, `dataMessage`, `mmsMessage`, or the deprecated `message` field may be specified per request. Combining an MMS payload with a non-empty legacy `message`, `textMessage`, or `dataMessage` is rejected with HTTP 400.

!!! info "Additional Notes"
    - Phone numbers must be **E.164-compatible**—except when **the message is encrypted** or `skipPhoneValidation=true`
    - `ttl` and `validUntil` are mutually exclusive
    - `scheduleAt` must be in the future (UTC timestamp)
    - `scheduleAt` must be ≤ `validUntil` if both are specified
    - Priorities ≥100 are expedited but may still be subject to delay
    - Data messages require app v1.40.0+ and server v1.24.0+
    - Scheduled messages require app v1.41.0+ and server v1.25.0+
    - MMS messages require a non-empty `text` or at least one attachment; attachment `data` is base64-encoded
    - MMS delivery status arrives via the `message:sent`/`message:failed`/`message:cancelled` webhooks (legacy `sms:*` names are deprecated but still emitted); there are no `mms:*` outbound events and no `Delivered` state for MMS

## 💻 Code Examples

### Text Message

Send `Your OTP is 1234` to `+1234567890` without phone number validation via device with ID `yVULogr4Y1ksRfnos1Dsw` if it was active within the last 12 hours. Skip phone number validation and expire the message after 1 hour. Use SIM card slot #1 and set priority to 100 to expedite processing.

=== "cURL"
    ```bash title="Send Text Message using cURL"
    curl -X POST "https://api.sms-gate.app/3rdparty/v1/messages?skipPhoneValidation=true&deviceActiveWithin=12" \
      -u "username:password" \
      --json '{
        "textMessage": {
          "text": "Your OTP is 1234"
        },
        "deviceId": "yVULogr4Y1ksRfnos1Dsw",
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100
      }'
    ```

=== "Python"
    ```python title="Send Text Message using Python"
    import requests
    from requests.auth import HTTPBasicAuth

    url = "https://api.sms-gate.app/3rdparty/v1/messages"
    params = {"skipPhoneValidation": True, "deviceActiveWithin": 12}

    payload = {
        "textMessage": {"text": "Your OTP is 1234"},
        "deviceId": "yVULogr4Y1ksRfnos1Dsw",
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100,
    }

    headers = {
        "Content-Type": "application/json",
    }

    response = requests.post(
        url,
        params=params,
        json=payload,
        headers=headers,
        auth=HTTPBasicAuth("username", "password"),
    )
    print(response.json())
    ```

=== "JavaScript"
    ```javascript title="Send Text Message using JavaScript"
    const axios = require('axios');

    const url = 'https://api.sms-gate.app/3rdparty/v1/messages';
    const params = {
        skipPhoneValidation: true,
        deviceActiveWithin: 12
    };

    const payload = {
        textMessage: {
            text: 'Your OTP is 1234'
        },
        deviceId: 'yVULogr4Y1ksRfnos1Dsw',
        phoneNumbers: ['+1234567890'],
        simNumber: 1,
        ttl: 3600,
        priority: 100
    };

    const headers = {
        'Content-Type': 'application/json',
    };

    axios.post(url, payload, {
        params,
        headers,
        auth: { username: 'username', password: 'password' }
    })
    ```

### Data Message

Send `SGVsbG8gRGF0YSBXb3JsZCE=` (base64-encoded `Hello Data World!`) to `+1234567890` without phone number validation and expire the message after 1 hour. Use SIM card slot #1 and set priority to 100 to bypass device-side rate limiting/delays.

=== "cURL"
    ```bash title="Send Data Message using cURL"
    curl -X POST "https://api.sms-gate.app/3rdparty/v1/messages?skipPhoneValidation=true&deviceActiveWithin=12" \
      -u "username:password" \
      --json '{
        "dataMessage": {
          "data": "SGVsbG8gRGF0YSBXb3JsZCE=",
          "port": 53739
        },
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100
      }'
    ```

=== "Python"
    ```python title="Send Data Message using Python"
    import base64

    import requests
    from requests.auth import HTTPBasicAuth

    url = "https://api.sms-gate.app/3rdparty/v1/messages"
    params = {"skipPhoneValidation": True, "deviceActiveWithin": 12}

    # Sample data: "Hello Data World!" encoded as base64
    message_data = base64.b64encode(b"Hello Data World!").decode("ascii")

    payload = {
        "dataMessage": {"data": message_data, "port": 53739},
        "phoneNumbers": ["+1234567890"],
        "simNumber": 1,
        "ttl": 3600,
        "priority": 100,
    }

    headers = {
        "Content-Type": "application/json",
    }

    response = requests.post(
        url,
        params=params,
        json=payload,
        headers=headers,
        auth=HTTPBasicAuth("username", "password"),
    )
    print(response.json())
    ```

=== "JavaScript"
    ```javascript title="Send Data Message using JavaScript"
    const axios = require('axios');

    const url = 'https://api.sms-gate.app/3rdparty/v1/messages';
    const params = {
        skipPhoneValidation: true,
        deviceActiveWithin: 12
    };

    // Sample data: "Hello Data World!" encoded as base64
    const messageData = Buffer.from('Hello Data World!', 'utf8').toString('base64');

    const payload = {
        dataMessage: {
            data: messageData,
            port: 53739
        },
        phoneNumbers: ['+1234567890'],
        simNumber: 1,
        ttl: 3600,
        priority: 100
    };

    const headers = {
        'Content-Type': 'application/json',
    };

    axios.post(url, payload, {
        params,
        headers,
        auth: { username: 'username', password: 'password' }
    })
    ```

### MMS Message

Send a multimedia message with a subject, a text body, and one base64-encoded attachment to `+1234567890`. See [MMS Support](./mms.md) for the complete wire format and examples for all official SDKs (Go, TypeScript, Python, PHP, Rust).

=== "cURL"
    ```bash title="Send MMS Message using cURL"
    curl -X POST "https://api.sms-gate.app/3rdparty/v1/messages" \
      -u "username:password" \
      --json '{
        "mmsMessage": {
          "subject": "Hello",
          "text": "World",
          "attachments": [
            {
              "contentType": "image/png",
              "name": "picture.png",
              "data": "BASE64DATA"
            }
          ]
        },
        "phoneNumbers": ["+1234567890"]
      }'
    ```

## 🏗️ Message Processing Stages

The steps apply to [Cloud](../getting-started/public-cloud-server.md) and [Private](../getting-started/private-server.md) modes. For [Local](../getting-started/local-server.md) mode, server-side step 2 is skipped.

1. **API Submission**  
    The external app makes a `POST` request to the `/messages` endpoint.

2. **Server Processing**  
    1. Validate payload.
    2. Add message to the queue.
    3. Send a push notification to the device.
    4. Provide messages to the device, sorted by priority, then by enqueue time (descending by default for LIFO; ascending if FIFO is configured).

3. **Device Handling**  
    1. Receive messages from the server.
    2. Add messages to the local queue with `Pending` state.
    3. Get messages one by one from the queue, sorted by priority, then by enqueue time (descending by default for LIFO; ascending if FIFO is configured).
    4. Apply limits/delays. Skip this step for messages with priority >= 100.
    5. Send SMS via Android SMS API and set the message status to `Processed`.

4. **Status Tracking**  
    Refer to the [Status Tracking](./status-tracking.md#message-lifecycle) guide to monitor the message status.

!!! tip "Best Practices"
    - **Batch Sending**:
        - Split large batches into small groups
        - Add delays between batches
        - Use priority ≥100 to bypass rate limits
    - **Message Handling**:
        - Use unique IDs for idempotency
        - Always set TTL values
        - Implement exponential backoff for retries
    - **Monitoring**:
        - Use webhooks for real-time status updates
        - Monitor for [`RESULT_ERROR_LIMIT_EXCEEDED` errors](../faq/errors.md#result_error_limit_exceeded-error-)

## ⚙️ Rate-Limiting and Delays

SMSGate provides mechanisms to control message sending rates and introduce delays between messages. These features help ensure reliable message delivery and compliance with carrier regulations. Configuration can be done through the app's user interface or programmatically via the API.

The primary way to manage rate-limiting and delays is through the app's user interface:

1. **Access Settings**:
    - Open the **Settings** tab within the app.
    - Navigate to **Messages**.

2. **Configure Delays**:
    - **Delay between messages**:
        - Specify a minimum and maximum time (in seconds) to introduce a random delay between sending messages.
        - This helps to simulate a more human-like sending pattern, reducing the likelihood of messages being flagged as spam.

3. **Set Rate Limits**:
    - **Limits**:
        - Specify the maximum number of messages that can be sent within a specified period (minute, hour, or day).
        - When the limit is reached, the app will pause sending messages until the limit period resets.

<figure markdown>
  ![Message Delays And Limits Settings](../assets/app-settings-messages-delays-limits.png){ width="400" align=center }
  <figcaption>Delays, seconds and Limits, period and messages count</figcaption>
</figure>

!!! note "Multiple Recipients"
    When a request includes multiple `phoneNumbers`, it is treated as a single logical message. Delay and rate‑limit evaluations occur once per request, not per recipient. On a single device, the SMS for all recipients are sent back‑to‑back within the same processing slot (not truly simultaneous).

## 🖥️ Server Queue Limits

The server implements queue limits to prevent devices from being overwhelmed with message processing tasks. These limits are enforced on the server side and apply to Cloud and Private Server deployments.

### How Queue Limits Work

Before enqueueing a message, the server checks if the device's queue has exceeded any configured limits. If limits are exceeded, the API returns **HTTP 503 Service Unavailable** with an error message indicating which limit was exceeded.

### Limit Types

| Limit Type          | Description                                             |
| ------------------- | ------------------------------------------------------- |
| **Max Pending**     | Maximum number of pending messages in a device's queue  |
| **Max Pending Age** | Maximum age of pending messages before they're rejected |
| **Max Failed**      | Maximum number of failed messages in a time window      |

### Server Type Differences

=== "Public Cloud"
    For Public Cloud deployments, the system enforces **automatic queue management** with a fixed 24-hour limit:

    - **Max Pending Age**: Automatically set to **24 hours** - messages pending longer than 24h are rejected
    - **Other Limits**: Not configurable - unlimited

    This automatic limit protects the shared infrastructure from devices with stale pending messages.

=== "Private Server"
    For self-hosted Private Server deployments, **all queue limits are configurable**. See [Private Server Documentation](./private-server.md#message-queue-limits) for configuration details.

### Error Response

When queue limits are exceeded, the API returns:

```json
{
  "error": "QueueLimitExceeded",
  "message": "queue limits exceeded: <reason>"
}
```

Common reasons:
- `too many pending messages: X / Y` - Device queue has too many pending messages
- `too old pending message: <timestamp>` - Oldest pending message exceeds the configured age limit
- `too many failed messages` - All recent messages have failed

### Best Practices

1. **Use Message TTL**: Always set `ttl` or `validUntil` to prevent messages from queuing indefinitely
2. **Monitor Queue Status**: Check device status to see pending message count
3. **Configure Appropriate Limits**: For Private servers, tune limits based on your device capacity

## ⚡ Message Priority

Control message processing order using the `priority` field. Higher priority messages are processed first.

| Level  | Range      | Description                            |
| ------ | ---------- | -------------------------------------- |
| High   | 100 to 127 | Highest priority, bypasses rate limits |
| Normal | 0 to 99    | Standard processing (default)          |
| Low    | -128 to -1 | Low priority                           |

!!! note Priority-Aware Throttling
    High-priority messages use intelligent throttling that prevents message bursts while maintaining urgency for truly high-priority messages.

    Standard rate limits and delays apply based on priority comparison with the previously sent message:

    - **Skip delays**: High-priority messages skip delays ONLY when they have higher priority than the last sent message
    - **Apply delays**: Standard rate limits apply when:
        - Message is not expedited (priority < 100)
        - Message is expedited but previous message had equal or higher priority

!!! note "Equal Priority Handling"
    When messages share the same `priority` value, the processing order can be configured. By default, messages are processed in **LIFO order** (Last-In-First-Out), but **FIFO order** (First-In-First-Out) can be chosen in the application settings.

!!! tip "Use Cases"
    - :material-run-fast: **High** – time-sensitive messages (OTPs, alerts)
    - :material-walk: **Normal** – routine communications (notifications, reminders)
    - :material-timer-sand: **Low** – non-urgent bulk traffic (marketing, backups)

## ⏰ Scheduled Messages

Schedule message delivery for a specific future time using the `scheduleAt` field. The message will be queued immediately but held until the specified timestamp before being sent.

### Overview

When you specify a future timestamp in the `scheduleAt` field:
1. The message is validated and stored in the queue immediately
2. The server orders scheduled messages by their scheduled time
3. The device receives the message but withholds sending until the scheduled time arrives

### Use Cases

- **Appointment Reminders**: Send reminders at a specific time before appointments
- **Timezone-Aware Notifications**: Schedule messages to arrive at optimal times across different timezones
- **Compliance**: Ensure messages are sent during permitted time windows

### API Usage

=== "Schedule a Message"
    ```bash title="Schedule a message for future delivery"
    curl -X POST "https://api.sms-gate.app/3rdparty/v1/messages" \
      -u "username:password" \
      --json '{
        "textMessage": {
          "text": "Your appointment is tomorrow at 10 AM"
        },
        "phoneNumbers": ["+1234567890"],
        "scheduleAt": "2026-12-31T09:00:00Z"
      }'
    ```

=== "Schedule with Expiration"
    ```bash title="Schedule with validUntil - message expires if not sent in time"
    curl -X POST "https://api.sms-gate.app/3rdparty/v1/messages" \
      -u "username:password" \
      --json '{
        "textMessage": {
          "text": "Time-sensitive reminder"
        },
        "phoneNumbers": ["+1234567890"],
        "scheduleAt": "2026-12-31T09:00:00Z",
        "validUntil": "2026-12-31T12:00:00Z"
      }'
    ```

### Field Constraints

| Constraint                         | Rule                                                          |
| ---------------------------------- | ------------------------------------------------------------- |
| `scheduleAt` must be in the future | Rejected if timestamp is in the past or equal to current time |
| `scheduleAt` ≤ `validUntil`        | Required when both fields are specified                       |
| Timezone                           | All timestamps must be in UTC (RFC3339 format)                |

### Best Practices

- **Always set `validUntil`**: If the scheduled time passes without delivery (e.g., device offline), the message will expire
- **Account for timezones**: All timestamps are UTC—convert from local time before sending
- **Use appropriate scheduling**: For very short delays (< 5 minutes), consider sending immediately with high `priority` instead of scheduling
- **Check device availability**: Ensure the target device will be online at the scheduled time

## 🕐 Working Hours

Control when messages are dispatched by defining an active time window. Messages queued outside this window are paused and automatically resume at the next window start.

### How It Works

When working hours are enabled:

1. Messages are only sent when the current time falls within the configured window
2. If the queue has pending messages when the window ends, delivery pauses
3. Sending automatically resumes at the next window start time
4. The check runs alongside rate limits — both must be satisfied before a message is sent

### Configuration

**Settings Path**: :gear: Settings → Messages → Working Hours

| Setting              | Description                                 | Default |
| -------------------- | ------------------------------------------- | ------- |
| Enable working hours | Toggle to activate the feature              | Off     |
| Start time           | Window opening time (HH:mm, 24-hour format) | 09:00   |
| End time             | Window closing time (HH:mm, 24-hour format) | 19:00   |

<figure markdown>
  ![Working Hours Settings](../assets/app-settings-working-hours.png){ width="400" align=center }
  <figcaption>Working Hours toggle with the start and end time window</figcaption>
</figure>

### Window Types

| Type      | Condition   | Example     | Behavior                                           |
| --------- | ----------- | ----------- | -------------------------------------------------- |
| Normal    | Start < End | 09:00–19:00 | Send between 09:00 and 19:00, pause overnight      |
| Overnight | Start > End | 22:00–06:00 | Send overnight (22:00–06:00), pause during the day |
| Full day  | Start = End | 09:00–09:00 | Always in hours (feature effectively disabled)     |

### Priority Bypass

Expedited messages (priority ≥ 100) are **never blocked** by working hours and are sent immediately regardless of the time window.

### Use Cases

- **Large campaigns**: Send 3,000 messages paced over several days without late-night deliveries
- **Compliance**: Meet regulatory requirements that restrict messaging to business hours

### Best Practices

- **Combine with rate limits** to pace delivery within the window (e.g., 59 SMS/hour between 09:00–19:00 → ~590/day)
- **Use scheduled messages** (`scheduleAt`) for one-off future delivery; use working hours for recurring daily windows

## 📚 See Also

- [API Documentation](https://api.sms-gate.app) - Complete API reference
- [Data SMS Support](./data-sms.md) - Sending binary data via SMS
- [MMS Support](./mms.md) - Sending multimedia messages with attachments
- [Message Encryption](../privacy/encryption.md) - Securing message content
- [Multi-SIM Support](./multi-sim.md) - Managing multiple SIM cards
- [Settings Management](./settings-management.md) - Configure rate limits and delays
- [Status Tracking](./status-tracking.md) - Monitor message delivery status
