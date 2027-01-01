---
title: "07. Async Python, LLM Streaming, Cost Math & Debugging Labs"
description: "FastAPI Async vs Sync Trap, LLM SSE Streaming, Monthly Token Cost တွက်နည်း နှင့် Junior AI Developer များ အဖြစ်အများဆုံး Bug ၅ ခု ဖြေရှင်းနည်း (မြန်မာဘာသာ)"
---

> **Junior AI Developer များ Production တွင် အဖြစ်အများဆုံး Performance Bug များဖြစ်သည့် Sync Blocking, Slow LLM UX, Token Bill Explosion နှင့် Dimension Mismatch Error များကို အခြေခံမှစ၍ ဖြေရှင်းနည်း လေ့လာပါမည်။**

---

## ၁။ The FastAPI `async def` Blocking Trap (အလွန်အရေးကြီး!)

- **What is Sync vs Async? (စားသောက်ဆိုင် ဥပမာ)**:
  - **Sync (Blocking)**: စားပွဲထိုး (Server) က Customer A မှာထားတဲ့ ဟင်းချက်ပြီးတဲ့အထိ မီးဖိုချောင်ရှေ့မှာ ရပ်စောင့်နေပြီး Customer B, C ကို အော်ဒါ လုံးဝ မကောက်ပေးနိုင်ခြင်း။
  - **Async (Non-Blocking)**: Customer A အော်ဒါကို မီးဖိုချောင် ပို့ပြီးတာနဲ့ စောင့်မနေဘဲ Customer B, C တို့ရဲ့ အော်ဒါကို ဆက်ကောက်ပေးနိုင်ခြင်း။
- **Why Junior Devs Break Production**: FastAPI တွင် `async def` Function ထဲ၌ **Blocking Sync Call (`requests.post` သို့ Sync `OpenAI()`)** ကို ခေါ်လိုက်ပါက Event Loop တစ်ခုလုံး ရပ်တန့်သွားပြီး User A မေးနေစဉ် User B, C, D တို့ပါ ဝင်မရဘဲ Hang ဖြစ်သွားမည်!
- **When to use `async def` vs `def`**:
  - `AsyncOpenAI` / `httpx.AsyncClient` သုံးလျှင် → `async def` + `await` သုံးပါ။
  - Sync Library (`requests`, `scikit-learn`, `pandas`) သုံးလျှင် → ရိုးရိုး `def` ကိုသာ သုံးပါ (FastAPI က Threadpool ထဲ အလိုအလျောက် Run ပေးသည်)။

```python
from openai import AsyncOpenAI

async_client = AsyncOpenAI(timeout=15.0)

@app.post("/ask-async")
async def ask_async(req: AskRequest):
    # Non-blocking async call — handles 100s of concurrent users cleanly!
    res = await async_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": req.question}],
    )
    return {"answer": res.choices[0].message.content}
```

---

## ၂။ LLM Streaming (`StreamingResponse`) — User 10s စောင့်မနေရစေရန်

- **What for use & Why use**: ChatGPT တွင် စာလုံးလေးများ တစ်လုံးချင်းစီ ပေါ်လာသလို (Typewriter Effect) ပြသခြင်း။ မသုံးလျှင် User က 5–10 စက္ကန့်လုံး ဗလာ Screen ကြီး ကြည့်စောင့်နေရပြီး App နှေးသည်ဟု ထင်သွားမည်။
- **Advantage**: Time-To-First-Token (`TTFT`) ကို `5s` မှ `0.4s` အထိ လျှော့ချနိုင်သည်။
- **How to test with `curl`**: `curl -N -X POST http://localhost:8000/ask-stream -H "Content-Type: application/json" -d '{"question":"Hi"}'`

```python
from fastapi.responses import StreamingResponse

@app.post("/ask-stream")
async def ask_stream(req: AskRequest):
    async def token_generator():
        stream = await async_client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": req.question}],
            stream=True,
        )
        async for chunk in stream:
            delta = chunk.choices[0].delta.content
            if delta:
                yield f"data: {delta}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(token_generator(), media_type="text/event-stream")
```

