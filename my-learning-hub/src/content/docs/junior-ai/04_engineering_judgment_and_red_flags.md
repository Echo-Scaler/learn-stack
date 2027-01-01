---
title: "04. Judgment: Assumptions, Trade-offs & Avoiding Red Flags"
description: "Junior AI Interview တွင် အဆုံးအဖြတ်ပေးသော Engineering Judgment, Bad AI-Generated Code ပြင်ဆင်ပုံ ဥပမာနှင့် Interview Q&A ၈ ခု (မြန်မာဘာသာ)"
---

> **Area 4 — Judgment**:
> - **Minimum Bar**: State assumptions, trade-offs, and limits clearly.
> - **Common Red Flag**: Blindly trusting AI-generated code or outputs.

---

## ၁။ Concrete Example: Catching Bugs in AI-Generated Code (Never Blindly Trust!)

ယနေ့ခေတ်တွင် ChatGPT / Copilot ကို Code ရေးခိုင်းခြင်းသည် အပြစ်မဟုတ်ပါ — သို့သော် **AI ထုတ်ပေးသော Code ကို မစစ်ဆေးဘဲ မျက်စိမှိတ် Commit တင်ခြင်း** သည် အကြီးမားဆုံး Red Flag ဖြစ်ပါသည်။

ဥပမာ — ChatGPT ကို *"Write a Python script to train a churn model and expose a FastAPI endpoint"* ဟု မေးလိုက်လျှင် အောက်ပါကဲ့သို့ **Bug ၄ ခုပါသော Code** မျိုး ထုတ်ပေးတတ်သည်:

```python
# ❌ AI-Generated Code (Contains 4 Serious Red Flags!)
df = pd.read_csv("churn.csv")
X = StandardScaler().fit_transform(df.drop("churn", axis=1)) # Bug 1: Data Leakage before split!
X_train, X_test, y_train, y_test = train_test_split(X, df["churn"]) # Bug 2: No stratify=y & no random_state!
model = LogisticRegression().fit(X_train, y_train)
print("Accuracy:", model.score(X_test, y_test)) # Bug 3: Accuracy on imbalanced data!

@app.post("/ask")
def ask(q: str):
    client = OpenAI(api_key="sk-proj-123456...") # Bug 4: Hardcoded Secret + No timeout/error handling!
    return client.chat.completions.create(model="gpt-4o", messages=[{"role":"user","content":q}])
```

### ဘာကြောင့် Bug ၄ ခုလုံး အန္တရာယ်ကြီးသလဲ? & ဘယ်လို ပြင်မလဲ?
1. **Bug 1 (Data Leakage)**: Split မလုပ်ခင် `StandardScaler` Run လိုက်၍ Test Set ထဲက Mean/Std များ Training ထဲ ခိုးဝင်သွားသည် → **Fix**: `train_test_split` အရင်လုပ်ပြီး `Pipeline` ထဲတွင် `StandardScaler` ထည့်ပါ။
2. **Bug 2 (No `stratify=y` & `random_state`)**: Imbalanced Data ဖြစ်လျှင် Test Set ထဲ Churn `0` ခု ဖြစ်သွားနိုင်ပြီး Run တိုင်း အဖြေပြောင်းနေမည် → **Fix**: `stratify=y, random_state=42` ထည့်ပါ။
3. **Bug 3 (Only Accuracy)**: 95% Accuracy ရသော်လည်း Churn 100% လုံး လွတ်နေနိုင်သည် → **Fix**: `classification_report` ဖြင့် Precision, Recall, F1, PR-AUC ကို စစ်ပါ။
4. **Bug 4 (Hardcoded API Key & No Timeout)**: GitHub ပေါ် Push လိုက်တာနဲ့ Hack ခံရပြီး ပိုက်ဆံအဖြတ်ခံရမည်; OpenAI နှေးလျှင် Server Hang ဖြစ်မည် → **Fix**: `os.environ` မှ ဖတ်ပြီး `timeout=15.0` + `try/except` ထည့်ပါ။

---

## ၂။ How to State Assumptions, Trade-offs & Limits Clearly (Formula ၃ ချက်)

Interview တွင် Senior Engineer က *"မင်းရဲ့ RAG App က ဘယ်လို အားနည်းချက်တွေ ရှိလဲ?"* ဟု မေးလျှင် *"အားနည်းချက် မရှိပါဘူး"* ဟု မဖြေပါနှင့်! အောက်ပါ ၃ ချက်ဖြင့် ရှင်းလင်းစွာ ပြောပြနိုင်မှ Senior များ လေးစားပါမည်:

1. **Assumptions (ကြိုတင်ယူဆချက်များ)**:
   - *"Document တွေက English text PDF 500 pages အောက်ဖြစ်ပြီး Scanned Image PDF မဟုတ်ဘူးလို့ ယူဆထားပါတယ်။"*
