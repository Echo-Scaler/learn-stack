---
title: "01. API Design Process & Industry Workflow (Basic → Mid-Level)"
description: "လုပ်ငန်းခွင်တွင် API တစ်ခုကို Requirements မှ Production Deployment အထိ မည်သည့် Process အဆင့်ဆင့်ဖြင့် ဒီဇိုင်းဆွဲ တည်ဆောက်သနည်း"
---

> **Junior Developer များသည် Code ကို တန်းရေးတတ်ကြသော်လည်း Mid-Level / Senior Engineer များသည် "Process" နှင့် "Contract" ကို ဦးစွာ တည်ဆောက်ကြပါသည်။ ဤအခန်းတွင် လုပ်ငန်းခွင်သုံး API Engineering Lifecycle အပြည့်အစုံကို လေ့လာပါမည်။**

---

## ၁။ API ဆိုတာ ဘာလဲ? (Basic Concept)

**API (Application Programming Interface)** ဆိုသည်မှာ Software System နှစ်ခု (ဥပမာ - Mobile App နှင့် Backend Server၊ သို့မဟုတ် Order Service နှင့် Payment Service) တို့ အချင်းချင်း Data ဖလှယ်ရန် သတ်မှတ်ထားသော **စည်းမျဉ်းနှင့် ဆက်သွယ်ရေး စာချုပ် (Contract)** ဖြစ်ပါသည်။

- **Client (Consumer)**: Request ပို့သူ (Web Frontend, Mobile App, Other Backend Service)
- **Server (Provider)**: Request ကို လက်ခံစစ်ဆေးပြီး Database/Logic များ လုပ်ဆောင်ကာ Response ပြန်ပေးသူ

---

## ၂။ လုပ်ငန်းခွင်သုံး API Design & Implementation Process (7-Step Workflow)

တကယ့် Software Company များတွင် API အသစ်တစ်ခု တည်ဆောက်သည့်အခါ အောက်ပါ **အဆင့် ၇ ဆင့်** အတိုင်း အလုပ်လုပ်ကြပါသည်:

```text
[1. Requirements & Domain] ──► [2. Paradigm Selection] ──► [3. Contract-First Design]
                                                                    │
[7. Monitor & Evolve] ◄── [6. Test & Security] ◄── [5. Implement] ◄── [4. Review & Mock]
```

### Step 1: Requirements & Domain Modeling (လိုအပ်ချက်နှင့် Data ပုံစံခွဲခြမ်းစိတ်ဖြာခြင်း)
- Business Logic ကို နားလည်အောင် လုပ်ရမည် (ဥပမာ - "User က Order တင်မယ်၊ Stock စစ်မယ်၊ ငွေချေမယ်")။
- ဘယ်သူတွေ သုံးမှာလဲ? (Public Mobile App, Internal Microservice, Third-party Partner?)
- Traffic ပမာဏ၊ Latency လိုအပ်ချက် (ဥပမာ - 50ms အတွင်း ပြန်ဖြေရမလား) ကို သတ်မှတ်ရမည်။

### Step 2: Paradigm Selection (သင့်တော်သော API အမျိုးအစား ရွေးချယ်ခြင်း)
- Standard CRUD & Public Integration → **REST API**
- Internal High-Speed Microservices → **gRPC**
- Complex UI / Mobile Screen များတွင် Over-fetching မဖြစ်စေရန် → **GraphQL**
- Real-time Bidirectional Chat / Live Map → **WebSockets**
- Async Event Notification (Payment Paid, Order Shipped) → **Webhooks**

### Step 3: Contract-First Design (Code မရေးမီ Spec အရင်ရေးခြင်း)
**Code-First** (Code ရေးပြီးမှ Doc ထုတ်ခြင်း) ထက် **Contract-First (Design-First)** ကို လုပ်ငန်းခွင်တွင် ပိုဦးစားပေးကြပါသည်:
- REST → **OpenAPI (Swagger) YAML/JSON** ရေးသည်။
- gRPC → **`.proto` (Protocol Buffers)** file ရေးသည်။
- GraphQL → **SDL (`.graphql` schema)** ရေးသည်။
- WebSockets / Webhooks → **AsyncAPI** သို့မဟုတ် Event Payload Spec ရေးသည်။

> **ဘာကြောင့် Contract-First က အရေးကြီးသလဲ?**
> Backend Developer က Code ရေးနေချိန်မှာပဲ Frontend / Mobile Developer များက ထို Spec ကို ကြည့်ပြီး Mock Server ဖြင့် တပြိုင်တည်း (Parallel) အလုပ်လုပ်နိုင်သောကြောင့် Project ပြီးစီးချိန် မြန်ဆန်ပါသည်။

### Step 4: API Design Review & Mocking
- Team Lead / Frontend / QA များနှင့် Field Names, Error Codes, Auth Method များကို Review လုပ်သည်။
- **Prism / Postman Mock Server / WireMock** ဖြင့် Dummy Response များ ထုတ်ပေးထားသည်။

### Step 5: Implementation (Layered Architecture ဖြင့် တည်ဆောက်ခြင်း)
Mid-Level Backend Code တွင် Logic အားလုံးကို Controller ထဲ စုပုံမရေးဘဲ အလွှာခွဲရေးရသည်:
1. **Transport / Controller Layer**: HTTP/gRPC Request ကို ဖတ်ခြင်း၊ Input Validation စစ်ခြင်း။
2. **Service / Business Logic Layer**: Domain rules, Transaction, Idempotency စစ်ခြင်း။
3. **Repository / Data Layer**: Database (MySQL/PostgreSQL) သို့မဟုတ် External API များနှင့် ချိတ်ဆက်ခြင်း။

