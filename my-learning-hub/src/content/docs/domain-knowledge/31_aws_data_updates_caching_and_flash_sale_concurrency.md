---
title: "31. Data Updates, Caching & Flash Sale Concurrency on AWS"
description: "CMS Cache Invalidation, Cache Stampede Prevention, Read Replica Lag (Read-Your-Own-Writes), RDS Proxy နှင့် Flash Sale Redis+SQS Concurrency Architecture (မြန်မာဘာသာ)"
---

> **CMS နှင့် E-Commerce စနစ်များတွင် Data Update သဘောသဘာဝ လုံးဝ ဆန့်ကျင်ဘက် ဖြစ်နေပါသည် — CMS သည် Read-Heavy (99:1 — ဖတ်သူ ၉၉ ယောက်၊ ရေးသူ ၁ ယောက်) ဖြစ်ပြီး E-Commerce Checkout သည် Write-Critical (Stock ၁ ခုတည်းကို လူ ၁၀၀ ပြိုင်ဝယ်လျှင် မှား၍ မရ) ဖြစ်ပါသည်။**

---

## ၁။ CMS Data Updates & CloudFront Caching Patterns

1. **Stale-While-Revalidate (User စောင့်စရာမလိုဘဲ Cache Update ဖြစ်စေခြင်း)**:
   - CloudFront Response Header တွင် `Cache-Control: public, max-age=60, stale-while-revalidate=300` ထားပါ။
   - *(ဘာကြောင့် ဒီ Header ကို သုံးရသလဲ? — 1 minute ကျော်သွား၍ Cache သက်တမ်းကုန်လျှင်တောင် User ကို စောင့်ခိုင်းမနေဘဲ Cache အဟောင်းကို ချက်ချင်းပြပေးပြီး နောက်ကွယ်မှ Origin Server ဆီက Data အသစ်ကို အလိုအလျောက် ပြန်ဖြည့်ပေးသောကြောင့် ဖြစ်သည်)*။
2. **Selective Invalidation (`/*` Wildcard ကို ရှောင်ခြင်း)**:
   - Editor က Blog/Product Page တစ်ခု Publish လုပ်လိုက်လျှင် **EventBridge + Lambda** မှတဆင့် ပြောင်းလဲသော Path (`/products/sku-1024`, `/`) ကိုသာ `CreateInvalidation` ခေါ်ပါ *(ဘာကြောင့် `/*` မလုပ်ရသလဲ? — Site တစ်ခုလုံး Cache ဖျက်လိုက်ပါက User ထောင်သောင်းချီ Origin DB ဆီ တပြိုင်တည်း ဝင်တိုးပြီး Server နှေးသွားမည် ဖြစ်သောကြောင့် ဖြစ်သည်)*။
3. **Cache Stampede / Thundering Herd Prevention**:
   - Hot Redis Key Expire ဖြစ်ချိန် Request 500 ခုလုံး DB ဆီ တပြိုင်တည်း မဝင်စေရန် Redis Mutex Lock (`SET lock:home 1 EX 10 NX`) သုံး၍ Request ၁ ခုတည်းကိုသာ DB Query ဆွဲခိုင်းပါ *(ကျန် 499 ခုက Old Stale Data ကိုသာ ယူသုံးသွားမည် ဖြစ်၍ DB CPU 100% မတက်တော့ပါ)*။

---

## ၂။ Read Replica Lag & RDS Connection Exhaustion

### Problem A: Read Replica Lag ("Update လုပ်ပြီး Data အဟောင်း မြင်နေရခြင်း")
- **ဘာကြောင့် ဖြစ်သလဲ?**: User က Shipping Address Update (Write to Primary DB) လုပ်ပြီး Redirect ဖြစ်သွားချိန် Copy DB (Read Replica) မှ ဖတ်မိရာ Sync ရောက်ဖို့ `50–500ms` နောက်ကျနေသဖြင့် Address အဟောင်း ပြန်ပေါ်နေခြင်း ဖြစ်သည်။
- **Fix (Read-Your-Own-Writes)**: Write လုပ်ပြီးတိုင်း Redis တွင် `stick_primary:{user_id}` ကို **5 seconds TTL** ဖြင့် သိမ်းထားပြီး ထို 5s အတွင်း ထို User ၏ Read Query များကို Primary RDS ဆီသို့သာ Route လုပ်ပါ။

