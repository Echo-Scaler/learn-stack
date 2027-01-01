---
title: "02. REST API (Part 1): Foundations, When/How to Use & Design"
description: "REST API ကို ဘယ်အချိန်မှာ သုံးမလဲ/မသုံးသင့်ဘူးလဲ၊ Resource Naming, HTTP Methods, Status Codes, Cursor vs Offset Pagination နှင့် OpenAPI 3.1 Step-by-Step"
---

> **REST (Representational State Transfer) သည် ယနေ့ခွင် Web, Mobile နှင့် Public Partner API များ၏ ၈၀% ကျော်တွင် အသုံးပြုနေသော အခြေခံအကျဆုံး စံနှုန်းဖြစ်ပါသည်။ ဤအခန်းတွင် REST ကို "ဘယ်အချိန်မှာ သုံးမလဲ"၊ "ဘယ်လို ဒီဇိုင်းဆွဲမလဲ" ဆိုသည်ကို အသေးစိတ် လေ့လာပါမည်။**

---

## ၁။ REST API ကို ဘယ်အချိန်မှာ သုံးမလဲ? (When to Use vs When NOT to Use)

### ✅ REST ကို သုံးသင့်သော အခြေအနေများ (When Used)
1. **Public & Partner APIs**: Stripe, Twilio, GitHub တို့ကဲ့သို့ ပြင်ပ Developer များ၊ Partner Company များ လွယ်ကူစွာ `curl` / Postman ဖြင့် စမ်းသပ်ချိတ်ဆက်နိုင်ရန်။
2. **Standard Web / Mobile CRUD**: User Profile, Product Catalog, Orders, Cart, Checkout စသည့် Resource-based Operations များ။
3. **CDN & Browser Caching လိုအပ်သည့် Read APIs**: `GET /v1/products` ကဲ့သို့ Traffic များသော Read Endpoint များကို HTTP `Cache-Control` / `ETag` ဖြင့် Cloudflare/CloudFront CDN တွင် Cache လုပ်လိုသည့်အခါ။
4. **File Upload / Download**: Multipart Form Data (`POST /v1/files`) သို့မဟုတ် Pre-signed S3 URL ထုတ်ပေးခြင်း။

### ❌ REST ကို မသုံးသင့်သော အခြေအနေများ (When NOT to Use)
1. **High-Throughput Internal Microservices**: တစ်စက္ကန့် Request သောင်းချီပြီး Latency < 10ms လိုသော Internal Service-to-Service များတွင် JSON parsing က နှေးသဖြင့် **gRPC** ကို သုံးသင့်သည်။
2. **Real-Time 2-Way Push**: Chat App သို့မဟုတ် Live Map Tracking တွင် REST ဖြင့် ၂ စက္ကန့်တစ်ခါ Polling လုပ်ခြင်းသည် Server Load များစေသဖြင့် **WebSockets** (သို့ **SSE**) ကို သုံးသင့်သည်။
3. **Complex Multi-Entity Mobile Screens**: Screen တစ်ခုတည်းအတွက် REST Endpoint ၅–၆ ခု ခေါ်နေရပြီး Bandwidth ကုန်နေပါက **GraphQL (BFF)** ကို စဉ်းစားသင့်သည်။

---

## ၂။ REST API အလုပ်လုပ်ပုံ (How HTTP Request & Response Work on the Wire)

Client (Browser / Mobile / Backend) က Server ထံ REST Request ပို့သည့်အခါ HTTP Protocol ပေါ်တွင် အောက်ပါအတိုင်း ၄ ပိုင်း ပါဝင်ပါသည်:

```http
POST /v1/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "items": [
    { "sku": "SKU-1024", "quantity": 2 }
  ],
  "shipping_address_id": "addr_88"
}
```

Server မှ ပြန်ဖြေသည့် HTTP Response:
```http
HTTP/1.1 201 Created
Location: /v1/orders/ord_98765
Content-Type: application/json
X-Request-Id: req_7f8a9b0c

{
  "data": {
    "id": "ord_98765",
    "status": "pending",
    "total_amount": 25000,
    "currency": "MMK",
    "created_at": "2027-01-01T12:30:00Z"
  }
}
```

