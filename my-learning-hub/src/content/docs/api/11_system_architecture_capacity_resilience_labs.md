---
title: "11. System Architecture: Capacity Math, SLOs & Resilience Labs"
description: "Principal System Architect Playbook: API Traffic/QPS/Bandwidth/RAM တွက်ချက်ပုံ၊ Error Budgets, Multi-Option Trade-off Matrices, Flash Sale Architecture နှင့် Zero-Downtime Migrations"
---

> **Mid-Level မှ Senior / System Architect အဆင့်သို့ တက်လှမ်းသည့်အခါ API Endpoint ရေးတတ်ရုံသာမက "100,000 DAU အတွက် QPS, Bandwidth, Redis RAM ဘယ်လောက်လိုမလဲ?"၊ "Traffic 10x တက်လာရင် ဘယ် Component က အရင်ပြိုကျမလဲ?" ဆိုသည်များကို ကိန်းဂဏန်းများဖြင့် တွက်ချက်ဒီဇိုင်းဆွဲနိုင်ရပါမည်။**

---

## ၁။ Back-of-the-Envelope Capacity Estimation (API Traffic တွက်ချက်နည်း)

Project အသစ်တစ်ခုအတွက် Infrastructure မဝယ်မီ အောက်ပါအတိုင်း တွက်ချက်ရပါသည်:

### ဥပမာ: 100,000 DAU (Daily Active Users) E-Commerce API
1. **Average QPS**:
   - User ၁ ယောက်လျှင် တစ်နေ့ API Calls = 20 requests
   - Total Daily Requests = `100,000 × 20 = 2,000,000 requests/day`
   - Average QPS = `2,000,000 / 86,400 seconds ≈ 23 QPS`
2. **Peak Burst QPS (3x to 5x Rule)**:
   - ညနေ ၈ နာရီ Peak Hour သို့မဟုတ် Campaign ချိန်တွင် Peak = `23 × 5 ≈ 115 QPS` (Flash Sale ဖြစ်ပါက 10x–50x အထိ တွက်ရသည်)။
3. **Bandwidth (REST JSON vs gRPC Protobuf)**:
   - Average Response = `5 KB` (JSON) → `115 QPS × 5 KB = 575 KB/s ≈ 4.6 Mbps`
   - Internal Microservices များတွင် **gRPC (1.2 KB Protobuf)** သုံးပါက Bandwidth 75% ခန့် သက်သာသည်။
4. **Redis Idempotency & Rate-Limit RAM Sizing**:
   - Daily `POST /v1/orders` = `50,000 orders/day`
   - Idempotency Key ၁ ခုစာ (Key + JSON response cached 24h) = `~2 KB`
   - Total Redis RAM needed = `50,000 × 2 KB = 100 MB` (အလွန်သက်သာပြီး Single Redis Node ဖြင့် လုံလောက်သည်)။
5. **Database Connection Pool Sizing**:
   - Formula: `pool_size = (CPU_cores × 2) + effective_spindle_count`
   - 4-core RDS Postgres/MySQL SSD တစ်လုံးအတွက် Optimal Pool Size မှာ `10–20` ခန့်သာ ဖြစ်သည်။ (App Pod 20 ခုရှိလျှင် Pod ၁ ခုလျှင် Max Pool 100 ထားမိပါက DB Connections 2,000 ဖြစ်ပြီး DB Crash ဖြစ်တတ်သဖြင့် **PgBouncer / RDS Proxy** သုံးရသည်)။

---

## ２။ NFRs & SLOs (Service Level Objectives & Error Budgets)

| Availability SLO | တစ်နှစ်လျှင် Down ခွင့်ရှိသော အချိန် | တစ်လလျှင် Down ခွင့်ရှိသော အချိန် (Error Budget) | သင့်တော်သော System |
| :--- | :--- | :--- | :--- |
| **99.9% (Three 9s)** | 8.76 hours | 43.8 minutes | Standard SaaS, Internal Admin Tools |
| **99.95%** | 4.38 hours | 21.9 minutes | E-Commerce Storefront, B2B APIs |
| **99.99% (Four 9s)** | 52.6 minutes | 4.38 minutes | Payment Gateways, Auth Services |

- **Latency Target**: `p50 < 40ms`, `p95 < 150ms`, `p99 < 400ms` (Mean/Average ကို ဘယ်တော့မှ SLO မထားရ — Outlier နှေးသူ 1% ကို `p99` ဖြင့် တိုင်းတာရသည်)။

---

## ၃။ Multi-Option Architecture Trade-Offs (Real-Work Case Studies)

### Case Study: Flash Sale Order API (10,000 Peak QPS)
User ၁၀,၀၀၀ က တစ်စက္ကန့်တည်းမှာ "Buy Now" နှိပ်သည့်အခါ Option ၃ ခု နှိုင်းယှဉ်ခြင်း:

| Option | Architecture | Pros | Cons | Reversibility |
| :--- | :--- | :--- | :--- | :--- |
| **Option A: Pragmatic** | REST → Single MySQL `SELECT ... FOR UPDATE` | ရိုးရှင်းသည်၊ Strong consistency | Lock contention ကြောင့် 500 QPS ကျော်လျှင် DB Timeout တက်မည် | Two-way door |
| **Option B: Balanced (Recommended)** | REST + **Redis Atomic `DECR` Stock** → **SQS/BullMQ** → MySQL Worker | 10,000+ QPS ခံနိုင်သည်၊ DB မပြိုကျပါ | Eventual consistency (Client က `202 Accepted` + Polling/SSE ဖြင့် စောင့်ရမည်) | Two-way door |
| **Option C: High-Scale** | Multi-Region Kafka + Sharded Inventory DB | 100,000+ QPS | Infra cost နှင့် Operational complexity အလွန်မြင့်သည် | One-way door |

---

## ４။ Zero-Downtime API Evolution (Expand-and-Contract Pattern)

Production တွင် Client များ သုံးနေဆဲ API Field သို့မဟုတ် DB Column ကို Service မရပ်ဘဲ ပြောင်းလဲလိုပါက **Expand-and-Contract** ၃ ဆင့်ဖြင့် လုပ်ဆောင်ရသည်:

```mermaid
flowchart LR
    S1["1. EXPAND: Add new field (dual-write / return both old & new)"] --> S2["2. MIGRATE: Update all Clients & Backfill old rows"]
    S2 --> S3["3. CONTRACT: Remove old field after 0 traffic verified"]
```

1. **Expand**: API Response တွင် Field အဟောင်း (`price`) ရော Field အသစ် (`price_amount`) ပါ ၂ ခုလုံး ပြန်ပေးထားသည်။
2. **Migrate**: Mobile/Web Client အားလုံးကို `price_amount` သုံးရန် Update တင်ပြီး Metrics တွင် `price` သုံးသူ 0% ဖြစ်သည်အထိ စောင့်ကြည့်သည်။
3. **Contract**: Deprecated field ကို ဘေးကင်းစွာ ဖယ်ရှားသည်။

---

## 🎉 ဂုဏ်ယူပါသည်!

**API 設計・実装 (API Design & Implementation)** Master Track (၁၂) ခန်းလုံးကို အောင်မြင်စွာ လေ့လာပြီးစီးပါပြီ။ Basic Concept မှ Mid/Senior System Architect Level အထိ **REST, gRPC, GraphQL, WebSockets, SSE, Webhooks, AI/MCP APIs နှင့် Capacity/Resilience Engineering** တို့ကို လက်တွေ့လုပ်ငန်းခွင်တွင် အပြည့်အဝ အသုံးချနိုင်ပြီ ဖြစ်ပါသည်။
