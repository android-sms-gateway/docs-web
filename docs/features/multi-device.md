# 📱📱 Multi-Device Support

The app supports multiple devices for a single account in **Cloud** or **Private Server** modes, distributing messages across all connected devices.

## ➕ Adding a Device

1. Open the app on the new device
2. Activate :material-cloud: **Cloud Server**
3. Tap **Start Service** - if the device is not registered yet, a dialog opens with three tabs: **Sign Up** (default), **Sign In**, and **By Code**

![First start registration dialog with the By Code tab active](../assets/first-start-dialog.png){ width="480" }

The dialog cannot be dismissed by tapping outside; tap **Cancel** to abort without starting the service.

!!! note "Private Server mode"
    On a private server, the private token is required only for **Sign Up** (creating a new account). **Sign In** and **By Code** enroll a device into an existing account using that account's credentials, so the private token is not needed for those flows. The account credentials are account-owner credentials — the same pair used by the `/api/3rdparty/v1` API — so share them as such.

=== ":material-account-key: Username & Password"
    !!! tip
        Use this method for trusted devices, which will have full access to the account.

    **Steps 📋**

    1. Open the registration dialog (see above)
    2. Choose the **Sign In** tab
    3. Enter username and password
    4. Confirm to join the account
    5. Wait for Cloud Server information in the Home tab

    <figure markdown>
      ![Home Tab Server Configuration](../assets/app-home-unconfigured.png){ width="400" align=center }
      <figcaption>Home tab with Cloud server enabled and the credentials still empty</figcaption>
    </figure>

=== ":material-lock-reset: One-Time Code"
    !!! tip
        Use this method for untrusted devices, which will only have limited access to the account.

    **Generate Code 🔑**

    1. On an already-registered device:  
       :gear: Settings → Cloud Server → Login code  
       The generator is visible only while the device is registered.
    2. Wait for code to appear
    3. Long press to copy

    <figure markdown>
      ![Cloud Server Settings](../assets/app-settings-cloud-server.png){ width="400" align=center }
      <figcaption>Login Code control used to sign in on another device</figcaption>
    </figure>

    **Apply Code 📲**

    1. Open the registration dialog (see above)
    2. Choose the **By Code** tab
    3. Enter the code
    4. Confirm with "Continue"

## 🗑️ Unregistering a Device

On a registered device, :gear: **Settings → Cloud Server → Credentials** offers an **Unregister device** action. It clears the registration on the device and stops the cloud session; the device must sign up or sign in again before the cloud server can be used.

!!! note
    This only clears the registration on the device — the cloud server keeps its own record, so commands for the previous registration can still be pushed to the device. The app ignores them while the device is unregistered. To remove a device from the account entirely (and delete its messages), use the **Remove Device** API under [Device Management](#api-endpoints) below.

## 📨 Message Distribution

=== ":fontawesome-solid-dice: Random Selection (Default)"
    ```bash
    curl https://api.sms-gate.app/3rdparty/v1/messages \
      -u "username:password" \
      --json '{
        "textMessage": {"text": "Test message"},
        "phoneNumbers": ["+19162255887"]
    }'
    ```

=== ":material-target: Explicit Selection"
    ```bash
    curl https://api.sms-gate.app/3rdparty/v1/messages \
      -u "username:password" \
      --json '{
        "textMessage": {"text": "Test message"},
        "phoneNumbers": ["+19162255887"],
        "deviceId": "dev_abc123"
    }'
    ```

## ⚙️ Device Management

### 🔘 Device State

Each device has a state of `Active` or `Disabled`. Only **Active** devices are selected when a message is sent without an explicit `deviceId`; Disabled devices stay registered but are skipped by message distribution. New registrations default to `Active`.

The device listing includes the current `state`. Change it with the [Set Device State](#api-endpoints) endpoint below, or with the state toggle in the [Web Dashboard](../services/web-dashboard.md#device-management).

### API Endpoints

=== ":material-api: List Devices"
    ```bash
    curl -X GET \
      https://api.sms-gate.app/3rdparty/v1/devices \
      -u "username:password"
    ```
    [API Documentation](https://api.sms-gate.app/#/User/get_3rdparty_v1_devices)

=== ":material-delete: Remove Device"
    ```bash
    curl -X DELETE \
      https://api.sms-gate.app/3rdparty/v1/devices/DEVICE_ID \
      -u "username:password"
    ```
    [API Documentation](https://api.sms-gate.app/#/User/delete_3rdparty_v1_devices__id_)

=== ":material-toggle-switch: Set Device State"
    ```bash
    curl -X PATCH \
      https://api.sms-gate.app/3rdparty/v1/devices/DEVICE_ID \
      -u "username:password" \
      --json '{"state": "Disabled"}'
    ```
    Use `{"state": "Active"}` to include the device in message selection again.

!!! danger "Device Removal Warning"
    Deleting a device will remove all associated messages, including pending ones. This action cannot be undone.
