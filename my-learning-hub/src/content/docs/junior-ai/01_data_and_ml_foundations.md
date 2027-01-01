---
title: "01. Data & ML Foundations: Cleaning, Baselines, Metrics & Leakage"
description: "Data သန့်စင်ပုံ၊ Baseline Model တည်ဆောက်ပုံ၊ Confusion Matrix / Precision / Recall / F1 တွက်နည်း အပြည့်အစုံနှင့် Data Leakage ကာကွယ်နည်း (မြန်မာဘာသာ)"
---

> **Area 1 — Data & ML**:
> - **Minimum Bar**: Clean data, train a baseline, explain metrics & leakage.
> - **Common Red Flag**: Only quoting accuracy on imbalanced data.

---

## ၁။ Data Cleaning (ဘာကြောင့် Clean လုပ်ရသလဲ? ဘယ်လို ပြောင်းသုံးမလဲ?)

- **What for use (ဘာအတွက် သုံးတာလဲ?)**: CSV / Excel / Database ထဲမှ ညစ်ပတ်နေသော Raw Data များကို ML Model ဖတ်နိုင်သော သန့်ရှင်းသည့် ဂဏန်း/Category ပုံစံသို့ ပြောင်းလဲခြင်း။
- **Why use (ဘာကြောင့် မဖြစ်မနေ လုပ်ရသလဲ?)**: **"Garbage In, Garbage Out"** — Data ညစ်ပတ်နေလျှင် မည်မျှကောင်းသော AI Model သုံးသုံး အဖြေမှားထွက်မည်။
- **When use (ဘယ်အချိန်မှာ သုံးသင့်သလဲ?)**: ML Project တိုင်း၏ ပထမဆုံးအဆင့် (EDA ပြီးတာနဲ့ Model မTrain မီ) တွင် သုံးရမည်။

### လက်တွေ့ ညစ်ပတ်နေသော CSV Data ဥပမာ
```csv
user_id,age,monthly_spend,plan,churn
101,25,"12,500 MMK",pro,0
101,25,"12,500 MMK",pro,0
102,-5,,basic,1
103,34,"8,000 MMK",,0
```
**ဒီ CSV ကို Model ထဲ တန်းထည့်လျှင် ဘာ Error တွေ တက်မလဲ?**
1. `"12,500 MMK"` သည် စာသား (String) ဖြစ်နေ၍ `ValueError: could not convert string to float` တက်မည်။
2. `user_id = 101` ၂ ခါ ပါနေလျှင် Model က ထို User ကို ၂ ဆ အလေးပေးပြီး မှားယွင်းစွာ သင်ယူမည် (**Duplicate Bias**) — ထို့အပြင် Train/Test Split လုပ်လျှင် 101 က Train ထဲရော Test ထဲပါ ရောက်သွားနိုင်သည်!
3. `age = -5` ကို မဖယ်ဘဲ ထည့်လျှင် ပျမ်းမျှအသက် တွက်ချက်မှု ပျက်စီးမည် (**Outlier Distortion**)။

### Step-by-Step Python Code (`clean_customer_data`)
```python
import pandas as pd
import numpy as np

def clean_customer_data(df: pd.DataFrame) -> pd.DataFrame:
    df = df.copy() # မူရင်း DataFrame မပျက်စီးစေရန် Copy အရင်ပွားသည်

    # 1. Duplicate ဖယ်ခြင်း: user_id တူနေလျှင် ပထမ ၁ ခုကိုသာ ချန်ထားသည်
    df = df.drop_duplicates(subset=["user_id"], keep="first")

    # 2. String ကို ဂဏန်းပြောင်းခြင်း: "12,500 MMK" -> "12500" -> 12500.0
    df["monthly_spend"] = (
        df["monthly_spend"]
        .astype(str)
        .str.replace(r"[^0-9.]", "", regex=True) # 0-9 နှင့် dot မှလွဲ၍ အကုန်ဖယ်
        .replace("", np.nan)                      # ဗလာဖြစ်သွားလျှင် NaN (Missing) ပြောင်း
        .astype(float)
    )

    # 3. မဖြစ်နိုင်သော Outlier ဖယ်ခြင်း: အသက် 13 အောက် / 100 ကျော်နေလျှင် NaN ပြောင်းထားသည်
    df.loc[(df["age"] < 13) | (df["age"] > 100), "age"] = np.nan

    # 4. Missing Category ဖြည့်ခြင်း: plan မပါလျှင် "unknown" ဟု သီးသန့် Group ခွဲထားသည်
    df["plan"] = df["plan"].fillna("unknown")

    return df
```
- **How to change (ဘယ်လို ပြောင်းလဲနိုင်သလဲ?)**:
  - အကယ်၍ `keep="last"` ပြောင်းလျှင် နောက်ဆုံး Update ဖြစ်သော Row ကို ယူမည် (Time-series log များတွင် `keep="last"` သုံးသင့်သည်)။
  - အကယ်၍ Row တစ်ခုလုံး Missing 90% ကျော်နေလျှင် `df.dropna(subset=["churn"])` ဖြင့် Target (Label) မပါသော Row များကို ဖယ်နိုင်သည်။

