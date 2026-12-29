---
title: "Sector 25: Distributed OMS (Order Management System) — Omnichannel Routing & Sync"
description: "Distributed Order Management System (OMS) ၏ အဓိက Business Logic၊ Smart Order Routing (DOM)၊ Split Shipment၊ BOPIS/BORIS နှင့် Retail POS, B2B, Online Store များကြား Unified Order Orchestration"
---

# 🔀 Sector 25: Distributed OMS (Order Management System)

E-Commerce Storefront တစ်ခုတည်းသာ ရှိချိန်တွင် Order Table တစ်ခုတည်းဖြင့် လုံလောက်သော်လည်း **Online Store (Web/App) + Retail POS ဆိုင်ခွဲများ + B2B Wholesale + Marketplace (Amazon/Rakuten/Shopee)** အားလုံးကို တစ်ပြိုင်နက် လည်ပတ်လာသည့်အခါ **Distributed OMS (DOM)** သည် အလယ်ဗဟိုမှ ညှိနှိုင်းထိန်းချုပ်ပေးသော **Central Brain / Orchestrator** ဖြစ်လာပါသည်။

---

## 1. 🧠 Why Distributed OMS Exists (The Omnichannel Hub)

```text
[EC-CUBE / Shopify]   [Retail POS Stores]   [B2B Portal / EDI]   [Amazon / Rakuten]
        │                     │                     │                     │
        └─────────────────────┴──────────┬──────────┴─────────────────────┘
                                         ▼
                        ┌─────────────────────────────────┐
                        │  DISTRIBUTED OMS (Orchestrator) │
                        │  • Unified Order Normalization  │
                        │  • Global ATP Inventory View    │
                        │  • Smart Sourcing & Split Rules │
                        │  • Returns / Exchanges / RMA    │
                        └────────┬───────────────┬────────┘
                                 ▼               ▼
                      [WMS / Store Ship]   [ERP Finance & CRM]
```

### Key Omnichannel Fulfillment Models Powered by OMS
1. **BOPIS (Buy Online, Pick Up In Store)**: အွန်လိုင်းမှ ဝယ်ယူပြီး အနီးဆုံး Retail POS ဆိုင်ခွဲတွင် ၂ နာရီအတွင်း သွားယူခြင်း
2. **BORIS (Buy Online, Return In Store)**: အွန်လိုင်းမှ ဝယ်ထားသော ပစ္စည်းကို Retail ဆိုင်ခွဲတွင် ပြန်အပ်ပြီး POS မှ Refund / Store Credit ထုတ်ပေးခြင်း
3. **Ship-from-Store (SFS)**: ဗဟိုဂိုဒေါင် (WMS) တွင် Stock ပြတ်သွားပါက Stock ပိုလျှံနေသော Retail ဆိုင်ခွဲမှ တိုက်ရိုက် Parcel ထုပ်ပို့ခြင်း
4. **Endless Aisle**: Retail ဆိုင်ခွဲတွင် Size/Color ပြတ်နေပါက POS Tablet မှတစ်ဆင့် ဗဟိုဂိုဒေါင် Stock ကို မှာယူပြီး Customer အိမ်သို့ တိုက်ရိုက်ပို့ပေးခြင်း

---

## 2. 🎯 Most Important OMS Logic: Distributed Order Routing (DOM)

Order တစ်ခုဝင်လာသည့်အခါ မည်သည့် Warehouse သို့မဟုတ် Retail Store မှ ပို့ဆောင်မည်ကို OMS ၏ **Sourcing Scoring Engine** က အလိုအလျောက် ဆုံးဖြတ်ပေးရပါသည်:

### Weighted Routing Score Formula
$$\text{NodeScore} = w_1(\text{CanFulfill100\%}) + w_2(\text{ShippingCost}^{-1}) + w_3(\text{Distance}^{-1}) + w_4(\text{StoreCapacity}) - w_5(\text{SplitPenalty})$$

**Production Routing Priority Order (Most Common in Real Work):**
1. **Hard Filter**: မှာယူထားသော SKU ၏ `ATP >= OrderedQty` ရှိသော Node များကိုသာ ရွေးချယ်ခြင်း (နှင့် B2B ဖြစ်ပါက `min_shelf_life` စစ်ခြင်း)
2. **Minimize Split Shipments**: Order တစ်ခုတည်းကို ဂိုဒေါင် ၂ ခုခွဲပို့ပါက Shipping Cost ၂ ဆကုန်ကျမည်ဖြစ်၍ **Single-Location Fulfillment** ကို အမြဲဦးစားပေးခြင်း
3. **Proximity / Shipping Zone**: Customer Postal Code နှင့် အနီးဆုံး Warehouse/Store ကို ရွေးချယ်ခြင်း (Delivery SLA 1-2 Days)
4. **Inventory Balancing**: ဆိုင်ခွဲတစ်ခုတွင် နေ့စဉ် Pick Capacity (ဥပမာ 50 parcels/day) ပြည့်သွားပါက အလိုအလျောက် Next Best Node သို့ Route ပြောင်းခြင်း

