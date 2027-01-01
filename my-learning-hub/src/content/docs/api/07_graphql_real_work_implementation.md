---
title: "07. GraphQL (Part 2): Mid-Level Production Patterns & Optimization"
description: "GraphQL BFF Architecture, N+1 Query Problem နှင့် DataLoader ဖြေရှင်းနည်း၊ Relay Cursor Pagination, Union Error Modeling နှင့် Security Guardrails"
---

> **GraphQL သည် Frontend အတွက် အလွန်အဆင်ပြေသော်လည်း Backend တွင် စနစ်တကျ မတည်ဆောက်ပါက Database N+1 Queries ကြောင့် Server Crash ဖြစ်ခြင်းနှင့် Malicious Nested Queries ကြောင့် CPU 100% တက်ခြင်းတို့ ဖြစ်တတ်ပါသည်။**

---

## ၁။ Real-World Industry Architecture: GraphQL BFF (Backend for Frontend)

```mermaid
flowchart LR
    Mobile["Mobile App (iOS/Android)"] -->|"POST /graphql (Minimal fields)"| BFF["GraphQL BFF"]
    Web["Web Dashboard"] -->|"POST /graphql (Full fields)"| BFF
    BFF -->|"gRPC / REST"| Prod["Product Service"]
    BFF -->|"gRPC / REST"| Rev["Review Service"]
    BFF -->|"gRPC / REST"| Inv["Inventory Service"]
```

---

## ၂။ Mid-Level Problem 1: The N+1 Query Problem & DataLoader

**ပြဿနာ**: Product ၂၀ ခုနှင့် ၎င်းတို့၏ Seller Info ကို Query ဆွဲသည့်အခါ:
- Naive Resolver တွင် `SELECT * FROM products LIMIT 20` (**1 query**) + Seller ၂၀ ခါ `SELECT * FROM sellers WHERE id = ?` (**20 queries**) = **21 Queries** ဖြစ်သွားသည်။

### ဖြေရှင်းနည်း: DataLoader (Batching + Per-Request Caching)
```javascript
import DataLoader from 'dataloader';

// Request တစ်ခုစီတိုင်းအတွက် Context ထဲတွင် DataLoader အသစ် ဆောက်ပေးရမည်
function createLoaders(db) {
  return {
    sellerLoader: new DataLoader(async (sellerIds) => {
      // 1. Single Batch Query: SELECT * FROM sellers WHERE id IN (...)
      const sellers = await db.sellers.findByIds(sellerIds);
      const sellerMap = new Map(sellers.map((s) => [s.id, s]));
      // 2. Return results in EXACT same order as sellerIds
      return sellerIds.map((id) => sellerMap.get(id) || null);
    }),
  };
}

const resolvers = {
  Product: {
    seller: (product, _args, context) => context.loaders.sellerLoader.load(product.sellerId),
  },
};
```
**ရလဒ်**: 21 Queries မှ **2 Queries** (`products` 1 ကြိမ် + `sellers IN (...)` 1 ကြိမ်) အဖြစ် ၁၀ ဆ ပိုမြန်သွားပါသည်။

---

## ၃။ Mid-Level Problem 2: Relay-Style Cursor Pagination

```graphql
type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

type ProductEdge {
  cursor: String!
  node: Product!
}

type ProductConnection {
  edges: [ProductEdge!]!
  pageInfo: PageInfo!
}

type Query {
  products(first: Int = 20, after: String): ProductConnection!
}
```

---

## ４။ Error Modeling: HTTP 200 + `errors` vs Union Result Types

GraphQL တွင် Error ဖြစ်သော်လည်း HTTP Status Code မှာ `200 OK` ပြန်လာတတ်သည်။
- **System / Auth Errors**: `errors` array + `extensions.code` (`UNAUTHENTICATED`, `INTERNAL_SERVER_ERROR`) ဖြင့် ပြန်သည်။
- **Domain / Business Errors**: Schema ထဲတွင် **Union Type** ဖြင့် Model လုပ်ခြင်းက Frontend TypeScript တွင် Type-safe ဖြစ်စေသည်:
  ```graphql
  type InsufficientStockError { message: String!, sku: String! }
  union CreateOrderResult = Order | InsufficientStockError
  ```

---

## ၅။ GraphQL Security & Caching Guardrails (Production)

1. **Query Depth Limiting**: Nested query 5–7 ဆင့်ထက် ပိုနက်လျှင် Reject လုပ်ခြင်း (DoS attack ကာကွယ်ရန်)။
2. **Query Complexity / Cost Analysis**: Field တိုင်းကို Cost သတ်မှတ်ပြီး Max Cost (ဥပမာ `1000`) ကျော်လျှင် Block ခြင်း။
3. **Disable Introspection in Production**: Production တွင် `__schema` Introspection ကို ပိတ်ထားခြင်း။
4. **Automatic Persisted Queries (APQ)**: Client မှ Query String အရှည်ကြီး မပို့ဘဲ Query Hash (`sha256`) ကို `GET` ဖြင့် ပို့စေခြင်းဖြင့် **CDN Caching** ပါ ရရှိနိုင်သည်။

👉 **နောက်တစ်ဆင့်**: Real-time နှစ်ဖက်သွား ဆက်သွယ်နိုင်သော [Chapter 08: WebSockets & SSE Real-Time Architecture](/api/08_websockets_realtime_architecture/) သို့ ဆက်လက်လေ့လာပါ။
