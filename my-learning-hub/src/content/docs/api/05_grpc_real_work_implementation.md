---
title: "05. gRPC (Part 2): Mid-Level Microservices Implementation & Process"
description: "gRPC Server & Client ကို Step-by-Step တည်ဆောက်အသုံးပြုပုံ၊ Deadline Propagation, Interceptors, Status Codes, L7 Load Balancing နှင့် Backward Compatibility"
---

> **gRPC ကို Production Microservices များတွင် တကယ်အသုံးပြုသည့်အခါ `.proto` compile လုပ်ရုံသာမက Server/Client Code ချိတ်ဆက်ပုံ၊ Deadline Propagation, Interceptors, L7 Load Balancing နှင့် Schema Evolution Rules များကို စနစ်တကျ ကျင့်သုံးရပါသည်။**

---

## ၁။ gRPC Industry Workflow (Step-by-Step Process)

1. **Central `/proto` Repository**: Service အားလုံး မျှဝေသုံးစွဲရန် `.proto` ဖိုင်များကို Git Repo တစ်ခုတည်းတွင် ထားသည်။
2. **Lint & Breaking Check (`buf`)**: CI Pipeline တွင် `buf lint` နှင့် `buf breaking` စစ်၍ Backward-incompatible change မပါစေရန် တားဆီးသည်။
3. **Code Generation (`protoc` / `buf generate`)**:
   ```bash
   protoc --go_out=. --go-grpc_out=. proto/ecommerce/order/v1/order.proto
   ```
4. **Server & Client Implementation**: Generate ထွက်လာသော Stub များကို သုံး၍ Implement လုပ်သည်။

---

## ၂။ How to Use Step-by-Step: Server & Client Implementation (Node.js Example)

### Step A: gRPC Server Implementation
```javascript
import * as grpc from '@grpc/grpc-js';
import * as protoLoader from '@grpc/proto-loader';

const packageDef = protoLoader.loadSync('./proto/order.proto');
const orderProto = grpc.loadPackageDefinition(packageDef).ecommerce.order.v1;

// Implement RPC handlers
const orderHandlers = {
  // 1. Unary RPC
  CreateOrder: async (call, callback) => {
    const { user_id, items, idempotency_key } = call.request;
    if (!items || items.length === 0) {
      return callback({
        code: grpc.status.INVALID_ARGUMENT,
        message: 'Order must contain at least one item',
      });
    }
    const order = await orderService.create(user_id, items, idempotency_key);
    callback(null, { order_id: order.id, status: 'ORDER_STATUS_PENDING', total_amount: order.total });
  },

  // 2. Server Streaming RPC
  TrackOrder: (call) => {
    const { order_id } = call.request;
    const events = [
      { order_id, status: 'ORDER_STATUS_PAID', location: 'Warehouse A', timestamp: '2027-01-01T10:00:00Z' },
      { order_id, status: 'ORDER_STATUS_SHIPPED', location: 'Yangon Hub', timestamp: '2027-01-01T12:00:00Z' },
    ];
    for (const evt of events) {
      call.write(evt); // Push each event to stream
    }
    call.end(); // Close stream
  },
};

const server = new grpc.Server();
server.addService(orderProto.OrderService.service, orderHandlers);
server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  console.log('gRPC OrderService listening on :50051');
});
```

### Step B: gRPC Client Usage (with Deadline & Metadata)
```javascript
const client = new orderProto.OrderService('order-service:50051', grpc.credentials.createInsecure());

// Set 2-second hard deadline + trace_id metadata
const deadline = new Date(Date.now() + 2000);
const metadata = new grpc.Metadata();
metadata.add('x-trace-id', 'trace_998877');

client.CreateOrder(
  { user_id: 'usr_1', items: [{ sku: 'SKU-1024', quantity: 2 }], idempotency_key: 'uuid-123' },
  metadata,
  { deadline },
  (err, response) => {
    if (err) {
      console.error(`gRPC Error [${err.code}]: ${err.message}`);
      return;
    }
    console.log('Created Order:', response.order_id);
  }
);
```

---

## ၃။ Real-World Industry Architecture: API Gateway (REST → gRPC)

```mermaid
flowchart LR
    Web["Web / Mobile Client"] -->|"REST JSON (HTTPS)"| GW["API Gateway / Envoy"]
    GW -->|"gRPC (HTTP/2 Binary)"| Ord["Order Service"]
    Ord -->|"gRPC (Deadline 1.5s)"| Inv["Inventory Service"]
    Ord -->|"gRPC (Deadline 1.5s)"| Pay["Payment Service"]
```

