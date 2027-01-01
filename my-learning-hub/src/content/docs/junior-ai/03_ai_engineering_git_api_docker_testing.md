---
title: "03. Engineering: Git, FastAPI, Pytest, Docker & Logging"
description: "Jupyter Notebook (.ipynb) ထဲကနေ ဘာကြောင့် ထွက်ရသလဲ? Git, FastAPI, Pydantic, Pytest (Mocking), Docker နှင့် Structured Logging တစ်ခုချင်းစီ ဘာလဲ/ဘာကြောင့်/ဘယ်လိုသုံး ရှင်းလင်းချက် (မြန်မာဘာသာ)"
---

> **Area 3 — Engineering**:
> - **Minimum Bar**: Git, tests, API basics, Docker/logging.
> - **Common Red Flag**: Notebook-only code that can't be run or explained.

---

## ၁။ ဘာကြောင့် Jupyter Notebook (`.ipynb`) ထဲမှာပဲ မရေးရတာလဲ?

- **When to use Notebook**: Data စမ်းကြည့်ရန် (Exploration), Chart ဆွဲကြည့်ရန် (EDA) အတွက်သာ ကောင်းသည်။
- **Why NOT for Production**:
  1. Cell များကို အပေါ်အောက် မှား Run မိလျှင် Variable State များ ရောထွေးတတ်သည်။
  2. Web/Mobile App များက Notebook ကို HTTP API အဖြစ် ခေါ်သုံး၍ မရပါ။
  3. Git Diff ကြည့်ရခက်ပြီး Team နှင့် ပူးပေါင်းရေးသားရန် မလွယ်ကူပါ။
- **Real-Work Structure (`src/` + `tests/` + `Dockerfile`)**:
```text
my-ai-service/
├── src/
│   ├── config.py        # .env ထဲမှ API Key များကို ဘေးကင်းစွာ ဖတ်ရန်
│   ├── rag_service.py   # Chunking, Retrieval, LLM Logic
│   └── main.py          # FastAPI Server Endpoints (/healthz, /ask)
├── tests/
│   └── test_api.py      # Pytest Unit & API Tests (API Key မကုန်ဘဲ စစ်ရန်)
├── .env.example         # Template ONLY (တကယ့် API Key ကို Git ထဲ ဘယ်တော့မှ မတင်ရ!)
├── .gitignore           # .env, __pycache__, .venv တို့ကို Git မှ ချန်ထားရန်
├── Dockerfile           # မည်သည့် Server တွင်မဆို တစ်ပုံစံတည်း Run နိုင်ရန်
└── requirements.txt     # Library Versions အတိအကျ မှတ်ထားရန်
```

---

## ၂။ Git Workflow (ဘာကြောင့် Branch ခွဲရေးရသလဲ?)

- **Why use**: `main` Branch ကို တိုက်ရိုက် Edit လုပ်မိလျှင် Working Code ပျက်စီးနိုင်သည်။ Feature အသစ်တိုင်းအတွက် Branch ခွဲရေးပြီး PR (Pull Request) တင်မှ Senior များ Review လုပ်နိုင်မည်။
```bash
git checkout -b feat/add-rag-endpoint   # Branch အသစ်ခွဲခြင်း
git add src/main.py tests/test_api.py    # လိုအပ်သော File များကိုသာ Add လုပ်ခြင်း (.env မပါစေရ!)
git commit -m "feat: add /ask endpoint with validation"
git push -u origin feat/add-rag-endpoint
```

---

## ၃။ FastAPI + Pydantic + Structured Logging (What / Why / How to Change)

- **What for use**: သင်၏ Python AI Function ကို Mobile/React Frontend များက HTTP (`POST /ask`) ဖြင့် ခေါ်သုံးနိုင်သော Web Server ဖြစ်အောင် ပြောင်းလဲပေးသည်။
- **Why Pydantic (`BaseModel`)?**: User က စာလုံး ၁ လုံးတည်း (`"hi"`) သို့မဟုတ် စာလုံး ၁ သိန်း ပို့ပြီး Server Hang / Token ဖိုး မဖြုန်းမိစေရန် **Input ကို အလိုအလျောက် စစ်ဆေးပေးသည်** (မကိုက်ညီလျှင် `422 Error` တန်းပြန်ပေးသည်)။
- **Why Structured JSON Logging?**: `print()` အစား `logger.info(...)` တွင် `req_id` နှင့် `latency_ms` ထည့်ထားခြင်းဖြင့် Production တွင် User တစ်ယောက် Error တက်လျှင် Log ထဲ၌ ချက်ချင်း ပြန်ရှာနိုင်သည်။
- **How to change**: `min_length=3, max_length=500` ကို သင့် App လိုအပ်ချက်အလိုက် `max_length=2000` သို့ ပြောင်းနိုင်သည်; `top_k` Default ကို `5` မှ `3` သို့ ပြောင်းနိုင်သည်။

