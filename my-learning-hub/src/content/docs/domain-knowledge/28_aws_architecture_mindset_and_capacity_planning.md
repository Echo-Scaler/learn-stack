---
title: "28. AWS Architect Mindset, NFRs & Capacity Planning"
description: "AWS Architecture စဉ်းစားပုံ (Constraints Before Services)၊ DAU မှ QPS/Bandwidth/RAM/DB Pool တွက်ချက်ပုံနှင့် Real-World Situations ၆ မျိုး (မြန်မာဘာသာ)"
---

> **Junior Engineer များသည် Problem ကို မစဉ်းစားဘဲ "EKS + Kafka + Aurora Global" ဟု AWS Services များကို အရင်ရွေးတတ်ကြသည်။ Principal Architect များသည် Constraints (ကန့်သတ်ချက်), Capacity Math (ကိန်းဂဏန်းတွက်ချက်မှု) နှင့် Reversibility (နောင်ပြင်ရလွယ်/ခက်) မှ စတင်စဉ်းစားကြပါသည်။**

---

## ၁။ AWS Architect Mental Model (အဆင့် ၄ ဆင့် စဉ်းစားပုံ)

### Step 1 — Define Constraints & NFRs (စနစ်၏ ကန့်သတ်ချက်နှင့် စံနှုန်းများကို အရင်သတ်မှတ်ခြင်း)
- **Traffic (ဝင်ရောက်သုံးစွဲမည့် လူဦးရေ)**:
  - တစ်နေ့လျှင် User ဘယ်နှစ်ယောက် ဝင်မလဲ (**DAU — Daily Active Users**)?
  - ပုံမှန်အချိန်ထက် ညနေ ၈ နာရီ သို့မဟုတ် Flash Sale ချိန်တွင် Traffic က 10x–50x ခုန်တက်နိုင်သလား? *(ဘာကြောင့် အရင်မေးရသလဲဆိုလျှင် ပုံမှန် traffic နဲ့ ၁ မိနစ်တည်း စုပြုံဝင်တဲ့ flash sale traffic မှာ သုံးရမယ့် AWS architecture လုံးဝ မတူလို့ ဖြစ်ပါတယ်)*။
- **Latency SLO (တုံ့ပြန်ချိန် မြန်ဆန်မှု စံနှုန်း)**:
  - Storefront မျက်နှာစာ: **`p95 < 200ms`** → ဆိုလိုသည်မှာ Request အခု ၁၀၀ ဝင်လာလျှင် **အမြန်ဆုံး ၉၅ ခု** သည် `0.2 seconds` (မျက်တောင်တစ်ခတ်စာ) အတွင်း ပြန်ဖြေနိုင်ရမည်။
  - Checkout ငွေရှင်းခြင်း: **`p99 < 500ms`** → Request အခု ၁၀၀ တွင် **၉၉ ခု** သည် `0.5 seconds` အတွင်း ပြီးရမည်။
  - *(ဘာကြောင့် Average/ပျမ်းမျှ ကို မသုံးဘဲ `p95`/`p99` ကို သုံးရသလဲ? — User ၉၉ ယောက်က 10ms နဲ့ မြန်နေပြီး ၁ ယောက်က 10s ကြာနေလျှင် Average က 110ms ဟု ကောင်းနေသလို ထင်ရသော်လည်း တကယ်တမ်း ၁ ယောက်ချင်းစီမှာ Error/Timeout တက်နေတတ်သောကြောင့် ဖြစ်ပါသည်)*။
- **Availability SLO (Server မပျက်ဘဲ အလုပ်လုပ်နိုင်စွမ်း)**:
  - **`99.9%` (Three 9s)** → တစ်လလျှင် **43.2 minutes** ခန့်သာ Down ခွင့်ရှိသည် *(ဘာကြောင့် 43 min လဲ? — တစ်လ စုစုပေါင်း 43,200 min ၏ 0.1% ဖြစ်သောကြောင့် E-Commerce/Blog အများစုအတွက် လုံလောက်သည်)*။
  - **`99.99%` (Four 9s)** → တစ်လလျှင် **4.38 minutes** ခန့်သာ Down ခွင့်ရှိသည် *(Payment Gateway နှင့် Bank များတွင်သာ သုံးပြီး AWS ကုန်ကျစရိတ် ၂–၃ ဆ ပိုများသည်)*။
- **Budget & Team Size (ငွေကြေးနှင့် လူအင်အား)**:
  - Developer 2–3 ယောက်သာရှိပြီး တစ်လ Budget `$300/mo` သာ ရှိသည့် Team သည် Kubernetes (EKS) + Managed Kafka မသုံးသင့်ပါ *(ဘာကြောင့်လဲ? — Infra ထိန်းသိမ်းရင်း အချိန်ကုန်ပြီး Business Feature မထွက်နိုင်တော့ဘဲ AWS ဘေလ်သာ တက်သွားမည် ဖြစ်သောကြောင့် ဖြစ်သည်)*။

