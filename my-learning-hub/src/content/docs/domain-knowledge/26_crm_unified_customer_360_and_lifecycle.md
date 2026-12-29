---
title: "Sector 26: CRM (Customer Relationship Management) — Unified Customer 360 & Omnichannel Identity"
description: "CRM ၏ အဓိက Business Logic၊ Identity Resolution (Golden Record)၊ B2C Loyalty & B2B Account Hierarchy၊ Lifecycle Segmentation နှင့် Retail POS, B2B, Online Store များကြား Customer Data Sync"
---

# 🤝 Sector 26: CRM (Customer Relationship Management) & Customer 360

Retail POS ဆိုင်ခွဲတွင် ငွေသားဖြင့် ဝယ်သွားသော Customer၊ Online Store တွင် Email ဖြင့် ဝယ်သော Customer နှင့် B2B Portal တွင် Company Account ဖြင့် ဝယ်သော Buyer တို့၏ Data များသည် စနစ်တစ်ခုစီတွင် ကွဲထွက်နေတတ်ပါသည်။ **CRM (Customer Relationship Management)** ၏ အဓိကတာဝန်မှာ ထို Channel အားလုံးကို ပေါင်းစည်း၍ **Unified Customer 360 (Golden Record)** တည်ဆောက်ပြီး Retention, Support နှင့် Repeat Sales ကို မြှင့်တင်ရန်ဖြစ်ပါသည်။

---

## 1. 🧩 Most Important CRM Logic: Identity Resolution (Golden Record)

Omnichannel စနစ်များတွင် Customer တစ်ယောက်တည်းကို POS, Web နှင့် LINE/App တို့တွင် Duplicate Record ၃–၄ ခု မဖြစ်စေရန် **Identity Resolution** Logic ကို မဖြစ်မနေ တည်ဆောက်ရပါသည်:

### Deterministic vs Probabilistic Matching
1. **Deterministic Match (Exact Keys — High Confidence)**:
   - Normalized `email` (lowercase + trimmed)
   - E.164 Normalized `phone_number` (ဥပမာ `+819012345678`)
   - `member_barcode_id` (POS App QR Code / Loyalty Card)
   - `line_user_id` (Japan Market တွင် LINE Official Account Linking သည် အသုံးအများဆုံး)
2. **Golden Record Survivorship Rules (Merge Conflict ဖြေရှင်းနည်း)**:
   - `name` / `shipping_address`: **Most Recently Updated** ကို ယူခြင်း
   - `email_opt_in` / `marketing_consent`: **Strictest / Most Recent Explicit Choice** (GDPR / APPI Compliance — Unsubscribe လုပ်ထားသူကို အခြား Channel မှ ပြန် Overwrite မလုပ်မိစေရ!)
   - `loyalty_points` / `lifetime_spend`: **Sum / Ledger Merge** (Duplicate ၂ ခု Merge လုပ်လျှင် Point များ မပျောက်စေဘဲ Ledger Transfer လုပ်ခြင်း)

---

## 2. 🏢 B2C vs B2B CRM Structure (Account Hierarchy)

B2C နှင့် B2B သည် CRM Data Model လုံးဝကွဲပြားပါသည်။ Real-work Enterprise တွင် နှစ်မျိုးလုံးကို Support လုပ်နိုင်ရန် **Account → Contact** Model ကို အသုံးပြုကြသည်:

| Feature | 🛍️ B2C CRM (Retail & Online) | 🏢 B2B CRM (Wholesale & Corporate) |
| :--- | :--- | :--- |
| **Core Entity** | Individual `Customer` | `Company Account` (Parent/Subsidiary) + Multiple `Contacts` (Buyer, Finance, Warehouse Receiver) |
| **Pricing & Terms** | Public Price + Coupons + Tier Discounts | **Contract Price Lists**, Net 30/60 Terms, Credit Limit, Approval Workflow |
| **Sales Process** | Automated Cart → Checkout → Retention | **Lead → Opportunity → Quote (CPQ) → Sales Order → Renewal** |
| **Support SLA** | Order Status, Returns, Refund Tickets | Dedicated Account Manager, SLA-backed Incident Tickets, Quarterly Business Reviews |

---

## 3. 🗄️ Production Database Structure (Customer 360 + Loyalty Ledger)

