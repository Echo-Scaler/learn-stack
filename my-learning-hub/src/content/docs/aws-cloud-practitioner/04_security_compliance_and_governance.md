---
title: "Step 04: Cloud Security, Encryption, DDoS Protection & Compliance"
description: "AWS KMS, CloudHSM, ACM, Secrets Manager, AWS Shield, WAF, Network Firewall, GuardDuty, Inspector, Macie, Security Hub, Artifact & Config ကို Real-Work Usage များဖြင့် မြန်မာလို အသေးစိတ် ရှင်းလင်းချက်"
---

# Step 04: Cloud Security, Encryption, DDoS Protection & Compliance
### 🟡 Intermediate Level — Defense-in-Depth Security Architecture

> **Learning Goal:** Data Encryption (At Rest & In Transit), Secrets Management, DDoS & Web Attack ကာကွယ်ရေး၊ Automated Threat Detection နှင့် Compliance Audit Services များကို Real-Work ဖြစ်ရပ်များဖြင့် ခွဲခြားတတ်စေရန် ဖြစ်ပါသည်။

---

## 1. Encryption & Secrets Management Services

Data များကို **At Rest (သိမ်းဆည်းထားချိန်)** နှင့် **In Transit (Network မှ ပို့ဆောင်ချိန်)** နှစ်မျိုးလုံးတွင် Encrypt လုပ်ထားရမည်။

| Service | အဓိက လုပ်ဆောင်ချက် | Real-Work Usage |
| :--- | :--- | :--- |
| **AWS KMS (Key Management Service)** | Encryption Keys များကို ဖန်တီးခြင်း၊ Rotate လုပ်ခြင်းနှင့် Manage လုပ်ခြင်း (Multi-tenant HSM)။ | S3 Buckets, EBS Volumes, RDS Databases များကို `KMS Key` ဖြင့် Encrypt လုပ်ခြင်း။ |
| **AWS CloudHSM** | Customer တစ်ဦးတည်းအတွက် **Dedicated Single-tenant Hardware Security Module**။ | ဘဏ်လုပ်ငန်းနှင့် အစိုးရ Regulatory Compliance အရ Dedicated Hardware Key Control လိုအပ်သည့်အခါ။ |
| **AWS Certificate Manager (ACM)** | SSL/TLS Certificates (`HTTPS`) များကို **အခမဲ့ (Free)** ထုတ်ပေးပြီး Auto-renew လုပ်ပေးခြင်း။ | Application Load Balancer (ALB) နှင့် CloudFront ပေါ်တွင် HTTPS ဖွင့်ခြင်း။ |
| **AWS Secrets Manager** | Database Passwords, API Keys များကို လုံခြုံစွာ သိမ်းဆည်းပြီး **Automatic Key Rotation** လုပ်ပေးခြင်း။ | RDS MySQL Password ကို Code ထဲမရေးဘဲ Secrets Manager မှ ခေါ်သုံးပြီး ရက် ၃၀ တစ်ခါ Auto-rotate လုပ်ခြင်း။ |
| **Systems Manager Parameter Store** | Configuration values နှင့် Secrets များကို Hierarchical (`/prod/db/host`) သိမ်းဆည်းခြင်း (Standard tier အခမဲ့)။ | App Environment Variables များကို Auto-rotation မလိုဘဲ စရိတ်သက်သာစွာ သိမ်းဆည်းခြင်း။ |

---

## 2. Network & Web Application Protection (DDoS & Firewall)

```
[ Internet Users / Attackers ]
       │
       ▼
[ AWS Shield ] ─────────► Layer 3/4 DDoS Protection (SYN Flood, UDP Reflection)
       │
       ▼
[ CloudFront / ALB ] ◄─── [ AWS WAF ] (Layer 7 HTTP Filtering: SQLi, XSS, Rate Limit)
       │
       ▼
[ AWS Network Firewall ] ► VPC-level Stateful Deep Packet Inspection
```

