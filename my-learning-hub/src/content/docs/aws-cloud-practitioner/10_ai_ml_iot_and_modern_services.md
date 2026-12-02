---
title: "Step 10: AI/ML, Generative AI (Bedrock), IoT & Modern Services"
description: "Amazon Bedrock, SageMaker, Rekognition, Comprehend, Polly, Transcribe, Translate, Lex, Kendra, Textract, AWS IoT Core, WorkSpaces & SES ကို Real-Work ဥပမာများဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 10: AI/ML, Generative AI (Bedrock), IoT & Modern Services
### 🔴 Advanced Level — Managed AI/ML, GenAI နှင့် Enterprise Productivity

> **Learning Goal:** CLF-C02 Syllabus အသစ်တွင် အရေးပါလာသော **Generative AI (Amazon Bedrock)**၊ Pre-trained AI Services များ (Rekognition, Textract, Comprehend, Lex, Polly, Transcribe, Translate)၊ Machine Learning (SageMaker) နှင့် IoT/Business Services များကို Real-Work Case Studies များဖြင့် နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. Generative AI & Machine Learning Platform

| Service | အဓိက လုပ်ဆောင်ချက် | Real-Work Usage |
| :--- | :--- | :--- |
| **Amazon Bedrock** | **Serverless Generative AI Platform** (Claude, Llama, Titan, Stable Diffusion စသော Foundation Models များကို API ဖြင့် သုံးခြင်း)။ | ကုမ္ပဏီ၏ ကိုယ်ပိုင် PDF/Docs Data များဖြင့် (RAG / Knowledge Bases) AI Assistant Chatbot တည်ဆောက်ခြင်း။ |
| **Amazon Q** | **Generative AI Assistant** for Business & Developers။ | Code ရေးသားခြင်း၊ AWS Troubleshooting လုပ်ခြင်းနှင့် ကုမ္ပဏီ Document များကို မေးမြန်းခြင်း။ |
| **Amazon SageMaker** | **End-to-End Machine Learning Platform** (ML Model များကို Build, Train & Deploy လုပ်ခြင်း)။ | Data Scientist များက Custom Fraud Detection သို့မဟုတ် Customer Churn Prediction ML Model များ Train လုပ်ခြင်း။ |

---

## 2. Pre-Trained AWS AI Services (No ML Expertise Needed!)

ML Model ကိုယ်တိုင် Train စရာမလိုဘဲ API Call တစ်ခုတည်းဖြင့် ချက်ချင်းသုံးနိုင်သော AI Services များ ဖြစ်သည်-

| Service | Input → Output | Real-Work Usage |
| :--- | :--- | :--- |
| **Amazon Rekognition** | **Image / Video → Analysis** | ဓာတ်ပုံ/ဗီဒီယိုထဲမှ မျက်နှာ (Facial Recognition), Object, Unsafe Content များ ရှာဖွေခြင်း (eKYC Identity Verification)။ |
| **Amazon Textract** | **Scanned PDF / Image → Text & Tables** | ဘဏ်စာရွက်စာတမ်း၊ Invoice, ID Card ဓာတ်ပုံများမှ စာသားနှင့် Table များကို OCR ဖြင့် အလိုအလျောက် ထုတ်ယူခြင်း။ |
| **Amazon Comprehend** | **Text → Sentiment & Insights (NLP)** | Customer Reviews များကို ဖတ်၍ Positive/Negative (Sentiment Analysis) နှင့် Key Phrases ခွဲခြားခြင်း။ |
| **Amazon Translate** | **Text → Translated Text** | E-Commerce Product Descriptions များကို English ↔ Japanese ↔ Burmese စသဖြင့် Real-time ဘာသာပြန်ခြင်း။ |
| **Amazon Transcribe** | **Audio / Speech → Text** | Customer Call Center ဖုန်းပြောသံများကို စာသား (Transcript) အဖြစ် ပြောင်းလဲသိမ်းဆည်းခြင်း။ |
| **Amazon Polly** | **Text → Lifelike Speech (Audio)** | စာသားများကို လူသံနှင့်တူသော အသံဖိုင် (MP3) အဖြစ် ပြောင်းလဲပေးခြင်း (News Reader, E-Learning)။ |
| **Amazon Lex** | **Voice/Text → Conversational Chatbot** | Amazon Alexa နည်းပညာဖြင့် Customer Support Chatbot & Voicebot တည်ဆောက်ခြင်း။ |
| **Amazon Kendra** | **Enterprise Intelligent Search** | ကုမ္ပဏီတွင်း Wiki, PDF, SharePoint များကို Natural Language မေးခွန်းဖြင့် ရှာဖွေခြင်း။ |
| **Amazon Personalize** | **User Behavior → Recommendations** | Amazon.com ကဲ့သို့ *"Customers who bought this also bought..."* Real-time Recommendation Engine။ |

