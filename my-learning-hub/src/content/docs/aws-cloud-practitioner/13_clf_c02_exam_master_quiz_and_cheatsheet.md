---
title: "Step 13: CLF-C02 Exam Cheatsheet & 30-Question Mock Exam"
description: "AWS Certified Cloud Practitioner (CLF-C02) စာမေးပွဲအတွက် Service Mapping Cheatsheet, Exam Traps နှင့် အဖြေရှင်းလင်းချက်အပြည့်အစုံပါဝင်သော မေးခွန်း ၃၀ Mock Exam"
---

# Step 13: CLF-C02 Exam Cheatsheet & 30-Question Mock Exam
### 🏆 Exam Mastery — Final Review & Real Exam Simulation

> **Exam Tip:** AWS Cloud Practitioner (CLF-C02) စာမေးပွဲတွင် မေးခွန်းအများစုသည် **Scenario-based** (*"ကုမ္ပဏီတစ်ခုက X ပြဿနာ ကြုံနေရတယ်၊ ဘယ် AWS Service ကို သုံးသင့်သလဲ?"*) ပုံစံဖြင့် လာပါသည်။ အောက်ပါ Cheatsheet ကို ဖတ်ပြီး မေးခွန်း ၃၀ ကို စမ်းသပ်ဖြေဆိုကြည့်ပါ။

---

## ⚡ "Which AWS Service?" Quick Mapping Cheatsheet

| မေးခွန်းထဲတွင် ပါတတ်သော Keyword | မှန်ကန်သော AWS Service |
| :--- | :--- |
| Physical Data Center Security, Hardware, Virtualization | **AWS Responsibility (Security OF the Cloud)** |
| OS Patching on EC2, Data Encryption, IAM, Security Groups | **Customer Responsibility (Security IN the Cloud)** |
| Temporary credentials for EC2 to access S3 (No hardcoded keys) | **IAM Role** |
| Restrict permissions across all accounts in Organization | **Service Control Policies (SCPs)** |
| Consolidated Billing + Volume Discounts across accounts | **AWS Organizations** |
| DDoS Protection (Free Automatic L3/L4) / Cost Protection (L7) | **AWS Shield Standard / Shield Advanced** |
| SQL Injection, XSS, IP/Geo Block at Layer 7 | **AWS WAF** |
| Intelligent Threat Detection (ML on logs) | **Amazon GuardDuty** |
| Vulnerability Scanning (EC2, ECR, Lambda CVEs) | **Amazon Inspector** |
| Discover Sensitive Data (PII / Credit Cards) in **S3** | **Amazon Macie** |
| Download Compliance Reports (SOC 2, ISO 27001, PCI-DSS) | **AWS Artifact** |
| Track Resource Configuration History & Compliance Rules | **AWS Config** |
| Who made what API call? (Audit Trail) | **AWS CloudTrail** |
| CPU/Memory Metrics, Logs, Alarms | **Amazon CloudWatch** |
| Up to 90% discount, interruptible batch jobs | **EC2 Spot Instances** |
| Up to 72% discount, flexible across EC2/Fargate/Lambda | **Compute Savings Plans** |
| Serverless Event-driven Functions (Max 15 mins) | **AWS Lambda** |
| Serverless Containers (No EC2 management) | **AWS Fargate** |
| Cheapest long-term archive (12–48 hr retrieval) | **S3 Glacier Deep Archive** |
| Offline Petabyte Data Migration Hardware | **AWS Snowball Edge / Snow Family** |
| Serverless SQL Query directly on S3 files | **Amazon Athena** |
| Managed Petabyte Data Warehouse (OLAP) | **Amazon Redshift** |
| Single-digit ms NoSQL Key-Value DB | **Amazon DynamoDB** |
| High Availability (Auto-failover) for RDS | **RDS Multi-AZ** |
| Read Scaling Performance for RDS | **RDS Read Replicas** |
| Dedicated Physical Private Fiber Connection (No Internet) | **AWS Direct Connect** |
| Global Content Caching at Edge Locations | **Amazon CloudFront** |
| Decouple Microservices with Message Queue | **Amazon SQS** |
| Fan-out Pub/Sub Notifications (Email/SMS/Lambda) | **Amazon SNS** |
| Infrastructure as Code (YAML/JSON Templates) | **AWS CloudFormation** |
| Serverless Generative AI Foundation Models | **Amazon Bedrock** |
| Extract Text & Tables from Scanned PDFs/Images | **Amazon Textract** |
| Estimate Cost BEFORE building on AWS | **AWS Pricing Calculator** |
| Set Spending Threshold & Email Alert | **AWS Budgets** |
| 15-min SLA Response + Dedicated TAM | **Enterprise Support Plan** |
| 24/7 Support (<1 hr SLA) + Full Trusted Advisor | **Business Support Plan** |

