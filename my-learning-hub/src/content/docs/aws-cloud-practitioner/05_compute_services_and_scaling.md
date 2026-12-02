---
title: "Step 05: Compute Services, Load Balancing & Auto Scaling"
description: "Amazon EC2, Instance Families, Purchasing Options (On-Demand, RI, Savings Plans, Spot), Auto Scaling, ELB (ALB/NLB/GWLB), AWS Lambda, ECS, EKS, Fargate, Elastic Beanstalk & Lightsail ကို Real-Work Usage များဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 05: Compute Services, Load Balancing & Auto Scaling
### 🟡 Intermediate Level — Server, Container နှင့် Serverless Compute ရွေးချယ်အသုံးချနည်း

> **Learning Goal:** AWS ပေါ်တွင် Code များကို Run ရန် Compute Services များ (EC2, Containers, Serverless, PaaS) ၏ ကွာခြားချက်၊ EC2 ဈေးနှုန်းသက်သာစေမည့် Purchasing Options များနှင့် High Availability ရရှိစေမည့် ELB + Auto Scaling ကို နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. Amazon EC2 (Elastic Compute Cloud)

**Amazon EC2** သည် AWS ၏ အဓိက Virtual Server (IaaS) ဝန်ဆောင်မှု ဖြစ်သည်။

### 🧩 EC2 အဓိက အစိတ်အပိုင်းများ
- **AMI (Amazon Machine Image):** OS (Amazon Linux 2023, Ubuntu, Windows) နှင့် Pre-installed software များပါသော Server Template။
- **EC2 User Data:** Instance စတင် Boot တက်ချိန်တွင် ၁ ကြိမ်တည်း အလိုအလျောက် Run ပေးသော Bootstrap Script (ဥပမာ- Nginx/Docker install လုပ်ခြင်း)။
- **Instance Families (အသုံးပြုမှုအလိုက် အမျိုးအစားများ):**
  - `T` / `M` (**General Purpose**): Web servers, Microservices (CPU နှင့် Memory မျှတသည်)။
  - `C` (**Compute Optimized**): High-performance web servers, Video encoding, Gaming (CPU အားကောင်းသည်)။
  - `R` / `X` (**Memory Optimized**): In-memory databases (Redis), Big Data analytics (RAM များသည်)။
  - `I` / `D` (**Storage Optimized**): High IOPS NoSQL DBs, Data warehousing။
  - `P` / `G` (**Accelerated Computing**): Machine Learning, AI Training, 3D Graphics (GPU ပါဝင်သည်)။

### 💰 EC2 Purchasing Options (စာမေးပွဲနှင့် FinOps အတွက် အလွန်အရေးကြီး!)

| Option | Discount | Commitment | မည်သည့် Workload တွင် သုံးသင့်သနည်း? |
| :--- | :---: | :---: | :--- |
| **On-Demand** | 0% (Full Price) | No commitment (စက္ကန့်/နာရီအလိုက်) | စမ်းသပ်ဆဲ Apps၊ ခန့်မှန်းမရသော Short-term workloads။ |
| **Savings Plans** | **72% ထိ** | 1 နှစ် (သို့) 3 နှစ် ($/hour Spend commitment) | **အသင့်တော်ဆုံး!** EC2, Fargate, Lambda တို့ကို 24/7 Run မည့် Production workloads များ (Instance Family ပြောင်းနိုင်သည်)။ |
| **Reserved Instances (RI)** | **72% ထိ** | 1 နှစ် (သို့) 3 နှစ် (Instance type fix) | Steady-state 24/7 workloads (Standard RI vs Convertible RI)။ |
| **Spot Instances** | **90% ထိ** | No commitment (AWS က ၂ မိနစ်ကြိုသတိပေးပြီး ပြန်သိမ်းနိုင်) | Fault-tolerant & Flexible jobs: Batch processing, Image rendering, CI/CD runners။ *(Database/Web primary အတွက် မသုံးရ!)* |
| **Dedicated Hosts** | — | Physical Server တစ်လုံးလုံး ငှားခြင်း | Per-socket/core Software Licenses (Oracle, SQL Server) နှင့် Strict Compliance များ။ |

---

## 2. High Availability: ELB & Auto Scaling Group (ASG)

Server တစ်လုံးတည်းဖြင့် Production Run ပါက ထို Server ပျက်သွားလျှင် Website Down သွားမည်။ ထို့ကြောင့် **ELB + Auto Scaling** ကို တွဲသုံးရသည်။

```
                  [ Internet Users ]
                          │
                          ▼
        [ Application Load Balancer (ALB) ]  (Health Check + HTTPS Termination)
              /                         \
             ▼                           ▼
   +-------------------+       +-------------------+
   |  AZ-A (Public/Pvt)|       |  AZ-B (Public/Pvt)|
   |   [ EC2 Web 1 ]   |       |   [ EC2 Web 2 ]   |  <── Auto Scaling Group (Min:2, Max:10)
   +-------------------+       +-------------------+      (CPU > 70% ဖြစ်လျှင် EC2 အသစ်တိုး)
```

- **Elastic Load Balancing (ELB):** ဝင်လာသော Traffic များကို Healthy ဖြစ်သော EC2 Instances များသို့ မျှဝေပေးသည်။
  - **ALB (Application Load Balancer):** Layer 7 (HTTP/HTTPS), URL Path routing (`/api`, `/images`) အတွက် သုံးသည်။
  - **NLB (Network Load Balancer):** Layer 4 (TCP/UDP), Ultra-high performance & Static IP လိုအပ်သည့်အခါ သုံးသည်။
  - **GWLB (Gateway Load Balancer):** Layer 3, Third-party Firewalls/Intrusion Detection Systems များ ချိတ်ဆက်ရန် သုံးသည်။
