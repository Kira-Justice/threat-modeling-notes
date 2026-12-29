# Threat Modeling Notes

A collection of concise, 30-minute threat modeling mini-projects analyzing everyday applications using the **STRIDE** framework.

## Projects

| # | Service / App Type | Focus Areas | File |
|---|-------------------|-------------|------|
| 1 | Discord-Style Chat App | Session security, real-time messaging APIs, access control | [`docs/chat-app-threat-model.md`](docs/chat-app-threat-model.md) |
| 2 | E-Commerce Store | Checkout integrity, payment tokens, IDOR prevention | [`docs/ecommerce-threat-model.md`](docs/ecommerce-threat-model.md) |

---

## Mini-Project 1: Discord-Style Chat App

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

## Mini-Project 2: E-Commerce Store

> **Scope:** High-level conceptual threat model for an online retail platform (product catalog, shopping cart, checkout, and order tracking).

### 1. Assets
- **Payment & Financial Data:** Card tokens, billing addresses, promo codes, and payout/refund states.
- **Customer PII & Accounts:** Names, emails, shipping addresses, phone numbers, and saved order histories.
- **Business Logic & Inventory:** Product pricing, stock quantities, discount rules, and order fulfillment status.

### 2. Entry Points
- **Checkout & Payment Flow:** Cart submission, coupon/discount code validation, and third-party payment gateway webhooks.
- **Search, Catalog & Reviews:** Product search bars, filter parameters, and customer review/image uploads.
- **Account & Support Portals:** Login, password reset, address book updates, and order-lookup/refund request forms.
- **Admin / Vendor Dashboard:** Product creation, pricing updates, and inventory management APIs.

### 3. STRIDE Check
- **Spoofing:** Using stolen credentials or forged session tokens to place orders or redeem saved store credit as another customer.
- **Tampering:** Modifying item prices, quantities, or discount parameters on the client side before submitting a checkout request.
- **Repudiation:** A customer denying they placed a high-value order or a vendor denying a manual price change due to missing audit trails.
- **Information Disclosure:** Accessing another customer's invoice, shipping address, or order history by manipulating an order ID in the URL (IDOR).
- **Denial of Service:** Automating cart reservations or hammering the checkout/search API to exhaust inventory locks or crash the site during peak sales.
- **Elevation of Privilege:** Exploiting a flaw in role-based access control to jump from a regular shopper account to a vendor or admin panel.

### 4. Controls
- **Preventive Control:** Recalculate totals, taxes, and discounts strictly on the server, use tokenized payment processing (avoid storing raw card numbers), and enforce object-level authorization on every order/invoice endpoint.
- **Detective Control:** Monitor payment webhooks for signature mismatches, alert on sudden spikes in failed logins or coupon attempts, and log all admin price/refund changes in an immutable audit trail.

---

## Repository Structure

```text
threat-modeling-notes/
├── README.md
└── docs/
    ├── chat-app-threat-model.md
    └── ecommerce-threat-model.md
