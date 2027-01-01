---
title: "30. AWS Fee & FinOps Mastery (Hidden Cost Traps & Optimization)"
description: "AWS ဘေလ် မတရားတက်စေသော Hidden Traps ၇ ခု (NAT Gateway, Egress, OpenSearch, CloudWatch Logs) နှင့် Monthly Bill 60% လျှော့ချနည်း (မြန်မာဘာသာ)"
---

> **AWS တွင် ငွေကုန်ကြေးကျ များစေသော အကြောင်းရင်းမှာ EC2/RDS Instance ဈေးကြီး၍ မဟုတ်ဘဲ "Data Transfer (Egress / NAT Gateway)", "Over-provisioned Managed Services", နှင့် "Forgotten Logs/Snapshots" များကြောင့် ဖြစ်ပါသည်။**

---

## ၁။ AWS Hidden Cost Traps (၇) ခုနှင့် ဖြေရှင်းနည်း

### Trap 1: The NAT Gateway Tax (`$0.045/GB` + `$32/mo` per AZ)
- **ဘာကြောင့် ငွေကုန်သလဲ?**: Private Subnet ထဲရှိ ECS Tasks များက S3 သို့ Images/Backups ပို့ခြင်း၊ ECR မှ Docker Image ဆွဲခြင်းတို့ ပြုလုပ်တိုင်း NAT Gateway ကို ဖြတ်သန်းပါက Data 1 GB လျှင် `$0.045` ကျသင့်သည် *(10 TB ဖြတ်လျှင် NAT Gateway ဖိုးတစ်ခုတည်း `$450` ကျသင့်သွားမည်!)*။
- **Fix**: **VPC Gateway Endpoints for S3 & DynamoDB** ကို ဖွင့်ပါ — **လုံးဝ အခမဲ့ (`$0.00`)** ဖြစ်ပြီး Traffic ကို NAT Gateway မဖြတ်ဘဲ AWS Internal Network မှ တိုက်ရိုက်ပို့ပေးသည်။ Dev/Staging တွင် NAT Gateway 3 ခုအစား 1 ခုသာ ထားပါ။

### Trap 2: ALB / EC2 Direct Egress (`$0.09/GB`) vs CloudFront
- **ဘာကြောင့် ငွေကုန်သလဲ?**: Product Images နှင့် Static Assets များကို ALB/EC2 မှ User ဆီ တိုက်ရိုက်ပို့လျှင် Data Transfer Out 1 GB လျှင် `$0.09` ပေးရသည်။
- **Fix**: **CloudFront CDN** မှတဆင့် ပို့ပါ *(CloudFront တွင် **1 TB/month Free Egress** ပါဝင်ပြီး S3 → CloudFront Data Transfer Fee မှာ `$0.00` ဖြစ်သောကြောင့် Bandwidth ဖိုး အများကြီး သက်သာသည်)*။

### Trap 3: Over-Provisioned AI Vector DB (`$700+/mo` vs `$0`)
- **ဘာကြောင့် ငွေကုန်သလဲ?**: Product/Doc 20,000 ခု (`160,000 vectors`, 1536 dims) အတွက် RAM **0.61 GB** နှင့် Disk **0.72 GB** သာ တကယ်လိုအပ်သော်လည်း Amazon OpenSearch Serverless ကို ဖွင့်မိပါက Minimum OCU Cost ကြောင့် တစ်လ **`$700+`** အလကား ပေးနေရမည်။
- **Fix**: 2 Million Vectors အောက်တွင် OpenSearch မဖွင့်ဘဲ လက်ရှိ **RDS PostgreSQL ထဲတွင် `pgvector` (HNSW Index)** ကို `$0` Extra Infra Cost ဖြင့် သုံးပါ။

### Trap 4: Cross-AZ Data Transfer (`$0.01/GB` each way = `$0.02/GB`)
- **ဘာကြောင့် ငွေကုန်သလဲ?**: ECS Task (AZ-a) က Redis (AZ-b) သို့မဟုတ် RDS Read Replica (AZ-c) ကို မကြာခဏ ခေါ်နေပါက Availability Zone ဖြတ်သန်းခ ၂ ဖက်စလုံး ပေးရသည်။
- **Fix**: High-throughput Read Replicas / ElastiCache Nodes များတွင် **AZ Affinity** (Same-AZ routing) သုံးပါ။