---

## ၃။ Resource Modeling & URL Naming Rules (အဆင့်ဆင့် ဒီဇိုင်းဆွဲနည်း)

### Rule 1: URL တွင် Verb (ကြိယာ) မသုံးဘဲ Plural Noun (အများကိန်း နာမ်) ကိုသာ သုံးပါ

| ❌ မကောင်းသော URL (RPC Style) | ✅ ကောင်းမွန်သော RESTful URL | ရှင်းလင်းချက် |
| :--- | :--- | :--- |
| `GET /getOrders` | `GET /v1/orders` | Order စာရင်းအားလုံး ယူရန် |
| `POST /createNewOrder` | `POST /v1/orders` | Order အသစ် ဖန်တီးရန် |
| `GET /getOrderById?id=42` | `GET /v1/orders/42` | Order #42 ကို ကြည့်ရန် |
| `POST /deleteOrder/42` | `DELETE /v1/orders/42` | Order #42 ကို ဖျက်ရန် |
| `POST /order/42/cancelOrder` | `POST /v1/orders/42/cancellations` | State Transition ကို Sub-resource အဖြစ် Model လုပ်ခြင်း |

### Rule 2: Nested Resources (Level 2 ဆင့်ထက် ပိုမနက်စေရ)
- ✅ `GET /v1/orders/42/items` (Order 42 ၏ Item များ)
- ❌ `GET /v1/users/10/orders/42/items/5/discounts` → `GET /v1/order-items/5/discounts` ဟု ခွဲထုတ်ပါ။

---

## ၄။ HTTP Methods နှင့် Safety / Idempotency

| HTTP Method | လုပ်ဆောင်ချက် | Safe? (Data မပြောင်း?) | Idempotent? (ထပ်ခါပို့လည်း ရလဒ်တူ?) | Real-Work Example |
| :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Resource ဖတ်ခြင်း | ✅ Yes | ✅ Yes | Product စာရင်း/အသေးစိတ် ကြည့်ခြင်း |
| **`POST`** | Resource အသစ်ဖန်တီးခြင်း | ❌ No | ❌ No *(Idempotency-Key မသုံးလျှင်)* | Order အသစ်တင်ခြင်း၊ Login ဝင်ခြင်း |
| **`PUT`** | Resource တစ်ခုလုံး အစားထိုးပြင်ခြင်း | ❌ No | ✅ Yes | User Profile တစ်ခုလုံး Update လုပ်ခြင်း |
| **`PATCH`** | Resource ၏ Field အချို့သာ ပြင်ခြင်း | ❌ No | ⚠️ Depends | Order Status ကို `shipped` သို့ ပြောင်းခြင်း |
| **`DELETE`** | Resource ဖျက်ခြင်း | ❌ No | ✅ Yes | Cart ထဲမှ Item ဖယ်ရှားခြင်း |

---

## ၅။ HTTP Status Codes (လုပ်ငန်းခွင်တွင် မှန်ကန်စွာ အသုံးပြုခြင်း)

### `2xx` (Success)
- `200 OK`: `GET`, `PUT`, `PATCH` အောင်မြင်သည့်အခါ။
- `201 Created`: `POST` ဖြင့် Resource အသစ် ဖန်တီးအောင်မြင်သည့်အခါ (`Location` Header တွဲပေးပါ)။
- `202 Accepted`: Job ကို Background Queue ထဲ ထည့်လိုက်ပြီး Async ဆက်လုပ်နေသည့်အခါ (ဥပမာ - CSV/PDF Export)။
- `204 No Content`: `DELETE` အောင်မြင်ပြီး Response Body ပြန်စရာမလိုသည့်အခါ။