---

## 📝 CLF-C02 Practice Mock Exam (30 Questions)

### Part A: Cloud Concepts & Well-Architected (Q1 – Q7)

**Q1.** ကုမ္ပဏီတစ်ခုသည် On-Premises Data Center အစား AWS Cloud ကို အသုံးပြုခြင်းဖြင့် ကြိုတင် Hardware ဝယ်ယူရသော စရိတ် (CapEx) ကို ရှောင်ရှားပြီး သုံးသလောက်သာ ပေးချေလိုသည်။ ဤသည်မှာ Cloud Computing ၏ မည်သည့်အားသာချက်နည်း?
- A) Go global in minutes
- B) Trade fixed expense for variable expense
- C) Benefit from massive economies of scale
- D) Increase speed and agility

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — CapEx (Fixed expense) မှ OpEx (Variable expense / Pay-as-you-go) သို့ ပြောင်းလဲခြင်း ဖြစ်ပါသည်။
</details>

**Q2.** AWS Service Model များအနက် OS Patching ကို AWS က တာဝန်ယူပြီး Developer က Application Code ကိုသာ Upload တင်၍ Run နိုင်သော Service မှာ အဘယ်နည်း?
- A) Amazon EC2
- B) AWS Elastic Beanstalk
- C) Amazon VPC
- D) Amazon EBS

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Elastic Beanstalk သည် PaaS ဖြစ်ပြီး OS နှင့် Platform ကို AWS က Manage လုပ်ပေးပါသည်။
</details>

**Q3.** AWS Well-Architected Framework ၏ မည်သည့် Pillar သည် Infrastructure ကို Code အဖြစ် ရေးသားခြင်း (IaC) နှင့် Frequent Small Reversible Changes များ ပြုလုပ်ခြင်းကို အဓိကထားသနည်း?
- A) Reliability
- B) Security
- C) Operational Excellence
- D) Performance Efficiency

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — Operational Excellence သည် Operations as Code နှင့် Continuous Improvement ကို အလေးပေးပါသည်။
</details>

**Q4.** Hardware Rack များကို Customer ၏ On-Premises Data Center အတွင်းသို့ တိုက်ရိုက်တပ်ဆင်၍ AWS APIs များဖြင့် Hybrid Cloud အသုံးပြုနိုင်သော Service မှာ အဘယ်နည်း?
- A) AWS Local Zones
- B) AWS Wavelength
- C) AWS Outposts
- D) AWS Direct Connect

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — AWS Outposts သည် AWS Managed Hardware ကို Customer ၏ On-Premises တွင် လာရောက်တပ်ဆင်ပေးခြင်း ဖြစ်သည်။
</details>

**Q5.** AWS Cloud Adoption Framework (CAF) တွင် ဝန်ထမ်းများအား Cloud Skills သင်တန်းပေးခြင်းနှင့် Organizational Culture ပြောင်းလဲခြင်းတို့သည် မည်သည့် Perspective တွင် ပါဝင်သနည်း?
- A) Governance
- B) People
- C) Business
- D) Operations

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — People Perspective သည် Training, Workforce Transformation နှင့် Culture ကို ကိုင်တွယ်သည်။
</details>

