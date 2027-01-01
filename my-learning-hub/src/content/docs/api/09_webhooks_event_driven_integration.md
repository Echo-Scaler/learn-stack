---
title: "09. Webhooks: Event-Driven Async Integration (Basic → Mid-Level)"
description: "Webhook ကို ဘယ်အချိန်မှာ သုံးမလဲ/မသုံးသင့်ဘူးလဲ၊ Consumer & Producer Full Architecture, HMAC-SHA256 Signature Verification, Replay Protection, Outbox, Idempotency နှင့် Retry/DLQ"
---

> **Payment Gateway (Stripe, 2C2P, KBZPay) မှ ငွေချေမှု အောင်မြင်သွားသည့်အခါ သင့် Backend Server က ၅ စက္ကန့်တစ်ခါ သွားမေးနေစရာမလိုဘဲ Payment Gateway ဘက်မှ သင့် Server ဆီသို့ HTTP `POST` ဖြင့် လှမ်းအကြောင်းကြားပေးသော စနစ်မှာ "Webhooks" ဖြစ်ပါသည်။**

---

## ၁။ Webhook ကို ဘယ်အချိန်မှာ သုံးမလဲ? (When to Use vs When NOT to Use)

### ✅ Webhooks ကို သုံးသင့်သော အခြေအနေများ (When Used)
1. **Asynchronous External Events**: ငွေပေးချေမှု အောင်မြင်ခြင်း (`payment.succeeded`)၊ Delivery ပြီးဆုံးခြင်း (`shipment.delivered`) ကဲ့သို့ ဘယ်အချိန် ဖြစ်မည်မှန်း ကြိုမသိနိုင်သော Event များ။
2. **Server-to-Server Integrations**: GitHub CI/CD triggers, Shopify Order sync, LINE/Telegram Bot messages။
3. **Long-Running Async Jobs**: Video Transcoding သို့မဟုတ် AI Batch Job ပြီးဆုံးကြောင်း Partner Backend သို့ အကြောင်းကြားခြင်း။

### ❌ Webhooks ကို မသုံးသင့်သော အခြေအနေများ (When NOT to Use)
1. **Browser / Mobile Direct Push**: Webhooks သည် Public Server URL သို့သာ ပို့နိုင်သဖြင့် Browser/Mobile App ထံ တိုက်ရိုက် မပို့နိုင်ပါ (**WebSockets / SSE / Push Notifications** ကို သုံးပါ)။
2. **Synchronous Immediate Response**: User က Checkout နှိပ်ပြီး ချက်ချင်း မျက်နှာပြင်ပေါ်တွင် Data လိုချင်လျှင် **REST / gRPC** ကို သုံးပါ။

---

## ２။ End-to-End Webhook Flow (Producer ↔ Consumer)

```mermaid
sequenceDiagram
    participant P as Producer (Payment Gateway)
    participant Q as Producer Outbox / Queue
    participant C as Consumer Webhook API
    participant DB as Consumer DB (Idempotency)
    participant W as Consumer Background Worker

    P->>Q: Payment Succeeded -> Enqueue Event evt_123
    Q->>C: POST /v1/webhooks/payment (X-Webhook-Signature + Raw JSON)
    C->>C: 1. Verify HMAC-SHA256 & Timestamp (<5m)
    C->>DB: 2. INSERT INTO processed_events (evt_123) ON CONFLICT DO NOTHING
    alt Already Processed
        C-->>Q: 200 OK (Duplicate ignored)
    else New Event
        C->>W: 3. Enqueue Job to BullMQ / SQS
        C-->>Q: 200 OK (< 50ms fast ack)
        W->>DB: 4. Mark Order Paid & Send Receipt Email
    end
```

---

## ၃။ How to Use Step-by-Step: Consumer Side (Webhook လက်ခံသူ)

### Step 1: Idempotency Database Table တည်ဆောက်ခြင်း
```sql
CREATE TABLE processed_webhook_events (
  event_id VARCHAR(128) PRIMARY KEY,
  provider VARCHAR(64) NOT NULL,
  received_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Step 2: Express Webhook Handler (HMAC + Replay + Fast 200 Ack)
```javascript
import crypto from 'crypto';
import express from 'express';

