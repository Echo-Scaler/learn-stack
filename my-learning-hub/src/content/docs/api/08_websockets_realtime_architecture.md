---
title: "08. WebSockets & SSE: Real-Time Architecture (Basic → Mid-Level)"
description: "Polling vs SSE vs WebSockets ဘယ်အချိန် ဘာသုံးမလဲ၊ SSE Wire Format, WebSocket 101 Handshake, Ticket Auth, Client Reconnect + Jitter, Backpressure နှင့် Redis Pub/Sub Scaling"
---

> **Live Chat, Grab/Foodpanda Rider Location Tracking, Live Stock Ticker, AI Chat Streaming တို့ကဲ့သို့ Server ဘက်မှ Data အသစ်ရှိတိုင်း ချက်ချင်း Push လုပ်ပေးရန် လိုအပ်သည့်အခါ WebSockets သို့မဟုတ် SSE (Server-Sent Events) ကို အသုံးပြုရပါသည်။**

---

## ၁။ Real-Time နည်းပညာ (၄) မျိုး (When to Use vs When NOT to Use)

| နည်းပညာ | Direction | Protocol | ✅ When to Use | ❌ When NOT to Use |
| :--- | :--- | :--- | :--- | :--- |
| **Short Polling** | Client → Server (5s တစ်ခါမေး) | HTTP | ယာယီ Job Status စစ်ခြင်း (Simple MVP) | High-traffic real-time feeds (Server CPU/DB ဖြုန်း) |
| **Server-Sent Events (SSE)** | **Server → Client (1-way)** | HTTP/1.1 or HTTP/2 | AI/LLM Token Streaming, Live Notifications, Stock Feed | Client မှ Server သို့ မြန်မြန်ဆန်ဆန် 2-way ပို့ရန် လိုသည့်အခါ |
| **WebSockets (`ws`/`wss`)** | **Full-Duplex (2-way)** | TCP Upgrade (`101`) | Live Chat, Multiplayer Games, Collaborative Editing, Rider GPS | 1-way notification only (SSE က ပိုရိုးရှင်းပြီး Firewall-friendly ဖြစ်) |

---

## ၂။ SSE (Server-Sent Events) Wire Format & Usage

Server မှ Client သို့ 1-way Push သာ လိုအပ်လျှင် WebSockets မလိုဘဲ Standard HTTP ဖြင့် `Content-Type: text/event-stream` ပြန်ပေးရုံသာ ဖြစ်သည်:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

id: evt_101
event: order_status
data: {"order_id":"ord_98765","status":"shipped"}

id: evt_102
event: order_status
data: {"order_id":"ord_98765","status":"out_for_delivery"}
```
Browser တွင် `const es = new EventSource('/v1/orders/98765/stream');` ဖြင့် ချိတ်ဆက်နိုင်ပြီး Network ပြတ်လျှင် Browser က `Last-Event-ID` Header ဖြင့် အလိုအလျောက် ပြန်ချိတ်ပေးပါသည်။

---

## ３။ WebSocket Lifecycle (`101 Switching Protocols`)

```mermaid
sequenceDiagram
    participant C as Client (Browser/App)
    participant API as REST Auth API
    participant WS as WebSocket Server
    participant R as Redis Pub/Sub

    C->>API: POST /v1/ws-ticket (Bearer JWT)
    API->>R: SET ws_ticket:tk_98a7b6 = user_1 (TTL 30s)
    API-->>C: { "ticket": "tk_98a7b6" }
    C->>WS: GET /ws?ticket=tk_98a7b6 (Upgrade: websocket)
    WS->>R: GET & DEL ws_ticket:tk_98a7b6
    WS-->>C: HTTP/1.1 101 Switching Protocols
    loop Full-Duplex Frames
        C->>WS: {"type":"CHAT_MSG","room":"r1","text":"Hello"}
        WS->>R: PUBLISH room:r1 ...
        R-->>WS: Message delivered to all nodes
        WS-->>C: {"type":"CHAT_MSG","from":"user_2","text":"Hi!"}
    end
```

---

## ၄။ How to Use Step-by-Step: Client Reconnect (Exponential Backoff + Jitter)

Server Restart ဖြစ်လျှင် Client ၁၀,၀၀၀ လုံး တစ်ပြိုင်တည်း Reconnect လုပ်ပြီး **Thundering Herd** မဖြစ်စေရန် Client ဘက်တွင် အောက်ပါအတိုင်း ရေးရသည်:

```javascript
// Production WebSocket Client with Exponential Backoff + Jitter
class ResilientSocket {
  constructor(getTicketUrl, wsBaseUrl) {
    this.getTicketUrl = getTicketUrl;
    this.wsBaseUrl = wsBaseUrl;
    this.retryCount = 0;
    this.connect();
  }

  async connect() {
    const res = await fetch(this.getTicketUrl, { method: 'POST', headers: { Authorization: `Bearer ${token}` } });
    const { ticket } = await res.json();

    this.ws = new WebSocket(`${this.wsBaseUrl}?ticket=${ticket}`);

    this.ws.onopen = () => {
      this.retryCount = 0; // Reset backoff on successful connect
      console.log('WebSocket connected');
    };

    this.ws.onmessage = (event) => {
      const msg = JSON.parse(event.data);
      console.log('Received:', msg);
    };

    this.ws.onclose = () => {
      const baseDelay = Math.min(30000, 1000 * (2 ** this.retryCount)); // Cap at 30s
      const jitter = Math.random() * 1000; // 0-1s random jitter
      this.retryCount++;
      setTimeout(() => this.connect(), baseDelay + jitter);
    };
  }
}
```

---

## ၅။ Server Implementation: Heartbeat, Backpressure & Multi-Server Scaling

```javascript
import { WebSocketServer } from 'ws';

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws) => {
  ws.isAlive = true;
  ws.on('pong', () => { ws.isAlive = true; });

  ws.on('message', (raw) => {
    const event = JSON.parse(raw.toString());
    if (event.type === 'CHAT_MESSAGE') {
      wss.clients.forEach((client) => {
        // Backpressure check: skip slow clients whose send buffer exceeds 1MB
        if (client.readyState === 1 && client.bufferedAmount < 1024 * 1024) {
          client.send(JSON.stringify({ type: 'CHAT_MESSAGE', data: event.data }));
        }
      });
    }
  });
});

// Ping every 30s so Load Balancers (ALB/Nginx) don't drop idle connections
setInterval(() => {
  wss.clients.forEach((ws) => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);
```

- **Multi-Server Scaling**: WS Server Pod များစွာ Scale ထားလျှင် **Redis Pub/Sub** (သို့ NATS/Kafka) ကို Backplane အဖြစ် ချိတ်ဆက်ထားပြီး Server A မှ Publish လုပ်သော Room Message ကို Server B, C တို့မှ Subscribe လုပ်၍ ၎င်းတို့ထံ ချိတ်ထားသော Client များဆီ Real-time ပို့ပေးနိုင်ပါသည်။

👉 **နောက်တစ်ဆင့်**: External Systems များ (Payment Gateway, GitHub, Shopify) မှ Event များကို အလိုအလျောက် လက်ခံပေးပို့သော [Chapter 09: Webhooks Event-Driven Integration](/api/09_webhooks_event_driven_integration/) သို့ ဆက်လက်လေ့လာပါ။