- **EC2 Auto Scaling Group (ASG):** CPU usage သို့မဟုတ် Request count ပေါ်မူတည်၍ EC2 Instances များကို အလိုအလျောက် တိုးပေးခြင်း (**Scale Out**) နှင့် လျှော့ပေးခြင်း (**Scale In**) ပြုလုပ်သည်။

---

## 3. Containers & Serverless Compute

| Service | အမျိုးအစား | ရှင်းလင်းချက်နှင့် Real-Work Usage |
| :--- | :--- | :--- |
| **AWS Lambda** | **Serverless (FaaS)** | Server လုံးဝ စီမံစရာမလိုဘဲ Code Function တင်ရုံဖြင့် Event (API Call, S3 Upload) တစ်ခုလာတိုင်း Run ပေးသည်။ **Max execution time = 15 minutes**။ Run သည့် Millisecond အလိုက်သာ ငွေပေးရသည်။ |
| **Amazon ECS** | **Container Orchestration** | AWS ၏ ကိုယ်ပိုင် Docker Container Management ဝန်ဆောင်မှု (Control plane အခမဲ့)။ |
| **Amazon EKS** | **Managed Kubernetes** | Open-source Kubernetes (K8s) ကို AWS ပေါ်တွင် Manage လုပ်ပေးခြင်း (Multi-cloud/K8s standard လိုအပ်သော Enterprise များအတွက်)။ |
| **AWS Fargate** | **Serverless Containers** | ECS/EKS အတွက် EC2 Server များ Manage လုပ်စရာမလိုဘဲ Container တစ်ခုချင်းစီကို Serverless အနေဖြင့် Run ပေးခြင်း။ |
| **AWS Elastic Beanstalk** | **PaaS** | Developer က Code (PHP, Node, Java, Python) ကို Zip တင်လိုက်ရုံဖြင့် EC2, ELB, ASG, RDS များကို AWS က အလိုအလျောက် တည်ဆောက်ပေးခြင်း။ *(Infra resource ဖိုးသာ ပေးရပြီး Beanstalk ကိုယ်တိုင်က Free)*။ |
| **Amazon Lightsail** | **Simple VPS** | Fixed monthly price ($3.50/month မှစ၍) ဖြင့် WordPress, Simple Web App များကို လွယ်ကူစွာ တင်နိုင်သော Service။ |
| **AWS Batch** | **Batch Computing** | Batch jobs ထောင်ပေါင်းများစွာကို Queue ဖြင့် စီမံပြီး EC2/Spot Instances များပေါ်တွင် အလိုအလျောက် Run ပေးခြင်း။ |

---

## 4. Real-Work Decision Guide & CLI Example

### 🤔 ဘယ် Compute Service ကို ရွေးမလဲ?
- **Simple WordPress / Blog (Fixed Budget):** → **Amazon Lightsail**
- **Web App (Code တင်ရုံဖြင့် Infra Auto-setup လိုချင်):** → **AWS Elastic Beanstalk**
- **Event-driven API / Image Resize (< 15 mins):** → **AWS Lambda**
- **Microservices with Docker (No Server Management):** → **Amazon ECS + AWS Fargate**
- **Legacy App / Full OS Control / 24-Hour Heavy Job:** → **Amazon EC2**

### 💻 Real-Work CLI: User Data ဖြင့် Nginx Web Server တစ်လုံး ချက်ချင်း Launch လုပ်ခြင်း
```bash
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --count 1 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --user-data '#!/bin/bash
    yum update -y
    yum install -y nginx
    systemctl start nginx
    systemctl enable nginx'
```

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"Batch processing job တစ်ခုက အချိန်မရွေး ခဏရပ်ပြီး ပြန်စလို့ရတယ်၊ ကုန်ကျစရိတ် အသက်သာဆုံး ဘာသုံးမလဲ?"* → **EC2 Spot Instances** (၉၀% ထိ သက်သာ)။
2. **Trap:** *"Server Manage လုပ်စရာမလိုဘဲ Docker Containers တွေ Run ချင်ရင် ဘာသုံးမလဲ?"* → **AWS Fargate**။
3. **Trap:** *"Code ကို ၂ နာရီကြာ Continuous Run ရမယ့် Workload ကို AWS Lambda နဲ့ Run လို့ရမလား?"* → **မရပါ!** Lambda ၏ အမြင့်ဆုံး Execution Time မှာ **၁၅ မိနစ် (15 minutes)** သာ ဖြစ်သည်။

### 📝 Practice Checkpoint
1. **Q:** ၁ နှစ် သို့မဟုတ် ၃ နှစ် Commitment ပေး၍ EC2, Fargate နှင့် Lambda တို့တွင် အသုံးပြုနိုင်သော Flexible Discount Plan မှာ အဘယ်နည်း?
   - **A:** **Compute Savings Plans**။
2. **Q:** HTTP/HTTPS Traffic များကို URL Path (`/orders`, `/products`) အလိုက် EC2 Target Groups များသို့ ခွဲဝေပေးနိုင်သော Load Balancer မှာ အဘယ်နည်း?
   - **A:** **Application Load Balancer (ALB)**။

---

> ➡️ **Next Step:** File များ၊ Database Disk များနှင့် Archive Data များ သိမ်းဆည်းရန် [**Step 06: Storage Services & Data Transfer**](/aws-cloud-practitioner/06_storage_services_and_data_transfer/) ကို ဆက်လက်လေ့လာပါ။