### Trap 5: CloudWatch Logs "Never Expire" Default
- **ဘာကြောင့် ငွေကုန်သလဲ?**: AWS Lambda / ECS Log Groups များသည် Default အားဖြင့် **Never Expire** ဖြစ်နေ၍ နှစ်ကြာလာသည်နှင့် Log Storage Fee (`$0.03/GB/mo` + `$0.50/GB` ingestion) စုပုံလာသည်။
- **Fix**: Log Group တိုင်းတွင် **Retention = 14 or 30 days** သတ်မှတ်ပြီး Production တွင် Debug Logs များကို ပိတ်ထားပါ။

### Trap 6: Idle Dev/Staging Multi-AZ RDS 24/7
- **Fix**: Dev/Staging Environment များကို **Single-AZ** ထားပြီး EventBridge Scheduler + Lambda ဖြင့် ည ၉:၀၀ မှ မနက် ၈:၀၀ အထိ Auto-Stop လုပ်ထားပါ *(အလုပ်မလုပ်တဲ့အချိန် ပိတ်ထားရုံနဲ့ **65% Save** ဖြစ်သည်)*။

### Trap 7: Unattached EBS Volumes, Old Snapshots & Unused Elastic IPs
- EC2 Terminate လုပ်ပြီး ကျန်ခဲ့သော EBS Volumes များနှင့် Unused Elastic IPs (`$0.005/hr`) များကို လစဉ် Cost Explorer ဖြင့် ရှင်းလင်းပါ။

---

## ၂။ Compute & Storage FinOps Levers

1. **AWS Graviton (`arm64`)**: ECS Fargate, EC2 (`t4g`/`c7g`), RDS (`db.t4g`/`db.r6g`), ElastiCache တို့တွင် Intel/AMD (`x86_64`) အစား `arm64` ပြောင်းသုံးရုံဖြင့် **~20% ဈေးသက်သာပြီး Performance ပိုမြန်သည်**။
2. **Fargate Spot + On-Demand Mix**: Stateless Background Workers များကို **Fargate Spot (up to 70% discount)** ဖြင့် တွဲသုံးပါ *(Spot instance က 2 min ကြိုသတိပေးပြီး ပိတ်တတ်သော်လည်း SQS Queue Job များမှာ Retry ပြန်လုပ်နိုင်၍ ဘာမှ မထိခိုက်ပါ)*။
3. **S3 Lifecycle Rules**: Order Invoices နှင့် Old Logs များကို ရက် ၃၀ ကြာလျှင် `S3 Standard-IA`၊ ရက် ၉၀ ကြာလျှင် `S3 Glacier Instant Retrieval` သို့ Auto-move လုပ်ပါ။

---

## ၃။ Before vs After Monthly Bill (50,000 DAU E-Commerce + AI Search)

| Component | Naive Setup (မစဉ်းစားဘဲ ဖွင့်မိပုံ) | Optimized FinOps Setup | Savings |
| :--- | :--- | :--- | :--- |
| **Compute** | 4× `m5.large` EC2 24/7 (`$280/mo`) | **ECS Fargate Graviton + Spot Mix** (`$110/mo`) | **~60%** |
| **NAT & Transfer** | NAT for S3 + ALB Egress (`$180/mo`) | **S3/DynamoDB Gateway Endpoints (`$0`) + CloudFront** (`$35/mo`) | **~80%** |
| **AI Vector Search** | OpenSearch Serverless (`$700/mo`) | **`pgvector` in existing RDS Postgres** (`$0` extra) | **`$700/mo`** |
| **Logs & Storage** | Never Expire Logs + S3 Standard (`$90/mo`) | **30-day Retention + S3 Lifecycle** (`$25/mo`) | **~72%** |

👉 **နောက်တစ်ဆင့်**: [Sector 31: Data Updates, Caching & Flash Sale Concurrency](/domain-knowledge/31_aws_data_updates_caching_and_flash_sale_concurrency/) သို့ ဆက်လက်လေ့လာပါ။
