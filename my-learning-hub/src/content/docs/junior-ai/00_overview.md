---
title: "🤖 Junior AI Developer Mastery: Roadmap & Hiring Bar (မြန်မာဘာသာ)"
description: "Junior AI Developer အလုပ်လျှောက်ရန် မဖြစ်မနေ သိရမည့် Data & ML, LLMs/RAG, Engineering, Judgment စံနှုန်းများ၊ Interview Red Flags များနှင့် Portfolio Projects (မြန်မာဘာသာ)"
---

> **Junior AI Developer ရာထူးတစ်ခု ရရှိရန် ChatGPT API ခေါ်တတ်ရုံ၊ Jupyter Notebook ထဲမှာ `model.fit()` Run တတ်ရုံဖြင့် မလုံလောက်တော့ပါ။ ကုမ္ပဏီများက Junior တစ်ယောက်ထံမှ အမှန်တကယ် မျှော်လင့်သော "Minimum Bar (အနိမ့်ဆုံး စံနှုန်း)" နှင့် Interview တွင် ကျရှုံးစေသော "Common Red Flags" များကို အခြေခံ (Basic Level) မှစ၍ Step-by-Step လေ့လာရမည့် သင်ရိုးဖြစ်ပါသည်။**

---

## 🧭 ၀။ မစတင်မီ သိထားသင့်သော အခြေခံများ (Prerequisites for Beginners)

ဤသင်ရိုးကို လေ့လာရန် AI/Math PhD မလိုအပ်ပါ။ အောက်ပါ အခြေခံ ၄ ခု ရှိရုံဖြင့် စတင်နိုင်ပါသည်:
1. **Python Basic**: Variables, Lists, Dictionaries, Functions (`def`), Loops (`for`), `if/else` ရေးတတ်ရန်။
2. **Terminal / Command Line**: Folder ရွှေ့ခြင်း (`cd`), Python Script Run ခြင်း (`python app.py`), Virtual Environment (`.venv`) ဆောက်တတ်ရန်။
3. **VS Code & Git**: Code Editor (VS Code) သုံးတတ်ပြီး GitHub ပေါ် Code တင်တတ်ရန်။
4. **သင်ခန်းစာတိုင်းတွင် ပါဝင်သော လေ့လာပုံ (6-Point Learning Framework)**:
   - **What for use (ဘာအတွက် သုံးတာလဲ?)**: ဒီနည်းပညာ/Code က ဘာပြဿနာကို ဖြေရှင်းပေးသလဲ?
   - **Why use (ဘာကြောင့် သုံးရသလဲ?)**: မသုံးရင် ဘာပြဿနာ တက်နိုင်သလဲ?
   - **When use (ဘယ်အချိန်မှာ သုံးသင့်သလဲ?)**: ဘယ်လို Project/အခြေအနေမှာ သုံးပြီး ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?
   - **How to use (ဘယ်လို သုံးရမလဲ?)**: Step-by-Step Code နှင့် နေ့စဉ်သုံး ဥပမာ။
   - **How to change (ဘယ်လို ပြောင်းလဲ ချိန်ညှိနိုင်သလဲ?)**: Parameters, Models, Settings များကို လိုအပ်သလို ပြောင်းသုံးနည်း။
   - **Advantages & Limits (အားသာချက် နှင့် ကန့်သတ်ချက်)**: ကောင်းကျိုး နှင့် Trade-off များ။

---

## 🎯 ၁။ Junior AI Developer Hiring Bar vs Interview Red Flags

အလုပ်အင်တာဗျူးများတွင် HR နှင့် Tech Lead များ စစ်ဆေးသော အဓိက နယ်ပယ် ၄ ခုမှာ အောက်ပါအတိုင်း ဖြစ်ပါသည်:

