---
title: "Sector 24: ERP (Enterprise Resource Planning) — Financial Sync, COGS & Multi-Channel Accounting"
description: "ERP (Enterprise Resource Planning) ၏ အဓိက Business Logic၊ Double-Entry General Ledger၊ FIFO/Weighted Average COGS တွက်ချက်မှုနှင့် Retail POS, B2B, Online Store များ၏ Sales/Costs ကို တိကျစွာ Sync လုပ်နည်း"
---

# 🏢 Sector 24: ERP (Enterprise Resource Planning) & Sales/Cost Sync

**ERP (Enterprise Resource Planning)** (ဥပမာ NetSuite, SAP S/4HANA, Microsoft Dynamics 365, Odoo, Freee/MoneyForward) သည် ကုမ္ပဏီတစ်ခုလုံး၏ **Financial System of Record (ငွေကြေးနှင့် စာရင်းကိုင် အမှန်တရားဗဟို)** ဖြစ်ပါသည်။

Retail POS ဆိုင်ခွဲများ၊ Online Store (EC-CUBE / Shopify / Custom) နှင့် B2B Wholesale အရောင်းများ အားလုံးမှ **Revenue (ဝင်ငွေ)**, **COGS (ကုန်ကျစရိတ်)**, **Tax (အခွန်)**, **Discounts/Fees**, နှင့် **Inventory Valuation (ကုန်ပစ္စည်းတန်ဖိုး)** တို့ကို တစ်ပြေးညီ ကိုက်ညှိရန် ERP Integration သည် မရှိမဖြစ် အရေးကြီးဆုံး ဖြစ်ပါသည်။

---

## 1. 💰 Core ERP Modules & Why Syncing Sales/Costs Is Hard

Retail, B2B နှင့် Online Store ၃ ခုလုံးတွင် ငွေကြေးစီးဆင်းပုံ မတူညီပါ:

| Dimension | 📟 Retail POS (Stores) | 🌐 Online Store (B2C) | 🏢 B2B Wholesale |
| :--- | :--- | :--- | :--- |
| **Revenue Recognition** | ငွေရှင်းပြီးချက်ချင်း (Immediate at Counter) | ကုန်ပစ္စည်း **Shipped / Delivered** ဖြစ်မှသာ (ASC 606 / IFRS 15) | **Invoice Issued + Goods Dispatched** |
| **Payment Terms** | Cash, Card, QR (Immediate Settlement) | Stripe/GMO/PayPay (T+2 to T+15 Payouts minus Fees) | **Net 30 / Net 60** (Accounts Receivable - AR Credit Limit) |
| **ERP Sync Granularity** | **Daily Z-Report Summary Journal Entry** (Store-level batch) | **Order-level or Payout-level** + Gateway Fee Reconciliation | **Individual Invoice & Credit Memo** per Corporate Account |
| **Tax & Invoicing** | Receipt / Qualified Invoice (Japan 8% / 10% Split) | Destination-based Tax / Consumption Tax | Tax-Exempt Certificates, Withholding Tax, Volume Rebates |

---

## 2. 📐 Most Important ERP Logic: Double-Entry Ledger & COGS Valuation

### A. Double-Entry Accounting (Debits MUST Equal Credits)
ERP စနစ်တွင် ငွေကြေးပြောင်းလဲမှုတိုင်းကို **Journal Entry (JE)** အဖြစ် သိမ်းဆည်းပြီး $\sum \text{Debit} = \sum \text{Credit}$ အမြဲညီမျှရပါမည်။

**Real-World Example: ¥11,000 Online Order (¥10,000 Product + ¥1,000 Tax, Cost = ¥6,000, Stripe Fee = ¥396)**

1. **At Payment Capture (Before Shipping — Deferred Revenue!)**:
   - `DR` Payment Clearing Account (Stripe): `¥11,000`
   - `CR` Unearned / Deferred Revenue (Liability): `¥10,000`
   - `CR` Sales Tax Payable (Liability): `¥1,000`
2. **At WMS Shipment (Recognize Revenue + COGS)**:
   - `DR` Unearned / Deferred Revenue: `¥10,000`
   - `CR` Product Sales Revenue (Online Channel): `¥10,000`
   - `DR` **COGS (Cost of Goods Sold)**: `¥6,000`
   - `CR` **Inventory Asset**: `¥6,000`
3. **At Bank Payout Settlement (Stripe Payout = ¥10,604)**:
   - `DR` Bank Cash Account: `¥10,604`
   - `DR` Payment Processing Fee Expense: `¥396`
   - `CR` Payment Clearing Account (Stripe): `¥11,000`

> [!IMPORTANT]
> **Senior Architect Rule**: Online Store မှ ငွေလက်ခံရရှိချိန်တွင် Revenue အဖြစ် ချက်ချင်းမသတ်မှတ်ရပါ။ ကုန်ပစ္စည်း မပို့ရသေးမီ **Deferred Revenue (Liability)** အဖြစ် ထားရှိပြီး WMS မှ `SHIPPED` Event ရောက်မှသာ Revenue နှင့် COGS ကို တစ်ပြိုင်နက်တည်း Recognize လုပ်ရပါသည်။