---

## ၂။ Data Leakage & `sklearn.pipeline.Pipeline` (ဘာကြောင့် ဖြစ်သလဲ? ဘယ်လို ကာကွယ်မလဲ?)

- **What is Data Leakage?**: စာမေးပွဲ မဖြေခင် **အဖြေစာရွက် (Test Set) ကို ကြိုခိုးကြည့်ပြီး ကျက်သလို** Model ကို Train နေစဉ် Test Set ထဲက အချက်အလက်များ ခိုးဝင်သွားခြင်း ဖြစ်သည်။
- **Why it is dangerous**: Test Score 98% ရနေသော်လည်း Production တကယ်တင်သည့်အခါ 60% ထိ ထိုးကျသွားတတ်သည်။

### ❌ ဘာကြောင့် ဒီ Code က မှားနေသလဲ?
```python
# ❌ BAD: Split မလုပ်ခင် StandardScaler ကို တစ်ခုလုံးပေါ် Run မိခြင်း!
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X) # <-- Test Set ထဲက Mean နဲ့ Std ပါ Training ထဲ ရောပါသွားပြီ!
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2)
```

### ✅ မှန်ကန်သော နည်းလမ်း (`train_test_split` အရင်လုပ် → `Pipeline` သုံး)
- **What for use (`Pipeline`)**: Data ဖြည့်ခြင်း (`Imputer`), Scale ညှိခြင်း (`StandardScaler`), Category ပြောင်းခြင်း (`OneHotEncoder`) နှင့် Model ကို **တစ်တွဲတည်း** ချိတ်ဆက်ပေးသော Tool ဖြစ်သည်။
- **Advantage**: `Pipeline.fit(X_train)` ခေါ်လိုက်တာနဲ့ `X_train` တစ်ခုတည်းပေါ်မှာပဲ Mean/Median တွက်ပေးပြီး `X_test` ကို စစ်သည့်အခါ `X_train` က တွက်ထားသည့် တန်ဖိုးဖြင့်သာ ပြောင်းပေးသဖြင့် **Data Leakage 0%** ဖြစ်စေသည်။

```python
from sklearn.model_selection import train_test_split
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.linear_model import LogisticRegression

num_cols = ["age", "monthly_spend"]
cat_cols = ["plan"]

# 1. Split အရင်လုပ်ပါ:
# - test_size=0.2: 80% ဖြင့် Train ပြီး 20% ဖြင့် စစ်မည်
# - random_state=42: နောက်တစ်ခါ Run လည်း ဒီ Split အတိုင်းပဲ ထွက်စေရန် (Reproducibility)
# - stratify=y: Train နဲ့ Test ၂ ခုလုံးမှာ Churn/Fraud ရာခိုင်နှုန်း တူညီနေစေရန်
X_train, X_test, y_train, y_test = train_test_split(
    X[num_cols + cat_cols], y, test_size=0.2, random_state=42, stratify=y
)

# 2. Pipeline တည်ဆောက်ခြင်း
preprocessor = ColumnTransformer([
    ("num", Pipeline([
        ("imputer", SimpleImputer(strategy="median")), # Outliers ရှိရင် Mean ထက် Median က ပိုမှန်လို့ Median သုံးသည်
        ("scaler", StandardScaler()),                # ဂဏန်း Scale မတူတာ (age 30 vs spend 50000) ညှိပေးသည်
    ]), num_cols),
    ("cat", OneHotEncoder(handle_unknown="ignore"), cat_cols), # "pro"/"basic" ကို 0/1 Column ပြောင်းသည်
])

clf = Pipeline([
    ("prep", preprocessor),
    ("model", LogisticRegression(class_weight="balanced", max_iter=1000)),
])
clf.fit(X_train, y_train)
```

- **How to change (ဘယ်လို ပြောင်းလဲ ချိန်ညှိနိုင်သလဲ?)**:
  - `strategy="median"` → Outlier မရှိသော ပုံမှန် Data ဆိုလျှင် `"mean"` သုံးနိုင်သည်။
  - `StandardScaler()` → RandomForest / XGBoost ကဲ့သို့ Tree-based Model များသုံးလျှင် Scaler မလိုအပ်သော်လည်း LogisticRegression / Neural Net တွင် မဖြစ်မနေ လိုအပ်သည်။
  - `class_weight="balanced"` → Class မညီမျှသော (ဥပမာ Fraud 1%, Normal 99%) Data တွင် ထည့်သုံးပါ; Class 50/50 ညီနေလျှင် ဖြုတ်ထားနိုင်သည်။

---

## ၃။ Baseline Model ဘာကြောင့် အရင်ဆောက်ရသလဲ?

