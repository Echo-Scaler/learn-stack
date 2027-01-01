---
title: "08. Working as a Junior AI Developer in Japan (JP Workplace, 日本語データ & Career)"
description: "ဂျပန် IT ကုမ္ပဏီများ (Web系 vs SIer) တွင် Junior AI Developer အဖြစ် အလုပ်လုပ်ရန် မဖြစ်မနေ သိရမည့် 日本語 Text Normalization (全角/半角), Space မပါသော 日本語 Chunking, 個人情報保護法 (APPI), 報連相 နှင့် ဂျပန်အင်တာဗျူး (မြန်မာဘာသာ)"
---

> **ဂျပန်နိုင်ငံ (Japan) ရှိ IT/AI ကုမ္ပဏီများတွင် Junior AI Developer အဖြစ် အလုပ်ဝင်လုပ်သည့်အခါ English Tutorial များတွင် မသင်ပေးသော "ဂျပန်စာ (日本語) Data ပြဿနာများ", "ဂျပန် Data Privacy ဥပဒေ" နှင့် "ဂျပန် IT လုပ်ငန်းခွင် ယဉ်ကျေးမှု (報連相)" တို့ကို မဖြစ်မနေ သိထားရန် လိုအပ်ပါသည်။**

---

## ၁။ ဂျပန် AI/IT ကုမ္ပဏီ အမျိုးအစား ၂ ခု (Web系 vs SIer)

ဂျပန်တွင် AI Developer အလုပ်လျှောက်သည့်အခါ ကုမ္ပဏီ ၂ မျိုး ကွဲပြားသည်:

| ကုမ္ပဏီ အမျိုးအစား | ဘာတွေ လုပ်ရသလဲ? | Junior ထံမှ မျှော်လင့်ချက် |
| :--- | :--- | :--- |
| **1. Web系 / AI Venture (自社開発)** | ကိုယ်ပိုင် AI Product / SaaS (Chatbot, RAG Search, Recommendation) များ ဖန်တီးခြင်း | FastAPI/Python Code ရေးနိုင်မှု, Prompt + RAG Evals, GitHub Portfolio ကို အဓိက ကြည့်သည် |
| **2. SIer / 受託開発 (Client Projects)** | ဘဏ်၊ အာမခံ၊ စက်ရုံ Client ကြီးများအတွက် AI စနစ် ဆောက်ပေးခြင်း | **設計書 (Design Docs)** ဖတ်/ရေးနိုင်မှု, **個人情報 (Security)** စည်းကမ်းလိုက်နာမှု, **日本語 N2/N1** နှင့် 報連相 |

---

## ၂။ 日本語 Data Engineering (ဂျပန်စာ Data ကိုင်တွယ်ရာတွင် အဖြစ်အများဆုံး ပြဿနာ ၃ ခု)

English Data တွင် အလုပ်လုပ်သော Code များသည် ဂျပန်စာ (`日本語`) PDF / CSV များနှင့် တွေ့လျှင် **ချက်ချင်း ပျက်စီးသွားတတ်သည်!**

### 2.1 全角 vs 半角 (Full-width vs Half-width) — `NFKC Normalization`
- **What is the problem?**: ဂျပန် CSV / Excel များတွင် ဂဏန်းနှင့် အင်္ဂလိပ်စာများသည် `１２，５００円` (全角 Full-width) နှင့် `12,500円` (半角 Half-width) ရောနေတတ်သည်။ Computer က `"１"` နှင့် `"1"` ကို မတူဘူးဟု မြင်၍ `float("１２５００")` လုပ်လျှင် Error တက်မည်!
- **What for use (`unicodedata.normalize("NFKC", ...)`)**: 全角 ဂဏန်း/စာလုံး နှင့် カタカナ များကို စံပုံစံ (Half-width numbers/ASCII, Full-width Katakana) သို့ အလိုအလျောက် ညှိပေးသည်။
- **When use**: ဂျပန်စာ CSV cleaning, RAG document ingestion နှင့် Search query preprocessing တိုင်းတွင် မဖြစ်မနေ သုံးပါ။

```python
import unicodedata
import re

raw_price = "　１２，５００円（税込） " # Full-width spaces, numbers, comma!

# Step 1: NFKC Normalize -> " 12,500円(税込) " ဖြစ်သွားမည်
normalized = unicodedata.normalize("NFKC", raw_price).strip()

# Step 2: ဂဏန်းသီးသန့် ထုတ်ယူခြင်း -> 12500.0
clean_num = float(re.sub(r"[^0-9.]", "", normalized))
print(normalized, "=>", clean_num)
```
- **Advantage**: `"ＡＩ"` နှင့် `"AI"`၊ `"ﾊﾝｶｸ"` နှင့် `"ハンカク"` ကို တူညီသွားစေ၍ Search / Embedding Accuracy သိသိသာသာ တက်လာစေသည်။