### B. Inventory Valuation & Landed Cost (COGS Formulas)
ကုန်ပစ္စည်းတစ်ခု၏ အမှန်တကယ်ကုန်ကျစရိတ် (**Landed Cost**) တွင် Supplier ဝယ်ဈေးသာမက သင်္ဘောခ၊ အကောက်ခွန်နှင့် အာမခံကြေးများပါ ထည့်တွက်ရသည်:

$$\text{Landed Unit Cost} = \text{Purchase Price} + \frac{\text{Freight} + \text{Customs Duty} + \text{Insurance}}{\text{Received Quantity}}$$

ERP တွင် အသုံးအများဆုံး COGS တွက်နည်း ၂ မျိုး:
1. **Weighted Average Cost (WAC / Moving Average)** — Retail & E-Commerce တွင် အသုံးအများဆုံး:
   $$\text{New WAC} = \frac{(\text{Old Qty} \times \text{Old WAC}) + (\text{New PO Qty} \times \text{New Landed Cost})}{\text{Old Qty} + \text{New PO Qty}}$$
2. **FIFO (First-In, First-Out Cost Layers)** — Batch/Lot အလိုက် Cost Layer သီးသန့်သိမ်းပြီး အဟောင်းဆုံး Layer မှ Cost ကို အရင်နုတ်ယူခြင်း။

---

## 3. 🗄️ Most Used ERP Integration Structure (Staging + Outbox Pattern)

POS, B2B နှင့် Online Store များမှ ERP API သို့ တိုက်ရိုက် synchronous call မခေါ်ရပါ (ERP များသည် Rate Limit နည်းပြီး Maintenance Window ရှိတတ်သည်)။ **Transactional Outbox + Accounting Staging Table** ကို အသုံးပြုရပါသည်:

```sql
-- ERP Financial Sync Staging Table (Idempotent & Auditable)
CREATE TABLE erp_journal_sync_queue (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE, -- e.g. 'POS_ZREPORT:STORE01:2026-12-28'
    channel ENUM('RETAIL_POS', 'ONLINE_B2C', 'B2B_WHOLESALE', 'WMS_ADJUST') NOT NULL,
    document_type ENUM('SALES_SUMMARY', 'INVOICE', 'CREDIT_MEMO', 'COGS_POSTING', 'PAYOUT_SETTLEMENT') NOT NULL,
    business_date DATE NOT NULL,
    currency CHAR(3) NOT NULL DEFAULT 'JPY',
    total_debit DECIMAL(16,2) NOT NULL,
    total_credit DECIMAL(16,2) NOT NULL,
    payload_json JSON NOT NULL, -- Pre-validated GL Account Lines
    sync_status ENUM('PENDING', 'SYNCED', 'FAILED', 'MANUAL_REVIEW') NOT NULL DEFAULT 'PENDING',
    erp_external_id VARCHAR(100) NULL,
    retry_count INT NOT NULL DEFAULT 0,
    last_error TEXT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    synced_at TIMESTAMP NULL,
    CHECK (total_debit = total_credit) -- Enforce Accounting Balance at DB Level!
);
```

---

## 4. ⚙️ Real-Work Production Pitfalls & Solutions

| Production Pitfall | Why It Happens | Senior Engineering Solution |
| :--- | :--- | :--- |
| **Duplicate Journal Entries** | ERP Webhook/API Timeout ဖြစ်ပြီး Worker က Retry လုပ်မိခြင်း | Deterministic `idempotency_key` (`CHANNEL:DOC_ID:EVENT`) ကို ERP ၏ `external_id` field တွင် Unique Constraint ထားပါ။ |
| **POS vs Online Summary Explosion** | POS အရောင်း 50,000/day ကို Order တစ်ခုချင်း ERP ထဲထည့်၍ ERP License/API Limit ပြည့်ခြင်း | Retail POS ကို **Daily Z-Report Consolidated Journal Entry (per Store + Payment Method + Tax Rate)** အဖြစ် Batch Post လုပ်ပါ။ |
| **Refund / Return COGS Mismatch** | Customer က ပစ္စည်းပြန်ပို့သော်လည်း Refund သာလုပ်ပြီး Inventory Asset ပြန်မတင်ခြင်း | Credit Memo ထုတ်ချိန်တွင် `Restockable` ဖြစ်ပါက `DR Inventory / CR COGS`၊ ပျက်စီးပါက `DR Shrinkage Expense / CR COGS` ခွဲ၍ Post လုပ်ပါ။ |
| **Closed Accounting Period Error** | လကုန်စာရင်းပိတ်ပြီး (Closed Period) နောက်မှ ယခင်လ Order Refund ဝင်လာခြင်း | ERP Period Lock ကို စစ်ဆေးပြီး Closed Period ဖြစ်ပါက **Current Open Period Date** ဖြင့် Posting Date ပြောင်းလဲသတ်မှတ်ပါ။ |
| **3-Way Match Failure (AP)** | Supplier Invoice ဈေးနှုန်းနှင့် PO ဈေးနှုန်း သို့မဟုတ် WMS လက်ခံအရေအတွက် မကိုက်ညီခြင်း | **PO Qty/Price == WMS Goods Receipt Qty == Supplier Invoice** 3-Way Match အောင်မြင်မှသာ Auto-Approve Payment လုပ်ပါ။ |