**Q6.** Region တစ်ခုအတွင်းရှိ Data Center တစ်ခု ပျက်စီးသွားသည့်တိုင် Application ဆက်လက် Run နိုင်ရန် မည်သည့် Architecture ကို အနည်းဆုံး အသုံးပြုရမည်နည်း?
- A) Single-AZ with EBS Snapshots
- B) Multi-AZ Deployment
- C) Edge Locations
- D) IAM Roles

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Availability Zone ၂ ခုနှင့်အထက်တွင် ခွဲ၍ Deploy လုပ်ခြင်း (Multi-AZ) ဖြင့် High Availability ရရှိပါသည်။
</details>

**Q7.** AWS Well-Architected Framework ၏ Sustainability Pillar အတွက် Energy Consumption အနည်းဆုံးဖြစ်စေရန် မည်သည့် EC2 Processor အမျိုးအစားကို ရွေးချယ်သင့်သနည်း?
- A) Intel Xeon
- B) AMD EPYC
- C) AWS Graviton (ARM-based)
- D) Dedicated Host

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — AWS Graviton processors များသည် Performance per watt အကောင်းဆုံးဖြစ်ပြီး Carbon footprint လျှော့ချပေးသည်။
</details>

---

### Part B: Security & Compliance (Q8 – Q16)

**Q8.** AWS Shared Responsibility Model အရ Amazon EC2 Instance ပေါ်ရှိ Guest Operating System (Linux/Windows) Security Patching ကို မည်သူက တာဝန်ယူသနည်း?
- A) AWS
- B) Customer
- C) AWS Support
- D) AWS Config

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — EC2 သည် IaaS ဖြစ်သဖြင့် Guest OS Patching သည် Customer ၏ တာဝန် (Security IN the Cloud) ဖြစ်သည်။
</details>

**Q9.** EC2 Instance ပေါ်တွင် Run နေသော Application က S3 Bucket ထဲသို့ ဖိုင်များ Upload တင်ရန် အလုံခြုံဆုံး နည်းလမ်းမှာ အဘယ်နည်း?
- A) Root User Access Key ကို Code ထဲ ထည့်သုံးခြင်း
- B) IAM User Access Key ကို EC2 Environment Variable တွင် ထည့်သုံးခြင်း
- C) IAM Role တစ်ခု ဖန်တီးပြီး EC2 Instance တွင် Attach လုပ်ခြင်း
- D) S3 Bucket ကို Public Write Access ဖွင့်ပေးခြင်း

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — IAM Role သည် Temporary Credentials ကို အသုံးပြုသဖြင့် Hardcoded Keys မလိုဘဲ အလုံခြုံဆုံး ဖြစ်သည်။
</details>

**Q10.** AWS Account ထဲတွင် ပြီးခဲ့သည့်အပတ်က မည်သည့် User သည် S3 Bucket Policy ကို ပြောင်းလဲသွားသနည်းဟု စစ်ဆေးလိုပါက မည်သည့် Service ကို အသုံးပြုရမည်နည်း?
- A) Amazon CloudWatch
- B) AWS CloudTrail
- C) Amazon Inspector
- D) AWS Trusted Advisor

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — AWS CloudTrail သည် Account အတွင်းရှိ API Calls များအားလုံး (Who, What, When, IP) ကို မှတ်တမ်းတင်ပေးသည်။
</details>

**Q11.** Web Application တစ်ခုကို SQL Injection နှင့် Cross-Site Scripting (XSS) တိုက်ခိုက်မှုများမှ ကာကွယ်ရန် မည်သည့် Service ကို အသုံးပြုသင့်သနည်း?
- A) AWS Shield Standard
- B) AWS WAF
- C) Amazon Macie
- D) AWS KMS

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — AWS WAF သည် Layer 7 HTTP/HTTPS traffic များကို စစ်ဆေးပြီး SQLi, XSS နှင့် Bot attacks များကို ကာကွယ်ပေးသည်။
</details>

**Q12.** Amazon S3 Bucket များအတွင်း Credit Card နံပါတ်များနှင့် ကိုယ်ရေးအချက်အလက် (PII) များ မတော်တဆ သိမ်းဆည်းထားမိခြင်း ရှိမရှိ Machine Learning ဖြင့် ရှာဖွေပေးသော Service မှာ အဘယ်နည်း?
- A) Amazon GuardDuty
- B) Amazon Inspector
- C) Amazon Macie
- D) AWS Secrets Manager

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — Amazon Macie သည် S3 Bucket များထဲရှိ Sensitive Data (PII) များကို ML ဖြင့် ရှာဖွေကာကွယ်ပေးသည်။
</details>

