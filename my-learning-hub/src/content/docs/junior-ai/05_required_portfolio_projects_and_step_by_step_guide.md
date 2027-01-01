---
title: "05. Required Portfolio Projects for Junior AI Jobs (Step-by-Step)"
description: "Junior AI Developer အလုပ်လျှောက်သည့်အခါ GitHub တွင် မဖြစ်မနေ ရှိရမည့် Project ၃ ခု၊ Build Checklist၊ Customize လုပ်နည်းနှင့် GitHub README Template (မြန်မာဘာသာ)"
---

> **Junior AI Developer အလုပ်လျှောက်သည့်အခါ "Titanic Survival Prediction" သို့မဟုတ် "Simple ChatGPT Clone" များသည် Interviewer များ ရိုးအီနေပြီ ဖြစ်ပါသည်။ အောက်ပါ Project ၃ ခုကို Production Engineering စံနှုန်းအတိုင်း တည်ဆောက်ထားပါက Resume Screening တွင် ချက်ချင်း ထင်ပေါ်စေပါမည်။**

---

## 🏆 Project 1 (Tabular ML): Customer Churn / Fraud Prediction API
*(Area 1: Data & ML + Area 3: Engineering ကို သက်သေပြရန်)*

- **What for & Why it impresses recruiters**: Data Cleaning မှစ၍ Leakage-free Pipeline, Baseline Comparison နှင့် FastAPI + Docker Production Deployment အထိ တတ်ကြောင်း သက်သေပြနိုင်သည်။
- **Step-by-Step Build Checklist**:
  1. `src/clean.py`: Duplicate rows, currency string cleaning, impossible outliers ဖယ်ရှားခြင်း။
  2. `src/train.py`: `train_test_split(..., stratify=y)` ပြီးမှ `ColumnTransformer` + `Pipeline` ဖြင့် `DummyClassifier`, `LogisticRegression`, `RandomForest` ၃ မျိုး Train ပြီး **Precision, Recall, F1, PR-AUC** နှိုင်းယှဉ်ပြခြင်း။
  3. `models/churn_pipeline.joblib`: အကောင်းဆုံး Pipeline ကို Export ထုတ်ခြင်း။
  4. `src/main.py`: FastAPI `POST /predict` endpoint (Pydantic input schema + probability + risk label return)။
  5. `tests/test_predict.py` + `Dockerfile`: `pytest` နှင့် Docker container ဖြင့် Run နိုင်ခြင်း။
- **How to customize for your portfolio**: Telco Churn Dataset အစား **Credit Card Fraud** သို့မဟုတ် **Loan Default Prediction** Dataset ဖြင့် ပြောင်းလဲ တည်ဆောက်နိုင်သည်။

---

## 🏆 Project 2 (LLMs / RAG + Evals): Company Docs / PDF Q&A Assistant
*(Area 2: LLMs/GenAI + Area 4: Judgment ကို သက်သေပြရန်)*

- **What for & Why it impresses recruiters**: LangChain ကို မျက်စိမှိတ် မသုံးဘဲ Chunking, Cosine Similarity Threshold, Prompt Injection Defense နှင့် Golden Dataset Evals (`Recall@3`) ကို ကိုယ်တိုင် တိုင်းတာပြနိုင်သည်။
- **Step-by-Step Build Checklist**:
  1. `src/chunker.py`: Custom Chunking (`chunk_size=400`, `overlap=60`) + Metadata (`source`, `page`)။
  2. `src/retriever.py`: Embeddings + Cosine Similarity / `pgvector` + Minimum Score Threshold (`0.35`)။
  3. `src/rag.py`: `<context>` Prompt Injection Defense + Citations (`[policy.pdf#p4]`) + Explicit Abstention (*"Not found in documents"*) + Timeout/Retry။
  4. `eval/eval_dataset.json` + `eval/run_eval.py`: မေးခွန်း 30 ခုဖြင့် **Retrieval `Recall@3`** (e.g. `90%`) နှင့် **Abstention Accuracy** ကို Measure လုပ်ပြခြင်း။
  5. `src/main.py` + `tests/test_rag.py` + `Dockerfile`။
- **How to customize for your portfolio**: မြန်မာနိုင်ငံ HR/Labour Law PDF, University Student Handbook, သို့မဟုတ် AWS/Docker Technical Docs များ ထည့်၍ စမ်းသပ်နိုင်သည်။

---

## 🏆 Project 3 (Structured GenAI Workflow): Support Ticket Triage & JSON Extractor
*(Area 2: Structured Output + Area 3: Production Engineering ကို သက်သေပြရန်)*

- **What for & Why it impresses recruiters**: ကုမ္ပဏီတိုင်းတွင် အသုံးအများဆုံး Workflow Automation (စာသားမှ Strict JSON ပြောင်းခြင်း + Cost/Latency Logging) ကို လက်တွေ့ တည်ဆောက်တတ်ကြောင်း ပြသနိုင်သည်။
- **Step-by-Step Build Checklist**:
  1. Pydantic `TicketClassification` schema (`Literal["billing", "bug", "refund"]`, `priority`, `order_id`, `reply_draft`)။
  2. Invalid JSON ဖြစ်ပါက Auto-retry (1x) လုပ်ခြင်း။
  3. XML Tags (`<ticket>...</ticket>`) ဖြင့် Prompt Injection ကာကွယ်ခြင်း။
  4. Request တိုင်း၏ Token usage (`$`) နှင့် Latency (`ms`) ကို JSON Log မှတ်ထားခြင်း။
- **How to customize for your portfolio**: Support Ticket အစား **Resume/CV Parser (PDF မှ Skills/Experience JSON ထုတ်ခြင်း)** သို့မဟုတ် **Invoice Receipt Extractor** အဖြစ် ပြောင်းလဲနိုင်သည်။

---

## 📄 Copy-Pasteable GitHub `README.md` Template (Project တိုင်းတွင် ထည့်ပါ)

```markdown
# 🤖 [Project Name] — Production-Ready AI Service

## 1. Problem Statement
Built an end-to-end [Churn Prediction / RAG Q&A / Ticket Triage] API with reproducible data pipelines, automated evaluations, and Dockerized deployment.

## 2. Architecture
Client -> FastAPI (/ask or /predict) -> Pydantic Validation -> [Pipeline / Retriever + LLM] -> Structured JSON + Logs

## 3. Evaluation Results
| Model / Config | Precision / Recall@3 | F1 / Faithfulness | Latency (p95) |
| :--- | :---: | :---: | :---: |
| Baseline (Dummy / No-overlap) | 0.00 / 72% | 0.00 / 68% | 15ms |
| Final (LogReg Pipeline / 400+60) | 0.76 / 90% | 0.79 / 92% | 45ms / 1.1s |

## 4. How to Run Locally
cp .env.example .env
docker build -t my-ai-app .
docker run --env-file .env -p 8000:8000 my-ai-app
pytest -v

## 5. Assumptions, Trade-offs & Limits
- Assumes English text PDFs (<500 pages); scanned OCR is out of scope.
- Chose `gpt-4o-mini` + 400-token chunks to keep latency <1.5s and reduce token cost by ~70%.
```

👉 **နောက်တစ်ဆင့်**: [Chapter 06: Real-Work AI Lifecycle & MLOps Basics](/junior-ai/06_real_work_ai_lifecycle_and_mlops_basics/) သို့ ဆက်လက်လေ့လာပါ။
