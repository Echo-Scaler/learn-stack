---
title: "Step 06: Storage Services & Data Migration"
description: "Amazon S3, S3 Storage Classes, Lifecycle Policies, Amazon EBS, EFS, FSx, AWS Backup, Storage Gateway, DataSync နှင့် AWS Snow Family ကို Real-Work Usage နှင့် CLI ဥပမာများဖြင့် မြန်မာလို အသေးစိတ် ရှင်းလင်းချက်"
---

# Step 06: Storage Services & Data Migration
### 🟡 Intermediate Level — Object, Block, File Storage နှင့် Petabyte Data Migration

> **Learning Goal:** Object Storage (S3), Block Storage (EBS), File Storage (EFS/FSx) တို့၏ ကွာခြားချက်၊ S3 Storage Classes များဖြင့် ကုန်ကျစရိတ် လျှော့ချနည်းနှင့် On-Premises မှ AWS သို့ Data ရွှေ့ပြောင်းနည်းများကို လက်တွေ့ ဥပမာများဖြင့် နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. Storage အမျိုးအစား ၃ မျိုး နှိုင်းယှဉ်ချက်

| Storage Type | AWS Service | ဘယ်လို အလုပ်လုပ်သလဲ? | Real-Work Usage |
| :--- | :--- | :--- | :--- |
| **Object Storage** | **Amazon S3** | File များကို Object (Key + Value) အဖြစ် Internet/API မှတစ်ဆင့် Unlimited သိမ်းဆည်းခြင်း (OS Mount လုပ်၍မရပါ)။ | Website Images, Videos, Backups, Static Website Hosting, Data Lake။ |
| **Block Storage** | **Amazon EBS** | EC2 Instance တစ်လုံးတွင် Hard Drive (SSD/HDD) အဖြစ် ချိတ်ဆက်သုံးခြင်း (**တစ်ချိန်တည်းတွင် တစ် AZ အတွင်းရှိ EC2 နှင့်သာ ချိတ်နိုင်သည်**)။ | EC2 OS Boot Volume, Database Storage (MySQL/PostgreSQL on EC2)။ |
| **File Storage** | **Amazon EFS / FSx** | Network File System (NFS / SMB) ဖြစ်ပြီး **EC2 Server အများအပြားမှ တစ်ပြိုင်နက် Shared Mount** လုပ်၍ ဖတ်/ရေးနိုင်ခြင်း။ | WordPress Media Uploads Shared Folder, Enterprise Windows File Share (`FSx`)။ |

---

## 2. Amazon S3 (Simple Storage Service) Deep Dive

- **Durability:** **99.999999999% (11 9s)** — Region တစ်ခုအတွင်းရှိ AZ အများအပြား (အနည်းဆုံး ၃ ခု) တွင် Data ကို အလိုအလျောက် Copy သိမ်းထားပေးသည်။
- **Max Object Size:** Single object တစ်ခုလျှင် **5 TB** အထိ သိမ်းနိုင်သည်။
- **Security:** Default အားဖြင့် S3 Bucket အားလုံးသည် **Private (Block Public Access ON)** ဖြစ်သည်။
- **S3 Features:** Versioning (မတော်တဆ ဖျက်မိ/Overwrite ဖြစ်ခြင်းမှ ကာကွယ်ရန်), Cross-Region Replication (CRR), Pre-signed URLs (ယာယီ Download link ထုတ်ပေးရန်), Static Website Hosting။

### 💰 S3 Storage Classes (ကုန်ကျစရိတ် လျှော့ချရေး မဟာဗျူဟာ)

| Storage Class | Retrieval Time | ဈေးနှုန်း | မည်သည့် Data များအတွက် သုံးသလဲ? |
| :--- | :--- | :---: | :--- |
| **S3 Standard** | Milliseconds | 💰💰💰 | နေ့စဉ် မကြာခဏ ဖတ်နေရသော Hot Data (App Images, Active Assets)။ |
| **S3 Intelligent-Tiering** | Milliseconds | 💰💰 + Small fee | Access pattern ခန့်မှန်းမရသော Data များ (AWS က အလိုအလျောက် Tier ရွှေ့ပေးသည်)။ |
| **S3 Standard-IA** *(Infrequent Access)* | Milliseconds | 💰💰 | တစ်လ ၁ ကြိမ်ခန့်သာ ဖတ်သော်လည်း လိုအပ်ချိန်တွင် ချက်ချင်းရလိုသော Data (Backups)။ |
| **S3 One Zone-IA** | Milliseconds | 💰 | AZ ၁ ခုတည်းတွင်သာ သိမ်းသည် (ပြန်ဖန်တီးနိုင်သော Secondary Backups)။ |
| **S3 Glacier Instant Retrieval** | Milliseconds | 💰 | တစ်နှစ် ၁ ကြိမ်ခန့်သာ ဖတ်သော်လည်း ချက်ချင်းပြန်ရလိုသော Medical/News Archives။ |
| **S3 Glacier Flexible Retrieval** | Minutes to Hours | 🪙 | နှစ်ချီသိမ်းထားမည့် Financial/Audit Archives (Retrieval: Expedited 1-5m, Standard 3-5h)။ |
| **S3 Glacier Deep Archive** | **12 to 48 Hours** | 🪙 (အသက်သာဆုံး!) | ၇ နှစ် မှ ၁၀ နှစ်အထိ ဥပဒေအရ သိမ်းထားရမည့် Coldest Compliance Data (~$0.00099/GB)။ |

