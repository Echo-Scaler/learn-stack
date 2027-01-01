---
title: "00a. Absolute Beginner Setup: Terminal, Python, .venv & First AI API (Basic-to-Do)"
description: "လုံးဝ အခြေခံ (Zero) မှစ၍ Terminal, Python, Virtual Environment (.venv), pip, .env, Basic Python Syntax နှင့် FastAPI Swagger UI (/docs) ကို ကိုယ်တိုင် လက်တွေ့ Run တတ်အောင် အသေးစိတ် သင်ကြားခြင်း (မြန်မာဘာသာ)"
---

> **ဤအခန်းသည် "AI Code တွေ မြင်ရင် ဘယ်ကစ Run ရမှန်းမသိဘူး၊ `.venv` ဆိုတာ ဘာလဲ? `pip` ဆိုတာ ဘာလဲ? `dict` နဲ့ `list` ဘာကွာလဲ?" ဟု မေးလေ့ရှိသော လုံးဝ အခြေခံ (Basic Basic) သမားများအတွက် တစ်ဆင့်ချင်း ကိုယ်တိုင် လိုက်လုပ်နိုင်အောင် ရေးသားထားခြင်း ဖြစ်ပါသည်။**

---

## ၁။ Terminal နှင့် Project Folder ဆောက်ခြင်း (Step-by-Step)

- **What is Terminal?**: Mouse ဖြင့် Folder နှိပ်ဖွင့်မည့်အစား စာရိုက်ပြီး Computer ကို ခိုင်းစေသော နေရာ (Mac တွင် `Terminal`, Windows တွင် `PowerShell` သို့ VS Code ထဲက `Ctrl + ~`)။
- **Why use**: AI Server များ Run ခြင်း, Library Install လုပ်ခြင်း, GitHub တင်ခြင်း အားလုံး Terminal မှ လုပ်ရသည်။

```bash
# 1. Desktop (သို့ Documents) ထဲတွင် Project Folder အသစ်ဆောက်ပြီး ဝင်ခြင်း
mkdir my-first-ai
cd my-first-ai

# 2. Python Install ရှိ/မရှိ စစ်ခြင်း (Python 3.10 နှင့်အထက် ဖြစ်သင့်သည်)
python3 --version
```
*(Windows တွင် `python3` အစား `python` ဟု ရိုက်ရတတ်သည်။)*

---

## ၂။ Virtual Environment (`.venv`) — ဘာလဲ? ဘာကြောင့် မဖြစ်မနေ သုံးရသလဲ?

- **What for use**: Project တစ်ခုစီအတွက် သီးသန့် "Library သေတ္တာ" တစ်လုံး ခွဲထားခြင်း။
- **Why use (မသုံးရင် ဘာဖြစ်မလဲ?)**:
  - Project A က `fastapi==0.100` လိုပြီး Project B က `fastapi==0.115` လိုသည့်အခါ `.venv` မခွဲထားလျှင် Version ချင်း ညှိမရဘဲ Project ဟောင်းများ ပျက်စီးကုန်မည်!
- **When use**: Python Project အသစ်စတိုင်း ပထမဆုံး အမြဲဆောက်ရမည်။

```bash
# 1. .venv ဖန်တီးခြင်း (တစ်ခါသာ လုပ်ရန်)
python3 -m venv .venv

# 2. .venv ကို ဖွင့်ခြင်း (Activate — Terminal ဖွင့်တိုင်း လုပ်ရမည်)
# Mac / Linux:
source .venv/bin/activate
# Windows (PowerShell):
# .venv\Scripts\Activate.ps1
```
✅ **အောင်မြင်လျှင်**: Terminal ရှေ့ဆုံးတွင် `(.venv)` ဟု ပေါ်လာမည်!

---

## ၃။ `pip install` နှင့် `requirements.txt` (Library များ ထည့်သွင်းခြင်း)

- **What for use**: သူများရေးပြီးသား AI/Web Tools (`pandas`, `fastapi`, `openai`) များကို ကိုယ့် Project ထဲ Download ဆွဲထည့်ခြင်း။
- **How to use**:
```bash
# Library များ Install လုပ်ခြင်း
pip install fastapi uvicorn openai python-dotenv

# Install လုပ်ထားသမျှကို requirements.txt ထဲ သိမ်းထားခြင်း
# (ဘာလို့လဲ? — ဂျပန်ကုမ္ပဏီက Senior သို့မဟုတ် Docker Server က ဒီဖိုင်ကြည့်ပြီး တစ်ပုံစံတည်း Install လုပ်နိုင်ဖို့)
pip freeze > requirements.txt
```
- **How to change / install from existing project**: သူများ GitHub Project ကို Clone လုပ်လာလျှင် `pip install -r requirements.txt` ဟု ရိုက်ရုံဖြင့် Library အားလုံး တစ်ခါတည်း ရမည်။

---

## ၄။ `.env` ဖိုင် နှင့် API Key (ဘေးကင်းစွာ သိမ်းဆည်းနည်း)

- **Why use**: OpenAI/Gemini API Key (`sk-...`) ကို Python Code ထဲ တိုက်ရိုက်ရေးပြီး GitHub တင်မိလျှင် ၅ မိနစ်အတွင်း Hacker များက ခိုးသုံးပြီး ပိုက်ဆံအဖြတ်ခံရမည်!
- **How to use**:
  1. Project root ထဲတွင် `.env` ဖိုင်ဆောက်ပြီး Key ထည့်ပါ:
     ```env
     OPENAI_API_KEY=sk-your-real-key-here
     ```
  2. `.gitignore` ဖိုင်ထဲတွင် `.env` နှင့် `.venv/` ကို ထည့်ထားပါ (GitHub ပေါ် မပါသွားစေရန်)။
  3. Python ထဲမှ ဖတ်သုံးပါ:
     ```python
     import os
     from dotenv import load_dotenv

     load_dotenv() # .env ဖိုင်ကို ဖတ်သည်
     api_key = os.getenv("OPENAI_API_KEY")
     ```

