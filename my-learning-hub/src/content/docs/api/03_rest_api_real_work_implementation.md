---
title: "03. REST API (Part 2): Mid-Level Production Implementation & Resilience"
description: "လုပ်ငန်းခွင်တွင် REST API Client & Server ကို Step-by-Step အသုံးပြုပုံ၊ Idempotency-Key, ETag Optimistic Locking, Retry + Exponential Backoff, Circuit Breaker နှင့် File Upload Patterns"
---

> **Junior Level တွင် CRUD Endpoint တစ်ခု အလုပ်လုပ်ရုံသာ ရေးတတ်သော်လည်း Mid-Level Real-Work တွင် Client ဘက်မှ ဘယ်လို Safe Call ခေါ်မလဲ၊ Server ဘက်မှ Concurrency, Duplicate Requests, Caching နှင့် Downstream Failures များကို ဘယ်လို ကိုင်တွယ်မလဲ ဆိုသည်ကို တိကျစွာ သိထားရပါမည်။**

---

## ၁။ Real-World Request Lifecycle (Production Server တွင် ဖြတ်သန်းပုံ)

```mermaid
sequenceDiagram
    participant C as Client (Mobile/Web)
    participant GW as API Gateway (Rate Limit)
    participant MW as Auth & Validation MW
    participant R as Redis (Idempotency)
    participant DB as MySQL/Postgres

    C->>GW: POST /v1/orders (Bearer + Idempotency-Key)
    GW->>GW: Check Token Bucket Rate Limit
    GW->>MW: Forward Request + X-Request-Id
    MW->>MW: Verify JWT & Validate JSON DTO
    MW->>R: GET idem:{user_id}:{key}
    alt Key exists (COMPLETED)
        R-->>C: 201 Created (Cached Response, No DB Write)
    else New Key
        MW->>R: SET NX IN_PROGRESS (TTL 60s)
        MW->>DB: BEGIN TX -> Check Stock -> Insert Order -> COMMIT
        DB-->>MW: Order #ord_98765
        MW->>R: SET COMPLETED + Response (TTL 24h)
        MW-->>C: 201 Created + Location Header
    end
```

---

## ၂။ How to Use Step-by-Step: Client-Side Production REST Usage

Frontend (React/Next.js) သို့မဟုတ် Backend-to-Backend Service မှ REST API ကို ခေါ်သုံးသည့်အခါ `fetch` ကို ရိုးရိုးမခေါ်ဘဲ **Timeout + Idempotency-Key + Safe Retry (5xx/Network only)** တွဲသုံးရပါသည်:

