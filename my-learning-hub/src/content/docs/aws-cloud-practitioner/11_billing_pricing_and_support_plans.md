---
title: "Step 11: AWS Billing, Pricing Models, Cost Management & Support Plans"
description: "AWS Free Tier, Pricing Fundamentals, AWS Pricing Calculator, AWS Budgets, Cost Explorer, Cost Anomaly Detection, Trusted Advisor, Consolidated Billing နှင့် AWS Support Plans (Basic to Enterprise) ကို Real-Work FinOps ဥပမာများဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 11: AWS Billing, Pricing Models, Cost Management & Support Plans
### 🔴 Advanced Level — Cloud FinOps နှင့် Enterprise Support Architecture

> **Learning Goal:** CLF-C02 Domain 4 (12%) နှင့် လက်တွေ့ လုပ်ငန်းခွင်တွင် AWS Bill မတက်အောင် ထိန်းချုပ်နည်း (Cost Management Tools)၊ AWS Support Plans ၅ မျိုး ကွာခြားချက်နှင့် Trusted Advisor အသုံးပြုပုံတို့ကို ကျွမ်းကျင်စွာ နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. AWS Pricing Fundamentals & Free Tier

AWS တွင် အဓိက **Pricing Drivers ၃ ခု** ရှိပါသည်-
1. **Compute:** Server/Lambda Run သည့် အချိန်နှင့် Resource (vCPU/RAM)။
2. **Storage:** သိမ်းဆည်းထားသော GB ပမာဏ။
3. **Outbound Data Transfer (Data Egress):**
   - **Data Transfer IN (AWS ထဲသို့ ဝင်ခြင်း):** အမြဲတမ်း **အခမဲ့ ($0)**။
   - **Data Transfer OUT (AWS မှ Internet သို့ ထွက်ခြင်း):** **ပေးရသည်**။
   - **Same-AZ Private IP Transfer:** အခမဲ့ (သို့) Cross-AZ Transfer အနည်းငယ် ပေးရသည်။

### 🎁 AWS Free Tier ၃ မျိုး
1. **Always Free:** ဘယ်တော့မှ မကုန်ဆုံးပါ (ဥပမာ- Lambda 1M requests/month, DynamoDB 25 GB)။
2. **12 Months Free:** Account စဖွင့်ပြီး ပထမ ၁၂ လ (ဥပမာ- EC2 `t2.micro`/`t3.micro` 750 hrs/month, S3 5 GB, RDS 750 hrs)။
3. **Trials:** စတင်အသုံးပြုချိန်မှ ရက် ၃၀ မှ ၆၀ ခန့် အခမဲ့ စမ်းသပ်ခွင့် (ဥပမာ- GuardDuty 30-day trial, Macie 30-day trial)။

---

## 2. Billing & Cost Management Tools (Exam Must-Know!)

| Tool | ဘာအတွက် သုံးသလဲ? (Exam Keyword) | Real-Work Usage |
| :--- | :--- | :--- |
| **AWS Pricing Calculator** | **Estimate Cost BEFORE Deployment** (Project မစမီ ကုန်ကျစရိတ် ကြိုတင် တွက်ချက်ခြင်း)။ | Client အတွက် Proposal တင်ရန် EC2 3 လုံး + RDS 1 လုံး လစဉ် ဘယ်လောက်ကျမလဲ တွက်ပြခြင်း။ |
| **AWS Budgets** | **Set Custom Cost/Usage Thresholds & Alerts** (သတ်မှတ် Budget ကျော်လျှင် Email/SNS Alert ပို့ခြင်း + Auto Action)။ | *"တစ်လ $50 ကျော်သွားရင် (သို့) $50 ကျော်မယ်လို့ Forecast ပြရင် ချက်ချင်း Email ပို့ပါ"* ဟု သတ်မှတ်ခြင်း။ |
| **AWS Cost Explorer** | **Visualize Historical Cost & 12-Month Forecast** (ပြီးခဲ့သော ၁၃ လ ကုန်ကျစရိတ် ခွဲခြမ်းစိတ်ဖြာခြင်း + Savings Plans Recommendations)။ | ဘယ် Service (EC2 vs NAT Gateway vs S3) က ငွေအကုန်ဆုံးလဲ Graph ဖြင့် စစ်ဆေးခြင်း။ |
| **AWS Cost & Usage Report (CUR)** | **Most Detailed Raw Billing CSV/Parquet** (Hour-by-hour, Resource-level အသေးစိတ်ဆုံး Report ကို S3 ထဲ ပို့ပေးခြင်း)။ | FinOps Team မှ Athena/QuickSight ဖြင့် Tag အလိုက် Department Billing တွက်ချက်ခြင်း။ |
| **AWS Cost Anomaly Detection** | **ML-based Unusual Spend Alert** (ပုံမှန်ထက် ထူးခြားစွာ ငွေတက်လာပါက အလိုအလျောက် Alert ပေးခြင်း)။ | Developer တစ်ယောက် မေ့ပြီး GPU EC2 ဖွင့်ထားမိသည်ကို ရက်ပိုင်းအတွင်း ဖမ်းမိခြင်း။ |
| **Cost Allocation Tags** | Resource များတွင် `Env=Prod`, `Team=Backend` စသဖြင့် Tag တပ်ပြီး Department အလိုက် ကုန်ကျစရိတ် ခွဲကြည့်ခြင်း။ | — |
| **AWS Organizations (Consolidated Billing)** | Accounts အားလုံး၏ Bill ကို တစ်စုတည်း ပေးချေခြင်း + **Volume Discounts** (ဥပမာ- Account အားလုံးပေါင်း S3 TB များလာလေ ဈေးပိုသက်သာလေ)။ | — |