---

### 2.2 日本語にはスペースがない! (Space မပါသော ဂျပန်စာ RAG Chunking)
- **Why English Code Fails on Japanese**: Chapter 02 တွင် ပြခဲ့သော `text.split()` သည် **Space ဖြင့် ဖြတ်သော** နည်းဖြစ်သည်။ ဂျပန်စာ (`就業規則` / `契約書`) တွင် စကားလုံးကြား Space မပါသောကြောင့် စာမျက်နှာတစ်ခုလုံးကို `split()` လုပ်လိုက်လျှင် `len(words) == 1` ဖြစ်သွားပြီး **Chunking လုံးဝ အလုပ်မလုပ်တော့ပါ!**
- **How to fix & When to use**:
  1. **Character-based Chunking + Sentence Boundary (`。`, `\n`)**: ဂျပန်စာ 15–20 characters ခန့်က English 10 words ခန့်နှင့် ညီမျှသဖြင့် `chunk_size=500 chars`, `overlap=80 chars` ဖြင့် `。` (丸) နေရာတွင် ညှိဖြတ်ပါ။
  2. **Morphological Analysis (`SudachiPy` / `Janome`)**: Hybrid Search (Keyword + Vector) လုပ်လိုလျှင် `SudachiPy` ဖြင့် ဂျပန်စာကို စကားလုံးခွဲ (`分かち書き`) လုပ်ရသည်။

```python
# ✅ Japanese-Safe Chunking (Splits cleanly at "。" instead of spaces!)
def chunk_japanese_text(text: str, source: str, max_chars: int = 400, overlap: int = 60) -> list[dict]:
    text = unicodedata.normalize("NFKC", text)
    sentences = [s + "。" for s in text.split("。") if s.strip()]
    chunks, current = [], ""

    for sent in sentences:
        if len(current) + len(sent) <= max_chars:
            current += sent
        else:
            if current:
                chunks.append({"text": current, "source": source, "chunk_id": len(chunks)})
            # Overlap: ရှေ့ Chunk ၏ နောက်ဆုံး 60 chars ကို ပြန်ယူထားသည်
            current = current[-overlap:] + sent if overlap > 0 else sent

    if current:
        chunks.append({"text": current, "source": source, "chunk_id": len(chunks)})
    return chunks
```
- **How to change**: ဂျပန် 法律/契約書 (Legal Contracts) ဆိုလျှင် `max_chars=600` သို့ တိုးနိုင်ပြီး FAQ တိုတိုများဆိုလျှင် `max_chars=250` သို့ လျှော့နိုင်သည်။

---

### 2.3 ဂျပန်စာ Token Cost နှင့် Model ရွေးချယ်မှု
- English တွင် စကားလုံး ၁ လုံး ≈ `1.3 tokens` ဖြစ်သော်လည်း **日本語 Kanji/Hiragana ၁ လုံးလျှင် `1–2 tokens` ခန့်** ကုန်တတ်သည်။
- ထို့ကြောင့် Prompt နှင့် System Instruction ကို ဂျပန်လို အရှည်ကြီး ရေးမည့်အစား ကျစ်လျစ်သော English/Japanese ညှိရေးခြင်းဖြင့် API Cost `20–30%` သက်သာစေနိုင်သည်။

---

## ၃။ ဂျပန် Data Privacy နှင့် Enterprise AI (個人情報保護法 APPI)

ဂျပန်ကုမ္ပဏီများသည် Security နှင့် Data Privacy ကို **အလွန်တင်းကျပ်စွာ** စစ်ဆေးသည်:
1. **Never paste Client Data into Public ChatGPT**: Client ၏ `氏名` (နာမည်), `住所` (လိပ်စာ), `電話番号`, `マイナンバー` (MyNumber) သို့မဟုတ် Company Source Code များကို ကိုယ်ပိုင် ChatGPT Account ထဲ လုံးဝ မထည့်ရပါ။
2. **Why JP Companies Use Azure OpenAI (Japan East) / AWS Bedrock (Tokyo)**:
   - Data များကို ဂျပန်နိုင်ငံတွင်း Server (`Tokyo/Osaka Region`) ၌သာ ထားရှိနိုင်ပြီး AI Model Train ရန် ပြန်မသုံး (Zero Data Retention) သောကြောင့် ဖြစ်သည်။
