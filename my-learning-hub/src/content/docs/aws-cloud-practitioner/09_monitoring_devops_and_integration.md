---
title: "Step 09: Monitoring, IaC, DevOps & App Integration"
description: "Amazon CloudWatch, AWS CloudTrail, X-Ray, CloudFormation, CDK, AWS CodePipeline, SQS, SNS, EventBridge, Step Functions & API Gateway ကို Real-Work CI/CD နှင့် Order Processing Flow ဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 09: Monitoring, IaC, DevOps & App Integration
### 🟡→🔴 Intermediate to Advanced — Observability, Automation & Decoupled Architecture

> **Learning Goal:** System Performance နှင့် Audit Logs များ စောင့်ကြည့်နည်း (`CloudWatch` vs `CloudTrail`)၊ Infrastructure ကို Code ဖြင့် တည်ဆောက်နည်း (`CloudFormation`)၊ CI/CD Pipelines နှင့် Microservices များကို Decouple လုပ်နည်း (`SQS` vs `SNS`) ကို နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. Observability & Governance: CloudWatch vs CloudTrail vs X-Ray

| Service | ဘာကို စောင့်ကြည့်/မှတ်တမ်းတင်သလဲ? (Exam Keyword) | Real-Work Example |
| :--- | :--- | :--- |
| **Amazon CloudWatch** | **Performance Metrics, Logs & Alarms** (CPU %, Memory, Disk, App Logs, Billing Alarms)။ | EC2 CPU Usage 80% ကျော်ပါက Auto Scaling ခေါ်ခြင်း သို့မဟုတ် Slack/Email Alert ပို့ခြင်း။ |
| **AWS CloudTrail** | **Governance, Compliance & API Audit Logs** (*"Who did what, when, and from which IP?"*)။ | မနေ့ညက S3 Bucket ကို မည်သည့် IAM User က ဖျက်လိုက်သနည်းဟု Audit စစ်ဆေးခြင်း။ *(Default 90 days Event History ပါဝင်)*။ |
| **AWS X-Ray** | **Distributed Tracing** for Microservices။ | API Gateway → Lambda → DynamoDB ခေါ်ရာတွင် မည်သည့်အပိုင်းက Latency အနှေးဆုံးဖြစ်နေသလဲ ရှာဖွေခြင်း။ |
| **AWS Health Dashboard** | **AWS Service Health & Account Alerts**။ | Tokyo Region ရှိ EC2 Service တွင် Outage ရှိမရှိနှင့် မိမိ Account Resource Maintenance ရှိမရှိ စစ်ဆေးခြင်း။ |

---

## 2. Infrastructure as Code (IaC) & DevOps CI/CD

### 🏗️ Infrastructure as Code (IaC)
Server များနှင့် VPC များကို Console တွင် Click နှိပ်၍ တည်ဆောက်မည့်အစား **Code (YAML/JSON/TypeScript)** ဖြင့် ရေးသားတည်ဆောက်ခြင်း ဖြစ်သည်။
- **AWS CloudFormation:** YAML/JSON Template ဖြင့် AWS Resources အားလုံးကို တစ်ပြိုင်နက် တည်ဆောက်/ဖျက်သိမ်းခြင်း (Repeatable, Version-controlled, Rollback on error)။
- **AWS CDK (Cloud Development Kit):** TypeScript, Python, Java, C# စသည့် Programming Languages များဖြင့် Infra ရေးပြီး CloudFormation Template သို့ Compile လုပ်ပေးခြင်း။
- **AWS Systems Manager (SSM):** EC2 Instances များကို SSH Port 22 ဖွင့်စရာမလိုဘဲ **Session Manager** ဖြင့် Login ဝင်ခြင်း၊ **Patch Manager** ဖြင့် OS Updates တင်ခြင်း။

### 🚀 AWS Developer & CI/CD Tools
```
[ CodeCommit / GitHub ] ──► [ CodeBuild ] ──► [ CodeDeploy ] ──► [ EC2 / ECS / Lambda ]
         ▲                                                               │
         └──────────────────── [ AWS CodePipeline ] ─────────────────────┘
                               (Orchestrates Everything)
```
- **AWS CodeCommit:** Private Git Repository (GitHub ကဲ့သို့)။
- **AWS CodeBuild:** Source Code ကို Compile လုပ်ပြီး Unit Tests Run ပေးခြင်း (Docker Image Build)။
- **AWS CodeDeploy:** EC2, ECS, Lambda, On-Premises များသို့ Automated Deploy (Blue/Green, Rolling) လုပ်ပေးခြင်း။
- **AWS CodePipeline:** Build → Test → Deploy အဆင့်အားလုံးကို အလိုအလျောက် ချိတ်ဆက်မောင်းနှင်ပေးသော CI/CD Orchestrator။