---

## 3. AWS Trusted Advisor (Best Practices Inspector)

**AWS Trusted Advisor** သည် သင့် AWS Account ကို စစ်ဆေးပြီး **Checks 5 Categories** ဖြင့် အကြံဉာဏ်များ ပေးသော Tool ဖြစ်သည်-
1. **Cost Optimization** (အသုံးမပြုဘဲ ရပ်နေသော Idle EC2/EBS များ ရှာပေးခြင်း)
2. **Performance**
3. **Security** (S3 Bucket Public ဖြစ်နေခြင်း၊ Root MFA မဖွင့်ထားခြင်း၊ Security Group `0.0.0.0/0` ပွင့်နေခြင်း)
4. **Fault Tolerance** (Multi-AZ မဖြစ်သေးသော RDS များ သတိပေးခြင်း)
5. **Service Quotas (Limits)**

> ⚠️ **Exam Note:** Basic & Developer Support Plans များတွင် Core Security Checks အနည်းငယ်သာ ရရှိပြီး **Business & Enterprise Support Plans** များတွင်သာ Trusted Advisor Full Checks အားလုံးကို ရရှိပါသည်။

---

## 4. AWS Support Plans နှိုင်းယှဉ်ချက် (Exam Favorite!)

| Support Plan | Target Audience | Response Time (Max) | Key Features |
| :--- | :--- | :--- | :--- |
| **Basic** *(Free)* | စမ်းသပ်သုံးစွဲသူများ | No Technical Support (Billing/Account 24/7 only) | Personal Health Dashboard, Core Trusted Advisor checks only |
| **Developer** *($29/mo+)* | Testing / Early Dev | Business hours email (**< 12–24 hrs**) | General guidance, 1 primary contact |
| **Business** *($100/mo+)* | **Production Workloads** | **24/7 Phone, Chat, Email** (Prod System Down: **< 1 hour**) | **Full Trusted Advisor**, Infrastructure Event Management (paid add-on), AWS Support API |
| **Enterprise On-Ramp** *($5,500/mo+)* | Growing Production | Business-critical system down: **< 30 mins** | Pool of TAMs (Technical Account Managers), Concierge Support |
| **Enterprise** *($15,000/mo+)* | Mission-Critical Enterprise | Business-critical system down: **< 15 mins** | **Dedicated TAM (Technical Account Manager)**, Well-Architected & Operational Reviews, Concierge |

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"AWS ပေါ်မှာ App အသစ်မတင်ခင် လစဉ် ကုန်ကျစရိတ် ဘယ်လောက်ရှိမလဲ တွက်ချင်ရင် Cost Explorer သုံးရမလား?"* → **မဟုတ်ပါ!** Deploy မလုပ်မီ ကြိုတွက်ရန် **AWS Pricing Calculator** ကို သုံးရမည်။ Cost Explorer သည် လက်ရှိ/အတိတ် ကုန်ကျစရိတ်ကို ကြည့်ရန် ဖြစ်သည်။
2. **Trap:** *"Production System Down ဖြစ်ရင် 15 minutes အတွင်း Response ရပြီး Dedicated TAM ပါတဲ့ Support Plan က ဘာလဲ?"* → **Enterprise Support Plan**။
3. **Trap:** *"24/7 Technical Support နဲ့ Full Trusted Advisor Checks တွေကို ဈေးအသက်သာဆုံးနဲ့ ရနိုင်တဲ့ Plan က ဘာလဲ?"* → **Business Support Plan**။

### 📝 Practice Checkpoint
1. **Q:** လစဉ် ကုန်ကျစရိတ် $100 မကျော်မီ (80% ရောက်ချိန်တွင်) အလိုအလျောက် Email Notification ပို့ပေးရန် မည်သည့် AWS Service ကို သတ်မှတ်ရမည်နည်း?
   - **A:** **AWS Budgets**။
2. **Q:** S3 Bucket များ Public ဖြစ်နေခြင်းနှင့် အသုံးမပြုသော EBS Volumes များ ရှိနေခြင်းကို အကြံပြုပေးသော Service မှာ အဘယ်နည်း?
   - **A:** **AWS Trusted Advisor**။

---

> ➡️ **Next Step:** ယခုအခါ Cloud Concepts မှ FinOps အထိ အားလုံးကို နားလည်ပြီးဖြစ်သဖြင့် Day 1 မှ Production Launch အထိ လက်တွေ့ Project တစ်ခုလုံးကို [**Step 12: End-to-End Real-Work Production Blueprint**](/aws-cloud-practitioner/12_real_work_end_to_end_blueprint/) တွင် တည်ဆောက်ကြည့်ကြပါစို့!
