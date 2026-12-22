# ❓ FAQ - General

## 🙈 How to hide messages on the device?

SMS messages sent or received by the app are always visible in the device's default SMS application due to technical limitations in Android (introduced in Android 4.4 KitKat).

Making SMSGate the default SMS app could solve this problem, but we intentionally avoid implementing this to prevent misuse and maintain transparency.

!!! tip "Recommendation"
    - Restrict physical access to the phone
    - Set a strong PIN code
    - Use a dedicated Android device

## 📱 How can I send an SMS using the second SIM card?

The SMSGate app supports sending messages from multiple SIM cards simultaneously. To utilize a secondary SIM card for message sending, please refer to the comprehensive [Multi-SIM Support](../features/multi-sim.md) section for detailed setup instructions and configuration options.

## 🔋 Does the app require power saving mode to be turned off to function without interruptions?

The SMSGate app is designed to work reliably even when power saving modes are enabled, though specific behavior may vary depending on the device manufacturer and Android version. Below are details for each operational mode:

### Local Mode 🏠

- **Power saving settings**  
  The app provides an option to disable battery optimizations directly from the *Settings* tab under the "System" section. This helps ensure uninterrupted operation.  
  The app also uses a foreground service with a wake lock, which allows it to function reliably even with power-saving mode enabled.  
- **Battery impact**  
  Using a wake lock and disabling battery optimizations may lead to increased battery consumption.

### Cloud Mode ☁️

- **Power saving settings**  
  Similar to Local Mode, disabling battery optimizations can enhance reliability. However, the app primarily relies on Firebase Cloud Messaging (FCM) push notifications, which functions without requiring power-saving mode to be turned off.  
- **Potential delays**  
  High message rates could cause occasional delays when the device is in power-saving mode due to FCM's limitations on high-priority notifications.