---

## 3. Application Integration (Decoupling & Event-Driven)

Microservices များ တိုက်ရိုက်ချိတ်ဆက်ထားပါက Service တစ်ခု ပျက်လျှင် တစ်ခုလုံး ရပ်တန့်သွားနိုင်သည်။ ထို့ကြောင့် **Decoupled Architecture** ကို သုံးရသည်။

| Service | Pattern | Real-Work Example |
| :--- | :--- | :--- |
| **Amazon SQS** *(Simple Queue Service)* | **Point-to-Point Queue (Pull Model)** | E-Commerce Checkout Order များကို Queue ထဲ ထည့်ထားပြီး Worker EC2/Lambda က တစ်ခုချင်း ဆွဲယူ Process လုပ်ခြင်း (Traffic spike ခံနိုင်သည်)။ |
| **Amazon SNS** *(Simple Notification Service)* | **Pub/Sub Fan-Out (Push Model)** | Event တစ်ခုဖြစ်သည်နှင့် Email, SMS, Mobile Push, SQS Queues အများအပြားသို့ တစ်ပြိုင်နက် Broadcast ပို့ခြင်း။ |
| **Amazon EventBridge** | **Serverless Event Bus** | AWS Services, SaaS Apps (Stripe, Zendesk) နှင့် Schedule (Cron Jobs) များမှ Event များကို Rule ဖြင့် Route လုပ်ခြင်း။ |
| **AWS Step Functions** | **Visual Serverless Workflow** | Order → Payment → Inventory → Shipping အဆင့်ဆင့်ကို State Machine ဖြင့် Error Handling/Retry ပါဝင်စွာ Orchestrate လုပ်ခြင်း။ |
| **Amazon API Gateway** | **Managed API Front Door** | REST, HTTP နှင့် WebSocket APIs များကို Throttling, Auth, Caching များဖြင့် Lambda/Backend သို့ ချိတ်ဆက်ပေးခြင်း။ |

---

## 4. Real-Work Scenario: Decoupled Order Processing Flow

1. User က **API Gateway** မှတစ်ဆင့် "Place Order" နှိပ်သည်။
2. Order Lambda က **SQS Queue** ထဲသို့ Order Message ထည့်ပြီး User ကို ချက်ချင်း *"Order Received!"* ဟု ပြန်ပြောသည် (User စောင့်စရာမလို)။
3. Backend Worker က SQS မှ Message ကို ယူ၍ Payment & Invoice ပြီးစီးပါက **SNS Topic** သို့ Publish လုပ်သည်။
4. SNS က Customer ထံ Email/SMS ပို့ပေးသလို Warehouse System သို့လည်း တစ်ပြိုင်နက် အကြောင်းကြားပေးသည်။

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"AWS Account ထဲမှာ ဘယ် User က EC2 Instance ကို Terminate လုပ်သွားသလဲ သိချင်ရင် CloudWatch Logs ကို စစ်ရမလား?"* → **မဟုတ်ပါ!** API Call Audit (Who did what?) အတွက် **AWS CloudTrail** ကို စစ်ရပါမည်။
2. **Trap:** *"Production VPC နဲ့ Server တွေကို Dev/Staging Account မှာပါ ပုံစံတူ ထပ်ခါတလဲလဲ အလိုအလျောက် တည်ဆောက်ချင်ရင် ဘာသုံးမလဲ?"* → **AWS CloudFormation**။
3. **Trap:** *"Microservices နှစ်ခုကြား Buffer/Queue ထားပြီး Traffic များချိန်မှာ Request တွေ မပျောက်အောင် ဘာသုံးမလဲ?"* → **Amazon SQS**။

### 📝 Practice Checkpoint
1. **Q:** Message တစ်စောင်ကို Subscribers အများအပြား (Email, SMS, Lambda, SQS) ထံသို့ တစ်ပြိုင်နက် Push ပေးပို့နိုင်သော Pub/Sub Service မှာ အဘယ်နည်း?
   - **A:** **Amazon SNS (Simple Notification Service)**။
2. **Q:** EC2 Instances များသို့ Inbound SSH Port 22 ဖွင့်စရာမလိုဘဲ Secure Browser/CLI Shell ဖြင့် ဝင်ရောက်စီမံနိုင်သော Service မှာ အဘယ်နည်း?
   - **A:** **AWS Systems Manager (Session Manager)**။

---

> ➡️ **Next Step:** Modern Cloud တွင် မရှိမဖြစ်ဖြစ်သော AI/ML, Generative AI (Amazon Bedrock), IoT နှင့် Business Apps များကို [**Step 10: AI/ML, GenAI & Modern Services**](/aws-cloud-practitioner/10_ai_ml_iot_and_modern_services/) တွင် ဆက်လက်လေ့လာပါ။
