---
title: "Sector 23: WMS (Warehouse Management System) — Architecture, Logic & Omnichannel Sync"
description: "Warehouse Management System (WMS) ၏ အဓိက Business Logic၊ Location Hierarchy၊ FEFO/FIFO Picking၊ Inventory Ledger Structure နှင့် Retail POS / B2B / Online Store များကြား Real-World Sync Architecture"
---

# 🏭 Sector 23: WMS (Warehouse Management System)

**WMS (Warehouse Management System)** သည် ကုန်ပစ္စည်းများ ဂိုဒေါင်အတွင်းသို့ စတင်ဝင်ရောက်ချိန် (**Inbound Receiving**) မှစ၍ စင်ပေါ်တင်သိမ်းဆည်းခြင်း (**Putaway**), ကောက်ယူထုပ်ပိုးခြင်း (**Picking & Packing**), နှင့် ပို့ဆောင်ခြင်း (**Outbound Dispatch**) အထိ Physical Stock တစ်ခုချင်းစီကို တိကျစွာ ထိန်းချုပ်သော စနစ်ဖြစ်ပါသည်။

E-Commerce (Online Store), Retail POS ဆိုင်ခွဲများနှင့် B2B Wholesale အော်ဒါများ အားလုံးသည် **တူညီသော ဂိုဒေါင် Stock Pool** မှ ခွဲဝေပို့ဆောင်ရသည့်အခါ WMS သည် **Physical Truth (လက်တွေ့ဂိုဒေါင်ရှိ အမှန်တကယ် Stock)** ၏ Single Source of Truth ဖြစ်လာပါသည်။

---

## 1. 🧭 Core WMS Lifecycle (Inbound → Storage → Outbound)

လုပ်ငန်းခွင် (Production Genba) တွင် WMS ၏ လုပ်ငန်းစဉ် ၆ ဆင့်ကို အောက်ပါအတိုင်း တင်းကျပ်စွာ လည်ပတ်ရပါသည်:

| Stage | Process Name | Real-World Action (Genba) | Inventory State Transition |
| :---: | :--- | :--- | :--- |
| **1** | **ASN & Receiving** | Supplier ထံမှ PO (Purchase Order) နှင့် ကိုက်ညီသော ကုန်ပစ္စည်းများကို Barcode Scan ဖတ်၍ လက်ခံခြင်း | `IN_TRANSIT` → `RECEIVED_DOCK` |
| **2** | **QC & Putaway** | အရည်အသွေးစစ်ဆေးပြီး သတ်မှတ် Zone / Aisle / Rack / Bin သို့ နေရာချထားခြင်း | `RECEIVED_DOCK` → `AVAILABLE` (or `QUARANTINE`) |
| **3** | **Allocation & Wave** | Online, POS Replenishment, B2B အော်ဒါများကို စုစည်းပြီး Pick List / Wave ထုတ်ပေးခြင်း | `AVAILABLE` → `ALLOCATED` |
| **4** | **Picking** | ဝန်ထမ်းများက Handheld Scanner ဖြင့် Bin မှ ကုန်ပစ္စည်းကောက်ယူခြင်း (Batch / Zone / Wave Pick) | `ALLOCATED` → `PICKED` |
| **5** | **Packing & Labeling** | Box ထုပ်ပိုးခြင်း၊ Weight စစ်ခြင်း၊ Carrier Shipping Label (Yamato/Sagawa/FedEx) ထုတ်ခြင်း | `PICKED` → `PACKED` |
| **6** | **Dispatch & Manifest** | ကားပေါ်တင်ပို့ပြီး ERP နှင့် OMS သို့ `SHIPPED` + Tracking Number Event ပို့ခြင်း | `PACKED` → `SHIPPED` (Deduct On-Hand) |

---

## 2. 🏗️ Most Used Production Structure: Location Hierarchy & Stock Formula

### A. Physical Location Hierarchy (4-Level Bin Addressing)
WMS တွင် SKU တစ်ခု၏ Quantity ကို "Warehouse 1 မှာ 100 ခုရှိတယ်" ဟု ရိုးရိုးမသိမ်းပါ။ **Bin-level** အထိ အတိအကျ သိမ်းရပါသည်:

