---
title: "29. AWS Security Architecture (VPC, WAF, OAC, IAM & PCI-DSS)"
description: "E-Commerce နှင့် CMS စနစ်များအတွက် AWS Defense-in-Depth လုံခြုံရေး (Private Subnets, WAF Bot Control, S3 OAC, Secrets Manager, PCI-DSS & AI ACL Pre-filtering)"
---

> **Production CMS နှင့် E-Commerce စနစ်များသည် နေ့စဉ် Bot Scraping, Credential Stuffing, Card Testing နှင့် SQLi/XSS Attack များကို ရင်ဆိုင်နေရပါသည်။ အလွှာ ၁ ခု ကျိုးပေါက်လျှင်တောင် နောက်အလွှာက ဆက်ကာကွယ်နိုင်မည့် Defense-in-Depth (အလွှာလိုက် ကာကွယ်မှု) တည်ဆောက်ပုံကို လေ့လာပါမည်။**

---

## ၁။ 5-Layer AWS Network & Edge Isolation (အလွှာ ၅ လွှာ ခွဲ၍ ကာကွယ်ခြင်း)

1. **Edge Layer (CloudFront + AWS WAF)**:
   - Public Internet မှ ဝင်လာသမျှ Traffic အားလုံး CloudFront + WAF ကို အရင်ဖြတ်ရမည် *(ဘာကြောင့်လဲ? — Attack Traffic တွေ Origin Server/ECS ထဲ မဝင်ခင် AWS Edge မှာတင် ကြိုတင် ပိတ်ချနိုင်ရန် ဖြစ်သည်)*။
   - **AWS Managed Rules**: OWASP Top 10 (`SQLi`, `XSS`) များကို အလိုအလျောက် စစ်ထုတ်ပေးသည်။
   - **Rate-Based Rules**: `/login`, `/register`, `/checkout` များတွင် IP တစ်ခုလျှင် 5 minutes အတွင်း max 100 requests ဟု ကန့်သတ်ပါ *(ဘာကြောင့်လဲ? — ပေါက်ကြားထားသော Password များဖြင့် စမ်းဝင်ခြင်း Credential Stuffing နှင့် ခိုးထားသော Card များ စမ်းသပ်ခြင်း Card Testing ကို တားဆီးရန် ဖြစ်သည်)*။
   - **Bot Control**: ပြိုင်ဘက်များက Program ရေး၍ Product ဈေးနှုန်းများ အလိုအလျောက် ခိုးကူးခြင်း (Price-scraping bots) ကို Block / CAPTCHA Challenge လုပ်ပါ။
2. **S3 Origin Access Control (OAC)**:
   - S3 Bucket ကို `Block all public access = ON` ထားပြီး Bucket Policy တွင် **CloudFront Distribution ARN** တစ်ခုတည်းကိုသာ `s3:GetObject` ခွင့်ပြုပါ *(ဘာကြောင့်လဲ? — Attacker က CloudFront/WAF ကို ကျော်၍ S3 URL တိုက်ရိုက် ခေါ်ယူခြင်း မပြုနိုင်စေရန် ဖြစ်သည်)*။
3. **Public Subnet (ALB & NAT Gateway Only)**:
   - Public IP ရှိသော Resource မှာ **ALB** နှင့် **NAT Gateway** သာ ဖြစ်ရမည်။
   - ALB Security Group တွင် CloudFront Prefix List မှလွဲ၍ အခြား IP များ Port 80/443 ဝင်ခွင့် ပိတ်ထားပါ *(Origin Cloaking — Attacker က ALB IP တိုက်ရိုက်ရှာပြီး WAF ကို ရှောင်တိုက်ခြင်းမှ ကာကွယ်ရန်)*။
4. **Private App Subnet (ECS Fargate / EC2 / Workers)**:
   - Public IP လုံးဝ မထားပါနှင့် *(Internet မှ App Container ဆီ တိုက်ရိုက် SSH/Port ဝင်၍ မရစေရန်)*။ ALB Security Group မှ လာသော Traffic ကိုသာ လက်ခံပါ။
