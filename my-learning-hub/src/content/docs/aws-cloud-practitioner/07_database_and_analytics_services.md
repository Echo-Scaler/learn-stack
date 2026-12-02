---
title: "Step 07: Databases, In-Memory Caching & Analytics Services"
description: "Amazon RDS, Multi-AZ vs Read Replicas, Amazon Aurora, DynamoDB, ElastiCache, Redshift, DocumentDB, Neptune, Athena, Glue, Kinesis, EMR & QuickSight ကို Real-Work E-Commerce ဥပမာများဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 07: Databases, In-Memory Caching & Analytics Services
### 🟡 Intermediate Level — SQL, NoSQL, Caching နှင့် Data Warehousing

> **Learning Goal:** Relational (SQL), Non-Relational (NoSQL), In-Memory Cache, Data Warehouse နှင့် Serverless Analytics Services များကို မည်သည့် Real-Work Problem တွင် မည်သည့် Service သုံးရမည်ကို တိကျစွာ ခွဲခြားတတ်စေရန် ဖြစ်ပါသည်။

---

## 1. Relational Databases (SQL): Amazon RDS & Amazon Aurora

### 🗄️ Amazon RDS (Relational Database Service)
MySQL, PostgreSQL, MariaDB, Oracle, SQL Server နှင့် Db2 တို့ကို AWS က Fully Managed လုပ်ပေးသော Database Service ဖြစ်သည်။ (OS Patching, Automated Backups တို့ကို AWS က တာဝန်ယူသည်)။

#### 🔑 RDS ၏ အရေးကြီးဆုံး Feature ၂ ခု (Exam Favorite!)
1. **Multi-AZ Deployment (High Availability / Disaster Recovery):**
   - Primary DB နှင့် Standby DB (အခြား AZ တွင်) ကို **Synchronous Replication** ဖြင့် ချိတ်ထားသည်။
   - Primary DB ပျက်ကျပါက Standby DB သို့ **Auto-failover (60–120s)** ဖြစ်သွားသည်။ *(Standby DB ကို Read Query များအတွက် တိုက်ရိုက်သုံး၍ မရပါ)*။
2. **Read Replicas (Performance / Read Scaling):**
   - **Asynchronous Replication** ဖြင့် Read-heavy traffic (ဥပမာ- Reporting, Dashboard) များကို ခွဲထုတ်ပေးသည်။ (Same Region သို့မဟုတ် Cross-Region ထားနိုင်သည်)။

### ⚡ Amazon Aurora
- AWS မှ Cloud အတွက် သီးသန့်တည်ဆောက်ထားသော MySQL နှင့် PostgreSQL compatible database ဖြစ်သည်။
- Standard MySQL ထက် **၅ ဆ (5x)**၊ PostgreSQL ထက် **၃ ဆ (3x)** ပိုမြန်သည်။
- Data များကို **AZ ၃ ခုတွင် ၆ စုံ (6 copies across 3 AZs)** အလိုအလျောက် Replicate လုပ်ပေးပြီး Storage 128 TB အထိ Auto-scale ဖြစ်သည်။
- **Aurora Serverless v2:** Traffic မရှိချိန်တွင် Capacity ကို ချက်ချင်း Scale down လုပ်ပေးနိုင်သည်။

---

## 2. NoSQL, Caching & Specialized Databases

| Service | Database Type | အဓိက အားသာချက်နှင့် Real-Work Usage |
| :--- | :--- | :--- |
| **Amazon DynamoDB** | **Serverless NoSQL** (Key-Value & Document) | **Single-digit millisecond latency** (တစ်စက္ကန့်၏ ထောင်ပုံတစ်ပုံအတွင်း မြန်ဆန်)၊ Unlimited Auto-scaling။ *(Shopping Cart, User Sessions, Gaming Leaderboards, IoT)*။ |
| **Amazon ElastiCache** | **In-Memory Cache** (Redis / Memcached) | Database ကို ခဏခဏ မမေးရအောင် RAM ထဲတွင် Data များကို Cache လုပ်ထားခြင်း (**Sub-millisecond latency**)။ *(Session Store, API Response Caching)*။ |
| **Amazon DocumentDB** | **Document DB** | **MongoDB** compatible fully managed database။ |
| **Amazon Neptune** | **Graph Database** | အချင်းချင်း ဆက်နွှယ်မှု ရှုပ်ထွေးသော Data များ (Social Networks, Fraud Detection, Recommendation Engines)။ |
| **Amazon MemoryDB** | **Durable In-Memory DB** | Redis-compatible ဖြစ်ပြီး Multi-AZ Durable storage ပါဝင်သော Primary In-Memory Database။ |

---

## 3. Data Warehousing & Big Data Analytics Services

