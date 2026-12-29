# Threat Modeling Notes

A collection of concise, 30-minute threat modeling mini-projects analyzing everyday applications using the **STRIDE** framework.

## Projects

| # | Service / App Type | Focus Areas | File |
|---|-------------------|-------------|------|
| 1 | Discord-Style Chat App | Session security, real-time messaging APIs, access control | [`docs/chat-app-threat-model.md`](docs/chat-app-threat-model.md) |

---

## Featured Mini-Project: Discord-Style Chat App

> **Scope:** High-level conceptual threat model for a consumer messaging platform.

### 1. Assets
- **Authentication & Session State:** Credentials, multi-factor tokens, and active session cookies/keys.
- **Message Content & Media:** Direct messages, server channels, and uploaded attachments.
- **Metadata & Graph Data:** Membership lists, direct-message relationships, and moderation/audit logs.

### 2. Entry Points
- **Identity Flows:** Sign-in, token refresh, and account recovery endpoints.
- **Messaging & Content APIs:** Real-time chat gateways, webhook receivers, and file-upload handlers.
- **Administrative Surfaces:** Role/permission mutations and bot/integration configuration panels.

### 3. STRIDE Check
- **Spoofing:** Impersonating a legitimate client or service identity to gain unauthorized session access.
- **Tampering:** Modifying messages, attachment payloads, or role assignments in transit or storage.
- **Information Disclosure:** Exposing private channels, attachments, or account metadata through flawed access checks.
- **Denial of Service:** Flooding real-time connections or upload pipelines to degrade service availability.

### 4. Controls
- **Preventive Control:** Enforce strong identity verification, short-lived scoped tokens, and strict server-side authorization checks on every read/write path.
- **Detective Control:** Centralize authentication, permission-change, and rate-limit anomaly alerts to flag suspicious account or traffic patterns early.

---