| Area (နယ်ပယ်) | ✅ Minimum Bar for Junior Roles (မဖြစ်မနေ လုပ်တတ်ရမည့် စံနှုန်း) | ❌ Common Red Flag in Interviews (အင်တာဗျူးတွင် ကျရှုံးစေသော အမှားများ) | အသေးစိတ် ဖတ်ရှုရန် |
| :--- | :--- | :--- | :--- |
| **1. Data & ML** | Data သန့်စင်ခြင်း (Clean data), Baseline Model အရင်ဆောက်ခြင်း, Metrics (Precision/Recall/F1) နှင့် Data Leakage ရှင်းပြနိုင်ခြင်း | Class မညီမျှသော Data (Imbalanced data) ပေါ်တွင် **Accuracy တစ်ခုတည်းကိုသာ** ကြည့်၍ ကောင်းသည်ဟု ပြောခြင်း | [📖 Ch 01 ဖတ်ရန်](/junior-ai/01_data_and_ml_foundations/) |
| **2. LLMs / GenAI** | LLM API များကို ချိတ်ဆက်ခြင်း, Basic RAG + Evaluation (Evals) တည်ဆောက်ခြင်း, Error/Timeout များကို ကိုင်တွယ်နိုင်ခြင်း | LangChain/LlamaIndex ကဲ့သို့ Wrapper Library များကိုသာ ခေါ်သုံးပြီး **Chunking နှင့် Eval Limits** ကို မသိခြင်း | [📖 Ch 02 ဖတ်ရန်](/junior-ai/02_llm_apis_rag_and_evals/) |
| **3. Engineering** | Git Workflow, Unit Tests (`pytest`), FastAPI Basics, Docker နှင့် Structured Logging ရေးတတ်ခြင်း | Jupyter Notebook (`.ipynb`) ထဲမှာပဲ Code ရှိပြီး **Server အဖြစ် Run မရခြင်း၊ ရှင်းမပြနိုင်ခြင်း** | [📖 Ch 03 ဖတ်ရန်](/junior-ai/03_ai_engineering_git_api_docker_testing/) |
| **4. Judgment** | မိမိစနစ်၏ Assumptions, Trade-offs (Cost vs Latency vs Accuracy) နှင့် ကန့်သတ်ချက်များကို ရှင်းလင်းစွာ ပြောနိုင်ခြင်း | AI (ChatGPT/Copilot) ထုတ်ပေးသော Code နှင့် Output များကို **မစစ်ဆေးဘဲ မျက်စိမှိတ် ယုံကြည်ခြင်း** | [📖 Ch 04 ဖတ်ရန်](/junior-ai/04_engineering_judgment_and_red_flags/) |

---

## 🗺️ ၂။ 8-Week Step-by-Step Learning Roadmap (အခြေခံမှ အလုပ်ရသည်အထိ)

| Week | Phase | ဘာတွေ လေ့လာရမလဲ? (What to Learn) | ဘာတွေ လက်တွေ့ လုပ်ရမလဲ? (Hands-on Output) |
| :---: | :--- | :--- | :--- |
| **Week 1–2** | **Python, Git & Data** | `pandas`, `numpy`, Missing values, Train/Val/Test split, Data Leakage, Git Branch/PR | CSV Dataset ၁ ခုကို Clean လုပ်ပြီး Leakage မပါသော Split Pipeline ရေးခြင်း |
| **Week 3–4** | **Classical ML & Metrics** | Baseline (`DummyClassifier`, `LogisticRegression`), Precision, Recall, F1, PR-AUC | Imbalanced Fraud/Churn Dataset တွင် Baseline vs RandomForest နှိုင်းယှဉ်ပြခြင်း |
| **Week 5–6** | **LLM APIs, RAG & Evals** | OpenAI/Gemini API, JSON Schema output, Chunking, Embeddings, Vector Search, Golden Dataset Evals | PDF/Docs များကို Chunking လုပ်ပြီး Citation + Eval Score ပါသော RAG တည်ဆောက်ခြင်း |
| **Week 7** | **Production Engineering** | FastAPI (`/predict`, `/ask`), Pydantic Validation, `pytest` (Mocking), Dockerfile, Logging | Notebook Code ကို `src/` Modules + FastAPI + Docker Container အဖြစ် ပြောင်းခြင်း |
| **Week 8** | **Portfolio & Interview Prep** | README Architecture Diagram, Assumptions & Trade-offs, Mock Q&A | GitHub တွင် Production-ready Projects ၃ ခု တင်၍ အလုပ်လျှောက်ခြင်း |