> 💡 **S3 Lifecycle Policy (Real-Work Automation):**  
> ဥပမာ- User Upload တင်ထားသော Log Files များကို Day 0–30 တွင် `S3 Standard` → Day 30 ကျော်လျှင် `Standard-IA` → Day 90 ကျော်လျှင် `Glacier Deep Archive` → Day 3650 တွင် အလိုအလျောက် Delete လုပ်ခိုင်းခြင်းဖြင့် Storage Bill ကို ၇၀% ကျော် လျှော့ချနိုင်သည်။

---

## 3. Block, File, Backup & Hybrid Data Transfer Services

- **Amazon EBS (Elastic Block Store):**
  - `gp3 / gp2` (General Purpose SSD), `io2 / io1` (Provisioned IOPS SSD - High-speed DBs), `st1 / sc1` (HDD - Big Data/Throughput)။
  - **EBS Snapshots:** Incremental Backup ဖြစ်ပြီး S3 ပေါ်တွင် သိမ်းဆည်းပေးသဖြင့် အခြား AZ သို့မဟုတ် Region သို့ Volume ပြန်ခွဲထုတ်နိုင်သည်။
- **Amazon EFS (Elastic File System):** Linux EC2 Instances များအတွက် Serverless, Auto-scaling NFS Shared Storage (Multi-AZ)။
- **Amazon FSx:**
  - **FSx for Windows File Server:** Windows SMB, NTFS, Active Directory Integration။
  - **FSx for Lustre:** High-Performance Computing (HPC), Machine Learning။
- **AWS Backup:** EC2, EBS, RDS, DynamoDB, EFS တို့၏ Backup များကို တစ်နေရာတည်းမှ Schedule ဆွဲ၍ Manage လုပ်ခြင်း။
- **AWS Storage Gateway:** On-Premises Server များမှ AWS S3 Cloud Storage ကို Local Disk ကဲ့သို့ Hybrid ချိတ်ဆက်သုံးခြင်း (S3 File Gateway, Volume Gateway, Tape Gateway)။
- **AWS DataSync:** On-Premises နှင့် AWS (S3/EFS/FSx) အကြား Network မှတစ်ဆင့် Terabytes Data များကို အမြန်ဆုံး Sync/Migrate လုပ်ခြင်း။
- **AWS Snow Family (Offline Physical Data Transfer):** Internet နှေးသော/မလုံလောက်သော နေရာများမှ Petabytes Data များကို AWS က ပို့ပေးသော Rugged Hardware Device (Snowcone, **Snowball Edge**) ထဲသို့ ထည့်၍ Courier ဖြင့် AWS သို့ ပြန်ပို့ခြင်း။

---

## 4. Real-Work Hands-On: S3 Bucket & Automated Lifecycle Backup (AWS CLI)

```bash
# 1. S3 Bucket အသစ်တစ်ခု Singapore Region တွင် ဖန်တီးခြင်း
aws s3 mb s3://my-company-prod-backups-2026 --region ap-southeast-1

# 2. Versioning ဖွင့်ခြင်း (မတော်တဆ ဖျက်မိခြင်းမှ ကာကွယ်ရန်)
aws s3api put-bucket-versioning \
  --bucket my-company-prod-backups-2026 \
  --versioning-configuration Status=Enabled

# 3. Local Backup Folder ကို S3 သို့ Sync တင်ခြင်း
aws s3 sync ./db-backups s3://my-company-prod-backups-2026/daily/
```

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"EBS Volume တစ်ခုကို AZ-A နဲ့ AZ-B မှာရှိတဲ့ EC2 နှစ်လုံးမှာ တစ်ပြိုင်နက် Mount လုပ်လို့ရသလား?"* → **မရပါ!** EBS သည် Single-AZ ဖြစ်သည်။ Multi-AZ Shared Storage အတွက် **Amazon EFS** ကို သုံးရပါမည်။
2. **Trap:** *"အချက်အလက် 60 TB ကို အင်တာနက် Bandwidth နှေးတဲ့နေရာကနေ AWS S3 ထဲ တစ်ပတ်အတွင်း ရွှေ့ချင်ရင် ဘာသုံးမလဲ?"* → **AWS Snowball Edge**။
3. **Trap:** *"7 နှစ်သိမ်းထားရမယ့် Audit Logs တွေကို ဈေးအသက်သာဆုံးနဲ့ ၁၂ နာရီအတွင်း ပြန်ထုတ်ယူနိုင်တဲ့ Storage Class က ဘာလဲ?"* → **S3 Glacier Deep Archive**။

### 📝 Practice Checkpoint
1. **Q:** Linux EC2 Instances ၁၀ လုံး (Multiple AZs) မှ တစ်ပြိုင်နက် ဖတ်/ရေး ပြုလုပ်နိုင်သော Managed NFS File System မှာ အဘယ်နည်း?
   - **A:** **Amazon EFS (Elastic File System)**။
2. **Q:** S3 Data များ၏ Access Pattern ကို ကြိုတင်မခန့်မှန်းနိုင်ဘဲ ကုန်ကျစရိတ် အလိုအလျောက် သက်သာစေလိုပါက မည်သည့် Storage Class ကို သုံးသင့်သနည်း?
   - **A:** **S3 Intelligent-Tiering**။

---

> ➡️ **Next Step:** Structured Data (SQL), NoSQL, In-Memory Caching နှင့် Big Data Analytics Services များကို [**Step 07: Databases, Caching & Analytics Services**](/aws-cloud-practitioner/07_database_and_analytics_services/) တွင် ဆက်လက်လေ့လာပါ။