| Service | Layer | အဓိက အသုံးဝင်ပုံ |
| :--- | :---: | :--- |
| **AWS Shield Standard** | Layer 3/4 | AWS Customer အားလုံးအတွက် **အလိုအလျောက် + အခမဲ့ (Automatic & Free)** ပါဝင်သော DDoS ကာကွယ်ရေး။ |
| **AWS Shield Advanced** | Layer 3/4/7 | **24/7 AWS Shield Response Team (SRT)**၊ DDoS ကြောင့် တက်လာသော Scaling Cost ကို ပြန်လည်ပေးလျော်သည့် **Cost Protection** ပါဝင်သော Paid Service (တစ်လ $3,000+)။ |
| **AWS WAF (Web Application Firewall)** | Layer 7 (HTTP/S) | **SQL Injection, Cross-Site Scripting (XSS)**, Bot Attacks များနှင့် IP/Geo Blocking များကို CloudFront, ALB, API Gateway တို့တွင် တားဆီးပေးခြင်း။ |
| **AWS Firewall Manager** | Multi-Account | AWS Organizations အတွင်းရှိ Accounts အားလုံး၏ WAF, Shield, Security Groups များကို တစ်နေရာတည်းမှ စီမံခြင်း။ |
| **AWS Network Firewall** | VPC Layer 3-7 | VPC တစ်ခုလုံးအတွက် Stateful Inspection, Domain Filtering နှင့် Intrusion Prevention (IPS) ပေးခြင်း။ |

---

## 3. Threat Detection, Vulnerability Scanning & Compliance

> ⚠️ **CLF-C02 Exam Must-Know:** အောက်ပါ Service ၅ ခု၏ အမည်နှင့် တာဝန်ကို စာမေးပွဲတွင် မကြာခဏ လှည့်ပတ်မေးလေ့ရှိပါသည်။

| Service | ဘာကို စစ်ဆေး/ရှာဖွေသလဲ? (Exam Keyword) | Real-Work Example |
| :--- | :--- | :--- |
| **Amazon GuardDuty** | **Intelligent Threat Detection** (ML သုံးပြီး CloudTrail, VPC Flow Logs, DNS Logs များမှ Anomaly ရှာခြင်း)။ | IAM Credential ခိုးခံရပြီး Cryptocurrency mining EC2 instance များ လျှို့ဝှက်ဖွင့်နေသည်ကို ချက်ချင်း Alert ပေးခြင်း။ |
| **Amazon Inspector** | **Automated Vulnerability Management** (EC2 OS Packages, ECR Container Images, Lambda Functions များရှိ CVE အားနည်းချက် ရှာခြင်း)။ | EC2 Ubuntu server ပေါ်တွင် OpenSSL security patch မတင်ရသေးသည်ကို စစ်ဆေးသတိပေးခြင်း။ |
| **Amazon Macie** | **Sensitive Data Discovery (PII)** in **Amazon S3** using Machine Learning။ | S3 Bucket ထဲတွင် Credit Card နံပါတ်များ၊ နိုင်ငံကူးလက်မှတ်/မှတ်ပုံတင် အချက်အလက် (PII) များ Public ဖြစ်နေသည်ကို ရှာဖွေပေးခြင်း။ |
| **AWS Security Hub** | **Central Security Dashboard** (GuardDuty, Inspector, Macie, Firewall Manager တို့မှ Alerts များကို တစ်နေရာတည်း စုစည်းခြင်း)။ | Security Engineer က နေ့စဉ် Security Score နှင့် Critical Findings များကို Dashboard တစ်ခုတည်းမှ စစ်ဆေးခြင်း။ |
| **Amazon Detective** | **Root Cause Investigation** (Security Incident ဖြစ်ပွားပြီးနောက် ဘာကြောင့်ဖြစ်သလဲ Graph ဖြင့် စုံစမ်းခြင်း)။ | GuardDuty Alert တက်လာပြီးနောက် Attacker ဝင်ရောက်ခဲ့သည့် IP နှင့် API Calls လမ်းကြောင်းကို ခြေရာခံခြင်း။ |
| **AWS Config** | **Resource Configuration Compliance & History** (Resource setting ပြောင်းလဲမှု မှတ်တမ်းနှင့် Rule စစ်ဆေးခြင်း)။ | S3 Bucket တစ်ခု Public ဖြစ်သွားပါက `Noncompliant` ဟု သတိပေးပြီး Auto-remediate လုပ်ခြင်း။ |
| **AWS Artifact** | **Compliance Reports & Agreements** (SOC 1/2/3, ISO 27001, PCI-DSS, HIPAA BAA စာရွက်စာတမ်းများ ဒေါင်းလုဒ်ဆွဲရန်)။ | Client သို့မဟုတ် Auditor က *"AWS Data Center က ISO 27001 ရထားကြောင်း သက်သေပြပါ"* ဟု တောင်းဆိုသည့်အခါ ဒေါင်းလုဒ်ဆွဲပေးခြင်း။ |