### Step 2 — Back-of-the-Envelope Capacity Math (50,000 DAU ဥပမာဖြင့် အဆင့်ဆင့် တွက်ချက်ပုံ)
AWS Server မဝယ်မီ Server ဘယ်လောက်အားကောင်းဖို့ လိုသလဲကို ဂဏန်းဖြင့် အရင်တွက်ကြည့်ပါ:
- **တစ်နေ့စုစုပေါင်း Request တွက်ခြင်း**:
  - `50,000 DAU × 25 requests/day = 1.25M requests/day` → တစ်နေ့ လူ ၅၀,၀၀၀ ဝင်ပြီး တစ်ယောက်က Page ကြည့်/Search ရှာ/Cart ထည့် စသဖြင့် ပျမ်းမျှ ၂၅ ကြိမ် နှိပ်လျှင် တစ်နေ့ Request **၁,၂၅၀,၀၀၀** ရောက်မည်။
- **တစ်စက္ကန့် Request (`QPS`) တွက်ခြင်း**:
  - တစ်နေ့မှာ စက္ကန့်ပေါင်း `86,400` (`24 × 60 × 60`) ရှိသဖြင့် **Average QPS** = `1,250,000 ÷ 86,400` = **`14.47 QPS`** (ပျမ်းမျှ တစ်စက္ကန့် ၁၄ ခုခွဲ)။
  - **Peak QPS (3x burst)** = **`43.4 QPS`** *(ဘာကြောင့် ၃ ဆ မြှောက်ရသလဲ? — လူတွေက ၂၄ နာရီလုံး ညီညီမျှမျှ မဝင်ဘဲ ညနေ ၈ နာရီလို အချိန်မျိုးမှာ စုပြုံဝင်တတ်သောကြောင့် ဖြစ်သည်)*။
- **Read vs Write ခွဲတွက်ခြင်း (80/20 Rule)**:
  - ပုံမှန် E-Commerce/CMS တွင် 80% က ကြည့်ရုံသက်သက် (Read) ဖြစ်ပြီး 20% သာ ဝယ်/ပြင် (Write) ဖြစ်သဖြင့် **`34.7 peak Read QPS`** နှင့် **`8.7 peak Write QPS`** ရှိမည်။
- **Bandwidth နှင့် Redis Cache ပမာဏ တွက်ခြင်း**:
  - Daily egress (အပြင်ထွက် Data): `9.54 GB/day` (`~286 GB/month`) → CloudFront Free Tier (`1 TB/mo`) ထဲတွင် အေးအေးဆေးဆေး ဝင်ဆံ့သဖြင့် Bandwidth ဖိုး မတက်ပါ။
  - Hot working set (တစ်နေ့ Read ၏ 20% ဖြစ်သော လူကြည့်အများဆုံး Products/Pages): `1.91 GB` → **`~3 GB ElastiCache Redis`** ၁ လုံးတည်းဖြင့် Hot Read အားလုံးကို Database မထိဘဲ Cache မှ ပြန်ဖြေနိုင်သည်။
- **အဖြေချုပ် (Takeaway)**:
  - 50,000 DAU အဆင့်တွင် **Multi-AZ RDS ၁ လုံး + 3GB Redis + ECS Fargate** ဖြင့် အေးအေးဆေးဆေး ခံနိုင်ပါသည် *(တစ်စက္ကန့် Write 9 ခုခန့်သာ ရှိသောကြောင့် DB Sharding သို့မဟုတ် Microservices အများကြီး ခွဲရန် လုံးဝ မလိုသေးပါ)*။

### Step 3 — Classify Reversibility (နောင်ပြင်ရ လွယ်/ခက် ခွဲခြားခြင်း)
- **Two-Way Door** (ပြန်ပြောင်းရလွယ်သော ဆုံးဖြတ်ချက်): ECS Task RAM/CPU တိုးခြင်း၊ Redis size တိုးခြင်း၊ CloudFront Cache TTL ပြောင်းခြင်း → မှားသွားလျှင် ၅ မိနစ်အတွင်း ပြန်ပြင်နိုင်သည်။
- **One-Way Door** (ပြန်ပြောင်းရခက်သော ဆုံးဖြတ်ချက်): Database Engine (MySQL ↔ Postgres)၊ VPC IP Range (CIDR)၊ Multi-tenant DB isolation model → စစချင်းကတည်းက သေချာစဉ်းစား ရွေးချယ်ရမည်။

### Step 4 — Earn Complexity With Numbers
- Traffic နှင့် Data ကိန်းဂဏန်းများက တကယ် တောင်းဆိုမှသာ Sharding, Microservices သို့မဟုတ် Kubernetes တို့ကို ထည့်သွင်းပါ *(မလိုအပ်ဘဲ ကြိုထည့်လျှင် ငွေနှင့် အချိန်သာ ဖြုန်းတီးရာရောက်မည်)*။

---

## ၂။ Real-World Situations ၆ မျိုးအတွက် AWS Architecture ရွေးချယ်မှု