```text
Warehouse (WH-TYO-01)
  └── Zone (COLD-A / AMBIENT-B / B2B-BULK / RETURNS-Q)
        └── Aisle (A01..A20)
              └── Rack / Bay (R01..R10)
                    └── Bin / Shelf (B01-L2)  <-- Scannable Barcode Location
```

### B. The Golden Inventory Quantity Formula (ATS / ATP)
Retail, B2B နှင့် Online Store များသို့ ရောင်းချနိုင်သော Stock (**Available-to-Sell / ATP**) ကို အောက်ပါ Formula ဖြင့် အမြဲတွက်ချက်ရပါသည်:

$$\text{Available (ATP)} = \text{OnHand} - \text{Allocated} - \text{Damaged/Quarantine} - \text{SafetyBuffer}$$

- **OnHand**: ဂိုဒေါင် Bin ထဲတွင် လက်တွေ့ရှိနေသော ပစ္စည်းအရေအတွက် (Shipped ဖြစ်မှသာ နုတ်ရမည်)
- **Allocated (Reserved)**: Online / B2B / Store Transfer အော်ဒါများအတွက် ချန်ထားပြီးသား ပစ္စည်း
- **SafetyBuffer**: Channel အလိုက် Overselling ကာကွယ်ရန် ချန်ထားသော အရန် Stock (ဥပမာ Flash Sale တွင် Online အတွက် Buffer 5 ခုချန်ခြင်း)

---

## 3. 🧠 Most Important WMS Business Logic (Real-Work Critical Rules)

### 1. Lot, Batch & Expiry Tracking (FEFO vs FIFO)
- **FIFO (First-In, First-Out)**: အရင်ဝင်လာသော ပစ္စည်းကို အရင်ထုတ်ခြင်း (Apparel, Electronics, General Retail)
- **FEFO (First-Expired, First-Out)**: သက်တမ်းအရင်ကုန်မည့် Lot ကို အရင်ထုတ်ခြင်း (**Food, Cosmetics, Pharma**)
- **B2B Shelf-Life Rule**: B2B Wholesale ဝယ်သူများ (ဥပမာ Supermarket Chain များ) သည် "Expiry Date အနည်းဆုံး ၆ လ ကျန်မှ လက်ခံမည်" (**1/3 Rule in Japan**) ဟု သတ်မှတ်လေ့ရှိသဖြင့် WMS Allocation Logic တွင် `expiry_date >= CURRENT_DATE + customer.min_shelf_life_days` စစ်ရပါသည်။

### 2. Picking Strategies by Channel (Retail vs B2B vs Online)
| Channel | Order Profile | Best WMS Picking Strategy | Unit of Measure (UoM) |
| :--- | :--- | :--- | :--- |
| **Online Store (B2C)** | 1–3 items per order, high daily volume | **Batch / Cluster Picking** (တစ်ခေါက်တည်း အော်ဒါ ၁၀–၂၀ ခု ပေါင်းကောက်) | **Each (Piece / 1x)** |
| **Retail POS Replenishment** | Weekly store restock across 50+ SKUs | **Zone Picking + Tote Consolidation** | **Inner Pack (6x / 12x)** |
| **B2B Wholesale** | Large volume, few SKUs, palletized | **Wave / Pallet Picking + SSCC-18 Label** | **Master Case (24x) / Pallet** |

### 3. Cycle Counting & Discrepancy Reconciliation
တစ်နှစ်တစ်ခါ ဂိုဒေါင်ပိတ်ပြီး စာရင်းစစ်ခြင်း (Annual Physical Count) အစား **ABC Cycle Counting** ကို အသုံးပြုကြသည်:
- **Class A SKUs** (အရောင်းအသွက်ဆုံး 20%): အပတ်စဉ် စစ်ဆေးခြင်း
- **Class B SKUs**: လစဉ် စစ်ဆေးခြင်း
- **Class C SKUs**: ၃ လတစ်ကြိမ် စစ်ဆေးခြင်း
- ကွာဟချက် (Shrinkage / Surplus) တွေ့ပါက `inventory_ledger` တွင် `ADJUSTMENT_LOSS` သို့မဟုတ် `ADJUSTMENT_GAIN` ဖြင့် **Append-Only Ledger Entry** ထည့်ပြီး ERP Accounting သို့ Cost Variance ပို့ရပါသည်။

---

## 4. 🗄️ Production Database Schema (Append-Only Ledger Pattern)