!!! tip "Recommendation"
    - **Testing**  
      Test the app with and without battery optimizations disabled to evaluate its performance on your device and Android version.  
    - **Device manufacturers**  
      Behavior may vary depending on the device manufacturer and specific Android customizations.  
    - **Local + Cloud**  
      For maximum responsiveness, consider using a local server alongside the cloud connection.  
    - **Don't Kill My App**  
      Follow the [Don't Kill My App](https://dontkillmyapp.com) guide to ensure the app is not killed by the operating system.

## 📨 How do I enable or disable delivery reports for messages?

```json title="Disable Delivery Reports"
{
  "textMessage": { "text": "Your OTP: 1234"},
  "phoneNumbers": ["+1234567890"],
  "withDeliveryReport": false // (1)!
}
```

1. Default: `true` (reports enabled)

## #️⃣ Can I use long or non-standard phone numbers?

By default, the app requires the phone number to be in E.164 compatible format. You can bypass this requirement by using the `skipPhoneValidation` query parameter:

```bash title="Bypass Phone Validation via API"
curl -X POST "https://api.sms-gate.app/messages?skipPhoneValidation=true"
```

## 🚫 How can I avoid mobile operator restrictions?

=== "⏱️ Random Delay"

    **Settings Path**:  
    :gear: Settings → Messages → "Delay between messages"

    The random delay can be introduced between messages by specifying a minimum and maximum time. This helps to reduce the likelihood of messages being flagged as spam by simulating a more human-like sending pattern.

    <figure markdown>
      ![Message Delays And Limits Settings](../assets/app-settings-messages-delays-limits.png){ width="400" align=center }
      <figcaption>Delays, seconds and Limits, period and messages count</figcaption>
    </figure>

=== "📉 Message Limits"

    **Settings Path**:  
    :gear: Settings → Messages → Limits

    The app offers a feature to restrict the number of messages sent within a specified period—be it a minute, hour, or day. When the limit is reached, the app will pause sending messages until the limit period resets.

    !!! warning "Caution"
        This feature should not be used for time-sensitive messages, such as sending authorization codes, where delays could cause issues.

=== "🔄 SIM Card Rotation"

    **Settings Path**:  
    :gear: Settings → Messages → "If SIM number is not specified"

    The app provides a feature to rotate between [multiple SIM cards](../features/multi-sim.md#sim-card-rotation) automatically, avoiding reaching SIM limits.

    <figure markdown>
      ![Messages Settings](../assets/app-settings-messages.png){ width="400" align=center }
      <figcaption>Messages section with the SIM selection, retention and delays</figcaption>
    </figure>

=== "🕐 Working Hours"

    **Settings Path**:  
    :gear: Settings → Messages → Working Hours

    Working hours restrict message delivery to a configurable time window. Messages queued outside the window are paused and automatically resume at the next window start. This is particularly useful for large campaigns that span multiple days — you can avoid sending messages during late-night hours while the queue continues to drain during the day.

    !!! tip "Overnight Windows"
        The feature supports overnight windows (e.g., 22:00 to 06:00) by setting a start time later than the end time.

    !!! warning "Caution"
        Messages with priority ≥ 100 bypass working hours and are sent immediately regardless of the time window.

## 📶 How can I check the online status of the device?

You can monitor the online status of your SMSGate device using multiple methods depending on your operational mode (Local, Cloud, or Private). Below is a visual overview of the available options:

```mermaid
graph TD
    A[Check Method] --> B[Local Mode]
    A --> C[Cloud Mode]
    B --> E["GET /health endpoint"]
    C --> F["lastSeen field in /device response"]
    B --> G["system:ping webhook"]
    C --> G["system:ping webhook"]
```

=== "Local mode"

    Attempting to connect to the device's API directly can give you an immediate sense of its online status. Accessing the `/health` endpoint is a straightforward way to do this.

=== "Cloud/Private mode"

    The app operates asynchronously, relying on PUSH notifications rather than maintaining a continuous connection to the server unless SSE is used.  
    You can use the `GET /device` endpoint to obtain some information about the device's state. The response includes a `lastSeen` field, showing the last time the device connected to the server. Due to the app's idle mode behavior, the device may only connect to the server once every 15 minutes, meaning the `lastSeen` time may not always represent the current status.

=== "Any mode"

    Irrespective of the mode, you can register a `system:ping` webhook to monitor the device's online status. This webhook will notify your server about the status of the app at user-defined intervals, set within the app's Settings on the device. This feature offers a proactive approach to track connectivity and ensure the device is functioning as expected across any operational mode.

    <figure markdown>
      ![Ping Settings](../assets/app-settings-ping.png){ width="400" align=center }
      <figcaption>Ping interval set in the app Settings</figcaption>
    </figure>

    !!! warning "Caution"
        Using the ping feature will increase battery usage. It's important to balance the need for frequent status updates with the impact on device battery life, especially if the device is expected to operate for extended periods without charging.

## 📛 Can I send SMS with a custom sender name?

The app uses your SIM card to send messages, so by default, it uses the same sender information as your phone's default messaging app (usually your phone number). Any changes to the sender name would need to be set up through your carrier, not within the app itself.

!!! question "Carrier-Dependent"
    Contact your mobile provider for:

    - Alphanumeric Sender ID services
    - Business SMS solutions

## 🔑 How do I change my password?

=== "Local Mode"
    1. Open the app and navigate to **Settings**
    2. Go to **Local Server**
    3. Tap **Credentials** → **Password**
    4. Enter your new password (at least 8 characters)
    5. Stop and restart the server using the button at the bottom to apply changes

    !!! warning "Server Restart Required"
        After changing credentials, you must stop and restart the local server for the changes to take effect.

=== "Cloud/Private Mode"
    1. Open the app and navigate to **Settings**
    2. Go to **Cloud Server**
    3. Tap **Credentials** → **Password**
    4. Enter your new password (at least 14 characters)
    5. Confirm the changes
 
    !!! danger "Important"
        - Password changes take effect immediately across all devices
        - You will need to re-authenticate with the new password on all clients
        - For Private Server mode, the same password management process applies
 
## 📸 Can I send MMS messages?

Yes. The SMSGate app supports sending MMS messages via the `POST /3rdparty/v1/messages` API endpoint using the `mmsMessage` field. You can include a text body, a subject line, and base64-encoded attachments (images, videos, audio).

```json
{
  "phoneNumbers": ["+1234567890"],
  "mmsMessage": {
    "subject": "Update",
    "text": "See attached file.",
    "attachments": [
      {
        "contentType": "image/jpeg",
        "name": "photo.jpg",
        "data": "<base64>"
      }
    ]
  }
}
```

See [MMS Support](../features/mms.md#-sending-mms-messages) for full details and constraints.

## 🤖 Does the app support Android 15 and higher?

The SMSGate app fully supports Android 15 (API level 35) and higher. However, there are two important considerations when installing and configuring the app on these newer Android versions.

=== "Installation"

    On Android 15+, Google Play Protect may block APK installation because the app is not distributed via Google Play.
    Follow the [installation guide](../installation.md#installing-from-apk) for the step-by-step APK flow, including the Play Protect fallback.
    A **"Harmful app blocked"** dialog is a different warning — it can also appear when updating an already-installed app. See the [installation guide](../installation.md#installing-from-apk) for how to verify the download and install anyway.

    !!! warning "Security Note"
        Only disable Play Protect temporarily for the installation. Re-enable it immediately after the app is installed, and download APKs only from the official GitHub releases page.

=== "Permissions"

    Due to enhanced privacy and security changes in Android 15+, the SMS permission may be grayed out in the Settings app by default. You must grant it [manually](./errors.md#does-not-have-androidpermissionsend_sms-error).

!!! note "Related Issue"
    See [Issue #280](https://github.com/capcom6/android-sms-gateway/issues/280) for community reports and discussion.

## 💬 Does the app support RCS messaging?

Currently, the app does not support RCS (Rich Communication Services) messaging. It is recommended to disable RCS in Google Messages to avoid [issues](./webhooks.md#the-smsreceived-webhook-is-not-triggering-material-message-question).

!!! failure "Reasons"
    1. No public API from Google
    2. Fragmented ecosystem (Samsung/Apple)
    3. No standardization for third-party apps
    
    [Google Support Thread](https://support.google.com/messages/thread/247624435)