Transaction Database (OLTP - ဥပမာ RDS) နှင့် ခွဲခြား၍ **စီးပွားရေး ခွဲခြမ်းစိတ်ဖြာမှု (OLAP / Analytics)** အတွက် အောက်ပါ Services များကို သုံးပါသည်-

| Service | ဘာအတွက် သုံးသလဲ? (Exam Keyword) | Real-Work Example |
| :--- | :--- | :--- |
| **Amazon Redshift** | **Petabyte-scale Data Warehouse (OLAP)** | နှစ်ချီစုဆောင်းထားသော Sales, Inventory နှင့် Marketing Data များကို SQL ဖြင့် Complex Analytics တွက်ချက်ခြင်း။ |
| **Amazon Athena** | **Serverless Interactive SQL Query on S3** | Server တည်ဆောက်စရာမလိုဘဲ **S3 Bucket ထဲရှိ CSV/JSON/Parquet ဖိုင်များကို SQL ဖြင့် တိုက်ရိုက် Query** ဖတ်ခြင်း (Scan ဖတ်သည့် Data ပမာဏအလိုက်သာ ပေးရသည်)။ |
| **AWS Glue** | **Serverless ETL (Extract, Transform, Load)** | Raw Data များကို S3 မှ ယူ၍ သန့်စင်ပြောင်းလဲပြီး Redshift သို့မဟုတ် Data Lake ထဲသို့ အလိုအလျောက် ထည့်ပေးခြင်း။ |
| **Amazon Kinesis** | **Real-time Streaming Data** | Stock Market ဈေးနှုန်းများ၊ IoT Sensor data များ၊ Website Clickstream များကို Real-time ဖမ်းယူ Analyze လုပ်ခြင်း။ |
| **Amazon EMR** | **Managed Big Data (Hadoop / Spark)** | Terabytes/Petabytes Data များကို Apache Spark, Hadoop, Hive တို့ဖြင့် Process လုပ်ခြင်း။ |
| **Amazon QuickSight** | **Serverless BI & Visualization Dashboard** | RDS, Redshift, Athena တို့မှ Data များကို Management အတွက် Charts/Graphs Dashboard များအဖြစ် ပြသပေးခြင်း။ |
| **Amazon OpenSearch Service** | **Log Analytics & Full-Text Search** | E-Commerce Search Bar (Keyword Search) နှင့် Application Log Monitoring။ |

---

## 4. Real-Work Scenario: Modern E-Commerce Data Architecture

```
[ E-Commerce App ]
  ├── Order & Payment Transactions (ACID) ──► Amazon Aurora (Multi-AZ)
  ├── Shopping Cart & Session Cache       ──► Amazon ElastiCache (Redis) + DynamoDB
  ├── Product Search Bar                  ──► Amazon OpenSearch
  ├── Real-time Clickstream Events        ──► Amazon Kinesis ──► S3 Data Lake
  └── Monthly CEO Sales Dashboard         ──► AWS Glue (ETL) ──► Redshift ──► QuickSight
```

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"RDS Database မှာ Read Query တွေ များလွန်းလို့ Performance နှေးနေတယ်။ Multi-AZ ဖွင့်ရမလား?"* → **မဟုတ်ပါ!** Performance Read Scaling အတွက် **Read Replicas** ကို သုံးရမည်။ Multi-AZ သည် High Availability (Failover) အတွက်သာ ဖြစ်သည်။
2. **Trap:** *"S3 Bucket ထဲက Log ဖိုင်တွေကို Server မထောင်ဘဲ Standard SQL နဲ့ တိုက်ရိုက် ရှာဖွေစစ်ဆေးချင်ရင် ဘာသုံးမလဲ?"* → **Amazon Athena**။
3. **Trap:** *"Social Network Friends ချိတ်ဆက်မှုနဲ့ Fraud Detection Pattern တွေ ရှာဖို့ ဘယ် Database သုံးမလဲ?"* → **Amazon Neptune (Graph DB)**။

### 📝 Practice Checkpoint
1. **Q:** Microsecond/Sub-millisecond latency ဖြင့် Database Read Load ကို လျှော့ချပေးနိုင်သော In-Memory Caching Service မှာ အဘယ်နည်း?
   - **A:** **Amazon ElastiCache**။
2. **Q:** 11.11 Sale နေ့တွင် Customer သန်းချီ ဝင်ရောက်သည့် Shopping Cart Data များကို Single-digit millisecond latency ဖြင့် Auto-scale လုပ်၍ သိမ်းဆည်းနိုင်သော Serverless NoSQL Database မှာ အဘယ်နည်း?
   - **A:** **Amazon DynamoDB**။

---

> ➡️ **Next Step:** Cloud Resources များကို လုံခြုံစွာ ချိတ်ဆက်ပေးမည့် Network & CDN Architecture ကို [**Step 08: Networking & Content Delivery**](/aws-cloud-practitioner/08_networking_and_content_delivery/) တွင် ဆက်လက်လေ့လာပါ။
