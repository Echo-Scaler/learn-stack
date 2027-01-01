---
title: "04. gRPC & Protocol Buffers (Part 1): When, How & Foundations"
description: "gRPC ကို ဘယ်အချိန်မှာ သုံးမလဲ/မသုံးသင့်ဘူးလဲ၊ HTTP/2 Multiplexing, Binary Protobuf vs JSON, .proto Schema ရေးသားပုံနှင့် 4 Communication Patterns Wire Flow"
---

> **Microservices Architecture တွင် Service တစ်ခုနှင့်တစ်ခု (ဥပမာ - API Gateway → Order Service → Inventory Service) အချင်းချင်း စကားပြောသည့်အခါ REST/JSON သည် Size ကြီးပြီး Type-safe မဖြစ်သဖြင့် Google မှ ဖန်တီးထားသော gRPC ကို လုပ်ငန်းခွင်တွင် တွင်ကျယ်စွာ အသုံးပြုကြပါသည်။**

---

## ၁။ gRPC ကို ဘယ်အချိန်မှာ သုံးမလဲ? (When to Use vs When NOT to Use)

### ✅ gRPC ကို သုံးသင့်သော အခြေအနေများ (When Used)
1. **Internal Microservice-to-Microservice Calls**: Backend Services အချင်းချင်း (Go ↔ Java ↔ Python ↔ Node.js) High-speed, Low-latency ချိတ်ဆက်သည့်အခါ။
2. **Polyglot Teams with Strict Contracts**: Service တစ်ခုက Go ဖြစ်ပြီး နောက်တစ်ခုက Java/Node ဖြစ်နေလျှင် `.proto` ဖိုင်တစ်ခုတည်းမှ Client/Server Code များကို အလိုအလျောက် ထုတ်ပေးနိုင်သည်။
3. **Real-Time Streaming Telemetry / Data Pipelines**: IoT Sensor Data ပို့ခြင်း၊ Log/Metric Streaming၊ Large Dataset Export လုပ်ခြင်း။
4. **Bandwidth-Constrained Networks**: JSON ထက် Payload Size ၃–၁၀ ဆ သေးငယ်သဖြင့် Mobile Native-to-Backend (gRPC mobile SDK) သို့မဟုတ် Inter-region Cloud Traffic ကုန်ကျစရိတ် လျှော့ချလိုသည့်အခါ။

### ❌ gRPC ကို မသုံးသင့်သော အခြေအနေများ (When NOT to Use)
1. **Direct Browser Frontend Calls (No Proxy)**: Browser များသည် HTTP/2 Trailers ကို Native Support မပေးသဖြင့် Envoy / gRPC-Web Proxy မပါဘဲ Browser မှ တိုက်ရိုက် မခေါ်နိုင်ပါ။
2. **Public Developer APIs**: Third-party Partner များက `curl` သို့မဟုတ် Postman ဖြင့် အလွယ်တကူ ဖတ်ရှုစမ်းသပ်လိုသော Public API များတွင် REST/JSON က ပိုသင့်တော်သည်။
3. **Simple Monolith CRUD**: Backend Service ၁ ခုတည်းသာ ရှိသော Project တွင် gRPC ထည့်ခြင်းသည် မလိုအပ်ဘဲ Build/Proto Complexity တိုးစေသည်။

---

## ၂။ gRPC vs REST Performance နှိုင်းယှဉ်ချက်

| နှိုင်းယှဉ်ချက် | REST API | gRPC |
| :--- | :--- | :--- |
| **Transport Protocol** | HTTP/1.1 (အများစု) | **HTTP/2** (Single TCP Connection Multiplexing + Header Compression) |
| **Payload Format** | **JSON** (Text — e.g. `145 bytes`) | **Protobuf** (Binary — e.g. `32 bytes`, 4x–10x smaller) |
| **Serialization Speed** | CPU များ (Text Parse/Stringify) | **အလွန်မြန်** (Binary field-tag decoding) |
| **Contract** | Optional (OpenAPI) | **Mandatory (`.proto` schema)** |

---

## ၃။ Step-by-Step: `.proto` Schema ရေးသားပုံ