**Q13.** Auditor တစ်ဦးက AWS Data Centers များ၏ ISO 27001 နှင့် SOC 2 Compliance Reports များကို တောင်းဆိုပါက မည်သည့် Service မှ ဒေါင်းလုဒ်ဆွဲပေးရမည်နည်း?
- A) AWS Config
- B) AWS Artifact
- C) AWS Security Hub
- D) Amazon Detective

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — AWS Artifact သည် Compliance Reports နှင့် Agreements များကို Self-service ဒေါင်းလုဒ်ဆွဲနိုင်သော နေရာဖြစ်သည်။
</details>

**Q14.** AWS Organizations အတွင်းရှိ Member Accounts များအားလုံးတွင် `us-east-1` မှလွဲ၍ အခြား Regions များ၌ EC2 ဖွင့်ခွင့်မပြုရန် မည်သည့် Feature ဖြင့် ကန့်သတ်နိုင်သနည်း?
- A) IAM Group Policy
- B) Service Control Policies (SCPs)
- C) Security Groups
- D) Network ACLs

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — SCPs သည် AWS Organizations အဆင့်တွင် Account များအားလုံးအတွက် Guardrails သတ်မှတ်ပေးသည်။
</details>

**Q15.** EC2 Instances များနှင့် Amazon ECR Container Images များတွင် Software Vulnerabilities (CVEs) ရှိမရှိ အလိုအလျောက် Scan ဖတ်ပေးသော Service မှာ အဘယ်နည်း?
- A) Amazon Inspector
- B) Amazon GuardDuty
- C) AWS Shield
- D) AWS KMS

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: A</strong> — Amazon Inspector သည် EC2, ECR နှင့် Lambda များတွင် CVE Vulnerability Scan လုပ်ပေးသည်။
</details>

**Q16.** Application Load Balancer (ALB) တွင် HTTPS ဖွင့်ရန် SSL/TLS Certificate များကို အခမဲ့ ထုတ်ပေးပြီး Auto-renew လုပ်ပေးသော Service မှာ အဘယ်နည်း?
- A) AWS Secrets Manager
- B) AWS Certificate Manager (ACM)
- C) AWS CloudHSM
- D) AWS IAM

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — ACM သည် Public SSL/TLS Certificates များကို အခမဲ့ ထုတ်ပေးပြီး Auto-renew လုပ်ပေးသည်။
</details>

---

### Part C: Cloud Technology & Services (Q17 – Q25)

**Q17.** ညဘက်တွင် Image Processing Batch Job များ Run ရန် လိုအပ်ပြီး အကယ်၍ Process ပြတ်တောက်သွားပါက ပြန်စနိုင်သော Workload အတွက် ဈေးအသက်သာဆုံး EC2 Purchasing Option မှာ အဘယ်နည်း?
- A) On-Demand Instances
- B) Reserved Instances
- C) Spot Instances
- D) Dedicated Hosts

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — Spot Instances သည် On-Demand ထက် 90% အထိ ဈေးသက်သာပြီး Fault-tolerant Batch jobs များအတွက် အကောင်းဆုံး ဖြစ်သည်။
</details>

**Q18.** Server များကို Manage လုပ်စရာမလိုဘဲ Docker Containers များကို AWS ပေါ်တွင် Serverless အနေဖြင့် Run နိုင်သော Compute Engine မှာ အဘယ်နည်း?
- A) Amazon EC2
- B) AWS Fargate
- C) AWS Elastic Beanstalk
- D) Amazon Lightsail

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — AWS Fargate သည် ECS/EKS အတွက် Serverless Container Compute ဖြစ်သည်။
</details>

