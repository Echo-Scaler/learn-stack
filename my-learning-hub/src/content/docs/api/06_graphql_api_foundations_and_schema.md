---
title: "06. GraphQL API (Part 1): When, How, Schema-First & Queries"
description: "GraphQL ကို ဘယ်အချိန်မှာ သုံးမလဲ/မသုံးသင့်ဘူးလဲ၊ Over/Under-fetching ပြဿနာ၊ SDL Schema, HTTP POST Wire Format, Query/Mutation/Variables/Fragments နှင့် Resolvers"
---

> **REST API တွင် Mobile App Screen တစ်ခုစာ Data ရဖို့ Endpoint ၃–၄ ခု ခေါ်နေရခြင်း (Under-fetching) နှင့် မလိုအပ်သော Field ၅၀ ကျော် ပါလာခြင်း (Over-fetching) တို့ကို ဖြေရှင်းရန် Meta မှ GraphQL ကို ဖန်တီးခဲ့ပါသည်။**

---

## ၁။ GraphQL ကို ဘယ်အချိန်မှာ သုံးမလဲ? (When to Use vs When NOT to Use)

### ✅ GraphQL ကို သုံးသင့်သော အခြေအနေများ (When Used)
1. **BFF (Backend for Frontend) for Mobile & Web**: Mobile App က Field ၃ ခုပဲ လိုပြီး Web Dashboard က Field ၁၅ ခု လိုအပ်သည့်အခါ Backend ၂ မျိုး မရေးဘဲ GraphQL တစ်ခုတည်းဖြင့် ဖြေရှင်းနိုင်သည်။
2. **Complex Nested / Relational UIs**: Product + Reviews + Seller + Recommendations တို့ကို HTTP Request **၁ ကြိမ်တည်း** ဖြင့် စုစည်းယူလိုသည့်အခါ။
3. **Rapid Frontend Iteration**: Frontend Team က UI အသစ်တိုင်းအတွက် Backend Endpoint အသစ် စောင့်စရာမလိုဘဲ Schema ထဲမှ ရှိပြီးသား Field များကို ကိုယ်တိုင် Query ဆွဲသုံးနိုင်သည်။

### ❌ GraphQL ကို မသုံးသင့်သော အခြေအနေများ (When NOT to Use)
1. **Simple 1:1 CRUD APIs**: Microservice တစ်ခုချင်းစီအတွက် GraphQL ထည့်ခြင်းသည် N+1, Complexity Limiting တို့ကြောင့် Over-engineering ဖြစ်စေသည်။
2. **File Uploads / Binary Streaming**: GraphQL သည် JSON-only ဖြစ်သဖြင့် Video/Image Upload များကို REST Pre-signed S3 URL ဖြင့်သာ လုပ်သင့်သည်။
3. **Heavy HTTP CDN Caching**: GraphQL သည် `POST /graphql` ကို သုံးသဖြင့် Cloudflare/Varnish HTTP `GET` CDN Caching နှင့် အလိုအလျောက် အလုပ်မလုပ်ပါ (APQ မသုံးလျှင်)။

---

## ၂။ Schema-First Design: SDL (Schema Definition Language)

```graphql
scalar DateTime

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  CANCELLED
}

type Product {
  id: ID!           # '!' = Non-nullable
  sku: String!
  name: String!
  price: Int!
  reviews(limit: Int = 5): [Review!]!
}

type Review {
  id: ID!
  rating: Int!
  comment: String
  authorName: String!
  createdAt: DateTime!
}

input OrderItemInput {
  sku: String!
  quantity: Int!
}

input CreateOrderInput {
  items: [OrderItemInput!]!
  shippingAddress: String!
}

type Order {
  id: ID!
  status: OrderStatus!
  totalAmount: Int!
}

type Query {
  product(id: ID!): Product
  products(category: String, limit: Int = 20): [Product!]!
}

type Mutation {
  createOrder(input: CreateOrderInput!): Order!
}
```

---

## ၃။ How to Use Step-by-Step: Client Request Wire Format (`POST /graphql`)

Client ဘက်မှ GraphQL Server သို့ Request ပို့သည့်အခါ HTTP `POST` ဖြင့် JSON Body ထဲတွင် `query`, `operationName`, နှင့် `variables` ကို ထည့်ပို့ရပါသည်:

```javascript
// Client-side Fetch to GraphQL Endpoint
const query = `
  query GetProductDetail($productId: ID!, $reviewLimit: Int) {
    product(id: $productId) {
      id
      name
      price
      reviews(limit: $reviewLimit) {
        rating
        comment
        authorName
      }
    }
  }
`;

const res = await fetch('https://api.example.com/graphql', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    operationName: 'GetProductDetail',
    query,
    variables: { productId: 'prod_101', reviewLimit: 3 },
  }),
});

const { data, errors } = await res.json();
```

### Mutation & Fragments
```graphql
# Mutation (Data ပြောင်းလဲခြင်း)
mutation PlaceCustomerOrder($input: CreateOrderInput!) {
  createOrder(input: $input) {
    id
    status
    totalAmount
  }
}

# Fragment (Reusable fields)
fragment ProductCard on Product {
  id
  name
  price
}
```

---

## ４။ Server Execution Pipeline & Resolvers

GraphQL Request ဝင်လာလျှင် Server သည် အဆင့် ၃ ဆင့် ဖြတ်သန်းသည်:
1. **Parse**: Query String ကို AST (Abstract Syntax Tree) အဖြစ် ပြောင်းသည်။
2. **Validate**: Client တောင်းသော Field များသည် Schema နှင့် ကိုက်ညီမှု ရှိ/မရှိ စစ်သည်။
3. **Execute**: Root Resolver (`Query`/`Mutation`) မှစ၍ Child Field Resolvers များကို Run ပြီး JSON တည်ဆောက်သည်။

```javascript
const resolvers = {
  Query: {
    product: async (_parent, args, context) => context.db.products.findById(args.id),
  },
  Product: {
    reviews: async (parent, args, context) => context.db.reviews.findByProductId(parent.id, args.limit),
  },
  Mutation: {
    createOrder: async (_parent, { input }, context) => {
      if (!context.user) throw new Error('UNAUTHENTICATED');
      return context.orderService.create(context.user.id, input);
    },
  },
};
```

👉 **နောက်တစ်ဆင့်**: Production တွင် ကြုံတွေ့ရမည့် **N+1 Query Problem**, **DataLoader**, **Relay Cursor Pagination** နှင့် **Security Guardrails** တို့ကို [Chapter 07: GraphQL (Part 2)](/api/07_graphql_real_work_implementation/) တွင် လေ့လာပါမည်။
