---
title: "Step 08: Networking & Content Delivery (VPC, Route 53, CloudFront)"
description: "Amazon VPC, CIDR, Public/Private Subnets, IGW, NAT Gateway, Security Groups vs NACLs, VPC Peering, Transit Gateway, VPN vs Direct Connect, Route 53 & CloudFront ကို Real-Work 3-Tier Network ဖြင့် မြန်မာလို ရှင်းလင်းချက်"
---

# Step 08: Networking & Content Delivery (VPC, Route 53, CloudFront)
### 🟡 Intermediate Level — Cloud Network Infrastructure နှင့် Global Content Delivery

> **Learning Goal:** AWS ပေါ်တွင် ကိုယ်ပိုင် Isolated Network (VPC) တည်ဆောက်ပုံ၊ Public vs Private Subnets ခွဲခြားပုံ၊ Security Group နှင့် NACL ကွာခြားချက်၊ On-Premises ချိတ်ဆက်မှု (VPN vs Direct Connect) နှင့် Route 53 + CloudFront တို့၏ အလုပ်လုပ်ပုံကို နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. Amazon VPC (Virtual Private Cloud) Architecture

**Amazon VPC** သည် AWS Cloud ပေါ်တွင် သင့်ကုမ္ပဏီတစ်ခုတည်းအတွက် သီးသန့်ကာရံထားသော **Virtual Private Network** ဖြစ်သည်။