- **External**: Client များအတွက် **REST / GraphQL** ကိုသာ ဖွင့်ပေးထားသည်။
- **Internal**: Gateway မှ နောက်ကွယ်ရှိ Microservices များသို့ **gRPC** ဖြင့် ချိတ်ဆက်သည်။

---

## ４။ Mid-Level Production Patterns (Resilience & Operations)

### ၁. Deadlines & Cascading Failure Prevention
gRPC Call တိုင်းတွင် **Deadline** မဖြစ်မနေ သတ်မှတ်ရမည်:
- API Gateway က Order Service ကို `Deadline = 2.0s` ဖြင့် ခေါ်လျှင် Order Service ဘက်မှ Inventory Service ကို ခေါ်သည့်အခါ ကျန်ရှိသော အချိန် (ဥပမာ `1.5s`) ကို Context မှတဆင့် Propagate လုပ်သည်။
- Inventory Service နှေးနေပါက `DEADLINE_EXCEEDED (4)` ဖြင့် ချက်ချင်း Abort လုပ်ပြီး Thread/Connection Pool များ ပိတ်ဆို့မနေအောင် ကာကွယ်သည်။

### ၂. gRPC Status Codes (Retry Logic ခွဲခြားခြင်း)

| gRPC Status Code | HTTP Equivalent | Retry လုပ်သင့်သလား? | အသုံးပြုရမည့် အခြေအနေ |
| :--- | :--- | :---: | :--- |
| `OK (0)` | `200 OK` | - | အောင်မြင်သည် |
| `INVALID_ARGUMENT (3)` | `400 / 422` | ❌ No | Client Input မှားနေသည် |
| `NOT_FOUND (5)` | `404` | ❌ No | Resource မရှိပါ |
| `ALREADY_EXISTS (6)` | `409` | ❌ No | Duplicate / Idempotency conflict |
| `PERMISSION_DENIED (7)` | `403` | ❌ No | Permission မရှိပါ |
| `UNAUTHENTICATED (16)` | `401` | ❌ No | Token မပါ / Expire ဖြစ်နေသည် |
| `DEADLINE_EXCEEDED (4)` | `504` | ⚠️ Idempotent only | Timeout ဖြစ်သွားသည် |
| `UNAVAILABLE (14)` | `503` | ✅ Yes (Backoff) | Service ယာယီ Down / Network blip |

### ၃. L4 vs L7 Load Balancing Warning
Kubernetes Default Service (L4 Connection-level LB) သည် TCP Connection တစ်ခုကို Pod တစ်လုံးတည်းသို့ ပို့ပေးသည်။ gRPC သည် HTTP/2 Long-lived Connection ၁ ခုတည်းပေါ်တွင် Request အားလုံး Multiplex လုပ်သဖြင့် Traffic အားလုံး Pod ၁ လုံးတည်းပေါ် စုပြုံကျသွားတတ်သည်။
- **Solution**: **L7 Proxy (Envoy / Linkerd / Istio)** သို့မဟုတ် Client-side Round-Robin Load Balancing ကို သုံးပါ။

---

## ၅။ Protobuf Backward Compatibility Rules (Golden Rules)

1. ❌ **ရှိပြီးသား Field Number ကို ဘယ်တော့မှ မပြောင်းပါနှင့်၊ ပြန်မသုံးပါနှင့်** (ဖျက်လျှင် `reserved 4, 5;` ဟု ပိတ်ထားပါ)။
2. ❌ **Field Data Type ကို Incompatible Type သို့ မပြောင်းပါနှင့်** (`string` ↔ `int32`)။
3. ✅ **Field အသစ်ထည့်လျှင် Field Number အသစ်သာ ပေးပါ**။

---

## ၆။ `grpcurl` ဖြင့် Terminal မှ စမ်းသပ်ခြင်း

```bash
grpcurl -plaintext \
  -H "x-trace-id: trace_998877" \
  -max-time 2.0 \
  -d '{"user_id":"usr_1","items":[{"sku":"SKU-1024","quantity":2}]}' \
  localhost:50051 ecommerce.order.v1.OrderService/CreateOrder
```

👉 **နောက်တစ်ဆင့်**: Frontend နှင့် Mobile App များ Data ယူရာတွင် Over-fetching / Under-fetching ပြဿနာကို ဖြေရှင်းပေးသော [Chapter 06: GraphQL API (Part 1)](/api/06_graphql_api_foundations_and_schema/) သို့ ဆက်လက်လေ့လာပါ။