```javascript
// Production-grade REST Client Helper (Node.js / Browser)
async function callOrderApiWithRetry(payload, idempotencyKey, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), 5000); // 5s hard timeout

    try {
      const res = await fetch('https://api.example.com/v1/orders', {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${getAccessToken()}`,
          'Content-Type': 'application/json',
          'Idempotency-Key': idempotencyKey, // Same UUID across all retries!
        },
        body: JSON.stringify(payload),
        signal: controller.signal,
      });

      clearTimeout(timeoutId);

      // 2xx Success
      if (res.ok) return await res.json();

      // 4xx Client Error (429 မှလွဲ၍ Retry မလုပ်ရ!)
      if (res.status >= 400 && res.status < 500 && res.status !== 429) {
        const errBody = await res.json();
        throw new Error(`Client Error ${res.status}: ${errBody.detail}`);
      }

      // 429 or 5xx: Retry with Exponential Backoff + Jitter
      if (attempt === maxRetries) throw new Error(`Failed after ${maxRetries} attempts: ${res.status}`);
      const retryAfter = res.headers.get('Retry-After');
      const backoffMs = retryAfter ? Number(retryAfter) * 1000 : (2 ** attempt) * 200 + Math.random() * 200;
      await new Promise((r) => setTimeout(r, backoffMs));
    } catch (err) {
      clearTimeout(timeoutId);
      if (attempt === maxRetries) throw err;
      await new Promise((r) => setTimeout(r, (2 ** attempt) * 200 + Math.random() * 200));
    }
  }
}
```

> **အရေးကြီးသော စည်းမျဉ်း**: `400`, `401`, `403`, `404`, `422` တို့ကို **ဘယ်တော့မှ Retry မလုပ်ပါနှင့်** (ထပ်ပို့လည်း အဖြေတူတူပဲ မှားနေမည်)။ `429`, `502`, `503`, `504` နှင့် Network Timeout များကိုသာ **Idempotency-Key တူတူဖြင့်** Retry လုပ်ရပါမည်။

---

## ၃။ Server-Side Pattern 1: Idempotency-Key (ငွေ ၂ ခါ မဖြတ်မိစေရန်)

```javascript
// Server Handler (Express + Redis)
async function createOrderHandler(req, res) {
  const key = req.header('Idempotency-Key');
  if (!key) {
    return res.status(400).json({ title: 'Missing Idempotency-Key header', status: 400 });
  }

  const cacheKey = `idem:${req.user.id}:${key}`;
  const existing = await redis.get(cacheKey);

  if (existing) {
    const parsed = JSON.parse(existing);
    if (parsed.state === 'IN_PROGRESS') {
      return res.status(409).json({ title: 'Request already in progress', status: 409 });
    }
    return res.status(parsed.status).json(parsed.body);
  }

  const locked = await redis.set(cacheKey, JSON.stringify({ state: 'IN_PROGRESS' }), 'EX', 60, 'NX');
  if (!locked) {
    return res.status(409).json({ title: 'Concurrent duplicate request', status: 409 });
  }

  try {
    const order = await orderService.createOrder(req.user.id, req.body);
    const responseBody = { data: order };
    await redis.set(cacheKey, JSON.stringify({ state: 'COMPLETED', status: 201, body: responseBody }), 'EX', 86400);
    return res.status(201).location(`/v1/orders/${order.id}`).json(responseBody);
  } catch (err) {
    await redis.del(cacheKey); // Release lock on failure so client can safely retry
    throw err;
  }
}
```

---

## ၄။ Server-Side Pattern 2: Optimistic Locking (`ETag` & `If-Match`)

Admin ၂ ယောက် (A နှင့် B) က Order #42 ကို တပြိုင်တည်း ပြင်သည့်အခါ **Lost Update Problem** မဖြစ်စေရန်:
1. `GET /v1/orders/42` ပြန်ပေးသည့်အခါ Server က `ETag: "v3"` Header ထည့်ပေးသည်။
2. `PATCH /v1/orders/42` ဖြင့် ပြင်သည့်အခါ Client က `If-Match: "v3"` Header ထည့်ပို့ရသည်။
3. Server ဘက်မှ SQL Query ကို Run သည်:
   ```sql
   UPDATE orders
   SET status = 'shipped', version = version + 1
   WHERE id = 42 AND version = 3;
   ```
4. Affected rows = `0` ဖြစ်ပါက `412 Precondition Failed` ပြန်ပေးပြီး Client ကို Data အသစ် ပြန် Refresh ခိုင်းရသည်။

---

## ၅။ Real-Work Pattern 3: Large File Upload (Pre-Signed URL Pattern)

API Server မှတဆင့် 50MB Video/PDF ဖိုင်များကို တိုက်ရိုက် ဖြတ်သန်း Upload လုပ်ခိုင်းပါက API Server RAM/Threads များ ပိတ်ဆို့သွားတတ်သည်။
- **Industry Standard Solution**:
  1. Client → `POST /v1/uploads/presign` (Filename, Content-Type, Size ပို့)
  2. API Server → Auth & Size စစ်ပြီး AWS S3 / GCS မှ **5-minute Pre-signed PUT URL** ထုတ်ပေးသည်။
  3. Client → ထို Pre-signed URL သို့ S3 ထံ တိုက်ရိုက် `PUT` ဖြင့် Upload တင်သည်။ (API Server Load 0%!)
  4. Client → `POST /v1/orders/42/attachments` ဖြင့် S3 File Key ကို DB တွင် သိမ်းခိုင်းသည်။

---

## ၆။ HTTP Caching & API Versioning

### Caching (`Cache-Control` + `304 Not Modified`)
```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=60, stale-while-revalidate=30
ETag: "prod-list-a8f9c2"
```
Client က `If-None-Match: "prod-list-a8f9c2"` ထည့်ပို့လျှင် Data မပြောင်းသေးပါက Body မပို့ဘဲ **`304 Not Modified`** ပြန်ပေးသည်။

### Versioning
Public REST API များတွင် **URI Path Versioning (`/v1/orders`, `/v2/orders`)** ကို အဓိက သုံးပြီး Version အဟောင်း ပိတ်မည်ဆိုပါက `Deprecation: true` နှင့် `Sunset: Wed, 01 Jul 2027 00:00:00 GMT` Header များ ကြိုတင်ထည့်ပေးရသည်။

---

## ၇။ Terminal Testing (`curl` Workflow)

```bash
# 1. Create Order with Idempotency-Key & inspect headers (-i)
curl -i -X POST https://api.example.com/v1/orders \
  -H "Authorization: Bearer eyJhbGciOiJI..." \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"sku":"SKU-1024","quantity":2}]}'

# 2. Conditional GET test for ETag / 304 Not Modified
curl -i -H 'If-None-Match: "v3"' https://api.example.com/v1/orders/42
```

👉 **နောက်တစ်ဆင့်**: Internal Microservices များတွင် REST ထက် ၅–၁၀ ဆ ပိုမြန်သော [Chapter 04: gRPC & Protocol Buffers (Part 1)](/api/04_grpc_foundations_and_protobuf/) သို့ ဆက်လက်လေ့လာပါ။