3. **PII Masking**: LLM ဆီ မပို့မီ Phone Number, Email, MyNumber များကို Regex ဖြင့် `[PHONE]`, `[EMAIL]` ဟု ဖုံးအုပ် (Mask) ပေးခြင်းသည် Junior Interview တွင် အလွန်အမှတ်ရစေသော Engineering Judgment ဖြစ်သည်။

---

## ๔။ ဂျပန် IT လုပ်ငန်းခွင် ယဉ်ကျေးမှု နှင့် မဖြစ်မနေ သိရမည့် ဂျပန် IT စကားလုံးများ

### 4.1 報連相 (Hou-Ren-Sou) — Junior AI Developer များအတွက် ရွှေစည်းမျဉ်း
- **報告 (Houkoku — Report)**: ပြီးစီးသွားသော Task ရလဒ်ကို ပြောပြခြင်း (*"Eval Recall@3 က 85% ရပါပြီ"* — ကိန်းဂဏန်းနှင့်တကွ ပြောပါ!)။
- **連絡 (Renraku — Inform)**: Schedule နောက်ကျမည် သို့မဟုတ် API Down နေကြောင်း ကြိုအသိပေးခြင်း။
- **相談 (Soudan — Consult)**: **Bug တစ်ခုတည်းမှာ မိနစ် ၃၀ ကျော် ပိတ်မိနေလျှင်** တစ်ယောက်တည်း ကြိတ်မရှာဘဲ Senior ကို ချက်ချင်း မေးပါ!
  - *မေးပုံ ဥပမာ*: *"Chunking Error ကို ၃၀ မိနစ် စစ်ပြီးပါပြီ (A နဲ့ B စမ်းပြီး မရသေးပါ)။ C နည်းလမ်းနဲ့ ဆက်စမ်းကြည့်ရမလား ခင်ဗျ?"* (ကိုယ်စမ်းပြီးသမျှပါ ပြောပြမှ ဂျပန် Senior များက ချီးကျူးမည်)။

### 4.2 Essential JP AI & IT Vocabulary (အလုပ်ခွင်သုံး ဝေါဟာရများ)

| 日本語 (Kanji/Kana) | Romaji / Reading | English / Meaning |
| :--- | :--- | :--- |
| **精度 / 正解率** | Seido / Seikairitsu | Precision / Accuracy |
| **再現率** | Saigenritsu | Recall |
| **過学習** | Kagakushuu | Overfitting |
| **推論 / 学習** | Suiron / Gakushuu | Inference / Training |
| **個人情報 (PII)** | Kojin Jouhou | Personal Identifiable Information |
| **検証環境 / 本番環境** | Kenshou / Honban Kankyou | Staging / Production Environment |
| **設計書 / 仕様書** | Sekkeisho / Shiyousho | Design Doc / Specification Doc |
| **再現性** | Saigensei | Reproducibility |

---

## ၅။ ဂျပန်တွင် Junior AI Developer အလုပ်လျှောက်ခြင်း (Job Hunting Tips)

1. **Portfolio Project (日本語対応 RAG!)**:
   - Chapter 05 မှ RAG Project ကို **ဂျပန် PDF (ဥပမာ - ဂျပန် IT ဥပဒေ သို့မဟုတ် 会社規定 Dummy PDF)** ဖြင့် NFKC Normalization + Sentence-boundary Chunking ထည့်၍ တည်ဆောက်ထားပါက ဂျပန် Tech Lead များက **"ဂျပန် Data ကို တကယ်ကိုင်တွယ်တတ်သူ"** အဖြစ် ချက်ချင်း သတိထားမိမည်!
2. **README ကို 日本語 + English ၂ ဘာသာဖြင့် ရေးပါ**:
   - Architecture Diagram, Eval Table (`Recall@3`), နှင့် Assumptions/Trade-offs ကို ဂျပန်လို ရှင်းရှင်းလင်းလင်း ထည့်ထားပါ။
3. **職務経歴書 (Shokumu Keirekisho) တွင် ဂဏန်းထည့်ရေးပါ**:
   - *"RAGを作りました"* (RAG ဆောက်ခဲ့ပါတယ်) အစား → *"日本語PDF 50件のRAGを構築し、Chunking改善によりRecall@3を72%から90%に向上させました"* ဟု Metric ဖြင့် ရေးပါ!

👉 **အခြေခံ Setup မှ စတင်လေ့လာလိုလျှင်**: [Chapter 00a: Absolute Beginner Setup & Python Basics](/junior-ai/00a_absolute_beginner_setup_and_python_basics/) သို့ သွားပါ။
