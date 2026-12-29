# Threat Model: Discord-Style Chat App

> **Scope:** Conceptual threat model for a consumer real-time messaging platform (direct messages, server channels, webhooks/bots, and file attachments).

## Data-Flow Diagram (DFD)

```mermaid
flowchart LR
    subgraph Client["Untrusted Client Zone"]
        U["User Client (Web / Desktop / Mobile)"]
        BOT["Webhook / Bot Sender"]
    end

    subgraph App["Edge & Application Tier"]
        AUTH["Auth & Session Service"]
        GW["Gateway / Messaging API"]
        UP["Attachment Upload Service"]
    end

    subgraph Data["Data & Audit Tier"]
        SESS[("Session & Token Store")]
        DB[("Messages, Channels & ACLs")]
        OBJ[("Object Storage / CDN")]
        LOG[("SIEM / Audit Logs")]
    end

    U -- "DF1: Login / MFA / Refresh" --> AUTH
    U -- "DF2: WebSocket Messages & Events" --> GW
    U -- "DF3: File Upload Request" --> UP
    BOT -- "DF4: Webhook Payload + Sig" --> GW

    AUTH -- "DF5: Token Read/Issue" --> SESS
    GW -- "DF6: Authz & Read/Write" --> DB
    UP -- "DF7: Signed Blob Store" --> OBJ

    AUTH -. "Auth Events" .-> LOG
    GW -. "ACL / Rate Events" .-> LOG
    UP -. "Scan / Access Logs" .-> LOG