---

## ၅။ AI Code များ ဖတ်တတ်ရန် Python Basic ၆ မျိုး (Line-by-Line)

AI Tutorial များတွင် အမြဲတွေ့ရမည့် Python Syntax ၆ ခုကို ဥပမာနှင့်တကွ ကြည့်ပါ:

### 5.1 Variable & f-string (တန်ဖိုးသိမ်းခြင်း နှင့် စာသားဆက်ခြင်း)
```python
model_name = "gpt-4o-mini"   # String (စာသား)
temperature = 0.0            # Float (ဒသမကိန်း)
max_tokens = 400             # Integer (ကိန်းပြည့်)

# f-string: စာသားထဲသို့ Variable တန်ဖိုး ထည့်သွင်းခြင်း (Prompt ရေးရာတွင် အမြဲသုံးသည်!)
prompt = f"You are an AI using {model_name} with temp={temperature}"
print(prompt)
```

### 5.2 List `[...]` vs Dictionary `{...}` (AI Data များ၏ အခြေခံ!)
- **List `[...]`**: အစဉ်လိုက် စုထားသော စာရင်း (ဥပမာ - Document Chunks များ)။
- **Dictionary `{...}`**: `key: value` စုံတွဲ (ဥပမာ - JSON Response နှင့် ChatGPT Messages)။
```python
# List ဥပမာ
chunks = ["Chunk 1: Leave policy...", "Chunk 2: Refund policy..."]
print(chunks[0]) # ပထမဆုံး ၁ ခုကို ယူခြင်း (Index 0 မှ စသည်!)

# Dictionary ဥပမာ (OpenAI/Gemini API ပို့ပုံ)
message = {"role": "user", "content": "Hello AI"}
print(message["content"]) # "Hello AI" ထွက်မည်
```

### 5.3 Loop (`for`) & List Comprehension (Data အများကြီးကို တစ်ပြိုင်နက် လုပ်ခြင်း)
```python
prices = [1000, 2000, 3000]
# ရိုးရိုး for loop
for p in prices:
    print(p * 1.1) # 10% Tax ပေါင်းခြင်း

# List Comprehension (AI Code များတွင် အလွန်သုံးသည် — အတိုချုံးရေးနည်း)
taxed_prices = [p * 1.1 for p in prices]
```

### 5.4 Function (`def`) + Type Hints (`str`, `int`, `list[str]`)
- **Why Type Hints?**: Input က စာသားလား ဂဏန်းလား ကြိုသိနိုင်ပြီး Bug နည်းစေသည် (ဂျပန်ကုမ္ပဏီများက Type Hints ပါမှ Code Review အောင်ပေးလေ့ရှိသည်!)။
```python
def calculate_cost(tokens: int, price_per_million: float = 0.15) -> float:
    return (tokens / 1_000_000) * price_per_million

print(calculate_cost(500_000)) # 0.075
```

### 5.5 `try / except` (Error တက်လျှင် App Crash မဖြစ်အောင် ထိန်းခြင်း)
```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print("Error ဖြစ်သွားသည်၊ သို့သော် App ဆက်အလုပ်လုပ်နေမည်:", e)
```

---

## ၆။ ပထမဆုံး AI API Server ကို Run ပြီး Browser ဖြင့် စမ်းသပ်ခြင်း (Swagger UI)

`main.py` ဖိုင်တစ်ခု ဆောက်ပြီး အောက်ပါ Code ကို ထည့်ပါ:

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="My First AI API")

class TextInput(BaseModel):
    text: str

@app.get("/health")
def health():
    return {"status": "running"}

@app.post("/count-words")
def count_words(data: TextInput):
    words = data.text.split()
    return {"word_count": len(words), "preview": words[:3]}
```

### Run & Test in Browser (Terminal command မရိုက်ဘဲ စမ်းနည်း!)
1. Terminal တွင် Run ပါ:
   ```bash
   uvicorn main:app --reload
   ```
   *(မှတ်ချက်: `--reload` ထည့်ထားသဖြင့် Code ပြင်ပြီး Save လိုက်တိုင်း Server အလိုအလျောက် Restart ဖြစ်ပေးမည်!)*
2. Chrome / Safari Browser ကို ဖွင့်ပြီး **`http://127.0.0.1:8000/docs`** သို့ ဝင်ပါ။
3. FastAPI က အလိုအလျောက် ထုတ်ပေးထားသော **Swagger UI** ပေါ်လာမည် — `POST /count-words` ကို နှိပ် → **Try it out** → စာရိုက်ထည့် → **Execute** နှိပ်၍ ကိုယ်ပိုင် API အလုပ်လုပ်ပုံကို ချက်ချင်း မြင်တွေ့နိုင်ပါပြီ!

👉 **နောက်တစ်ဆင့်**: [Chapter 00b: AI, ML, LLM & RAG အခြေခံသဘောတရားများ (No Code)](/junior-ai/00b_ai_ml_llm_rag_concepts_from_scratch/) သို့ ဆက်လက်လေ့လာပါ။
