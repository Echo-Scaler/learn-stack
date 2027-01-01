---
title: "06. Real-Work AI Lifecycle, Cross-Validation & MLOps Basics"
description: "ကုမ္ပဏီတွင် AI Project တစ်ခုကို Ticket မှ Production Monitoring အထိ လုပ်ဆောင်ရသည့် Process ၆ ဆင့်၊ Stratified K-Fold Cross-Validation, Experiment Tracking နှင့် Data Drift (မြန်မာဘာသာ)"
---

> **Junior AI Developer တစ်ယောက် လုပ်ငန်းခွင်ထဲ ဝင်သည့်အခါ နေ့စဉ် ဘယ်လို Process အတိုင်း အလုပ်လုပ်ရသလဲ? Idea မှ Production Monitoring အထိ 6-Step Real-Work Lifecycle ကို အခြေခံမှစ၍ လေ့လာပါမည်။**

---

## ၁။ 6-Step Real-Work AI Project Lifecycle (လုပ်ငန်းခွင် လုပ်ငန်းစဉ် ၆ ဆင့်)

```mermaid
flowchart TD
    S1["1. Problem & Metric<br/>(Business Goal + Eval Bar)"] --> S2["2. Data Audit & Baseline<br/>(Clean + Dummy/LogReg)"]
    S2 --> S3["3. Iterate & Track<br/>(K-Fold CV / Evals)"]
    S3 --> S4["4. Wrap in API + Guardrails<br/>(FastAPI + Tests + Docker)"]
    S4 --> S5["5. CI/CD & Staging<br/>(GitHub Actions + Smoke Test)"]
    S5 --> S6["6. Monitor & Drift<br/>(Latency, Cost, Accuracy)"]
```

### Step 1 — Problem Framing & Success Metric
- **Why use**: *"AI ထည့်ချင်တယ်"* ဟု မစဘဲ Business ပြဿနာ နှင့် တိုင်းတာမည့် Metric ကို အရင်သတ်မှတ်ရသည်။
- **Example**: *"Support Ticket Triage အချိန်ကို 5 min မှ 30s လျှော့ချမယ်၊ Precision >= 85% ဖြစ်ရမယ်"*။

### Step 2 — Data Audit & Baseline
- **What & Why**: Data အရေအတွက်၊ Missing %, Class imbalance ကို စစ်ပြီး `DummyClassifier` / `LogisticRegression` Baseline အရင် Run သည်။

### Step 3 — Stratified K-Fold Cross-Validation & Experiment Tracking
- **What for use**: 80/20 Split ၁ ကြိမ်တည်းက ကံကောင်း/ကံဆိုး ဖြစ်နိုင်သဖြင့် Data ကို ၅ ပိုင်းခွဲ၍ ၅ ကြိမ် စာမေးပွဲစစ်ခြင်း။
- **Why use & Advantage**: Data နည်းသောအခါ (ဥပမာ Rows 1,000 ခန့်) Model အမှန်တကယ် တည်ငြိမ်/မတည်ငြိမ် Mean ± Std Score ဖြင့် သိနိုင်သည်။
- **How to change**: `n_splits=5` သည် စံနှုန်း ဖြစ်သည်။ Data အလွန်နည်းလျှင် (`<300 rows`) `n_splits=10` ပြောင်းနိုင်ပြီး Data များလွန်းလျှင် (`>100k rows`) မြန်စေရန် `n_splits=3` ပြောင်းနိုင်သည်။

```python
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(clf, X, y, cv=cv, scoring="f1")
print(f"5-Fold F1: {scores.mean():.3f} ± {scores.std():.3f}")
```
- **Experiment Tracking**: စမ်းသပ်မှုတိုင်း (`chunk_size`, `model`, `F1`, `Recall@3`, `latency_ms`) ကို `experiments.json` (သို့ MLflow) တွင် မှတ်တမ်းတင်ထားပါ။

### Step 4 — Production Packaging & Guardrails
- Model နှင့် Preprocessing ကို `Pipeline` တစ်ခုတည်းအဖြစ် `.joblib` သိမ်းပြီး FastAPI + Pytest + Docker ဖြင့် Wrap လုပ်သည်။

### Step 5 — CI/CD & Staging Smoke Test
- **Why use**: Code Push တိုင်း လူက Manual Test မလုပ်ဘဲ GitHub Actions က `pytest` + `docker build` အလိုအလျောက် စစ်ပေးသဖြင့် Bug များ Production ထဲ မရောက်အောင် တားဆီးနိုင်သည်။

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - run: pytest -v
```

### Step 6 — Production Monitoring & Data Drift
- **What is Data Drift?**: ဇန်နဝါရီလက Train ထားသော Model ကို ဇူလိုင်လတွင် သုံးသည့်အခါ Customer အသုံးအနှုန်း၊ ရာသီဥတု သို့မဟုတ် ဈေးနှုန်းများ ပြောင်းလဲသွား၍ Model Accuracy ကျဆင်းသွားခြင်း။
- **Example**: ဇန်နဝါရီတွင် ပျမ်းမျှ `monthly_spend = 10,000 MMK` ဖြင့် Train ထားသော်လည်း ငွေကြေးဖောင်းပွမှုကြောင့် ဇူလိုင်တွင် `30,000 MMK` ဖြစ်လာလျှင် Model ခန့်မှန်းချက် မှားယွင်းလာမည်။
- **How to Monitor & Fix**: Input Feature Distribution, Prediction Ratio (ဥပမာ - Churn Rate ရုတ်တရက် 10% မှ 60% ခုန်တက်သွားခြင်း), `p95` Latency, Token Cost, နှင့် User Feedback (👍/👎) တို့ကို Dashboard တွင် စောင့်ကြည့်ပြီး Drift တွေ့လျှင် Data အသစ်ဖြင့် Retrain လုပ်ရမည်။

---

## ၂။ Reproducibility Checklist (မနေ့က Run တာနဲ့ ဒီနေ့ Run တာ အဖြေတူစေရန်)

- [ ] `random_state=42` ကို Split နှင့် Model နှစ်ခုလုံးတွင် ထည့်ထားသလား?
- [ ] `requirements.txt` တွင် Version များကို Pin (`scikit-learn==1.5.2`) လုပ်ထားသလား?
- [ ] Preprocessing (`StandardScaler`, `OneHotEncoder`) ကို Model နှင့်အတူ `Pipeline` ထဲမှာပဲ `.joblib` သိမ်းထားသလား?

👉 **နောက်ဆုံးအခန်း**: [Chapter 07: Async Python, LLM Streaming, Cost Math & Debugging Labs](/junior-ai/07_python_async_streaming_and_debugging_labs/) သို့ ဆက်လက်လေ့လာပါ။
