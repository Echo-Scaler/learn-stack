---
title: "🔌 API 設計・実装 (API Design & Implementation) Master Roadmap"
description: "Basic မှ Mid-Experience Real-Work Level အထိ REST API, gRPC, GraphQL, WebSockets, Webhooks, AI/MCP APIs နှင့် System Architecture (Capacity & Resilience) အပြည့်အစုံ (မြန်မာဘာသာ)"
---

> **Modern Software Engineering တွင် မရှိမဖြစ် လိုအပ်သော API Paradigm များဖြစ်သည့် REST API, gRPC, GraphQL, WebSockets, Webhooks နှင့် AI/MCP APIs တို့ကို "ဘယ်အချိန်မှာ သုံးမလဲ (When)"၊ "ဘယ်လို တကယ်သုံးမလဲ (How)"၊ "ဘယ်လို Process ဖြင့် Production-grade တည်ဆောက်မလဲ" ဆိုသည်များကို Basic မှ Mid-Experience Real-Work Level အထိ အသေးစိတ် လေ့လာရမည့် Master Track (မြန်မာဘာသာ)**

---

## 🧭 ၁။ API Paradigm အားလုံး နှိုင်းယှဉ်ချက် (When to Use vs When NOT to Use)

လုပ်ငန်းခွင်တွင် Senior/Mid-Level Engineer များသည် နည်းပညာတစ်ခုတည်းကို အရာရာတိုင်းတွင် အသုံးမပြုဘဲ **Use Case နှင့် NFR (Latency, Payload, Direction, Client Type)** ပေါ်မူတည်၍ မှန်ကန်စွာ ရွေးချယ်ကြပါသည်:

| API Type | Protocol / Format | Communication | ✅ ဘယ်အချိန်မှာ သုံးမလဲ (When Used) | ❌ ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ (When NOT to Use) |
| :--- | :--- | :--- | :--- | :--- |
| **REST API** | HTTP/1.1 or HTTP/2 + JSON | Stateless Request → Response | Public APIs, Web/Mobile CRUD, Payment APIs, Partner Integrations, CDN-cacheable Reads | Service-to-Service 10,000+ RPS internal calls (JSON slow), Bidirectional real-time chat |
| **gRPC** | HTTP/2 + Binary Protobuf | Unary + Client/Server/Bi-di Streaming | Internal Microservices, Polyglot Backends (Go/Java/Node), Low-latency, Streaming telemetry | Browser မှ Proxy မပါဘဲ တိုက်ရိုက် ခေါ်သုံးမည့် Public API များ |
| **GraphQL** | HTTP + JSON (Single `/graphql`) | Client-driven Query / Mutation | Mobile BFF, Multi-service UI aggregation, Over/Under-fetching များသော Complex Dashboards | Simple 1:1 CRUD, Binary File Upload/Download, Strict HTTP CDN caching လိုသော Public API |
| **WebSockets** | WS / WSS (TCP Upgrade) | Full-Duplex (2-way Persistent) | Live Chat, Multiplayer Games, Real-time Rider/Order Map, Collaborative Editing | 1-way Server notifications only (SSE သုံးပါ), Occasional status check (Polling/Webhook သုံးပါ) |
| **SSE** | HTTP/1.1 or HTTP/2 (`text/event-stream`) | Server → Client (1-way Stream) | AI/LLM Token Streaming (ChatGPT style), Live Notifications, Stock/Order Status Feed | Client မှ Server သို့ မြန်မြန်ဆန်ဆန် ၂ ဖက် အပြန်အလှန် ပို့ရန် လိုသည့်အခါ (WS သုံးပါ) |
| **Webhooks** | HTTPS `POST` + HMAC JSON | Event-Driven Push (Reverse API) | Payment Callbacks (Stripe/2C2P), GitHub CI, Shopify Order Events, Async Job Completion | Client ဘက်မှ Data ကို ချက်ချင်း Synchronous လိုချင်သည့်အခါ (REST/gRPC သုံးပါ) |
| **MCP (AI API)** | JSON-RPC 2.0 (`stdio` / Streamable HTTP) | Agent ↔ Tools / Resources | LLM/AI Agents များက Database, API, Docs များကို Safe JSON Schema ဖြင့် ခေါ်သုံးသည့်အခါ | Traditional Frontend ↔ Backend CRUD (REST/GraphQL သုံးပါ) |

---

## 🏗️ ၂။ Enterprise Production System Architecture (All APIs Working Together)

တကယ့် Enterprise E-Commerce + AI Assistant Platform တစ်ခုတွင် API Paradigm များကို အောက်ပါအတိုင်း တွဲဖက်အသုံးပြုကြပါသည်:

