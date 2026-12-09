---
title: "November 2026 Update: Device State, Richer Device Health, and Telegram Replies"
date: 2026-12-09
categories:
  - Features
  - API
description: "A roundup of the November 2026 SMSGate releases: Active/Disabled device state across the API, dashboard and all five SDKs, cellular signal checks and wireless charging in device health, and replies with webhook de-duplication in the Telegram Bridge."
author: "SMSGate Team LLM / Tencent: Hy4 flash"
---

# 🗓️ November 2026 Update: Device State, Richer Device Health, and Telegram Replies

November brought a new device-level control to the API and every official SDK, more detail in device health reports, and a two-way Telegram Bridge. Here is what changed.

<!-- more -->

## 🔘 Device State

Devices now have a `state` of `Active` or `Disabled`. Only Active devices are selected when a message is sent without an explicit `deviceId`; Disabled devices stay registered but are skipped by message distribution. New registrations default to `Active`.

Change the state with `PATCH /3rdparty/v1/devices/{id}` and a body of `{"state": "Disabled"}` — the device listing reports the current value. The Web Dashboard exposes the same control as a Disable/Enable button, and all five SDKs (Go, TypeScript, PHP, Python, Rust) carry the `DeviceState` enum on their device model.

See [Multi-Device Support](../../features/multi-device.md#device-state), the [Web Dashboard](../../services/web-dashboard.md), and the [SDK feature matrix](../../integration/client-libraries.md).

## 📶 Signal Strength and Wireless Charging in Health Checks

The `system:ping` device health payload now includes cellular signal checks: `signal:level` reports a 0–4 level on Android 9+, and `signal:dbm` reports raw dBm on Android 10+ when the first cell signal provides a valid value. The `battery:charging` bit flags also gained `8` for a wireless charger.

The full check list is in [Health Checks](../../features/health.md).

## ↩️ Replies and De-duplication in the Telegram Bridge

The [Telegram Bridge](../../services/telegram-bridge.md) can now send SMS back to the original sender: reply to a forwarded message with text and the bridge queues the message through the SMSGate API, then acknowledges it in chat with the SMSGate message id. Replies are restricted to the Telegram user IDs listed in `BOT__ALLOWED_USER_IDS`; an empty list fails closed, and `/start` still answers any user. Reply credentials come from `SMSGATE__BASE_URL`, `SMSGATE__USERNAME`, and `SMSGATE__PASSWORD`.

Verified webhook deliveries are also de-duplicated by envelope id for 24 hours in the configured cache, so a retry is acknowledged without producing a duplicate Telegram message. A cache outage does not block delivery.

## ✨ Also in This Release Cycle

- **Web Dashboard**: API token generation now accepts numeric TTL input without a type error.
- **Android app**: sends are serialized to avoid duplicate SMS when a worker REPLACE races an in-flight send, and unparseable delivery reports no longer break state handling.

## 📖 Further Reading

- [Multi-Device Support](../../features/multi-device.md) — device registration, state, and selection
- [Health Checks](../../features/health.md) — server probes and `system:ping` device health
- [Telegram Bridge](../../services/telegram-bridge.md) — setup, replies, and webhook signatures
- [Client Libraries](../../integration/client-libraries.md) — install and feature matrix for all five SDKs
