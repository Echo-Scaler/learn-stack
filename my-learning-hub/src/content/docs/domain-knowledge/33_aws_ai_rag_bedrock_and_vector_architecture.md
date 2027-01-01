---
title: "33. AWS AI, Bedrock, RAG & Vector Search Architecture"
description: "AWS ပေါ်တွင် E-Commerce & CMS AI Search/Chatbot တည်ဆောက်ပုံ (pgvector vs OpenSearch, Hybrid Search + RRF, Bedrock SSE Streaming, Semantic Cache & ACL Pre-filtering)"
---

> **`/ai-master` + `/system-architect` Blueprint**: E-Commerce Product Discovery နှင့် CMS Knowledge Base များတွင် AI/RAG (**Retrieval-Augmented Generation** — AI ကို ကိုယ်တိုင် မှန်းဖြေခိုင်းမည့်အစား သင့် Database/Docs ထဲက အချက်အလက်အမှန်ကို အရင်ရှာပေးပြီးမှ ဖြေခိုင်းခြင်း) ထည့်သွင်းသည့်အခါ Vector DB ရွေးချယ်မှု၊ Token Cost 60–80% လျှော့ချနည်းနှင့် Security ACL Enforcement တို့ကို လေ့လာပါမည်။

---

## ၁။ Vector Database ရွေးချယ်မှု (Sizing-Driven Choice)

*(Vector/Embedding ဆိုသည်မှာ "အနက်ရောင် ပြေးဖိနပ်" ကဲ့သို့ စာသားများကို အဓိပ္ပာယ်တူတာချင်း ရှာနိုင်ရန် ဂဏန်းတန်း Numbers array အဖြစ် ပြောင်းထားခြင်း ဖြစ်သည်)*:

| Scale (Vectors Count) | Recommended AWS Vector Store | RAM / Monthly Cost | ဘာကြောင့် ဤ Storage ကို ရွေးသနည်း? |
| :--- | :--- | :--- | :--- |
| **`< 2 Million` Vectors** *(CMS/E-Com အများစု)* | **`pgvector` (HNSW) inside RDS PostgreSQL** | `~0.6–4 GB` RAM (`$0` extra infra!) | DB အသစ် ဝယ်စရာမလိုဘဲ SQL `WHERE price < 50000 AND stock > 0` နှင့် တစ်ခါတည်း တွဲစစ်နိုင်သည် |
| **`2M – 50M` Vectors** | **Amazon OpenSearch Service** (Managed) | Dedicated `r6g` nodes (`$250–$800/mo`) | Native Hybrid Search (BM25 + k-NN) နှင့် High QPS scaling |
| **`50M+` Vectors / Multi-Team** | **OpenSearch Serverless** or **Qdrant/Pinecone** | `$700+/mo` | Managed auto-scaling vector clusters |

---

## ၂။ Production Hybrid RAG Pipeline on AWS

```mermaid
flowchart LR
    User["User Query"] -->|"HTTPS"| API["ECS / Lambda (Response Streaming)"]
    API -->|"1. Check Exact/Semantic Cache"| Redis["ElastiCache Redis"]
    Redis -->|"Cache Hit (0 LLM Cost!)"| User
    Redis -->|"Cache Miss"| Embed["Bedrock Titan Embeddings"]
    Embed -->|"2. Hybrid Search (HNSW + BM25 + ACL Filter)"| DB["RDS pgvector / OpenSearch"]
    DB -->|"Top-K Chunks + Citations"| API
    API -->|"3. Grounded Prompt (SSE Stream)"| LLM["Amazon Bedrock (Claude / Nova)"]
    LLM -->|"Token Stream"| User
```

### မဖြစ်မနေ ပါဝင်ရမည့် Production Rules (၄) ချက်
1. **Security & ACLs at Retrieval Time**: Customer Order Assistant သို့မဟုတ် Staff CMS KB တွင် `WHERE tenant_id = $1 AND acl_groups && $2` ကို **Vector Query ထဲမှာပဲ Pre-filter** လုပ်ပါ *(Prompt ထဲမှာ တားရုံဖြင့် Prompt Injection Attack ဖြင့် ကျော်ဖြတ်ခံရနိုင်သောကြောင့် ဖြစ်သည်)*။
2. **Hybrid Search + RRF**: Product SKU (`"IPHONE-16-PRO"`) ကဲ့သို့ Exact Keyword များကို Dense Vector တစ်ခုတည်းက လွဲတတ်သဖြင့် **BM25 (စာလုံးအတိအကျ ရှာခြင်း) + Vector Search (အဓိပ္ပာယ်တူ ရှာခြင်း)** ၂ ခုလုံးကို **Reciprocal Rank Fusion (RRF)** ဖြင့် ပေါင်းစပ်ပါ။
3. **Token Cost Optimization (60–80% Save)**:
   - **Redis Semantic/Exact Cache**: မကြာခဏ မေးသော FAQ/Product Questions များကို Redis တွင် Cache ထားပါ *(အဓိပ္ပာယ်တူ မေးခွန်းဟောင်းဖြစ်လျှင် Bedrock AI ဆီ ထပ်မပို့ဘဲ Redis မှ ချက်ချင်းပြန်ဖြေသဖြင့် `15,000 queries/day` တွင် LLM cost `$621/mo` မှ `~$180/mo` သို့ ကျဆင်းနိုင်သည်)*။
   - **Model Routing**: Query classification/routing ကို Lightweight Model (Claude Haiku / Nova Lite) ဖြင့် လုပ်ပြီး Complex Synthesis မှသာ Larger Model သုံးပါ။
4. **Explicit Abstention**: Retrieval Score နိမ့်ပါက Hallucination (AI က မဟုတ်တာ လျှောက်ဖြေခြင်း) မလုပ်ဘဲ *"Verified information not found"* ဟု တိကျစွာ ပြန်ဖြေပါ။

👉 **နောက်တစ်ဆင့်**: [Sector 34: Observability, Disaster Recovery & Incident Runbooks](/domain-knowledge/34_aws_observability_dr_and_production_incidents/) သို့ ဆက်လက်လေ့လာပါ။