| Situation / Condition | Recommended AWS Stack | ဘာကြောင့် ဤ Stack ကို ရွေးသနည်း? (Why Suitable) |
| :--- | :--- | :--- |
| **1. Startup / Small Shop**<br>`<$120/mo` (တစ်လ \$120 အောက် Budget), `<5k DAU` (တစ်နေ့ User 5,000 အောက်) | **App Runner / EC2 Graviton (`t4g.small`)** + **Single-AZ RDS** + **S3/CloudFront** | NAT Gateway (`$32/mo`) မလိုသဖြင့် ငွေကုန်သက်သာသည်၊ Server Admin ဝန်ထုပ်ဝန်ပိုး 0% ဖြစ်ပြီး ရက်ပိုင်းအတွင်း Launch နိုင်သည်။ |
| **2. Growing Brand E-Com**<br>`5k–150k DAU` (တစ်နေ့ User 5 ထောင်မှ 1 သိန်းခွဲ) | **CloudFront + WAF** → **ALB** → **ECS Fargate (`arm64`)** → **RDS Proxy + Multi-AZ RDS** + **Redis** + **SQS** | EC2 OS Patching လုပ်စရာမလိုဘဲ Container Auto-scale ဖြစ်သည်၊ Multi-AZ RDS ကြောင့် DB ပျက်လျှင် 60s အတွင်း Auto-failover ဖြစ်သည်။ |
| **3. Flash Sale / Drop**<br>`5k–20k+ QPS` (၁ စက္ကန့် Request ၂ သောင်းကျော် စုပြုံဝင်ခြင်း) | **CloudFront Waiting Room** + **Pre-warmed ECS** + **Redis `DECR`** + **SQS `202 Accepted`** + **DynamoDB** | ပုံမှန် Auto-scaling က Container အသစ်တက်ရန် 2–4 min ကြာ၍ မမှီနိုင်သောကြောင့် CloudFront မှ တန်းစီခိုင်းပြီး Redis+SQS ဖြင့် DB မပြိုအောင် ထိန်းရခြင်း ဖြစ်သည်။ |
| **4. Global Multi-Region**<br>(Japan + SEA + US နိုင်ငံစုံမှ ဝယ်ခြင်း) | **CloudFront** + **Aurora Global DB** + **S3 CRR** + **Route 53 Latency Routing** | Region တိုင်းတွင် Local Read Replica ရှိ၍ Read `<10ms` ရရှိပြီး နိုင်ငံအလိုက် PDPA/GDPR Data Residency ဥပဒေကို လိုက်နာနိုင်သည်။ |
| **5. High-Traffic CMS / Media**<br>(99% Read, 1% Write — သတင်း/မဂ္ဂဇင်း) | **Next.js ISR / Astro Static** + **CloudFront Origin Shield** + **Isolated Preview Origin** | Breaking News တင်ချိန် Traffic 20x တက်သော်လည်း Origin Server ဆီ Request 1% သာ ရောက်စေပြီး 99% ကို CDN မှ ပြန်ဖြေပေးနိုင်သည်။ |
| **6. Multi-Tenant SaaS**<br>(Shopify ကဲ့သို့ ဆိုင် 1,000+ ဖွင့်ပေးခြင်း) | **CloudFront Multi-Tenant + ACM** + **Shared RDS (PostgreSQL RLS)** / Silo VIP DB | AWS ALB တစ်ခုလျှင် SSL Cert 25 ခုသာ ရသည့် Limit ကို CloudFront ဖြင့် ကျော်လွှားပြီး Tenant Data မရောစေရန် DB Level RLS ဖြင့် ကာကွယ်သည်။ |

---

## ၃။ Standard Production Reference Diagram (Balanced Tier)

```mermaid
flowchart LR
    User["Users / Mobile / Web"] -->|"HTTPS"| CF["CloudFront CDN + AWS WAF"]
    CF -->|"Static Media / Cached CMS"| S3["S3 Bucket (Private OAC)"]
    CF -->|"Dynamic API / Checkout"| ALB["Application Load Balancer"]

    subgraph VPC["VPC (Private Subnets)"]
        ALB -->|"HTTP"| ECS["ECS Fargate (App / API / BFF)"]
        ECS -->|"Cache & Lock"| Redis["ElastiCache Redis"]
        ECS -->|"Pooled SQL + pgvector"| Proxy["RDS Proxy"] --> RDS["RDS Multi-AZ"]
        ECS -->|"Async Jobs / Webhooks"| SQS["Amazon SQS + DLQ"]
        SQS -->|"Emails / Sync / Resize"| Worker["ECS Worker / Lambda"]
        Worker --> RDS
    end

    Pay["Stripe / 2C2P / KBZPay"] -->|"Webhook POST + HMAC"| CF
```

👉 **နောက်တစ်ဆင့်**: [Sector 29: AWS Security Architecture (VPC, WAF, OAC, IAM & PCI-DSS)](/domain-knowledge/29_aws_security_waf_vpc_iam_and_compliance/) သို့ ဆက်လက်လေ့လာပါ။
