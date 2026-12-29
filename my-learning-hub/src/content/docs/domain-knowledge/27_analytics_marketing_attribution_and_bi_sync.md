---
title: "Sector 27: Analytics, BI & Marketing Attribution — Syncing Sales, Costs & ROAS Across Channels"
description: "Retail POS, B2B နှင့် Online Store များ၏ Sales, COGS, Ad Spend နှင့် Customer Data များကို Data Warehouse (Star Schema) တွင် ပေါင်းစည်း၍ Net Margin, MER, LTV:CAC နှင့် Attribution တွက်ချက်နည်း"
---

# 📈 Sector 27: Analytics, BI & Marketing Attribution (Omnichannel Sync)

Online Ads (Meta, Google, TikTok, LINE) တွင် ကြော်ငြာငွေသုံးစွဲလိုက်သော်လည်း Customer က **Online တွင်ကြည့်ပြီး Retail POS ဆိုင်ခွဲတွင် သွားဝယ်ခြင်း (ROPO — Research Online, Purchase Offline)** သို့မဟုတ် **B2B Lead ဖြစ်သွားခြင်း** များသည် နေ့စဉ်ဖြစ်ပွားနေပါသည်။

ထို့ကြောင့် Modern Commerce Engineering တွင် **Analytics & Marketing Layer** သည် Online Store, Retail POS, B2B ERP, WMS နှင့် Ad Platforms များမှ Sales နှင့် Costs များကို **Single Data Warehouse** တစ်ခုတည်းတွင် ပေါင်းစည်းတွက်ချက်ပေးရပါသည်။

---

## 1. 🏗️ Most Used Modern Analytics Architecture (ELT + Medallion Layers)

Production တွင် Operational Database (MySQL/Postgres) ပေါ်၌ Heavy BI Query များ တိုက်ရိုက်မ run ရပါ (Checkout နှင့် POS နှေးကွေး/Crash ဖြစ်တတ်သည်)။ **ELT Pipeline → Cloud Data Warehouse (BigQuery / Snowflake / Redshift)** ကို အသုံးပြုကြသည်:

```text
[Online DB] [POS DB] [B2B ERP] [WMS COGS] [Meta/Google Ads] [GA4 / CAPI]
      │         │        │         │              │               │
      └─────────┴────────┴────┬────┴──────────────┴───────────────┘
                              ▼ (Fivetran / Airbyte / CDC Debezium)
               ┌──────────────────────────────┐
               │   BRONZE (Raw Immutable)     │  <-- Exact API / DB Snapshots
               ├──────────────────────────────┤
               │   SILVER (Cleaned / dbt)     │  <-- Deduped, Currency Normalized, Unified SKUs
               ├──────────────────────────────┤
               │   GOLD (Star Schema Marts)   │  <-- fact_sales, fact_costs, dim_customer, dim_product
               └──────────────┬───────────────┘
                              ▼
             [BI Dashboards (Looker / Metabase / Tableau) & Reverse ETL to CRM/Ads]
```

---

## 2. 📐 Most Important Formulas: True Omnichannel Profitability

Marketing Team များသည် **ROAS** တစ်ခုတည်းကိုသာ ကြည့်၍ ဆုံးဖြတ်တတ်သော်လည်း **COGS (ERP/WMS)**, **Shipping**, **Payment Fees**, နှင့် **Returns** များမပါလျှင် အရှုံးပေါ်နေသော Campaign ကို အမြတ်ထွက်သည်ဟု အထင်မှားတတ်ပါသည်။

### The 6 Essential Production KPIs
1. **Net Sales**:
   $$\text{Net Sales} = \text{Gross Sales} - \text{Discounts} - \text{Returns/Refunds} - \text{Sales Tax}$$
2. **Contribution Margin (True Profit per Order — Synced with ERP/WMS)**:
   $$\text{Contribution Margin} = \text{Net Sales} - \text{COGS} - \text{Shipping/3PL} - \text{Payment Fees} - \text{Ad Spend}$$
3. **MER (Marketing Efficiency Ratio — Blended Omnichannel ROAS)**:
   $$\text{MER} = \frac{\text{Total Net Revenue (Online + Retail POS + B2B)}}{\text{Total Marketing Spend}}$$
4. **Gross Margin %**:
   $$\text{Gross Margin \%} = \frac{\text{Net Sales} - \text{COGS}}{\text{Net Sales}} \times 100$$
5. **CAC (Customer Acquisition Cost)** & **LTV:CAC Ratio** (Healthy Target: $\ge 3:1$):
   $$\text{CAC} = \frac{\text{Total Acquisition Spend}}{\text{New First-Time Customers Acquired}}$$
6. **Cohort Retention Rate**: လတစ်လတွင် စတင်ဝယ်ယူခဲ့သော Customer အုပ်စု (Cohort) ၏ 30 / 60 / 90 / 180 ရက်အကြာ ပြန်လည်ဝယ်ယူနှုန်း။

---

## 3. 🗄️ Most Used BI Data Structure: Unified Star Schema (Gold Layer)

Retail POS, B2B နှင့် Online Store ၃ ခုလုံး၏ Sales နှင့် Costs ကို Query တစ်ကြောင်းတည်းဖြင့် နှိုင်းယှဉ်နိုင်ရန် **Dimensional Modeling (Star Schema)** ကို အသုံးပြုကြသည်:

