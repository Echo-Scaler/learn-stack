---
title: "10. AI APIs, LLM Streaming (SSE) & MCP Architecture"
description: "ခေတ်မီ AI Systems များတွင် LLM Streaming APIs (SSE), RAG Hybrid Search APIs နှင့် Model Context Protocol (MCP) Server/Client APIs များကို Production-grade တည်ဆောက်အသုံးပြုပုံ"
---

> **AI / LLM Applications များသည် ရိုးရိုး CRUD API များနှင့် မတူဘဲ Latency (2s–30s) ကြာမြင့်ခြင်း၊ Token-by-Token Streaming လုပ်ရခြင်း၊ Non-deterministic ဖြစ်ခြင်းနှင့် AI Agent များက Backend Tools များကို ခေါ်သုံးရန် MCP (Model Context Protocol) လိုအပ်ခြင်းတို့ ရှိပါသည်။**

---

## ၁။ AI APIs ကို ဘယ်အချိန်မှာ ဘယ်ပုံစံ သုံးမလဲ?

| AI Use Case | API Pattern | ဘာကြောင့် သုံးသနည်း? |
| :--- | :--- | :--- |
| **ChatGPT-style Conversational UI** | **SSE (`text/event-stream`)** | LLM Response တစ်ခုလုံး ပြီးအောင် 15s စောင့်မနေဘဲ Token ထွက်လာသမျှ ချက်ချင်း ပြသရန် (TTFT — Time To First Token မြန်စေရန်) |
| **RAG Knowledge Base Search** | **REST `POST /v1/rag/query`** | Hybrid Search (Dense Vector + BM25 + RRF) နှင့် ACL/Tenant Pre-filtering လုပ်ပြီး Citations များ ပြန်ပေးရန် |
| **AI Agent ↔ Backend Tools/DB** | **MCP (`stdio` / Streamable HTTP)** | AI Model များက Order ရှာခြင်း၊ Ticket ဖွင့်ခြင်းတို့ကို Strict JSON Schema ဖြင့် Safe ဖြစ်အောင် ခေါ်သုံးရန် |
| **Batch Document Indexing / Eval** | **REST `202 Accepted` + Webhooks** | PDF ၁,၀၀၀ ကို Chunking & Embedding လုပ်သည့်အခါ Timeout မဖြစ်စေရန် Background Queue + Webhook ဖြင့် အကြောင်းကြားရန် |

---

## ၂။ LLM Streaming API (SSE) — Step-by-Step Usage

### Server-Side SSE Streaming (Node.js / Express)
```javascript
app.post('/v1/ai/chat/stream', async (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const controller = new AbortController();
  // Client disconnects -> abort upstream LLM call to save token costs!
  req.on('close', () => controller.abort());

  try {
    const llmStream = await llmClient.chatStream(req.body.messages, { signal: controller.signal });
    for await (const chunk of llmStream) {
      res.write(`event: delta\ndata: ${JSON.stringify({ text: chunk.text })}\n\n`);
    }
    res.write(`event: done\ndata: ${JSON.stringify({ finish_reason: 'stop' })}\n\n`);
    res.end();
  } catch (err) {
    if (!controller.signal.aborted) {
      res.write(`event: error\ndata: ${JSON.stringify({ message: 'Generation failed' })}\n\n`);
      res.end();
    }
  }
});
```

### Client-Side `ReadableStream` Consumption
Browser တွင် `EventSource` သည် `GET` သာ ရသဖြင့် `POST` Body ပို့ရသော AI Chat APIs များအတွက် `fetch()` + `ReadableStream` ကို သုံးရသည်:
```javascript
const response = await fetch('/v1/ai/chat/stream', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${token}` },
  body: JSON.stringify({ messages: [{ role: 'user', content: 'Explain gRPC in Burmese' }] }),
});