---

## 3. IoT, End-User Computing & Customer Engagement

- **AWS IoT Core:** IoT Devices (Sensors, Smart Meters, Cars) သန်းပေါင်းများစွာကို AWS Cloud နှင့် MQTT/HTTPS ဖြင့် လုံခြုံစွာ ချိတ်ဆက်ပေးခြင်း။
- **Amazon WorkSpaces:** Cloud ပေါ်တွင် Managed Windows/Linux **Virtual Desktop (VDI)** ပေးခြင်း (Remote ဝန်ထမ်းများ လုံခြုံစွာ အလုပ်လုပ်ရန်)။
- **Amazon AppStream 2.0:** Desktop တစ်ခုလုံးမဟုတ်ဘဲ Desktop Application တစ်ခုချင်းစီကို Browser မှတစ်ဆင့် Stream လုပ်ပေးခြင်း။
- **Amazon Connect:** Cloud-based **Omnichannel Contact Center** (Call Center စနစ်ကို မိနစ်ပိုင်းအတွင်း ထူထောင်နိုင်ပြီး Amazon Lex/Transcribe တို့နှင့် တွဲသုံးနိုင်သည်)။
- **Amazon SES (Simple Email Service):** Transactional Emails (OTP, Order Confirmation) နှင့် Marketing Emails များ ပေးပို့ခြင်း။
- **AWS Amplify:** Frontend Web & Mobile Apps (React, Next.js, Flutter) များကို အမြန်ဆုံး Build & Host လုပ်ခြင်း။

---

## 4. Real-Work Scenario: Automated Invoice & Customer Support Pipeline

1. **Invoice Processing:** Supplier ပို့လိုက်သော PDF Invoice ကို S3 သို့ တင်သည် → **Amazon Textract** က Invoice Number နှင့် Amount ကို ဖတ်ယူပြီး DynamoDB ထဲ ထည့်သည်။
2. **Customer Support:** Customer ဖုန်းခေါ်လျှင် **Amazon Connect** + **Amazon Lex** က ဖြေကြားပြီး ဖုန်းပြောသံကို **Amazon Transcribe** ဖြင့် စာသားပြောင်းကာ **Amazon Comprehend** ဖြင့် Customer စိတ်ကျေနပ်မှု (Sentiment) ကို တိုင်းတာသည်။
3. **AI Knowledge Assistant:** ဝန်ထမ်းများ မေးမြန်းမှုကို **Amazon Bedrock** (Claude Foundation Model) ဖြင့် ဖြေကြားပေးသည်။

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"Scanned PDF ဖိုင်တွေထဲက Table နဲ့ Form data တွေကို Extract လုပ်ချင်ရင် Rekognition သုံးရမလား?"* → **မဟုတ်ပါ!** Document/Table OCR အတွက် **Amazon Textract** ကို သုံးရပါမည်။
2. **Trap:** *"Customer Review တွေကို ဖတ်ပြီး Positive လား Negative လား ခွဲခြားချင်ရင် ဘာသုံးမလဲ?"* → **Amazon Comprehend (NLP)**။
3. **Trap:** *"Audio ကို Text ပြောင်းတာက Polly လား?"* → **မဟုတ်ပါ!** Audio → Text သည် **Transcribe** ဖြစ်ပြီး၊ Text → Speech (Audio) သည် **Polly** ဖြစ်သည်။

### 📝 Practice Checkpoint
1. **Q:** Foundation Models (FMs) များကို Server Manage လုပ်စရာမလိုဘဲ API ဖြင့် အသုံးပြု၍ Generative AI Applications များ တည်ဆောက်နိုင်သော AWS Service မှာ အဘယ်နည်း?
   - **A:** **Amazon Bedrock**။
2. **Q:** Remote ဝန်ထမ်းများအတွက် Cloud ပေါ်တွင် Fully Managed Virtual Windows/Linux Desktop ပေးသော Service မှာ အဘယ်နည်း?
   - **A:** **Amazon WorkSpaces**။

---

> ➡️ **Next Step:** AWS Cloud ကုန်ကျစရိတ် တွက်ချက်မှု၊ Cost Optimization Tools များနှင့် Support Plans များကို [**Step 11: Billing, Pricing & Support Plans**](/aws-cloud-practitioner/11_billing_pricing_and_support_plans/) တွင် ဆက်လက်လေ့လာပါ။