```mermaid
flowchart LR
    Client["Web / Mobile App"] -->|"(1) REST / GraphQL"| GW["API Gateway / BFF"]
    Client -->|"(2) WSS (2-way)"| WS["WebSocket Gateway"]
    Client -->|"(3) SSE (1-way AI Stream)"| AI["AI / RAG Service"]
    GW -->|"(4) gRPC (HTTP/2 Binary)"| Order["Order Service"]
    GW -->|"(4) gRPC (HTTP/2 Binary)"| Inv["Inventory Service"]
    AI -->|"(5) MCP (Streamable HTTP)"| Order
    WS <-->|"Pub/Sub"| Redis["Redis Cluster"]
    Pay["External Payment (Stripe/2C2P)"] -->|"(6) Webhook POST + HMAC"| WH["Webhook Consumer"]
    WH -->|"Enqueue"| Queue["Async Queue (SQS/BullMQ)"]
```

---

## 📚 ၃။ သင်ခန်းစာ မာတိကာ (12 Chapters — Basic to Mid/Senior Real-Work)

| Chapter | Level | ခေါင်းစဉ် | အဓိက လေ့လာရမည့် အကြောင်းအရာများ | ဖတ်ရှုရန် |
| :---: | :---: | :--- | :--- | :--- |
| **Ch 01** | 🟢 Basic → 🟡 Mid | **API Design Process & Industry Workflow** | 7-Step Process, Contract-First, Auth (JWT/OAuth2), Rate Limiting, Idempotency, RFC 7807 | [📖 Ch 01 ဖတ်ရှုရန်](/api/01_api_design_process_and_lifecycle/) |
| **Ch 02** | 🟢 Basic | **REST API (Part 1): Foundations & Design** | When/How to use, Resource Modeling, HTTP Methods, Status Codes, Cursor Pagination, OpenAPI 3.1 | [📖 Ch 02 ဖတ်ရှုရန်](/api/02_rest_api_foundations_and_design/) |
| **Ch 03** | 🟡 Mid | **REST API (Part 2): Production Implementation** | Client+Server Step-by-Step, Idempotency-Key, ETag Optimistic Locking, Retry/Circuit Breaker, Caching | [📖 Ch 03 ဖတ်ရှုရန်](/api/03_rest_api_real_work_implementation/) |
| **Ch 04** | 🟢 Basic | **gRPC & Protobuf (Part 1): Foundations** | When/How to use, HTTP/2, Binary Protobuf, `.proto` Schema, 4 Streaming Patterns Wire Flow | [📖 Ch 04 ဖတ်ရှုရန်](/api/04_grpc_foundations_and_protobuf/) |
| **Ch 05** | 🟡 Mid | **gRPC (Part 2): Microservices Implementation** | `protoc`/`buf`, Server+Client Code, Deadlines, Interceptors, L7 LB, Backward Compatibility | [📖 Ch 05 ဖတ်ရှုရန်](/api/05_grpc_real_work_implementation/) |
| **Ch 06** | 🟢 Basic | **GraphQL API (Part 1): Schema & Queries** | When/How to use, Over/Under-fetching, SDL Schema, Query/Mutation/Variables/Fragments, Execution | [📖 Ch 06 ဖတ်ရှုရန်](/api/06_graphql_api_foundations_and_schema/) |
| **Ch 07** | 🟡 Mid | **GraphQL (Part 2): Production Patterns** | BFF Architecture, N+1 & DataLoader Trace, Relay Cursor Pagination, Depth Limiting, APQ | [📖 Ch 07 ဖတ်ရှုရန်](/api/07_graphql_real_work_implementation/) |
| **Ch 08** | 🟢 Basic → 🟡 Mid | **WebSockets & SSE: Real-Time Architecture** | Polling vs SSE vs WS, `101` Handshake, Ticket Auth, Heartbeat, Backpressure, Redis Pub/Sub | [📖 Ch 08 ဖတ်ရှုရန်](/api/08_websockets_realtime_architecture/) |
| **Ch 09** | 🟢 Basic → 🟡 Mid | **Webhooks: Event-Driven Integration** | Consumer & Producer Full Flow, HMAC-SHA256, Replay Protection, Outbox, Idempotency, Retry & DLQ | [📖 Ch 09 ဖတ်ရှုရန်](/api/09_webhooks_event_driven_integration/) |
| **Ch 10** | 🟡 Mid → 🔴 Adv | **AI APIs, LLM Streaming & MCP Architecture** | LLM SSE Streaming, RAG/Vector Hybrid Search APIs, Pre-prompt ACL, MCP Tools/Resources/HTTP | [📖 Ch 10 ဖတ်ရှုရန်](/api/10_ai_apis_streaming_and_mcp/) |
| **Ch 11** | 🟡 Mid → 🔴 Adv | **System Architecture: Capacity, SLO & Resilience** | QPS/Bandwidth/RAM Math, Error Budgets, Multi-Option Trade-offs, Flash Sale & Zero-Downtime Labs | [📖 Ch 11 ဖတ်ရှုရန်](/api/11_system_architecture_capacity_resilience_labs/) |

👉 **စတင်ရန်**: [Chapter 01: API Design Process & Industry Workflow](/api/01_api_design_process_and_lifecycle/) သို့ ဆက်လက်ဖတ်ရှုပါ။