---

## ၃။ Monthly Token Cost Math (Project မတင်ခင် ကုန်ကျစရိတ် တွက်နည်း)

Project တစ်ခု Production မတင်ခင် ၁ လ API ဖိုး ဘယ်လောက်ကျမလဲ ကြိုတွက်တတ်ရမည်:
- **Scenario**: နေ့စဉ် Questions `5,000/day` (`150,000/month`)
- Request ၁ ခုလျှင် Context + Prompt = `1,500 input tokens`, Answer = `300 output tokens`
- Total Monthly Input = `150,000 × 1,500` = `225M tokens`
- Total Monthly Output = `150,000 × 300` = `45M tokens`
- **Cost Reduction Tricks (ကုန်ကျစရိတ် 70% လျှော့ချနည်း)**:
  1. `max_tokens=400` ကန့်သတ်ထားပါ (AI စာအရှည်ကြီး မရေးမိစေရန်)။
  2. မကြာခဏ မေးသော FAQ များကို **Redis Cache** ဖြင့် ခံထားပါ (LLM ကို ထပ်မခေါ်ရတော့ပါ)။
  3. Classification/Extraction အတွက် ဈေးကြီးသော Flagship Model အစား `gpt-4o-mini` / `gemini-flash` ကို သုံးပါ။

---

## ၄။ 5 Real-World AI Debugging Labs (Error တက်လျှင် ဘယ်လို ရှာမလဲ?)

| Bug / Error | ဘာကြောင့် ဖြစ်သလဲ? (Root Cause) | ဖြေရှင်းနည်း (Fix) |
| :--- | :--- | :--- |
| **1. `ValueError: shapes (1536,) and (768,) not aligned`** | Document Embed လုပ်တုန်းက OpenAI (`1536 dims`) သုံးပြီး Query ရှာတော့ Gemini/Local (`768 dims`) သုံးမိခြင်း | Ingestion နှင့် Query ၂ ခုလုံးတွင် **Embedding Model Name နှင့် Dimension တူညီရမည်** |
| **2. `json.decoder.JSONDecodeError` on LLM Output** | LLM က JSON အပြင် ```` ```json ... ``` ```` Markdown backticks ပါ ထည့်ပေးလိုက်ခြင်း | API ၏ `response_format={"type": "json_object"}` (သို့) Structured Output Schema သုံးပါ |
| **3. `422 Unprocessable Entity` from Frontend** | Frontend ပို့သော JSON Field Name/Type နှင့် FastAPI Pydantic Model မကိုက်ညီခြင်း | Browser Network Tab တွင် Request Payload ကို စစ်ပြီး Pydantic Schema နှင့် ညှိပါ |
| **4. `CORS policy: No 'Access-Control-Allow-Origin'`** | React/Next.js (`localhost:3000`) မှ FastAPI (`localhost:8000`) ကို ခေါ်ရာတွင် FastAPI CORS ပိတ်နေခြင်း | `CORSMiddleware` တွင် `allow_origins=["http://localhost:3000"]` ထည့်ပါ |
| **5. `KeyError: 'OPENAI_API_KEY'` in Docker** | `.env` ဖိုင်ကို Docker Container ထဲ Load မလုပ်မိခြင်း | `docker run --env-file .env ...` ဖြင့် Pass လုပ်ပါ |

---

## 🎉 ဂုဏ်ယူပါသည်!

**Junior AI Developer Mastery (Ch 00 → Ch 07)** သင်ရိုးတစ်ခုလုံးကို အောင်မြင်စွာ လေ့လာပြီးစီးပါပြီ!
- **Next Step**: [Chapter 05: Required Portfolio Projects](/junior-ai/05_required_portfolio_projects_and_step_by_step_guide/) မှ Project ၃ ခုကို GitHub တွင် စနစ်တကျ တည်ဆောက်ပြီး ယုံကြည်မှုရှိရှိ Junior AI Developer အလုပ်များ လျှောက်ထားနိုင်ပါပြီ။