---

## 4. Real-Work Scenario: E-Commerce Security Hardening Checklist

1. **HTTPS:** ACM မှ SSL Certificate ယူပြီး ALB တွင် HTTPS (TLS 1.3) ဖွင့်သည်။
2. **Web Attacks:** ALB ရှေ့တွင် **AWS WAF** တပ်ဆင်၍ SQL Injection နှင့် Rate Limiting (တစ်မိနစ်လျှင် IP တစ်ခုမှ Request 1000 ကျော်လျှင် Block) ထည့်ထားသည်။
3. **Database Credentials:** RDS Password ကို **Secrets Manager** ထဲ ထည့်ပြီး ၃၀ ရက်တစ်ခါ Auto-rotate လုပ်သည်။
4. **S3 Sensitive Data:** Customer Invoice PDF များ သိမ်းသော S3 Bucket ကို **KMS** ဖြင့် Encrypt လုပ်ပြီး **Amazon Macie** ဖြင့် PII Leak မဖြစ်အောင် စောင့်ကြည့်သည်။
5. **Threat Monitoring:** Account တစ်ခုလုံးတွင် **GuardDuty** နှင့် **Security Hub** ကို တစ်ချက်တည်းဖြင့် ဖွင့်ထားသည်။

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"SQL Injection နဲ့ Cross-Site Scripting (XSS) ကို ကာကွယ်ချင်ရင် AWS Shield သုံးရမလား?"* → **မဟုတ်ပါ!** SQLi/XSS သည် Layer 7 ဖြစ်သဖြင့် **AWS WAF** ကို သုံးရပါမည်။
2. **Trap:** *"S3 Bucket ထဲမှာ Customer တွေရဲ့ Credit Card/PII Data တွေ မတော်တဆ ပါနေသလား ရှာချင်ရင် ဘာသုံးမလဲ?"* → **Amazon Macie** (Inspector မဟုတ်ပါ)။
3. **Trap:** *"AWS ရဲ့ PCI-DSS သို့မဟုတ် ISO Compliance Certificate ကို ဘယ်က ဒေါင်းလုဒ်ဆွဲမလဲ?"* → **AWS Artifact**။

### 📝 Practice Checkpoint
1. **Q:** EC2 Instances များနှင့် ECR Container Images များတွင် Software Vulnerabilities (CVEs) ရှိမရှိ အလိုအလျောက် Scan ဖတ်ပေးသော Service မှာ အဘယ်နည်း?
   - **A:** **Amazon Inspector**။
2. **Q:** Database Password များကို အလိုအလျောက် Rotate လုပ်ပေးနိုင်ပြီး Encrypted သိမ်းဆည်းပေးသော Service မှာ အဘယ်နည်း?
   - **A:** **AWS Secrets Manager**။

---

> ➡️ **Next Step:** Application များ Run ရန်အတွက် Virtual Servers, Containers နှင့် Serverless Compute Services များကို [**Step 05: Compute Services & Scaling**](/aws-cloud-practitioner/05_compute_services_and_scaling/) တွင် ဆက်လက်လေ့လာပါ။