5. **Isolated Data Subnet (RDS & ElastiCache Redis)**:
   - Internet Gateway / NAT Gateway Route လုံးဝ မရှိပါ *(Database သည် Internet နှင့် လုံးဝ အဆက်အသွယ် ဖြတ်ထားပြီး Private App Subnet မှ Port `5432`/`3306`/`6379` ကိုသာ ခွင့်ပြုထားသည်)*။

---

## ၂။ IAM Least Privilege, Secrets & Encryption

- **Zero Static AWS Keys**: Code သို့မဟုတ် `.env` ထဲတွင် `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` ဘယ်တော့မှ မထည့်ပါနှင့် *(GitHub/Docker Image ပေါက်ကြားလျှင် AWS Account တစ်ခုလုံး ခိုးခံရနိုင်သောကြောင့် **ECS Task IAM Role** ဖြင့် ယာယီ Token ကိုသာ အလိုအလျောက် သုံးပါ)*။
- **AWS Secrets Manager**: DB Passwords, Stripe/2C2P Secret Keys, JWT Signing Keys များကို Secrets Manager တွင် သိမ်းပြီး Automatic Rotation ဖွင့်ထားပါ။
- **Encryption at Rest & in Transit**: RDS, EBS, S3, ElastiCache, SQS အားလုံး **KMS Encryption** ဖွင့်ထားပြီး Data ဖြတ်သန်းမှုတိုင်းတွင် **TLS 1.2/1.3** သုံးပါ။

---

## ၃။ E-Commerce PCI-DSS, Webhooks & AI Security

1. **PCI-DSS Scope Minimization (Credit Card Data မသိမ်းခြင်း)**:
   - Credit Card Number, CVV များကို သင့် Backend/RDS ဆီ **လုံးဝ မဖြတ်သန်းစေဘဲ** Stripe Elements / 2C2P Hosted Checkout Tokenization ကို သုံးပါ *(ဘာကြောင့်လဲ? — Card data ကို ကိုယ့် Server ဖြတ်သန်းသိမ်းမိပါက နှစ်စဉ် PCI-DSS Audit ကြေး ဒေါ်လာသောင်းချီ ကုန်ကျပြီး Hack ခံရလျှင် တရားစွဲခံရနိုင်သောကြောင့် ဖြစ်သည်)*။
2. **Payment Webhook Verification**:
   - Raw Request Body Bytes ပေါ်တွင် **HMAC-SHA256** Signature + Timestamp (`< 5 min`) စစ်ပြီး `event_id` Idempotency Table ဖြင့် Duplicate များကို ပယ်ချပါ *(Attacker က ငွေချေပြီးကြောင်း Webhook အတု ပို့ခြင်းနှင့် ၂ ခါ Order တက်ခြင်းမှ ကာကွယ်ရန်)*။
3. **AI / RAG Search Security (`/ai-master`)**:
   - E-Commerce Order Assistant သို့မဟုတ် Internal Staff CMS Search တွင် LLM Prompt ထဲ၌ *"User A ကို User B ရဲ့ Data မပြောနဲ့"* ဟု ရေးမထားပါနှင့် *(Prompt Injection ဖြင့် လှည့်စားခံရနိုင်သောကြောင့် **Vector/SQL Retrieval Query ထဲမှာပဲ `WHERE tenant_id = $1 AND user_id = $2` Pre-filter** ကို မဖြစ်မနေ ထည့်ရပါမည်)*။

👉 **နောက်တစ်ဆင့်**: [Sector 30: AWS Fee & FinOps Mastery (Hidden Cost Traps)](/domain-knowledge/30_aws_finops_cost_optimization_and_billing_traps/) သို့ ဆက်လက်လေ့လာပါ။