- **What for use**: ရှုပ်ထွေးသော Model (XGBoost, Deep Learning) များ မသုံးမီ ရိုးရှင်းမြန်ဆန်သော Model (`DummyClassifier`, `LogisticRegression`) ဖြင့် အနိမ့်ဆုံး စံချိန် (Benchmark) တစ်ခု သတ်မှတ်ခြင်း။
- **Why use & Advantage**:
  1. Pipeline တစ်ခုလုံး Bug မရှိဘဲ End-to-End Run နိုင်ကြောင်း မိနစ်ပိုင်းအတွင်း စစ်ဆေးနိုင်သည်။
  2. ဥပမာ — `LogisticRegression` (1ms latency) က `F1 = 0.78` ရနေပြီး သင် ၃ ရက်ကြာ Train ထားသော XGBoost က `0.79` ပဲ ရတယ်ဆိုလျှင် Production တွင် ရိုးရှင်းမြန်ဆန်သော `LogisticRegression` ကိုသာ သုံးသင့်ကြောင်း **Data ဖြင့် သက်သေပြနိုင်** သည်။

```python
from sklearn.dummy import DummyClassifier
from sklearn.metrics import classification_report

# Dummy Baseline: အမြဲတမ်း အများဆုံး Class (0) ကိုပဲ ခန့်မှန်းသည့် Model
dummy = DummyClassifier(strategy="most_frequent")
dummy.fit(X_train, y_train)
print("Dummy F1:", classification_report(y_test, dummy.predict(X_test), zero_division=0))
```

---

## ၄။ Metrics & Confusion Matrix (Accuracy ဘာကြောင့် လိမ်တတ်သလဲ?)

Transaction **1,000 ခု** တွင် **990 ခု** က ပုံမှန် (`0`) ဖြစ်ပြီး **10 ခု** သာ Fraud (`1`) ဖြစ်သည် ဆိုပါစို့:
- Model က ဘာမှ မစဉ်းစားဘဲ အားလုံးကို `"Normal (0)"` ဟု ဖြေလိုက်လျှင်:
  - **Accuracy** = `990 / 1000` = **`99.0%`**!! (99% ဆိုပြီး အလွန်ကောင်းသလို ထင်ရသော်လည်း Fraud 10 ခုလုံး လွတ်သွား၍ **လုံးဝ အသုံးမဝင်ပါ!**)

### မှန်ကန်စွာ တွက်ချက်ပုံ (Confusion Matrix)
Model က Fraud 12 ခုဟု ခန့်မှန်းရာ 8 ခု မှန် (`TP=8`) ပြီး 4 ခု မှား (`FP=4`)၊ Fraud 2 ခု လွတ်သွား (`FN=2`) သည် ဆိုပါစို့:
- **Precision** = `TP / (TP + FP)` = `8 / (8 + 4)` = **`66.7%`** *(Model က Fraud လို့ ဖမ်းလိုက်တဲ့ ၁၂ ခုမှာ ၈ ခုပဲ တကယ် မှန်တယ်)*
- **Recall** = `TP / (TP + FN)` = `8 / (8 + 2)` = **`80.0%`** *(တကယ် Fraud ၁၀ ခုမှာ ၈ ခု ဖမ်းမိတယ်)*
- **F1-Score** = `2 × (Precision × Recall) / (Precision + Recall)` = **`72.7%`** *(Precision နဲ့ Recall ၂ ခုလုံး ညီညွတ်မျှတမှု)*

### When to use Precision vs Recall? (ဘယ်အချိန် ဘာကို ဦးစားပေးမလဲ?)
| Business Case | ဘယ် Metric ကို ဦးစားပေးမလဲ? | ဘာကြောင့်လဲ? (Example) |
| :--- | :--- | :--- |
| **Cancer / Fraud Detection** | **Recall** မြင့်ရမည် | ကင်ဆာ/Fraud တစ်ခု လွတ်သွားလျှင် (`FN`) အသက်အန္တရာယ်/ငွေဆုံးရှုံးမှု ကြီးမားသဖြင့် False Alarm နည်းနည်းပါးပါး (`FP`) ခံနိုင်သည်။ |
| **Email Spam Filter / YouTube Kids** | **Precision** မြင့်ရမည် | အရေးကြီးသော အလုပ် Email ကို Spam ထဲ မှားထည့်မိလျှင် (`FP`) ပြဿနာကြီးသဖြင့် Spam လို့ သတ်မှတ်သမျှ တကယ် Spam ဖြစ်မှ ရမည်။ |
| **Imbalanced Data နှိုင်းယှဉ်ခြင်း** | **F1-Score & PR-AUC** | Positive Class (1%–5%) နည်းသော Dataset များတွင် Model ၂ ခု နှိုင်းယှဉ်ရန် အကောင်းဆုံး ဖြစ်သည်။ |

👉 **နောက်တစ်ဆင့်**: [Chapter 02: LLMs / GenAI — APIs, Chunking, Basic RAG & Evals](/junior-ai/02_llm_apis_rag_and_evals/) သို့ ဆက်လက်လေ့လာပါ။