Senior Engineers များသည် Stock Table ကို `UPDATE quantity = quantity - 1` တိုက်ရိုက်လုပ်ရုံဖြင့် မရပ်ပါ။ **Immutable Stock Ledger** နှင့် **Snapshot Balance** တွဲသုံးရပါသည်:

```sql
-- 1. Physical Bin Balance (Current State per SKU + Bin + Lot)
CREATE TABLE wms_bin_inventory (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    warehouse_id BIGINT NOT NULL,
    bin_id BIGINT NOT NULL,
    sku_id BIGINT NOT NULL,
    lot_number VARCHAR(64) NULL,
    expiry_date DATE NULL,
    qty_on_hand INT NOT NULL DEFAULT 0,
    qty_allocated INT NOT NULL DEFAULT 0,
    version INT NOT NULL DEFAULT 1, -- Optimistic Locking
    updated_at TIMESTAMP NOT NULL,
    UNIQUE KEY uq_bin_sku_lot (warehouse_id, bin_id, sku_id, lot_number),
    CHECK (qty_on_hand >= 0),
    CHECK (qty_allocated >= 0 AND qty_allocated <= qty_on_hand)
);

-- 2. Immutable Movement Ledger (Audit Trail + ERP Cost Sync Source)
CREATE TABLE wms_stock_movements (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    movement_uuid CHAR(36) NOT NULL UNIQUE, -- Idempotency Key
    warehouse_id BIGINT NOT NULL,
    sku_id BIGINT NOT NULL,
    from_bin_id BIGINT NULL,
    to_bin_id BIGINT NULL,
    lot_number VARCHAR(64) NULL,
    movement_type ENUM('RECEIVE','PUTAWAY','ALLOCATE','PICK','SHIP','TRANSFER_OUT','TRANSFER_IN','RETURN_RESTOCK','DAMAGE','CYCLE_ADJUST') NOT NULL,
    qty_delta INT NOT NULL,
    unit_cost_snapshot DECIMAL(14,4) NULL, -- Landed Cost for ERP COGS
    reference_type VARCHAR(32) NOT NULL,   -- 'PO', 'ECOM_ORDER', 'B2B_SO', 'POS_TRANSFER'
    reference_id VARCHAR(64) NOT NULL,
    created_by BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 5. 🔄 Syncing WMS with Retail POS, B2B & Online Stores

```text
[Online Store / B2B Portal / Retail POS]
        │  1. Order Created (Reserve Request)
        ▼
      [OMS] ──(2. Pick/Fulfill Ticket)──▶ [WMS]
        ▲                                   │
        │  3. Inventory Delta (ATP Event)   │ 4. Goods Receipt / Shipped / Damage
        └───────────────────────────────────┴──────────────▶ [ERP Finance (GL & COGS)]
```

### Real-Work Sync Rules (Critical for Production)
1. **Never Sync Full Catalog Every Minute**: SKU 50,000 ကို ၁ မိနစ်တစ်ခါ Full Sync လုပ်ပါက DB နှင့် API Rate Limit ပြိုလဲတတ်သည်။ **Event-Driven Delta Sync** (`stock.changed` event via Kafka/SQS) + ညစဉ် **Full Nightly Reconciliation** တွဲသုံးပါ။
2. **UoM Conversion Guard**: Supplier က Master Case (1 Case = 24 Pcs) ဖြင့် ပို့သော်လည်း WMS Database အတွင်း၌ **Base Unit (Piece = 1)** ဖြင့်သာ အမြဲသိမ်းပါ။ B2B နှင့် Online ကြား Unit မှားယွင်းတွက်ချက်မှု (24x Stock Bug) ကို ကာကွယ်နိုင်သည်။
3. **Short-Pick Handling**: ဂိုဒေါင်ထဲတွင် System ပေါ်၌ 5 ခုပြသော်လည်း လက်တွေ့ 3 ခုသာ တွေ့သည့်အခါ (**Short Pick**), WMS က `short_picked` Event ကို OMS သို့ ချက်ချင်းပို့၍ (က) အခြားဂိုဒေါင်မှ Split Ship လုပ်ခြင်း သို့မဟုတ် (ခ) ကျန် 2 ခုအတွက် Auto-Refund / Backorder ဖန်တီးခြင်း လုပ်ဆောင်ရပါသည်။
