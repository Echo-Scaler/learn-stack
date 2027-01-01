---
title: "32. AWS Compute Selection, Media & Email Pipelines"
description: "EC2 vs App Runner vs ECS Fargate vs EKS vs Lambda ရွေးချယ်ပုံ၊ S3 Pre-signed Media Pipeline, Heavy Jobs (OOMKilled ကာကွယ်ခြင်း) နှင့် Amazon SES Email Architecture (မြန်မာဘာသာ)"
---

> **AWS တွင် Compute Service ၅ မျိုးကျော် ရှိသည့်အနက် မှန်ကန်စွာ မရွေးချယ်တတ်ပါက Ops Overhead (ထိန်းသိမ်းရသည့် ဝန်ထုပ်) များခြင်း သို့မဟုတ် Bill တက်ခြင်းတို့ ဖြစ်တတ်ပါသည်။**

---

## ၁။ AWS Compute Decision Matrix (ဘယ်အချိန် ဘာသုံးမလဲ?)

| Compute Service | Best Used For (ဘယ်အချိန် သုံးမလဲ) | Avoid When (ဘယ်အချိန် မသုံးသင့်ဘူးလဲ) |
| :--- | :--- | :--- |
| **AWS App Runner** | Startup MVP, Simple Web/API Container *(VPC/ALB ကိုယ်တိုင် ဆောက်စရာမလိုဘဲ Docker push ရုံဖြင့် Run နိုင်သည်)* | VPC Internal Microservices နှင့် Custom ALB routing လိုအပ်သည့်အခါ |
| **ECS Fargate (`arm64`)** *(Sweet Spot)* | **Production CMS & E-Commerce APIs**, Background Workers *(Server OS Patching လုပ်စရာမလိုဘဲ Container Auto-scale ဖြစ်သည်)* | 24/7 Flat 100% CPU usage *(EC2 Reserved Instances က ပိုသက်သာ)* |
| **EC2 (Graviton + ASG)** | Legacy Monoliths, Predictable 24/7 Heavy Workloads, Custom Kernel/GPU | Small team တွင် OS Patching/SSH management မလုပ်ချင်သည့်အခါ |
| **AWS Lambda** | Event-driven Jobs (S3 Image Resize, Webhooks, Cron, Light APIs) *(မသုံးတဲ့အချိန် 0$ ပဲ ကျသည်)* | Long-running > 15 min jobs *(Lambda max timeout = 15 min)*, High steady RPS |
| **Amazon EKS (Kubernetes)** | Large Enterprise (20+ Microservices, Multi-team Platform Engineering) | 1–10 developer team *(Control plane `$73/mo` + Ops complexity အလွန်မြင့်)* |

---

## ၂။ Media & Heavy Job Pipeline (Avoiding Container `OOMKilled`)

### ၁. S3 Pre-Signed URL Upload (Zero API Load)
Image/Video 50MB Upload များကို API Server မှ ဖြတ်သန်းခိုင်းပါက Container RAM ပြည့်ပြီး **`OOMKilled` (Exit Code 137 — Linux Kernel က Process ကို သတ်ပစ်ခြင်း)** ဖြစ်တတ်သည်:
1. Admin/Client → `POST /v1/media/presign` (Filename, Content-Type, Size)
2. ECS API → Auth & File Size (`<= 10MB`) စစ်ပြီး S3 **5-minute Pre-signed PUT URL** *(Browser က API Server ကို မဖြတ်ဘဲ S3 ထဲသို့ ၅ မိနစ်အတွင်း တိုက်ရိုက် Upload တင်ခွင့်ရသော ယာယီ Link)* ထုတ်ပေးသည်။
3. Client → S3 Bucket ထံ တိုက်ရိုက် `PUT` ဖြင့် Upload တင်သည်။
4. **S3 Event Notification → SQS → Lambda/Worker** မှ WebP/AVIF Thumbnail များ အလိုအလျောက် Resize လုပ်ပေးသည်။
- **S3 Bucket CORS Rule**: Browser Direct PUT အတွက် `AllowedMethods: ["PUT"]`, `AllowedOrigins: ["https://yourdomain.com"]` မဖြစ်မနေ ထည့်ပါ *(မထည့်လျှင် Browser တွင် CORS Error တက်ပြီး Upload မရပါ)*။

### ၂. Heavy Export / PDF Invoices
Order 50,000 ခုစာ CSV Export သို့မဟုတ် PDF Invoice Generation များကို API Container ထဲတွင် တိုက်ရိုက် မလုပ်ဘဲ **SQS Queue → Dedicated ECS Worker** ဖြင့် Async လုပ်ပြီး S3 Download Link ကို Email/Notification ပို့ပါ။

---

## ၃။ Production Email (Amazon SES) & Distributed Cron

### ၁. Amazon SES Architecture (Account Suspend မခံရစေရန်)
EC2 Port 25 သည် Spam ကာကွယ်ရန် Default Block ဖြစ်နေသဖြင့် **Amazon SES** ကို သုံးရသည်:
- Domain DNS တွင် **SPF, DKIM, DMARC** Records များ Setup လုပ်ပါ *(ဘာကြောင့်လဲ? — သင့် Website မှ ပို့သော Email များသည် Spam/အတု မဟုတ်ကြောင်း Gmail/Yahoo တို့ကို သက်သေပြရန် ဖြစ်သည်)*။
- SES **Bounce & Complaint Events** များကို **SNS → SQS → Lambda/Worker** ဖြင့် ဖမ်းယူပြီး Hard-bounced Email (လက်ခံမည့် Email လုံးဝ မရှိတော့၍ ပြန်ကန်ထွက်လာခြင်း) များကို DB တွင် `email_suppressed = true` မှတ်ထားပါ *(Bounce Rate 5% ကျော်လျှင် AWS က SES Account ပိတ်တတ်သောကြောင့် ဖြစ်သည်!)*။

### ၂. Avoiding Duplicate Cron Jobs Across Containers
Auto-scaled ECS Containers 4 ခုထဲတွင် `crontab` ထည့်ထားပါက Abandoned Cart Email 4 စောင်စီ ပို့မိမည် *(Container 4 ခုလုံးက တပြိုင်တည်း Cron run မိသောကြောင့် ဖြစ်သည်)*။
- **Fix**: **Amazon EventBridge Scheduler** ဖြင့် SQS / Lambda / ECS `RunTask` ကို Trigger လုပ်ပါ (သို့ Redis `SET NX` Distributed Lock သုံးပါ)။

👉 **နောက်တစ်ဆင့်**: [Sector 33: AWS AI, Bedrock, RAG & Vector Search Architecture](/domain-knowledge/33_aws_ai_rag_bedrock_and_vector_architecture/) သို့ ဆက်လက်လေ့လာပါ။