**Q19.** ဥပဒေအရ ၁၀ နှစ်ကြာ သိမ်းဆည်းထားရမည့် Financial Archive Data များ (တစ်နှစ်မှ ၁ ကြိမ်ပင် ဖွင့်ကြည့်ရန် မလိုဘဲ ၁၂-၄၈ နာရီအတွင်း ပြန်ထုတ်ယူနိုင်လျှင် ရသည်) အတွက် ဈေးအသက်သာဆုံး S3 Storage Class မှာ အဘယ်နည်း?
- A) S3 Standard-IA
- B) S3 Intelligent-Tiering
- C) S3 Glacier Instant Retrieval
- D) S3 Glacier Deep Archive

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: D</strong> — S3 Glacier Deep Archive သည် AWS တွင် ဈေးအသက်သာဆုံး Long-term Archive Storage Class ဖြစ်သည်။
</details>

**Q20.** အင်တာနက် Connection နှေးကွေးသော နေရာမှ Data 80 TB ကို AWS S3 သို့ အမြန်ဆုံးနှင့် အလုံခြုံဆုံး ရွှေ့ပြောင်းလိုပါက မည်သည့် Service ကို သုံးသင့်သနည်း?
- A) AWS DataSync
- B) AWS Snowball Edge
- C) AWS Direct Connect
- D) S3 Transfer Acceleration

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Bandwidth နှေးသော နေရာများမှ 10s of Terabytes ကို ရွှေ့ပြောင်းရန် Physical Device ဖြစ်သော Snowball Edge ကို သုံးရသည်။
</details>

**Q21.** Amazon RDS Database တွင် Read-heavy Reporting Queries များ များပြားလာသဖြင့် Primary Database Performance မကျစေရန် မည်သည့် Feature ကို ဖွင့်သင့်သနည်း?
- A) RDS Multi-AZ
- B) RDS Read Replicas
- C) Amazon Redshift
- D) Amazon ElastiCache

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Read Replicas သည် Read traffic များကို ခွဲထုတ်ပေးပြီး Performance Scaling လုပ်ပေးသည်။ (Multi-AZ သည် Failover HA အတွက်သာ)။
</details>

**Q22.** Server ထောင်စရာမလိုဘဲ Amazon S3 Bucket ထဲရှိ CSV/Parquet Log ဖိုင်များကို Standard SQL ဖြင့် တိုက်ရိုက် Query ဖတ်နိုင်သော Serverless Service မှာ အဘယ်နည်း?
- A) Amazon Redshift
- B) Amazon Athena
- C) Amazon RDS
- D) Amazon EMR

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Amazon Athena သည် S3 ပေါ်ရှိ Data များကို Serverless SQL ဖြင့် တိုက်ရိုက် Query ဖတ်နိုင်သည်။
</details>

**Q23.** VPC Subnet တစ်ခုလုံးသို့ ဝင်ရောက်လာသော မသင်္ကာဖွယ် IP Address တစ်ခုကို Explicit Deny Rule ရေး၍ ပိတ်ဆို့လိုပါက မည်သည့် Component ကို သုံးရမည်နည်း?
- A) Security Group
- B) Network ACL (NACL)
- C) Internet Gateway
- D) Route Table

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — NACL သည် Stateless Subnet Firewall ဖြစ်ပြီး Allow ရော Deny rules ပါ ရေးသားနိုင်သည်။ (Security Group တွင် Deny မရှိပါ)။
</details>

**Q24.** Microservices ၂ ခုအကြား Decouple လုပ်၍ Traffic များချိန်တွင် Message များ မပျောက်စေရန် Queue အဖြစ် ကြားခံထားရှိလိုပါက မည်သည့် Service ကို သုံးသင့်သနည်း?
- A) Amazon SNS
- B) Amazon SQS
- C) Amazon SES
- D) AWS Step Functions

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Amazon SQS သည် Point-to-Point Message Queue Service ဖြစ်ပြီး Microservices များကို Decouple လုပ်ပေးသည်။
</details>

**Q25.** Scanned PDF Invoices များနှင့် ID Card ဓာတ်ပုံများမှ စာသားနှင့် Table အချက်အလက်များကို အလိုအလျောက် Extract လုပ်ယူလိုပါက မည်သည့် AI Service ကို သုံးသင့်သနည်း?
- A) Amazon Rekognition
- B) Amazon Textract
- C) Amazon Comprehend
- D) Amazon Polly

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Amazon Textract သည် Scanned Documents များမှ Text, Forms နှင့် Tables များကို OCR ဖြင့် Extract လုပ်ပေးသည်။
</details>