```protobuf
syntax = "proto3";

package ecommerce.order.v1;

option go_package = "github.com/myorg/proto/order/v1;orderv1";

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0; // Proto3 default is always 0
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_PAID = 2;
  ORDER_STATUS_SHIPPED = 3;
  ORDER_STATUS_CANCELLED = 4;
}

message OrderItem {
  string sku = 1;        // Field Tag 1
  int32 quantity = 2;    // Field Tag 2
  int64 unit_price = 3;  // Minor units (e.g., Kyats / Cents)
}

message CreateOrderRequest {
  string user_id = 1;
  repeated OrderItem items = 2; // Array/List
  string idempotency_key = 3;
}

message CreateOrderResponse {
  string order_id = 1;
  OrderStatus status = 2;
  int64 total_amount = 3;
}

message TrackOrderRequest {
  string order_id = 1;
}

message OrderTrackingEvent {
  string order_id = 1;
  OrderStatus status = 2;
  string location = 3;
  string timestamp = 4;
}

service OrderService {
  // 1. Unary RPC
  rpc CreateOrder(CreateOrderRequest) returns (CreateOrderResponse);

  // 2. Server Streaming RPC
  rpc TrackOrder(TrackOrderRequest) returns (stream OrderTrackingEvent);
}
```

### Wire Format တွင် Protobuf မည်သို့ အလုပ်လုပ်သနည်း?
JSON တွင် `{"sku":"SKU-1024","quantity":2}` ဟု Field Name များကို စာသားအတိုင်း ပို့ရသော်လည်း Protobuf တွင် Field Tag (`1`, `2`) နှင့် Binary Length-Prefixed Bytes များကိုသာ ပို့သဖြင့် Network Bandwidth နှင့် CPU ကို အများကြီး သက်သာစေပါသည်။

---

## ၄။ gRPC Communication Patterns (၄) မျိုး နှင့် လက်တွေ့အသုံးပြုပုံ

```mermaid
flowchart LR
    U["1. Unary: 1 Req -> 1 Res"]
    SS["2. Server Stream: 1 Req -> N Res"]
    CS["3. Client Stream: N Req -> 1 Res"]
    BD["4. Bi-directional: N Req <-> N Res"]
```

1. **Unary RPC (`rpc GetUser(Req) returns (Res)`)**:
   - **How Used**: REST Request-Response ကဲ့သို့ Client က ၁ ခါခေါ် → Server က ၁ ခါပြန်ဖြေ။
   - **Industry Use**: Auth Token Verify, Inventory Stock Check, Create Order။
2. **Server Streaming (`rpc TrackOrder(Req) returns (stream Res)`)**:
   - **How Used**: Client က Order ID ၁ ခုပို့ → Server က Status Update Event များကို Stream အဖြစ် ဆက်တိုက် Push လုပ်ပေး။
   - **Industry Use**: Live Order/Delivery Progress, Stock Price Ticker, Large Database Table Export။
3. **Client Streaming (`rpc UploadMetrics(stream Req) returns (Res)`)**:
   - **How Used**: Client က Data Chunk များကို Stream ဖြင့် ဆက်တိုက်ပို့ → ပြီးဆုံးမှ Server က Summary Response ၁ ခု ပြန်ပေး။
   - **Industry Use**: IoT Sensor Telemetry, Chunked Video/Audio Upload။
4. **Bidirectional Streaming (`rpc LiveSync(stream Req) returns (stream Res)`)**:
   - **How Used**: Client ရော Server ပါ တပြိုင်တည်း Independent Streams ၂ ခုဖြင့် အပြန်အလှန် ပို့။
   - **Industry Use**: Real-time Internal Service Sync, Live Voice/Translation Gateway။

👉 **နောက်တစ်ဆင့်**: [Chapter 05: gRPC (Part 2) — Mid-Level Microservices Implementation](/api/05_grpc_real_work_implementation/) တွင် Server & Client Code အစအဆုံး၊ Deadline Propagation, Interceptors နှင့် Production Load Balancing ကို လေ့လာပါမည်။