const app = express();

// IMPORTANT: Use express.raw() to preserve exact bytes for HMAC verification
app.post('/v1/webhooks/payment', express.raw({ type: 'application/json' }), async (req, res) => {
  const signature = req.header('X-Webhook-Signature'); // e.g., "t=1700000000,v1=abc123..."
  const secret = process.env.WEBHOOK_SECRET;

  if (!signature || !verifySignature(req.body, signature, secret)) {
    return res.status(401).send('Invalid signature');
  }

  const event = JSON.parse(req.body.toString('utf8'));

  // Idempotency check (atomic INSERT ON CONFLICT DO NOTHING)
  const inserted = await db.query(
    'INSERT INTO processed_webhook_events (event_id, provider) VALUES ($1, $2) ON CONFLICT (event_id) DO NOTHING RETURNING event_id',
    [event.id, 'payment_gw']
  );

  if (inserted.rowCount === 0) {
    return res.status(200).json({ received: true, duplicate: true });
  }

  // Enqueue to background worker & respond fast (<50ms)
  await jobQueue.add('process-payment-webhook', event);
  return res.status(200).json({ received: true });
});

function verifySignature(rawBody, header, secret) {
  const parts = Object.fromEntries(header.split(',').map((p) => p.split('=')));
  const timestamp = Number(parts.t);
  const sig = parts.v1;

  // 1. Replay attack protection (5-minute tolerance)
  if (!timestamp || !sig || Math.abs(Date.now() / 1000 - timestamp) > 300) {
    return false;
  }

  // 2. Compute expected HMAC-SHA256
  const payload = `${timestamp}.${rawBody.toString('utf8')}`;
  const expected = crypto.createHmac('sha256', secret).update(payload).digest('hex');

  // 3. Constant-time comparison (prevents timing attacks)
  const sigBuf = Buffer.from(sig, 'hex');
  const expBuf = Buffer.from(expected, 'hex');
  return sigBuf.length === expBuf.length && crypto.timingSafeEqual(sigBuf, expBuf);
}
```

---

## ４။ How to Use Step-by-Step: Producer Side (Webhook ပေးပို့သူ)

သင်ကိုယ်တိုင် Partner များထံ Webhook ပို့ပေးရသည့် Backend တည်ဆောက်လျှင်:
1. **Transactional Outbox Pattern**: DB ထဲတွင် Order Status ပြောင်းသည့် Transaction တစ်ခုတည်းမှာပဲ `outbox_events` Table ထဲသို့ Event ထည့်ပါ (DB commit အောင်မြင်မှ Webhook ပို့မည်)။
2. **Exponential Backoff Retries**: Partner Server မှ `5xx` သို့ Timeout ပြန်လျှင် `1m → 5m → 30m → 2h → 24h` အတိုင်း Retry ပို့ပါ (`400/404/410` ဆိုလျှင် Endpoint ပျက်နေပြီဖြစ်၍ Retry ရပ်နိုင်သည်)။
3. **Dead Letter Queue (DLQ)**: ၂၄ နာရီကြာအောင် မအောင်မြင်ပါက DLQ ထဲ ထည့်ပြီး Partner Dashboard တွင် Alert ပြပေးပါ။
4. **SSRF Protection**: Customer က Webhook URL နေရာတွင် `http://169.254.169.254/latest/meta-data/` (Cloud Metadata) သို့မဟုတ် `http://127.0.0.1:3306` ထည့်ပြီး Internal Network ကို Attack မလုပ်နိုင်ရန် DNS Resolve လုပ်ပြီး Private IP Ranges (`10.0.0.0/8`, `127.0.0.0/8`, `169.254.0.0/16`) များကို Block ထားရမည်။

👉 **နောက်တစ်ဆင့်**: ခေတ်မီ AI Systems များတွင် အသုံးပြုသော [Chapter 10: AI APIs, LLM Streaming & MCP Architecture](/api/10_ai_apis_streaming_and_mcp/) သို့ ဆက်လက်လေ့လာပါ။