```python
# src/main.py
import logging, time, uuid
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

logging.basicConfig(level=logging.INFO, format='{"time":"%(asctime)s","level":"%(levelname)s","msg":%(message)s}')
logger = logging.getLogger("ai-api")

app = FastAPI(title="Junior AI Service")

class AskRequest(BaseModel):
    question: str = Field(..., min_length=3, max_length=500)
    top_k: int = Field(default=5, ge=1, le=20)

class AskResponse(BaseModel):
    answer: str
    citations: list[str]
    latency_ms: int

# /healthz: AWS ALB / Docker က ဒီ Server အသက်ရှင်နေသေးလား စစ်ရန် မဖြစ်မနေ ပါရမည်
@app.get("/healthz")
def healthz():
    return {"status": "ok"}

@app.post("/ask", response_model=AskResponse)
def ask(req: AskRequest):
    req_id = str(uuid.uuid4())[:8]
    start = time.perf_counter()
    try:
        answer, citations = rag_service.answer(req.question, top_k=req.top_k)
        latency_ms = int((time.perf_counter() - start) * 1000)
        logger.info(f'"req_id={req_id} status=200 latency_ms={latency_ms}"')
        return AskResponse(answer=answer, citations=citations, latency_ms=latency_ms)
    except TimeoutError:
        logger.error(f'"req_id={req_id} status=504 error=llm_timeout"')
        raise HTTPException(status_code=504, detail="LLM upstream timeout. Please retry.")
```

---

## ၄။ `pytest` Testing & Mocking (ဘာကြောင့် OpenAI API ကို Mock လုပ်ရသလဲ?)

- **Why use Mocking (`unittest.mock.patch`)?**: GitHub Actions (CI) တွင် Code Push တိုင်း Test Run သည့်အခါ OpenAI/Gemini API ကို တကယ်သွားခေါ်လျှင် **(1) ပိုက်ဆံကုန်မည်**, **(2) Network နှေးလျှင် Test Fail ဖြစ်မည်**, **(3) LLM အဖြေ စာသားပြောင်းတိုင်း Test Fail ဖြစ်မည်**။
- **Advantage**: Mock လုပ်ထားသဖြင့် 0.1 စက္ကန့်အတွင်း API Cost `$0` ဖြင့် Validation, Timeout Handling (`504`) နှင့် Response Format မှန်/မမှန် အမြဲ စစ်နိုင်သည်။

```python
# tests/test_api.py
from fastapi.testclient import TestClient
from unittest.mock import patch
from src.main import app

client = TestClient(app)

def test_healthz():
    res = client.get("/healthz")
    assert res.status_code == 200

@patch("src.main.rag_service.answer")
def test_ask_success(mock_answer):
    # OpenAI ဆီ မသွားဘဲ Dummy အဖြေ ပြန်ပေးခိုင်းထားခြင်း
    mock_answer.return_value = ("Refund takes 5-7 business days.", ["policy.pdf#p2"])
    res = client.post("/ask", json={"question": "How long is a refund?"})
    assert res.status_code == 200
    assert res.json()["citations"] == ["policy.pdf#p2"]

@patch("src.main.rag_service.answer")
def test_ask_timeout_returns_504(mock_answer):
    # Timeout ဖြစ်လျှင် Server Crash မဖြစ်ဘဲ 504 ပြန်/မပြန် စစ်ဆေးခြင်း
    mock_answer.side_effect = TimeoutError("OpenAI timeout")
    res = client.post("/ask", json={"question": "How long is a refund?"})
    assert res.status_code == 504

def test_ask_validation_error():
    res = client.post("/ask", json={"question": "hi"}) # min_length=3 အောက်ဖြစ်၍ 422 ပြန်ရမည်
    assert res.status_code == 422
```

---

## ၅။ Docker (`Dockerfile` ဘာကြောင့် သုံးရသလဲ? ဘယ်လို ပြောင်းသုံးမလဲ?)

- **Why use**: *"ကျွန်တော့် MacBook မှာတော့ Run ရတယ်၊ Server ပေါ်ကျမှ Python Version မတူလို့ Error တက်တယ်"* ဆိုသည့် ပြဿနာ မဖြစ်စေရန် Python 3.11 + Libraries အားလုံးကို Container Image တစ်ခုတည်းထဲ ထည့်ပိတ်ထားခြင်း ဖြစ်သည်။
- **How to change**: Port ပြောင်းချင်လျှင် `--port 8080` နှင့် `docker run -p 8080:8080` ပြောင်းပါ; Production တွင် Traffic များလျှင် `--workers 2` ထည့်နိုင်သည်။

```dockerfile
FROM python:3.11-slim               # ပေါ့ပါးသော Python 3.11 Linux Image ကို အခြေခံယူသည်

WORKDIR /app                        # Container ထဲတွင် /app Folder ဖန်တီး၍ ဝင်သည်
COPY requirements.txt .             # Library စာရင်းကို အရင် Copy ကူးသည် (Docker Cache မြန်စေရန်)
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/                    # Code များကို Container ထဲ ထည့်သည်
EXPOSE 8000                         # Port 8000 ကို ဖွင့်ထားကြောင်း ကြေညာသည်

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
```bash
docker build -t junior-ai-api .
docker run -d --name ai-app --env-file .env -p 8000:8000 junior-ai-api
curl -i http://localhost:8000/healthz
```

👉 **နောက်တစ်ဆင့်**: [Chapter 04: Judgment, Trade-offs & Interview Red Flags](/junior-ai/04_engineering_judgment_and_red_flags/) သို့ ဆက်လက်လေ့လာပါ။