### `4xx` (Client Error — Retry မလုပ်သင့်သော Error များ, `429` မှလွဲ၍)
- `400 Bad Request`: JSON Syntax မှားနေခြင်း (Malformed JSON)။
- `401 Unauthorized`: Auth Token မပါခြင်း (သို့) Token Expire ဖြစ်နေခြင်း။
- `403 Forbidden`: Login ဝင်ထားသော်လည်း ထို Resource ကို ကြည့်/ပြင်ခွင့် (Permission) မရှိခြင်း။
- `404 Not Found`: Request လုပ်သော Resource ID မရှိခြင်း။
- `409 Conflict`: Data Conflict ဖြစ်ခြင်း (ဥပမာ - Email တူနေခြင်း၊ Order Shipped ဖြစ်ပြီးမှ Cancel လုပ်ခြင်း)။
- `412 Precondition Failed`: `If-Match` ETag မတူ၍ Optimistic Lock Conflict ဖြစ်ခြင်း။
- `422 Unprocessable Entity`: JSON မှန်သော်လည်း Business Validation မအောင်မြင်ခြင်း (ဥပမာ - `quantity: -5` သို့ Stock မလောက်ခြင်း)။
- `429 Too Many Requests`: Rate Limit ကျော်လွန်ခြင်း (`Retry-After` Header ပါရမည်)။

### `5xx` (Server Error — Safe/Idempotent ဖြစ်လျှင် Retry လုပ်နိုင်)
- `500 Internal Server Error`: Unhandled Exception / DB Error။
- `502 Bad Gateway` / `503 Service Unavailable`: Upstream Service Down / Maintenance။
- `504 Gateway Timeout`: Downstream Service မှ သတ်မှတ်ချိန်အတွင်း ပြန်မဖြေနိုင်ခြင်း။

---

## ၆။ Filtering, Sorting နှင့် Pagination (Offset vs Cursor)

```http
GET /v1/orders?status=paid&sort=-created_at&limit=20&cursor=eyJpZCI6MTAwfQ
```

1. **Offset Pagination (`?page=2&limit=20`)**:
   - SQL: `LIMIT 20 OFFSET 20`
   - **When Used**: Admin Panel Table များတွင် Page 1, 2, 10 ဟု တိုက်ရိုက်ခုန်ကြည့်ရန် (Data နည်းသောနေရာ)။
   - **Why Careful**: Row ၁ သန်းကျော်လျှင် `OFFSET 500000` က DB ကို နှေးစေပြီး Data အသစ်ဝင်ပါက Duplicate/Skip ဖြစ်နိုင်သည်။
2. **Cursor (Keyset) Pagination (`?cursor=100&limit=20`)**:
   - SQL: `WHERE id < 100 ORDER BY id DESC LIMIT 20`
   - **When Used**: Mobile Infinite Scroll, Public List APIs နှင့် High-Traffic Feeds (Index သုံး၍ အမြဲ Fast ဖြစ်သည်)။

---

## ၇။ Step-by-Step: OpenAPI 3.1 Contract-First Spec ရေးသားခြင်း

```yaml
openapi: 3.1.0
info:
  title: Order Management API
  version: 1.0.0
servers:
  - url: https://api.example.com/v1
paths:
  /orders:
    post:
      summary: Create a new customer order
      security:
        - bearerAuth: []
      parameters:
        - name: Idempotency-Key
          in: header
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '201':
          description: Order created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderResponse'
        '422':
          description: Validation or stock error
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    CreateOrderRequest:
      type: object
      required: [items]
      properties:
        items:
          type: array
          minItems: 1
          items:
            type: object
            required: [sku, quantity]
            properties:
              sku: { type: string, example: "SKU-1024" }
              quantity: { type: integer, minimum: 1, maximum: 50 }
    OrderResponse:
      type: object
      properties:
        id: { type: string, example: "ord_98765" }
        status: { type: string, enum: [pending, paid, shipped, cancelled] }
        total_amount: { type: integer, example: 25000 }
```

👉 **နောက်တစ်ဆင့်**: [Chapter 03: REST API (Part 2) — Mid-Level Production Implementation](/api/03_rest_api_real_work_implementation/) တွင် Client & Server Step-by-Step Code, Idempotency, Optimistic Locking, Retry/Circuit Breaker နှင့် Caching တို့ကို လေ့လာပါမည်။