```
                              [ Public Internet ]
                                       │
                                       ▼
                        [ Internet Gateway (IGW) ]
                                       │
┌──────────────────────────────────────┼──────────────────────────────────────┐
│ Amazon VPC (10.0.0.0/16)             │                                      │
│                                      ▼                                      │
│ ── PUBLIC SUBNET (10.0.1.0/24) ──────────────────────────────────────────── │
│    [ Application Load Balancer ]     [ NAT Gateway ]                        │
│              │                              ▲                               │
│              ▼ (Only ALB -> EC2)            │ (Outbound OS Updates only)    │
│ ── PRIVATE SUBNET (10.0.2.0/24) ────────────┼────────────────────────────── │
│    [ EC2 App Server ] ──────────────────────┘                               │
│              │                                                              │
│              ▼ (Port 3306 Only from App SG)                                 │
│ ── ISOLATED DB SUBNET (10.0.3.0/24) ─────────────────────────────────────── │
│    [ Amazon RDS MySQL (No Internet Access) ]                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔑 VPC Core Components
- **CIDR Block:** VPC ၏ IP Address အတိုင်းအတာ (ဥပမာ- `10.0.0.0/16` = IP ပေါင်း 65,536 ခု)။
- **Public Subnet:** Route Table တွင် `0.0.0.0/0 -> Internet Gateway (IGW)` ပါဝင်သော Subnet။ *(ALB, NAT Gateway, Bastion Host များ ထားသည်)*။
- **Private Subnet:** Internet မှ တိုက်ရိုက် ဝင်ရောက်၍ မရသော Subnet။ *(App Servers နှင့် Databases များ ထားသည်)*။
- **Internet Gateway (IGW):** Public Subnet နှင့် Internet ကြား ဝင်/ထွက် ဆက်သွယ်ပေးသော တံခါးပေါက်။
- **NAT Gateway:** Private Subnet ထဲရှိ EC2 များ အင်တာနက်မှ **Outbound** Software updates (`apt update`) ဆွဲနိုင်ရန် (သို့သော် Internet မှ Inbound တိုက်ရိုက်ဝင်ခွင့်မရှိစေရန်) Public Subnet တွင် ထားရှိသော Managed Service။
- **VPC Endpoints (PrivateLink):** VPC ထဲမှ **S3 / DynamoDB** (Gateway Endpoint) သို့မဟုတ် အခြား AWS Services (Interface Endpoint) များကို Public Internet မဖြတ်ဘဲ AWS Private Network ဖြင့် လုံခြုံစွာ ချိတ်ဆက်ခြင်း။

---

## 2. Firewall ၂ ထပ်: Security Groups vs Network ACLs (Exam Must-Know!)

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Level** | **Instance Level** (EC2/RDS ကို ကာကွယ်) | **Subnet Level** (Subnet တစ်ခုလုံးကို ကာကွယ်) |
| **State** | **Stateful** (Inbound Allow လုပ်လျှင် Return Outbound ကို အလိုအလျောက် ခွင့်ပြု) | **Stateless** (Inbound ရော Outbound ပါ နှစ်ဖက်လုံး Rule ရေးရသည်) |
| **Rules** | **Allow rules only** (Deny ရေး၍မရပါ) | **Allow and Deny rules** နှစ်မျိုးလုံး ရေးနိုင်သည် |
| **Evaluation** | Rule အားလုံးကို စုပေါင်းစစ်ဆေးသည် | Rule Number အစဉ်အတိုင်း (အငယ်ဆုံးမှ စ၍) စစ်ဆေးသည် |

> 💡 **Real-Work Usage:** မသင်္ကာဖွယ် Attacker IP တစ်ခုကို Subnet တစ်ခုလုံးမှ Block (Explicit Deny) လုပ်လိုပါက **NACL** တွင် Deny Rule ထည့်ရသည်။ ပုံမှန် EC2/RDS Port များ (`443`, `3306`) ဖွင့်ရန် **Security Group** ကို သုံးသည်။

---

## 3. Hybrid Connectivity & Multi-VPC

| Service | ရှင်းလင်းချက် | Real-Work Usage |
| :--- | :--- | :--- |
| **AWS Site-to-Site VPN** | Public Internet ပေါ်မှတစ်ဆင့် Encrypted Tunnel (IPsec) ဖြင့် On-Premises နှင့် VPC ကို ချိတ်ဆက်ခြင်း။ | မိနစ်ပိုင်းအတွင်း စရိတ်သက်သာစွာ Hybrid ချိတ်ဆက်လိုသည့်အခါ။ |
| **AWS Direct Connect (DX)** | On-Premises မှ AWS သို့ **Dedicated Physical Fiber Cable** ဖြင့် တိုက်ရိုက်ချိတ်ဆက်ခြင်း (Internet မဖြတ်ပါ)။ | High Bandwidth (1Gbps–100Gbps), Consistent Low Latency နှင့် Security အမြင့်ဆုံး လိုအပ်သော ဘဏ်/Enterprise များ (တပ်ဆင်ချိန် ရက်သတ္တပတ်/လချီ ကြာသည်)။ |
| **VPC Peering** | VPC ၂ ခုကြား Private IP ဖြင့် တိုက်ရိုက်ချိတ်ဆက်ခြင်း (**Transitive Peering မရပါ** - A↔B, B↔C ဖြစ်သော်လည်း A↔C မရပါ)။ | VPC အနည်းငယ် (၂ ခု ၃ ခု) ကိုသာ ချိတ်ဆက်လိုသည့်အခါ။ |
| **AWS Transit Gateway** | VPC ရာထောင်ချီနှင့် On-Premises VPN/DX များကို ဗဟို Hub Router တစ်ခုတည်းဖြင့် Star Topology ချိတ်ဆက်ခြင်း။ | Enterprise Multi-Account / Multi-VPC Network များ စီမံခန့်ခွဲခြင်း။ |

---

## 4. DNS & Content Delivery: Route 53, CloudFront & Global Accelerator

- **Amazon Route 53:** 100% SLA ရှိသော AWS ၏ Managed DNS Service (Domain Registration, DNS Routing, Health Checks)။
  - **Routing Policies:** Simple, Weighted (A/B Testing), Latency-based, Failover (Primary/DR), Geolocation (နိုင်ငံအလိုက်), Multi-Value Answer။
- **Amazon CloudFront (CDN):** ကမ္ဘာတစ်ဝန်း Edge Locations ၄၀၀+ တွင် Static/Dynamic Content များကို **Cache** လုပ်ပေးပြီး Latency လျှော့ချပေးခြင်း + DDoS Protection (`Shield` + `WAF`) တွဲသုံးနိုင်ခြင်း။
- **AWS Global Accelerator:** User နှင့် အနီးဆုံး Edge Location မှတစ်ဆင့် AWS Global Private Network ကို အသုံးပြုပြီး Non-HTTP (TCP/UDP) Traffic များ (Gaming, VoIP, IoT) ကို Static Anycast IP ၂ ခုဖြင့် အမြန်ဆုံး ပို့ဆောင်ပေးခြင်း။ *(Cache မလုပ်ပါ)*။

---

## 5. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"On-Premises Data Center ကနေ AWS ကို Public Internet မဖြတ်ဘဲ Consistent Latency နဲ့ High Bandwidth ချိတ်ဆက်ချင်ရင် ဘာသုံးမလဲ?"* → **AWS Direct Connect** (Site-to-Site VPN သည် Public Internet ကို ဖြတ်သည်)။
2. **Trap:** *"Specific Malicious IP Address တစ်ခုကို VPC Subnet ထဲ မဝင်အောင် Explicit Deny လုပ်ချင်ရင် ဘာသုံးမလဲ?"* → **Network ACL (NACL)** (Security Group တွင် Deny rule မရှိပါ)။
3. **Trap:** *"S3 Bucket ထဲက Video/Images တွေကို ကမ္ဘာတစ်ဝန်းက User တွေ အမြန်ဆုံး Cache လုပ်ပြီး ကြည့်နိုင်အောင် ဘာသုံးမလဲ?"* → **Amazon CloudFront**။

### 📝 Practice Checkpoint
1. **Q:** Private Subnet ထဲရှိ EC2 Instance များသည် Internet မှ တိုက်ရိုက် ဝင်ခွင့်မပေးဘဲ Outbound software patches များ ဒေါင်းလုဒ်ဆွဲနိုင်ရန် မည်သည့် AWS Component ကို Public Subnet တွင် ထားရှိရမည်နည်း?
   - **A:** **NAT Gateway**။
2. **Q:** Stateful ဖြစ်ပြီး Instance Level တွင် Inbound ခွင့်ပြုရုံဖြင့် Return Outbound Traffic ကို အလိုအလျောက် ခွင့်ပြုပေးသော Virtual Firewall မှာ အဘယ်နည်း?
   - **A:** **Security Group**။

---

> ➡️ **Next Step:** Monitoring, Infrastructure as Code (IaC), CI/CD နှင့် Event-Driven Integration Services များကို [**Step 09: Monitoring, DevOps & App Integration**](/aws-cloud-practitioner/09_monitoring_devops_and_integration/) တွင် ဆက်လက်လေ့လာပါ။