2. **Trade-offs (အပေးအယူ ရွေးချယ်မှု)**:
   - *"`gpt-4o-mini` + `chunk_size=400` ကို ရွေးသုံးထားလို့ Latency `1.2s` နဲ့ API Cost 70% သက်သာပေမယ့် Multi-page Table ရှုပ်ထွေးတာတွေမှာ Accuracy နည်းနည်း လျော့နိုင်ပါတယ်။"*
3. **Limits & Next Step (ကန့်သတ်ချက် နှင့် ဆက်လုပ်မည့်အဆင့်)**:
   - *"လက်ရှိမှာ PDF အသစ်တင်တိုင်း Re-index script ကို Manual run ရသေးလို့ Real-time Sync မဖြစ်သေးပါဘူး — Production ဆိုရင် S3 Event + Queue နဲ့ Auto-index လုပ်ပါမယ်။"*

---

## ３။ Top 8 Junior AI Interview Questions (Red Flag vs Strong Answer)

| Question | ❌ Red Flag Answer | ✅ Strong Junior Answer |
| :--- | :--- | :--- |
| **1. Model Accuracy 99% ရတယ်ဆို ကောင်းပြီလား?** | "ဟုတ်ကဲ့၊ 99% ဆိုတော့ Production တင်လို့ရပါပြီ" | "Data က Imbalanced (99:1) ဖြစ်နေရင် Accuracy 99% က ဘာမှ မသိဘဲ 0 ချည်း ဖြေလည်း ရပါတယ်။ Precision, Recall, F1 နဲ့ PR-AUC ကို ကြည့်ရပါမယ်" |
| **2. LangChain ဘယ်လို အလုပ်လုပ်လဲ?** | "Library ခေါ်သုံးလိုက်တာပဲ၊ အထဲကတော့ မသိဘူး" | "Document ကို 400-token chunks (60 overlap) ခွဲပြီး Embed လုပ်တယ်၊ Cosine similarity နဲ့ Top-3 ရှာပြီး Prompt ထဲ ထည့်မေးပါတယ်" |
| **3. LLM Hallucination ကို ဘယ်လို လျှော့မလဲ?** | "Prompt မှာ 'မလိမ်နဲ့' လို့ ရေးထားတယ်" | "Temperature 0.0 ထားမယ်၊ `<context>` ထဲကပဲ ဖြေခိုင်းပြီး မပါရင် 'မသိပါ' (Abstention) ပြန်ဖြေခိုင်းမယ်၊ Golden Dataset Evals နဲ့ Faithfulness စစ်ပါမယ်" |
| **4. Production မှာ Notebook သုံးလို့ရလား?** | "Colab Link ပေးလိုက်ရင် ရတယ်ထင်တယ်" | "မရပါဘူး။ Modular `src/` code, FastAPI endpoint, Pydantic validation, `pytest` နဲ့ Dockerfile အဖြစ် Package လုပ်ရပါမယ်" |
| **5. Data Leakage ကို ဘယ်လို ကာကွယ်မလဲ?** | "Data clean ပြီးရင် Model fit လုပ်တာပဲ" | "`train_test_split` ကို အရင်လုပ်ပြီးမှ Scaler/Imputer ကို `X_train` ပေါ်မှာပဲ `Pipeline` နဲ့ Fit လုပ်ပါမယ်" |
| **6. ChatGPT API Down သွားရင် ဘယ်လိုလုပ်မလဲ?** | "User ကို 500 Error ပြမယ်" | "Timeout 15s + Exponential Backoff Retry (3x) ထားမယ်၊ မရရင် Fallback model သို့ Friendly 504 message ပြန်ပေးပါမယ်" |
| **7. Chunk Size ဘာလို့ 400 tokens ရွေးတာလဲ?** | "Tutorial ထဲကအတိုင်း ထည့်လိုက်တာ" | "သေးလွန်းရင် Context ပြတ်တယ်၊ ကြီးလွန်းရင် မဆိုင်တဲ့ စာတွေ ပါလာလို့ Eval Dataset ပေါ်မှာ `200`, `400`, `800` စမ်းပြီး Recall@3 အမြင့်ဆုံးကို ရွေးတာပါ" |
| **8. `pytest` မှာ OpenAI API ကို တကယ် ခေါ်စစ်သလား?** | "ဟုတ်ကဲ့၊ Test run တိုင်း API key ထည့် run ပါတယ်" | "မခေါ်ပါဘူး။ CI မှာ Cost မကုန်အောင် `unittest.mock.patch` နဲ့ Mock လုပ်ပြီး API validation, error handling နဲ့ business logic ကို စစ်ပါတယ်" |

👉 **နောက်တစ်ဆင့်**: [Chapter 05: Required Portfolio Projects for Junior AI Job Applications](/junior-ai/05_required_portfolio_projects_and_step_by_step_guide/) သို့ ဆက်လက်လေ့လာပါ။