---

## 📚 ၃။ သင်ခန်းစာ မာတိကာ (11 Chapters — Zero Setup မှ Japan AI Job အထိ)

| Chapter | ခေါင်းစဉ် | အဓိက လေ့လာရမည့် အကြောင်းအရာများ | ဖတ်ရှုရန် |
| :---: | :--- | :--- | :--- |
| **Ch 00a** *(Start Here!)* | **Absolute Beginner Setup & Python Basics** | Terminal, `.venv`, `pip`, `.env`, List/Dict/Function နှင့် FastAPI Swagger UI (`/docs`) | [📖 Ch 00a ဖတ်ရန်](/junior-ai/00a_absolute_beginner_setup_and_python_basics/) |
| **Ch 00b** | **AI, ML, LLM & RAG အခြေခံသဘောတရားများ (No Code)** | AI vs ML vs LLM, Token, Context Window, Temperature, Embedding, Vector DB, RAG vs Fine-Tuning, Agents | [📖 Ch 00b ဖတ်ရန်](/junior-ai/00b_ai_ml_llm_rag_concepts_from_scratch/) |
| **Ch 01** | **Data & ML Foundations** | Data Cleaning, Baseline Models, Precision/Recall/F1 (Why Accuracy Lies), Data Leakage Prevention | [📖 Ch 01 ဖတ်ရန်](/junior-ai/01_data_and_ml_foundations/) |
| **Ch 02** | **LLMs, RAG & Evals** | API Wiring, Retries/Timeouts, Chunking & Overlap, Vector Search, Golden Dataset Evals | [📖 Ch 02 ဖတ်ရန်](/junior-ai/02_llm_apis_rag_and_evals/) |
| **Ch 03** | **AI Engineering (Git, API, Docker)** | Moving out of Notebooks, FastAPI + Pydantic, Pytest Mocking, Dockerfile & Logging | [📖 Ch 03 ဖတ်ရန်](/junior-ai/03_ai_engineering_git_api_docker_testing/) |
| **Ch 04** | **Judgment & Interview Red Flags** | Stating Assumptions & Trade-offs, Reviewing AI-Generated Code, Top 8 Interview Q&A | [📖 Ch 04 ဖတ်ရန်](/junior-ai/04_engineering_judgment_and_red_flags/) |
| **Ch 05** | **Required Portfolio Projects** | အလုပ်လျှောက်ရန် မဖြစ်မနေ ရှိရမည့် Project ၃ ခု၊ Architecture နှင့် GitHub README Template | [📖 Ch 05 ဖတ်ရန်](/junior-ai/05_required_portfolio_projects_and_step_by_step_guide/) |
| **Ch 06** | **Real-Work AI Lifecycle & MLOps** | 6-Step Company Process, Stratified K-Fold CV, Experiment Tracking & Data Drift Monitoring | [📖 Ch 06 ဖတ်ရန်](/junior-ai/06_real_work_ai_lifecycle_and_mlops_basics/) |
| **Ch 07** | **Async, Streaming, Cost & Debugging** | FastAPI `async` Trap, LLM SSE Streaming, Token Cost Math & 5 Real Debugging Labs | [📖 Ch 07 ဖတ်ရန်](/junior-ai/07_python_async_streaming_and_debugging_labs/) |
| **Ch 08** *(Japan Career)* | **Working as a Junior AI Dev in Japan** | 日本語 NFKC, Space မပါသော 日本語 Chunking, 個人情報 (APPI), 報連相 နှင့် JP Interview | [📖 Ch 08 ဖတ်ရန်](/junior-ai/08_working_as_junior_ai_dev_in_japan/) |

👉 **လုံးဝ အခြေခံမှ စတင်ရန်**: [Chapter 00a: Absolute Beginner Setup & Python Basics](/junior-ai/00a_absolute_beginner_setup_and_python_basics/) မှ အရင်ဆုံး စတင်ဖတ်ရှုပါ။
