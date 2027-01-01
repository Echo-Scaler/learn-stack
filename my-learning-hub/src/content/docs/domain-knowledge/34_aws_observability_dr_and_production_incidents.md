---
title: "34. AWS Observability, Disaster Recovery & Incident Runbooks"
description: "CloudWatch Alarms, OpenTelemetry Tracing, Disaster Recovery (Backup vs Pilot Light vs Warm Standby vs Multi-Region) နှင့် Production Incident Troubleshooting Runbooks (မြန်မာဘာသာ)"
---

> **Production System တစ်ခု တည်ဆောက်ပြီးနောက် Day-2 Operations ဖြစ်သော Monitoring, Alerting, Disaster Recovery (RTO/RPO) နှင့် Server Down ချိန် ချက်ချင်း ဖြေရှင်းနိုင်မည့် Incident Runbooks များကို လေ့လာပါမည်။**

---

## ၁။ Observability & AWS Budgets Setup

1. **Structured JSON Logging**:
   - Container Logs များကို Plain text မထုတ်ဘဲ `{"level":"error","trace_id":"req_9f8a","user_id":"u_1","latency_ms":420,"msg":"..."}` ဟု JSON Format ဖြင့် CloudWatch Logs သို့ ပို့ပါ *(ဘာကြောင့် JSON သုံးရသလဲ? — Error ဖြစ်သည့် User နှင့် Request ID ကို CloudWatch Insights ဖြင့် စက္ကန့်ပိုင်းအတွင်း Search ရှာနိုင်ရန် ဖြစ်သည်; **Retention = 30 days** ထားရန် မမေ့ပါနှင့်)*။
2. **Essential CloudWatch Alarms (4 Golden Signals)**:
   - `ALB HTTPCode_ELB_5XX_Count > 1%` for 2 minutes → PagerDuty/Slack Alert *(User ၁၀၀ မှာ ၁ ယောက်ကျော် 5xx Error တက်နေပြီ)*။
   - `ALB TargetResponseTime (p99) > 800ms` → Investigate slow SQL or downstream API။
   - `RDS CPUUtilization > 80%` or `FreeStorageSpace < 15%`။
   - `SQS ApproximateNumberOfMessagesVisible (DLQ) > 0` → **DLQ (Dead Letter Queue)** *(Retry ၃–၅ ခါ လုပ်သော်လည်း မအောင်မြင်၍ သီးသန့်ခွဲထုတ်ထားသော Queue)* ထဲ Failed webhook/order job ရောက်နေပြီ ဖြစ်၍ ချက်ချင်း စစ်ဆေးရမည်။
3. **AWS Budgets Alert**:
   - Monthly Budget ၏ **50%, 80%, 100%** ရောက်တိုင်း Email/Slack Alert ပို့ထားပါ *(NAT Gateway / DDoS / Accidental GPU instance များကြောင့် ဘေလ်မတရား မတက်ခင် ကြိုသိနိုင်ရန်)*။

---

## ၂။ Disaster Recovery Strategies (RTO vs RPO Trade-Offs)

- **RTO (Recovery Time Objective)**: Server ပျက်သွားပါက **အချိန်ဘယ်လောက်အတွင်း** ပြန်ကောင်းအောင် လုပ်နိုင်ရမည်နည်း?
- **RPO (Recovery Point Objective)**: System ပျက်သွားချိန် **Data ဘယ်လောက်အထိ** ဆုံးရှုံးခံနိုင်သနည်း? (`RPO = 0` ဆိုလျှင် Data တစ်စက်မှ မပျောက်ရ)။

| DR Strategy | RTO (ပြန်ကောင်းချိန်) | RPO (Data ဆုံးရှုံးနိုင်မှု) | Cost | သင့်တော်သော Business |
| :--- | :--- | :--- | :--- | :--- |
| **Backup & Restore** | `Hours` (2–6h) | `Hours` (Last snapshot) | `$` (Lowest) | Internal tools, Small blogs |
| **Pilot Light** *(DB ပဲ Run ထား)* | `15–30 min` | `Seconds–Minutes` | `$$` | Standard SaaS & Mid-size CMS |
| **Warm Standby** *(Scaled-down copy)* | `Minutes` (1–5m) | `Seconds` | `$$$` | Production E-Commerce (`99.95%`) |
| **Multi-Region Active-Active** | `< 1 min` (Auto) | `Near Zero` | `$$$$` | Global Payments, Tier-1 Marketplaces |

- **Minimum Production Baseline**: Multi-AZ RDS (~60s Auto-failover, `RPO = 0`), Automated RDS Snapshots (7–35 days), S3 Versioning + Object Lock (Invoices/Audit logs)။

---

## ၃။ Quick Incident Troubleshooting Runbook (Production တွင် Down လျှင် စစ်ဆေးရန်)

1. **Symptom: Site returning `502 Bad Gateway` / `504 Gateway Timeout`**
   - Check ALB Target Group Health Checks (`/healthz` failing? App `OOMKilled`?).
   - Check ECS Task Stopped Reason (`Exit Code 137` = RAM ပြည့်၍ သေသွားခြင်း → increase memory or offload heavy job to SQS)။
2. **Symptom: Checkout suddenly slow (`p99 > 5s`) + `Too many connections`**
   - Check RDS `DatabaseConnections` & `ReadIOPS` → Enable/verify **RDS Proxy**, check missing DB index or lock contention (`SHOW PROCESSLIST` / `pg_stat_activity`)။
3. **Symptom: Users see old content after CMS Publish**
   - Check `Cache-Control` headers and CloudFront Invalidation status (`Invalidation` triggered by EventBridge?)။
4. **Symptom: AWS Bill spiked overnight**
   - Open **AWS Cost Explorer** (Group by: **Service** & **Usage Type**): Look for `NatGateway-Bytes`, `DataTransfer-Out-Bytes`, or `OpenSearch` OCU spikes။

---

## 🎉 ဂုဏ်ယူပါသည်!

**Domain 5: AWS Cloud & AI Architecture Mastery (Sectors 28–34)** အခန်း (၇) ခန်းလုံးကို အောင်မြင်စွာ လေ့လာပြီးစီးပါပြီ။