### Step 6: Testing, Security & Contract Verification
- **Unit Test**: Business Logic ကို စစ်သည်။
- **Integration / API Test**: Database အစစ် (သို့) Testcontainers ဖြင့် Status Code, Response Body ကို စစ်သည်။
- **Security Checks**: Auth, Rate Limit, Input Sanitization စစ်သည်။

### Step 7: Deployment, Observability & Versioning
- API Gateway (AWS API Gateway, Kong, Nginx, Envoy) နောက်တွင် Deploy လုပ်သည်။
- **Logging, Metrics (Latency p95/p99, Error Rate 4xx/5xx), Distributed Tracing (Trace ID)** များ တပ်ဆင်သည်။

---

## ၃။ Mid-Level Engineer တိုင်း မဖြစ်မနေ သိထားရမည့် Production Standards (၅) ချက်

### ၁. Authentication vs Authorization
- **Authentication (AuthN - "သင် ဘယ်သူလဲ?")**:
  - **API Key** (`X-API-Key`): Server-to-Server သို့မဟုတ် Public Partner API များတွင် သုံးသည်။
  - **JWT (JSON Web Token - Bearer Token)**: `Authorization: Bearer <token>` ဖြင့် Stateless User Session များတွင် သုံးသည်။
  - **OAuth 2.0 / OIDC**: Third-party Login နှင့် Scoped Access (ဥပမာ - `read:orders`, `write:payments`) များတွင် သုံးသည်။
- **Authorization (AuthZ - "သင် ဘာလုပ်ခွင့်ရှိလဲ?")**:
  - RBAC (Role-Based Access Control - `admin`, `customer`) နှင့် Resource Ownership Check (ဥပမာ - User A က User B ၏ Order ID ကို ဝင်ကြည့်၍ မရစေရန် **IDOR Prevention** စစ်ဆေးခြင်း)။

### ၂. Standard Error Format (RFC 7807 Problem Details)
API Error ပြန်သည့်အခါ Endpoint တိုင်း ပုံစံတူညီနေရပါမည် (တစ်နေရာက `{"msg": "error"}`၊ နောက်တစ်နေရာက `{"error_message": "..."}` မဖြစ်စေရ)။

```json
{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient Inventory",
  "status": 422,
  "detail": "Product SKU-1024 has only 2 items remaining, but 5 were requested.",
  "instance": "/v1/orders",
  "trace_id": "req_9f8a7b6c5d4e",
  "errors": [
    { "field": "items[0].quantity", "message": "Exceeds available stock (2)" }
  ]
}
```

### ၃. Idempotency (ထပ်ခါတလဲလဲ ပို့မိလျှင် နှစ်ခါ မဖြစ်စေခြင်း)
Mobile Network ပြတ်တောက်၍ Client က "Pay Now" Request ကို ၂ ခါ Retry ပို့မိလျှင် ငွေ ၂ ခါ မဖြတ်မိစေရန် Client ဘက်မှ `Idempotency-Key: <UUID>` Header ပို့ပြီး Server ဘက်မှ Redis/DB တွင် ထို Key ကို သိမ်းဆည်းစစ်ဆေးရပါသည်။

### ၄. Rate Limiting & Throttling
Server Crash မဖြစ်စေရန် Client တစ်ဦးချင်းစီအတွက် Request အရေအတွက် ကန့်သတ်ရသည် (Token Bucket / Sliding Window Algorithm)။
Response Headers များတွင် Client သိစေရန် ထည့်ပေးရသည်:
```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
Retry-After: 30
```

### ၅. Backward Compatibility (Breaking Changes မဖြစ်စေခြင်း)
Production တွင် Client များ သုံးနေဆဲ API ကို ရုတ်တရက် ပျက်စီးစေမည့် အပြောင်းအလဲ (Breaking Change) မလုပ်ရပါ:
- ✅ **Safe (Non-Breaking)**: Optional Response Field အသစ်ထပ်ထည့်ခြင်း၊ Optional Query Parameter အသစ်ထည့်ခြင်း။
- ❌ **Breaking**: ရှိပြီးသား Field နာမည်ပြောင်းခြင်း/ဖျက်ခြင်း၊ Data Type ပြောင်းခြင်း (`integer` → `string`)၊ Optional Request Field ကို Required ပြောင်းခြင်း။

---

## 📝 ၄။ Checklist: API အသစ်တစ်ခု Production မတင်မီ စစ်ဆေးရန်

- [ ] **HTTPS (TLS)** မဖြစ်မနေ သုံးထားသလား?
- [ ] **Input Validation** (Type, Length, Min/Max, Enum) အပြည့်အစုံ ပါသလား?
- [ ] **Pagination** (List API များတွင် Limit မပါဘဲ Row ၁ သန်းလုံး ဆွဲမထုတ်မိစေရန်) ထည့်ထားသလား?
- [ ] **Timeouts** (Database နှင့် Downstream API Call များတွင် Timeout သတ်မှတ်ထားသလား?)
- [ ] **Sensitive Data** (Password, Secret Keys, Full Credit Card Number များ Response နှင့် Log ထဲ မပါစေရန် စစ်ပြီးပြီလား?)

👉 **နောက်တစ်ဆင့်**: [Chapter 02: REST API (Part 1) — Foundations & Design](/api/02_rest_api_foundations_and_design/) သို့ ဆက်လက်လေ့လာပါ။
