---

### `docs/ecommerce-threat-model.md`

```markdown
# Threat Model: E-Commerce Store

> **Scope:** Conceptual threat model for an online retail platform (catalog/search, shopping cart, promo validation, checkout, payment webhooks, and order management).

## Data-Flow Diagram (DFD)

```mermaid
flowchart LR
    subgraph External["Client & External Zone"]
        SHOP["Shopper Browser / App"]
        ADMIN["Admin / Vendor Portal"]
        PSP["Payment Gateway (PSP)"]
    end

    subgraph App["Application & Checkout Tier"]
        IAM["Auth & Account Service"]
        CAT["Catalog & Search API"]
        CHK["Cart & Checkout Engine"]
        WH["Webhook Receiver"]
    end

    subgraph Data["Data & Audit Tier"]
        DB[("Orders, Users & Inventory DB")]
        TOK[("PSP Token Vault / Ref IDs")]
        LOG[("Immutable Audit & SIEM Logs")]
    end

    SHOP -- "DF1: Login / Reset" --> IAM
    SHOP -- "DF2: Search / Filter / Reviews" --> CAT
    SHOP -- "DF3: Cart / Promo / Checkout" --> CHK
    ADMIN -- "DF4: Price & Stock Updates" --> CHK
    PSP -- "DF5: Payment Status Webhook" --> WH

    CHK -- "DF6: Server Price & Lock" --> DB
    CHK -- "DF7: Tokenized Charge Req" --> PSP
    WH -- "DF8: Order State Update" --> DB
    CHK -- "DF9: Store Payment Ref" --> TOK

    IAM -. "IAM Logs" .-> LOG
    CHK -. "Price / Refund Logs" .-> LOG
    WH -. "Sig / Replay Alerts" .-> LOG