```sql
-- Unified Omnichannel Sales & Cost Fact Table (1 Row = 1 Order Line Item across ALL Channels)
CREATE TABLE gold_fact_order_lines (
    order_line_sk BIGINT PRIMARY KEY,
    order_date_key INT NOT NULL,          -- YYYYMMDD (Joins dim_date)
    channel_key INT NOT NULL,             -- 'ONLINE_WEB', 'RETAIL_POS', 'B2B_WHOLESALE'
    store_or_warehouse_key INT NOT NULL,  -- Joins dim_location
    customer_golden_key BIGINT NOT NULL,  -- Joins dim_customer (from CRM Golden Record)
    product_sku_key BIGINT NOT NULL,      -- Joins dim_product (Unified Master SKU)
    campaign_key INT NULL,                -- Joins dim_marketing_campaign
    currency_code CHAR(3) NOT NULL,
    fx_rate_to_base DECIMAL(12,6) NOT NULL,
    qty_sold INT NOT NULL,
    qty_returned INT NOT NULL DEFAULT 0,
    gross_revenue_base DECIMAL(14,2) NOT NULL,
    discount_amount_base DECIMAL(14,2) NOT NULL,
    return_amount_base DECIMAL(14,2) NOT NULL DEFAULT 0,
    net_revenue_base DECIMAL(14,2) NOT NULL,
    cogs_amount_base DECIMAL(14,2) NOT NULL,       -- Synced from ERP / WMS Landed Cost!
    fulfillment_cost_base DECIMAL(14,2) NOT NULL,  -- Pick/Pack + Shipping Label Cost
    payment_fee_base DECIMAL(14,2) NOT NULL,       -- Stripe / Card Terminal Fee
    contribution_margin_base DECIMAL(14,2) NOT NULL
);
```

---

## 4. 🎯 Marketing Attribution & Server-Side Tracking (CAPI + Offline Conversions)

Browser Cookie များ (iOS Safari ITP, Ad Blockers) ကြောင့် Client-side Pixel Tracking သည် Conversion 30–40% ခန့် ပျောက်ဆုံးနေပါသည်။ Production တွင် **Server-Side Tracking + Offline Conversion Sync** တွဲသုံးရပါသည်:

1. **Server-Side CAPI (Meta Conversions API / Google Enhanced Conversions)**:
   - Checkout Backend မှ `order.paid` Event ထွက်သည်နှင့် **Hashed Email/Phone (SHA-256)** + `event_id` (Deduplication Key) + `fbp/fbc/gclid` ကို Server-to-Server ပို့ခြင်း
2. **Offline Conversion Sync (POS & B2B → Ad Platforms)**:
   - Retail POS တွင် ဝယ်ယူသူက Loyalty Card/Phone ပေးခဲ့ပါက သို့မဟုတ် B2B Deal ပိတ်သွားပါက ညစဉ် Reverse ETL ဖြင့် Hashed Email/Phone + Net Order Value ကို Google/Meta Offline Conversions API သို့ ပြန်ပို့ခြင်း (ROPO Attribution!)
3. **Attribution Models**:
   - **Last-Click**: နောက်ဆုံး Click ကို 100% Credit ပေးခြင်း (Short-cycle promo များအတွက်)
   - **Data-Driven / Time-Decay**: Multi-touch journey တစ်လျှောက် ဝယ်ယူခါနီး Touchpoint များကို အလေးချိန်ပိုပေးခြင်း
   - **MMM (Marketing Mix Modeling) & Geo-Holdout Tests**: Offline Retail + TV/Billboard + Digital Ads များ၏ True Incremental Lift ကို တိုင်းတာခြင်း

---

## 5. ⚠️ Real-Work Analytics & Marketing Sync Pitfalls

| Pitfall | Real-World Symptom | Production Engineering Fix |
| :--- | :--- | :--- |
| **Double-Counting Pixel + CAPI** | Meta Ads Manager တွင် Revenue ၂ ဆတက်ပြနေခြင်း | Browser Pixel နှင့် Server CAPI နှစ်ခုလုံးတွင် **တူညီသော `event_id` (e.g. `order_12345`)** ထည့်ပို့၍ Deduplicate လုပ်ပါ။ |
| **Timezone & Currency Drift** | Online Store က UTC၊ Retail POS က JST (+09:00)၊ B2B က USD ဖြစ်နေ၍ Daily Sales မကိုက်ခြင်း | Fact Table တွင် `business_date_local` (Store/Org Timezone) နှင့် `fx_rate_to_base` (Order Date FX Rate) ကို အမြဲ Snapshot သိမ်းပါ။ |
| **Stale COGS in Margin Reports** | Supplier ဈေးတက်သွားသော်လည်း Analytics တွင် ယခင်နှစ် Cost အဟောင်းဖြင့် Profit တွက်နေခြင်း | `gold_fact_order_lines.cogs_amount_base` ကို ERP ၏ **Shipped-Date WAC/FIFO Cost** မှ တိုက်ရိုက် Sync ယူပါ။ |
| **Returns Not Deducted** | ကြော်ငြာကြောင့် အရောင်းတက်သော်လည်း Return 40% ပြန်ဝင်နေသော SKU ကို Ads ဆက်မောင်းနေခြင်း | `net_revenue_base` နှင့် `contribution_margin_base` တွင် Return/Refund များကို နေ့စဉ် Re-aggregate (Incremental dbt model) လုပ်ပါ။ |