---

### Part D: Billing, Pricing & Support Plans (Q26 – Q30)

**Q26.** AWS ပေါ်သို့ Infrastructure မတင်မီ Architecture အသစ်တစ်ခု၏ လစဉ်ကုန်ကျစရိတ်ကို ကြိုတင်တွက်ချက်ကြည့်လိုပါက မည်သည့် Tool ကို သုံးရမည်နည်း?
- A) AWS Cost Explorer
- B) AWS Budgets
- C) AWS Pricing Calculator
- D) AWS Cost & Usage Report

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — Deploy မလုပ်မီ Estimate တွက်ချက်ရန် AWS Pricing Calculator ကို သုံးရသည်။
</details>

**Q27.** AWS Account တွင် လစဉ်သုံးစွဲမှု $100 ၏ 80% သို့ ရောက်ရှိပါက အလိုအလျောက် Email Notification ပို့ပေးရန် မည်သည့် Service ကို Configure လုပ်ရမည်နည်း?
- A) AWS Budgets
- B) AWS Trusted Advisor
- C) AWS Organizations
- D) AWS Cost Explorer

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: A</strong> — AWS Budgets သည် Thresholds သတ်မှတ်၍ Alert ပေးနိုင်သည်။
</details>

**Q28.** 24/7 Technical Support (Phone/Chat/Email) နှင့် Production System Down ဖြစ်ပါက ၁ နာရီအတွင်း Response ရရှိပြီး Full Trusted Advisor Checks ပါဝင်သော ဈေးအသက်သာဆုံး Support Plan မှာ အဘယ်နည်း?
- A) Basic
- B) Developer
- C) Business
- D) Enterprise

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: C</strong> — Business Support Plan သည် 24/7 Support, <1 hr Production Down SLA နှင့် Full Trusted Advisor ပါဝင်သော အသက်သာဆုံး Plan ဖြစ်သည်။
</details>

**Q29.** Dedicated Technical Account Manager (TAM) နှင့် Business-Critical System Down ဖြစ်ပါက ၁၅ မိနစ်အတွင်း Response ရရှိသော Support Plan မှာ အဘယ်နည်း?
- A) Developer
- B) Business
- C) Enterprise On-Ramp
- D) Enterprise

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: D</strong> — Enterprise Support Plan တွင် Dedicated TAM နှင့် 15-minute SLA ပါဝင်ပါသည်။
</details>

**Q30.** AWS Data Transfer Pricing အရ အောက်ပါတို့အနက် မည်သည့် Data Transfer သည် အမြဲတမ်း အခမဲ့ ($0) ဖြစ်သနည်း?
- A) Data Transfer OUT from EC2 to the Internet
- B) Data Transfer IN from the Internet to AWS
- C) Data Transfer OUT from S3 to the Internet
- D) Cross-Region Data Transfer

<details>
<summary>✅ အဖြေနှင့် ရှင်းလင်းချက် ကြည့်ရန်</summary>
<strong>Answer: B</strong> — Internet မှ AWS Cloud ထဲသို့ ဝင်ရောက်သော Data Transfer IN (Ingress) သည် အမြဲတမ်း အခမဲ့ ဖြစ်ပါသည်။
</details>

---

## 🎉 ဂုဏ်ယူပါတယ်!
သင်သည် **AWS Cloud Practitioner (CLF-C02) Complete Master Blueprint** ၏ Step 01 မှ Step 13 အထိ အားလုံးကို ပြီးမြောက်အောင်မြင်စွာ လေ့လာပြီးဖြစ်ပါသည်။
- **Next Career Step:** [**All in One Feature of SAA (Solutions Architect Associate)**](/aws-saa/00_overview/) သို့မဟုတ် [**AWS Cloud & DevOps Master Real Labs**](/aws/00_overview/) သို့ ဆက်လက်တက်လှမ်းနိုင်ပါပြီ!