const reader = response.body.getReader();
const decoder = new TextDecoder();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const textChunk = decoder.decode(value, { stream: true });
  appendToChatUI(textChunk);
}
```

---

## ３။ RAG & Vector Search API Design (Security & Grounding)

Enterprise RAG API (`POST /v1/rag/search`) တည်ဆောက်သည့်အခါ **အရေးကြီးဆုံး Production Rule** မှာ:
- **Security & ACLs at Retrieval Time**: LLM ကို "User A မကြည့်သင့်တဲ့ Document တွေ မပြောနဲ့" ဟု Prompt ထဲမှာ သွားမှာမထားရပါ! **Vector/BM25 Database Query ထဲမှာပဲ `tenant_id` နှင့် `acl_groups` Metadata Pre-filter ကို မဖြစ်မနေ ထည့်ရမည်**။
- **Hybrid Search + RRF**: Dense Vector (Semantic meaning) + Sparse BM25 (Exact SKU/Code keyword match) ၂ ခုလုံးကို ရှာပြီး **Reciprocal Rank Fusion (RRF)** ဖြင့် ပေါင်းစပ်ကာ Reranker ဖြင့် စစ်ထုတ်ရမည်။
- **Explicit Abstention**: Retrieval Score သည် Threshold ထက် နိမ့်နေပါက Hallucination မဖြစ်စေရန် `"Verified information not found in knowledge base"` ဟု တိကျစွာ ပြန်ဖြေရမည်။

---

## ４။ MCP (Model Context Protocol) API Architecture

**MCP** သည် AI Agents (Claude, Gemini, IDE Agents) များက ပြင်ပ Tools, Databases နှင့် APIs များကို စံနှုန်းတစ်ခုတည်းဖြင့် ချိတ်ဆက်အသုံးပြုနိုင်သော **JSON-RPC 2.0 Protocol** ဖြစ်ပါသည်။

### MCP Primitives (၃) မျိုး
1. **Tools** *(Model-controlled)*: LLM က Parameters များ ထည့်၍ ခေါ်သုံးနိုင်သော Functions (ဥပမာ `search_orders`, `refund_payment`)။
2. **Resources** *(Client/App-controlled)*: URI ဖြင့် ဖတ်နိုင်သော Read-only Context (`docs://api/v1/spec`, `db://schema/orders`)။
3. **Prompts** *(User-controlled)*: Reusable workflow templates (Slash commands)။

### Transport ၂ မျိုး
- **`stdio`**: Local CLI / IDE Tools များအတွက် (JSON-RPC messages များကို `stdout` တွင် ပို့ပြီး Application Logs များကို `stderr` တွင်သာ ရေးရမည်)။
- **Streamable HTTP + OAuth 2.1**: Remote Team/Enterprise MCP Servers များအတွက် Per-user/Per-tenant Scoped Bearer Token ဖြင့် ချိတ်ဆက်ရန်။

### Agent-Ergonomic MCP Tool Schema Example
```json
{
  "name": "search_orders",
  "description": "Search customer orders with pagination. Returns summary fields only.",
  "annotations": { "readOnlyHint": true, "destructiveHint": false, "idempotentHint": true },
  "inputSchema": {
    "type": "object",
    "required": ["customer_id"],
    "properties": {
      "customer_id": { "type": "string", "description": "Customer ID (e.g., cus_123)" },
      "status": { "type": "string", "enum": ["pending", "paid", "shipped", "cancelled"] },
      "limit": { "type": "integer", "minimum": 1, "maximum": 50, "default": 20 },
      "cursor": { "type": "string", "description": "Pagination cursor from previous response" }
    }
  }
}
```
- **Coarse-Grained Design**: Agent က Round-trip ၁၀ ခါ မခေါ်ရအောင် Filter + Pagination ပါသော Tool ၁ ခုတည်းအဖြစ် ဒီဇိုင်းဆွဲပါ။
- **Output-Size Cap**: Context Window မပြည့်စေရန် `limit` ကို အများဆုံး `50` ဟု ကန့်သတ်ပြီး `next_cursor` ပြန်ပေးပါ။

👉 **နောက်တစ်ဆင့်**: [Chapter 11: System Architecture — Capacity, SLO & Resilience Labs](/api/11_system_architecture_capacity_resilience_labs/) တွင် QPS/Bandwidth/RAM တွက်ချက်ပုံနှင့် Real-World Architecture Trade-offs များကို လေ့လာပါမည်။