### Problem B: RDS `Too many connections`
- **ဘာကြောင့် ဖြစ်သလဲ?**: Traffic Spike ချိန် ECS Task ၃၀ ခု (သို့) Lambda ၅၀၀ ခု တပြိုင်တည်း DB ချိတ်လိုက်ရာ RDS ၏ `max_connections` Limit ပြည့်သွားသောကြောင့် ဖြစ်သည်။
- **Fix**: App နှင့် RDS ကြားတွင် **Amazon RDS Proxy** ထည့်ပါ *(App Connections 1,000 ကို DB Connections 20 ခန့်အဖြစ် ထိန်းညှိ Pool လုပ်ပေးပြီး Failover ချိန်တွင်လည်း Connection မပြတ်အောင် ထိန်းပေးသည်)*။

---

## ၃။ Flash Sale & High-Concurrency Inventory Architecture

Auto Scaling သည် Task အသစ်တက်ရန် **2–4 minutes** ကြာသောကြောင့် ည ၈:၀၀ Flash Sale တွင် RDS `SELECT ... FOR UPDATE` သုံးပါက DB Row Lock များ ပိတ်ဆို့ပြီး System Crash ဖြစ်မည်။

```mermaid
sequenceDiagram
    participant U as User
    participant CF as CloudFront Waiting Room
    participant API as ECS API (Idempotency-Key)
    participant R as ElastiCache Redis
    participant Q as Amazon SQS
    participant W as Worker -> RDS

    U->>CF: Click Buy Now (10,000 QPS)
    CF->>API: Rate-controlled Traffic (e.g. 500/s)
    API->>R: DECR stock:sku_1024
    alt Stock < 0
        API->>R: INCR stock:sku_1024 (Rollback)
        API-->>U: 422 Out of Stock
    else Stock >= 0
        API->>Q: Enqueue Order Creation
        API-->>U: 202 Accepted (order_id)
        Q->>W: Worker processes DB TX + Payment
    end
```

---

## ၄။ Transactional Outbox & Zero-Downtime DB Migrations

1. **Transactional Outbox Pattern (DB ↔ Search/Cache Sync)**:
   - Product Price/Stock ပြောင်းလဲသည့်အခါ RDS Transaction တစ်ခုတည်းမှာပဲ `outbox_events` Table ထဲ Event ထည့်ပြီး Worker မှတဆင့် `pgvector`/OpenSearch နှင့် Redis Cache ကို Sync လုပ်ပါ *(ဘာကြောင့်လဲ? — DB Save ပြီးမှ Search Update ခေါ်ရာတွင် Network ပြတ်သွားပါက DB မှာ ဈေးပြောင်းပြီး Search မှာ ဈေးအဟောင်း ကျန်နေမည့် Dual-write bug မဖြစ်စေရန် ဖြစ်သည်)*။
2. **Zero-Downtime Migrations (Expand-and-Contract)**:
   - Deploy 1 (**Expand**): Column အသစ် Nullable ထည့် + Code v2 (Dual-write) Deploy *(Deploy လုပ်နေစဉ် Old Container များက Column အဟောင်းကို ဆက်သုံးနိုင်စေရန်)*။
   - Step 2 (**Migrate**): Old rows များကို Backfill လုပ်။
   - Deploy 2 (**Contract**): Old Container မရှိတော့မှ Old Column ကို ဖယ်ရှား။

👉 **နောက်တစ်ဆင့်**: [Sector 32: Compute Selection, Media & SES Email Pipelines](/domain-knowledge/32_aws_compute_containers_serverless_and_mediapipelines/) သို့ ဆက်လက်လေ့လာပါ။