```sql
-- 1. Unified Customer Golden Record
CREATE TABLE crm_customers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    golden_uuid CHAR(36) NOT NULL UNIQUE,
    customer_type ENUM('B2C_INDIVIDUAL', 'B2B_CONTACT') NOT NULL,
    b2b_account_id BIGINT NULL, -- Links to crm_b2b_accounts for Wholesale
    primary_email VARCHAR(255) NULL,
    primary_phone_e164 VARCHAR(32) NULL,
    full_name VARCHAR(150) NOT NULL,
    loyalty_tier ENUM('BRONZE', 'SILVER', 'GOLD', 'PLATINUM') NOT NULL DEFAULT 'BRONZE',
    marketing_email_opt_in BOOLEAN NOT NULL DEFAULT FALSE,
    marketing_line_opt_in BOOLEAN NOT NULL DEFAULT FALSE,
    lifetime_net_spend DECIMAL(16,2) NOT NULL DEFAULT 0.00,
    total_orders_count INT NOT NULL DEFAULT 0,
    last_purchase_at TIMESTAMP NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 2. Cross-Channel Identity Graph (Maps POS, Web, LINE, ERP IDs -> 1 Golden Customer)
CREATE TABLE crm_identity_links (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    source_system ENUM('ONLINE_WEB', 'RETAIL_POS', 'B2B_PORTAL', 'LINE_OA', 'ERP_NETSUITE') NOT NULL,
    external_id VARCHAR(128) NOT NULL,
    linked_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uq_source_ext (source_system, external_id),
    FOREIGN KEY (customer_id) REFERENCES crm_customers(id)
);

-- 3. Immutable Loyalty Points Ledger (Prevents Point Drift & Fraud across POS + Online)
CREATE TABLE crm_loyalty_ledger (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    channel ENUM('RETAIL_POS', 'ONLINE_WEB', 'B2B_PORTAL', 'ADMIN_ADJUST') NOT NULL,
    event_type ENUM('EARN', 'REDEEM', 'REFUND_CLAWBACK', 'EXPIRE', 'MERGE_TRANSFER') NOT NULL,
    points_delta INT NOT NULL, -- Positive for EARN, Negative for REDEEM/CLAWBACK
    expires_at TIMESTAMP NULL,
    reference_order_id VARCHAR(64) NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 4. 📊 RFM Segmentation & Automated Lifecycle Triggers

CRM တွင် Customer များကို အုပ်စုခွဲ၍ Marketing Automation ပို့ရန် **RFM Model** ကို လုပ်ငန်းခွင်တိုင်းနီးပါးတွင် အသုံးပြုကြသည်:

- **R (Recency)**: နောက်ဆုံးဝယ်ယူခဲ့သည်မှာ ဘယ်နှစ်ရက်ကြာပြီလဲ (POS + Online နှစ်ခုလုံးပေါင်း၍ တွက်ရမည်!)
- **F (Frequency)**: ၁၂ လအတွင်း စုစုပေါင်း ဘယ်နှစ်ကြိမ်ဝယ်ခဲ့သလဲ
- **M (Monetary)**: စုစုပေါင်း Net Spend (Refund များနုတ်ပြီး) ဘယ်လောက်ရှိသလဲ

| RFM Segment | Real-World Action (Retail + Online + B2B) |
| :--- | :--- |
| **Champions (High R, F, M)** | Early Access to New Drops, VIP Concierge, Zero-Shipping Threshold |
| **At-Risk High Value (Low R, High M)** | Automated Win-Back Email / LINE Coupon 45 days after usual repurchase cycle |
| **POS-Only Shoppers** | Trigger "Link your Online Account for 500 Bonus Points" on digital receipt |
| **B2B Dormant Account** | Auto-create Follow-up Task for Account Executive in CRM Pipeline |

---

## 5. ⚠️ Real-Work CRM Sync Pitfalls & Solutions

1. **POS Offline Loyalty Double-Spend**: Customer က Point 5,000 ကို Online မှာသုံးပြီး တစ်ချိန်တည်းမှာ Offline POS ဆိုင်မှာပါ ထပ်သုံးမိခြင်း → **Solution**: Point Redemption သည် Online/Real-time API Authorization + Pessimistic Row Lock (`SELECT ... FOR UPDATE`) ဖြင့်သာ ခွင့်ပြုပြီး Offline POS Mode တွင် Point Earn သာခွင့်ပြု၍ Redeem ကို ယာယီပိတ်ထားပါ။
2. **Return Point Clawback Bug**: Order ¥10,000 ဝယ်၍ Point 1,000 ရပြီးနောက် ပစ္စည်းပြန်အပ် (Return) သော်လည်း Point 1,000 ကို ပြန်မနုတ်မိခြင်း → **Solution**: OMS မှ `ORDER_RETURNED` Event ရောက်သည်နှင့် `crm_loyalty_ledger` တွင် `REFUND_CLAWBACK (-1000)` အလိုအလျောက် ထည့်သွင်းပါ။
3. **Consent Violation across Channels**: Customer က Email Unsubscribe လုပ်ပြီးနောက် POS Sync Job က `marketing_opt_in = true` ဖြင့် ပြန် Overwrite လုပ်မိခြင်း → **Solution**: Consent table တွင် `consent_updated_at` timestamp ဖြင့် **Last-Write-Wins** စစ်ဆေးပြီး Opt-Out event ကို Global Suppression List တွင် အမြဲဦးစားပေးပါ။
