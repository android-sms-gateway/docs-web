# FAQ - Reading Messages

The main article about reading messages is located [here](../features/reading-messages.md).

## Can I get incoming messages?

Yes, you can get incoming messages asynchronously via the `sms:received` webhook in two ways:

1. Any new incoming message will trigger the `sms:received` webhook by default.
2. For retrieving previously received messages, the `POST /messages/inbox/export` request can be used.

## Can I use a `GET` request to read messages?

The device-local `/inbox` endpoints are only available in Local Server Mode, so there is no equivalent synchronous read from the device in Cloud mode.

Since v1.76.0, the app can upload its inbox to the cloud server as encrypted batches — the server stores the device's opaque encryption envelope and never sees plaintext. New messages require an encryption passphrase set under **Settings → Encryption → Passphrase**; without it, the app does not queue new messages for upload and logs an ERROR ("Failed to prepare inbox upload"). Entries already queued while a passphrase was set can still upload after the passphrase is removed. The uploaded inbox can then be listed, filtered, and paginated through the `/3rdparty/v1/inbox` API with the `inbox:list` scope, and individual attachments can be read with `inbox:read`. See [Reading Messages](../features/reading-messages.md) for the local endpoints and [Authentication](../integration/authentication.md) for the inbox scopes.