---

## 3. 🗄️ Most Used Production Data Structure (Order vs Fulfillment Split)

Real-work OMS တွင် **Customer Order (Commercial Intent)** နှင့် **Fulfillment Order (Execution Ticket)** ကို **အမြဲတမ်း Table ခွဲထားရပါသည်**။ သို့မှသာ Split Shipment, Partial Cancel, Backorder နှင့် Re-routing များကို အမှားမရှိ ကိုင်တွယ်နိုင်မည်။

```sql
-- 1. Unified Commercial Order (Normalized across Web, POS, B2B, Marketplace)
CREATE TABLE oms_orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(64) NOT NULL UNIQUE,
    channel ENUM('ONLINE_WEB', 'MOBILE_APP', 'RETAIL_POS', 'B2B_PORTAL', 'MARKETPLACE') NOT NULL,
    external_order_id VARCHAR(128) NULL,
    customer_id BIGINT NOT NULL,
    currency CHAR(3) NOT NULL DEFAULT 'JPY',
    subtotal_amount DECIMAL(14,2) NOT NULL,
    tax_amount DECIMAL(14,2) NOT NULL,
    shipping_amount DECIMAL(14,2) NOT NULL,
    grand_total DECIMAL(14,2) NOT NULL,
    order_status ENUM('CREATED','CONFIRMED','ALLOCATED','PARTIALLY_SHIPPED','FULFILLED','CANCELLED','RETURNED') NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uq_channel_ext (channel, external_order_id)
);

-- 2. Fulfillment Orders (1 Commercial Order -> 1..N Warehouses or Retail Stores)
CREATE TABLE oms_fulfillments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    oms_order_id BIGINT NOT NULL,
    fulfillment_node_type ENUM('WMS_WAREHOUSE', 'RETAIL_STORE', '3PL_DROPSHIP') NOT NULL,
    fulfillment_node_id BIGINT NOT NULL,
    fulfillment_status ENUM('PENDING','ROUTED_TO_WMS','PICKING','PACKED','SHIPPED','READY_FOR_PICKUP','DELIVERED','REJECTED') NOT NULL,
    carrier_code VARCHAR(32) NULL,
    tracking_number VARCHAR(100) NULL,
    shipped_at TIMESTAMP NULL,
    FOREIGN KEY (oms_order_id) REFERENCES oms_orders(id)
);
```

---

## 4. 🔄 Real-Work Order Sync & Production Edge Cases

| Edge Case | What Goes Wrong in Real Work | Production OMS Pattern |
| :--- | :--- | :--- |
| **Partial Shipment + Partial Capture** | Item 2 ခုမှာ Item 1 ခုသာ Ship ပြီး ကျန် 1 ခု Out-of-Stock ဖြစ်သွားခြင်း | Payment Auth ကို Ship ဖြစ်သည့် Item တန်ဖိုးအတိုင်းသာ **Partial Capture** လုပ်ပြီး ကျန်ပမာဏကို Release/Void လုပ်ပါ။ |
| **Store Rejects SFS Order** | Retail ဆိုင်ခွဲတွင် System ပေါ်၌ 1 ခုပြသော်လည်း ပစ္စည်းပျောက်နေ၍ Reject လုပ်ခြင်း | OMS က `REJECTED` Event လက်ခံရသည်နှင့် ထို Store ၏ SKU ကို `0` သို့ Auto-Adjust လုပ်ပြီး **Auto Re-Route** ဖြင့် Next Warehouse သို့ ချက်ချင်းလွှဲပေးပါ။ |
| **Cancel Race Condition** | Customer က "Cancel Order" နှိပ်ချိန်တွင် WMS က ပစ္စည်းထုပ်ပြီး ကားပေါ်တင်နေပြီဖြစ်ခြင်း | Cancel Request သည် Synchronous မဟုတ်ဘဲ `CANCEL_REQUESTED` အဖြစ် WMS သို့ စစ်ဆေးခိုင်းပြီး WMS က `PACKED/SHIPPED` မဖြစ်သေးမှသာ Cancel Confirm လုပ်ပါ။ |
| **B2B Backorder & Partial Release** | B2B ဝယ်သူက SKU 500 မှာသော်လည်း 300 သာ ရှိသေးခြင်း | Customer Profile ပေါ်မူတည်၍ `allow_partial_shipment = true` ဖြစ်ပါက 300 ကို ချက်ချင်း Fulfill လုပ်ပြီး ကျန် 200 ကို `BACKORDERED` Fulfillment Ticket ခွဲထားပါ။ |
