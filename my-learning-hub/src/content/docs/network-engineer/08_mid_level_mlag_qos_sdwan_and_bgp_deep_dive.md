---
title: "08. Mid-Level Extras: MLAG/Stacking, QoS, BGP, SD-WAN & IPAM/RFO"
description: "Mid-Level / Data Center / ISP Network Engineer များအတွက် Switch Stacking & MLAG/vPC, QoS (DSCP/VoIP), BGP Path Attributes, SD-WAN နှင့် IPAM/RFO တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ Usage, Why, When, Advantages နှင့် Real-Work Issue & Answer ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Junior မှ Mid-Level / Senior Network Engineer, Data Center, သို့မဟုတ် ISP/Multi-Site WAN Engineer ရာထူးများအတွက် မဖြစ်မနေ သိထားသင့်သော MLAG/vPC, QoS, BGP Path Selection, SD-WAN နှင့် IPAM/RFO တို့ကို လက်တွေ့ ဥပမာများဖြင့် အသေးစိတ် လေ့လာပါမည်။**

---

## 🏗️ ၁။ Switch Stacking & MLAG / vPC (Cross-Switch LACP Redundancy)

### 📖 ဘာလဲ? ဘာကြောင့် သုံးတာလဲ? (Detailed Beginner-Friendly Explanation)
```mermaid
flowchart LR
    ASW["Access Switch / Server (LACP)"] -->|"Cable 1 (Active)"| CoreA["Core-A (MLAG / vPC Peer 1)"]
    ASW -->|"Cable 2 (Active)"| CoreB["Core-B (MLAG / vPC Peer 2)"]
    CoreA <-->|"Peer-Link (10G/40G Data Sync)"| CoreB
    CoreA <-.->|"Peer-Keepalive (Heartbeat Check)"| CoreB
```

- **အတိုကောက် အပြည့်အစုံ**:
  - **LACP (Link Aggregation Control Protocol)**: Switch Port ၂ ခု (သို့ ၂ ခုအထက်) ကို Cable ၂ ချောင်းပေါင်းပြီး Logical Link ၁ ခုတည်းလို သုံးစေသော Protocol။
  - **MLAG (Multi-Chassis Link Aggregation Group)**: Physical Switch **၂ လုံး (Multi-Chassis)** ကို Logical Switch **၁ လုံးတည်းလို** ပေါင်းစည်း၍ Cross-Switch LACP ချိတ်ဆက်နိုင်သော နည်းပညာ (Cisco Nexus Data Center Switch များတွင် **vPC — Virtual Port Channel**, Cisco Catalyst တွင် **StackWise** ဟု ခေါ်သည်)။
- **ဘာကြောင့် ပုံမှန် LACP နဲ့ မလုံလောက်ဘဲ MLAG ကို သုံးရတာလဲ?**:
  - **ပြဿနာ**: ပုံမှန် LACP သည် Switch **၁ လုံးတည်း** (ဥပမာ Core-A တစ်လုံးတည်း) ပေါ်ရှိ Port ၂ ခုကိုသာ Cable ၂ ချောင်း ပေါင်းစည်းနိုင်သည်။ အကယ်၍ Core-A တစ်လုံးလုံး မီးပျက်ခြင်း (သို့) Firmware Upgrade အတွက် Reboot ချလိုက်ခြင်း ဖြစ်ပါက Cable ၂ ချောင်းလုံး ပြတ်သွားပြီး Office/Server တစ်ခုလုံး Down သွားမည်!
  - **MLAG မရှိဘဲ Core ၂ လုံး ခွဲထိုးရင်ကော?**: Cable ၁ ကို Core-A ထိုးပြီး Cable ၂ ကို Core-B ထိုးလျှင် **STP (Spanning Tree Protocol)** က Layer 2 Loop မဖြစ်အောင် Cable ၁ ချောင်းကို **Block** လုပ်ပစ်သဖြင့် Bandwidth တစ်ဝက် ဆုံးရှုံးမည်။
  - **MLAG ၏ ဖြေရှင်းချက်**: Core-A နှင့် Core-B ကြား **Peer-Link** (MAC Table & Config Sync လုပ်ရန် 10G/40G Fiber) နှင့် **Peer-Keepalive** (တစ်လုံးနှင့်တစ်လုံး အသက်ရှင်/မရှင် စစ်ရန် Heartbeat Link) ချိတ်ထားခြင်းဖြင့် Access Switch / Server က Core-A နှင့် Core-B ကို Switch ၁ လုံးတည်းဟု မြင်ပြီး **Cable ၂ ချောင်းလုံး တပြိုင်တည်း Active (Bandwidth 2x, STP Block 0%)** သုံးနိုင်သလို, Core-A တစ်လုံးလုံး မီးပျက်သွားလျှင်ပင် Core-B မှ **Zero-Downtime** ဖြင့် ဆက်သွားနိုင်ပါသည်။

### 📍 ဘယ်နေရာမှာ သုံးလဲ? / ⚠️ ဘာတွေ သတိထားရမလဲ? (Where Used & Gotchas)
- **Where Used**: Enterprise Campus Core Switches နှင့် Data Center Top-of-Rack (ToR) Switches များတွင် Database/VMware Servers နှင့် Access Switches များ Zero-Downtime ချိတ်ဆက်ရန် သုံးသည်။
- **⚠️ သတိထားရန် (Gotchas)**:
  1. **StackWise vs MLAG/vPC**: **StackWise** တွင် Control Plane (OS/CPU) ၁ ခုတည်းသာ ဖြစ်၍ IOS Upgrade လုပ်လျှင် Stack တစ်ခုလုံး Reboot ကျတတ်သည်။ **MLAG / vPC** တွင် Control Plane သီးခြားစီ ဖြစ်၍ Core-A ကို အရင် Upgrade လုပ်ပြီးမှ Core-B ကို Upgrade လုပ်ခြင်းဖြင့် **Zero-Downtime** ရသည်။
  2. **Split-Brain Prevention (အရေးကြီးဆုံး!)**: Peer-Link ပြတ်သွားလျှင် နှစ်လုံးလုံးက *"ငါပဲ Primary"* ဟု ထင်ပြီး Network ပျက်သွားခြင်း (**Split-Brain**) မဖြစ်စေရန် **Peer-Keepalive Link** ကို Data Plane Fiber နှင့် မရောဘဲ သီးခြား Management Port ပေါ်တွင် ချိတ်ထားရမည်။
  3. **Consistency Check**: Core-A နှင့် Core-B နှစ်လုံးစလုံးတွင် STP Mode, Native VLAN, Allowed VLANs များ ၁၀၀% တူညီမှသာ MLAG/vPC Port များ Up ဖြစ်မည်။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)
1. **Example 1 — Single-Core Failure Risk on LACP**
   - **Real-Work Issue**: Access Switch တွင် 20G LACP ရှိသော်လည်း Core-A ၁ လုံးတည်းမှာ ထိုးထား၍ Core-A Down လျှင် Floor တစ်ခုလုံး ပြတ်သွားသည်။
   - **Detailed Answer**: Core-A + Core-B ကို **vPC / MLAG** ချိတ်ပြီး Cable ၁ ချောင်းစီ ခွဲထိုးခြင်းဖြင့် Core ၁ လုံး Down လည်း Floor မပြတ်တော့ပါ။
2. **Example 2 — vPC / MLAG Split-Brain Outage**
   - **Real-Work Issue**: Core-A နှင့် Core-B ကြား Peer-Link နှင့် Keepalive ၂ ခုလုံး ပြတ်သွားရာ နှစ်လုံးလုံးက "ငါပဲ Primary" ဟု ထင်ပြီး Traffic 50% ပျောက်နေသည်။
   - **Detailed Answer**: vPC Peer-Keepalive ကို Data Plane Fiber နှင့် မရောဘဲ **Dedicated Management Out-of-Band Link** ပေါ်တွင် ထားရသည်။
3. **Example 3 — Type-1 Consistency Check Failure**
   - **Real-Work Issue**: vPC Member Port ထဲ VLAN 50 ထည့်ပြီးနောက် Core-B ပေါ်က vPC Port Suspend ဖြစ်သွားသည်။
   - **Detailed Answer**: vPC Peer ၂ ခုလုံးတွင် STP Mode, Native VLAN, Allowed VLANs များ ၁၀၀% တူညီမှ vPC Up ဖြစ်မည် → Core-A ရော Core-B ပါ VLAN 50 Sync လုပ်ပေးရသည်။
4. **Example 4 — StackWise Master Election Surprise**
   - **Real-Work Issue**: Switch 4 လုံး Stack ချိတ်ပြီး Reboot ချရာ Port Numbering များ ပြောင်းပြန်ဖြစ်သွားသည်။
   - **Detailed Answer**: Switch 1 ကို `switch 1 priority 15` (Highest) manual သတ်မှတ်ပြီး `switch 1 provision ...` ထားမှ Master မပြောင်းပါ။
5. **Example 5 — Orphan Port Dropping During Upgrade**
   - **Real-Work Issue**: Server ၁ လုံးက Core-A တစ်လုံးတည်းမှာပဲ Single-NIC (Orphan Port) ချိတ်ထားရာ Core-A Upgrade ချိန် Server Down သွားသည်။
   - **Detailed Answer**: Critical Servers များအားလုံးကို Dual-NIC LACP ဖြင့် Core-A + Core-B နှစ်ဖက်စလုံး ချိတ်ထားရသည်။
6. **Example 6 — Stack Cable Unplugged Alert**
   - **Real-Work Issue**: Rack နောက်ဘက် StackWise Cable ၁ ချောင်း ချောင်နေ၍ Stack Ring Half-Speed ဖြစ်နေသည်။
   - **Detailed Answer**: `show switch stack-ring speed` နှင့် SNMP Alert ဖြင့် Stack Ring Full/Redundant ဖြစ်ကြောင်း စစ်ဆေးရသည်။
7. **Example 7 — vPC Peer-Gateway for Storage/NAS**
   - **Real-Work Issue**: NetApp/Synology NAS နှင့် Core Switch ကြား vPC ချိတ်ထားရာ Packet Drop ဖြစ်နေသည်။
   - **Detailed Answer**: Core Switch vPC Domain တွင် `peer-gateway` ဖွင့်ပေးမှ Peer Switch ၏ Router MAC သို့ လာသော Frame များကို Local Switch က တိုက်ရိုက် Route လုပ်ပေးနိုင်မည်။

---

## 🎯 ၂။ QoS (Quality of Service) & BGP Path Attributes

### 📖 ဘာလဲ? (Detailed Explanation)
- **QoS (Quality of Service)**: ISP Link (ဥပမာ 100Mbps) 100% ပြည့်နေချိန်တွင် Large File Download ကြောင့် **VoIP (Voice over IP)** / Zoom Video Call များ မထစ်စေရန် Traffic ကို Class ခွဲ၍ Voice/Video ကို **LLQ (Low Latency Queueing)** Priority Queue ဖြင့် **DSCP EF 46 (Differentiated Services Code Point — Expedited Forwarding)** Tag ကပ်ကာ ဦးစားပေး ပို့ပေးခြင်း ဖြစ်သည်။
- **BGP Path Attributes (Border Gateway Protocol — Dual-ISP Tuning)**:
  - **Local Preference (`LOCAL_PREF`)**: **Outbound** Traffic (ငါတို့ရုံးက အပြင်ထွက်လျှင် ဘယ် ISP ကို သုံးမလဲ? — ဂဏန်းကြီးလေ ဦးစားပေးလေ, Default `100`)။
  - **AS-Path Prepending (Autonomous System Path Prepending)**: **Inbound** Traffic (Internet မှ ငါတို့ Public Server ဆီ ပြန်ဝင်လာလျှင် ဘယ် ISP မှ ဝင်စေမလဲ? — Backup ISP ဘက်တွင် ကိုယ့် AS Number ကို ၃ ခါ ထပ်ထည့်၍ လမ်းကြောင်းရှည်အောင် လုပ်ခြင်း)။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)
1. **Example 1 — Zoom/VoIP Choppy During Large Backup (QoS Priority)**
   - **Real-Work Issue**: နေ့လယ်ပိုင်း Cloud Backup ဆွဲတိုင်း Office VoIP Phone များ အသံပြတ်နေသည်။
   - **Detailed Answer**: Edge Router/Firewall တွင် `DSCP EF (46)` (Voice) ကို **LLQ Priority Queue (20% Bandwidth)** ပေးပြီး Bulk Data (`DSCP 0`) ကို Police/Shape လုပ်ပေးရသည်။
2. **Example 2 — ISP Policing Dropping Your Burst Traffic**
   - **Real-Work Issue**: 100Mbps ISP Link တွင် Burst 120Mbps တက်တိုင်း ISP က Packet များ Drop ချပစ်၍ TCP Retransmission ဖြစ်နေသည်။
   - **Detailed Answer**: ကိုယ့် Router Outbound တွင် **Traffic Shaping (`95 Mbps`)** ထည့်ထားခြင်းဖြင့် Buffer ထဲ ထိန်းပို့ပြီး ISP Hard Police Drop မဖြစ်အောင် ကာကွယ်နိုင်သည်။
3. **Example 3 — Outbound Traffic Using Slow Backup ISP (`Local Preference`)**
   - **Real-Work Issue**: Primary Fiber (1Gbps) နှင့် Backup Fiber (100Mbps) ၂ ခုလုံး BGP ချိတ်ထားရာ Traffic အချို့ Backup 100Mbps မှ ထွက်နေသည်။
   - **Detailed Answer**: Primary ISP မှ ဝင်လာသော Routes များကို Route-Map ဖြင့် **`set local-preference 200`** ပေးခြင်းဖြင့် Outbound Traffic 100% Primary မှ ထွက်မည်။
4. **Example 4 — Inbound Traffic Coming Through Backup ISP (`AS-Path Prepend`)**
   - **Real-Work Issue**: Outbound က Primary မှ ထွက်သော်လည်း Internet မှ Inbound Traffic က Backup ISP မှ ဝင်နေ၍ Asymmetric ဖြစ်နေသည်။
   - **Detailed Answer**: Backup ISP သို့ ကြေညာသော BGP Route-Map တွင် **`set as-path prepend 65001 65001 65001`** ထည့်ခြင်းဖြင့် Internet Router များက Primary ISP ကို ရွေးလာမည်။
5. **Example 5 — BGP Route Leak Protection (`Prefix-List`)**
   - **Real-Work Issue**: ကိုယ့် Edge Router က ISP A မှ ရသော Internet Routes များကို ISP B ဆီ ပြန်ကြေညာမိပါက ကိုယ့်ရုံးက Transit ISP ဖြစ်ပြီး Link ပြည့်သွားမည်!
   - **Detailed Answer**: ISP ၂ ခုလုံးသို့ Outbound Route-Map တွင် ကိုယ့် Public IP Block (e.g. `203.0.113.0/24`) တစ်ခုတည်းသာ Allow ပေးသော **Prefix-List** မဖြစ်မနေ တပ်ဆင်ရသည်။
6. **Example 6 — Multi-Area OSPF Summarization**
   - **Real-Work Issue**: Branch 20 ခုမှ Subnet 200 ကျော် Core Area 0 ထဲ ဝင်နေ၍ Core Route Table ကြီးနေသည်။
   - **Detailed Answer**: Area Border Router (ABR) တွင် `area 1 range 10.20.0.0 255.255.0.0` ဖြင့် Summary Route ၁ ကြောင်းတည်းသာ Area 0 ထဲ ပို့ပေးရသည်။
7. **Example 7 — BGP Default Route Only vs Full Table**
   - **Real-Work Issue**: Branch Firewall (RAM 4GB) တွင် ISP ထံမှ BGP Full Routing Table (950,000+ routes) ယူမိ၍ RAM 100% ပြည့်ပြီး Crash ဖြစ်သွားသည်။
   - **Detailed Answer**: Dual-ISP Enterprise Edge တွင် Full Table မယူဘဲ **`Default Route (0.0.0.0/0)` + Customer/Local Routes** သာ ယူရသည်။

---

## 🌐 ၃။ SD-WAN, IPAM (NetBox) & Incident RFO Discipline

### 📖 ဘာလဲ? (Detailed Explanation)
- **SD-WAN (Software-Defined Wide Area Network)**: Fiber + 5G/Starlink Link ၂ ခုလုံးကို တပြိုင်တည်း ချိတ်ထားပြီး **Latency, Jitter, Packet Loss** ကို **SLA (Service Level Agreement)** Probe ဖြင့် Real-time တိုင်းတာကာ Zoom/ERP Traffic ကို အကောင်းဆုံး Link မှ Auto ပို့ပေးပြီး, Branch များတွင် **ZTP (Zero-Touch Provisioning)** ဖြင့် Auto-config ချပေးသော နည်းပညာ (**MPLS — Multiprotocol Label Switching** ဈေးကြီးမှုကို အစားထိုးသည်)။
- **IPAM (IP Address Management — NetBox / phpIPAM)**: Excel Sheet ဟောင်းများအစား VLAN, Subnets, Switch Ports, Racks များကို Single Source of Truth အဖြစ် သိမ်းဆည်းသော Tool။
- **RFO (Reason For Outage) & TAC (Technical Assistance Center)**: P1 Incident ပြီးတိုင်း Management ထံ တင်ပြရသော Formal Report (**RFO**) နှင့် Cisco/Fortinet/ISP Support (**TAC**) သို့ Escalate လုပ်ခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)
1. **Example 1 — Fiber Degraded (Not Down!) Breaking Zoom Calls (SD-WAN SLA)**
   - **Real-Work Issue**: Primary ISP Fiber Port Up နေသော်လည်း ISP Core တွင် Packet Loss 8% ဖြစ်နေ၍ BGP/HSRP က Failover မလုပ်ပေးပါ။
   - **Detailed Answer**: SD-WAN SLA Probe (e.g., Packet Loss `< 1%`, Jitter `< 30ms`) ထားခြင်းဖြင့် Fiber Link Up နေသော်လည်း Quality ကျသည်နှင့် 1s အတွင်း Backup Link သို့ Auto-steer လုပ်ပေးသည်။
2. **Example 2 — Application-Aware Steering (ERP vs YouTube)**
   - **Real-Work Issue**: Branch Office တွင် 100M Fiber နှင့် 50M Broadband ရှိရာ ERP/VoIP ကို Fiber မှ သွားစေပြီး YouTube/Updates ကို Broadband မှ ထွက်စေလိုသည်။
   - **Detailed Answer**: SD-WAN Application Policy ဖြင့် Layer 7 App Signature ခွဲ၍ Route လုပ်ပေးရသည်။
3. **Example 3 — Branch Office Zero-Touch Provisioning (ZTP)**
   - **Real-Work Issue**: နယ်မြို့ Branch အသစ် ၁၀ ခုတွင် IT Engineer ကိုယ်တိုင် မသွားနိုင်ဘဲ SD-WAN Box တပ်ဆင်ရမည်။
   - **Detailed Answer**: SD-WAN Orchestrator တွင် Template ကြိုဆောက်ထားပြီး Branch ဝန်ထမ်းက ပါဝါနှင့် ISP Cable ထိုးလိုက်သည်နှင့် Cloud မှ Config Auto-download ကျပြီး VPN Auto-up ဖြစ်မည်။
4. **Example 4 — Excel IP Sheet Out-of-Date IP Conflict (IPAM NetBox)**
   - **Real-Work Issue**: Engineer A က Excel ထဲ Update မလုပ်မိ၍ Engineer B က တူညီသော IP ကို Server အသစ်တွင် ထပ်ပေးမိသည်။
   - **Detailed Answer**: **NetBox (IPAM)** ကို Single Source of Truth ထားပြီး Python Automation ဖြင့် Actual ARP/DHCP နှင့် Auto-reconcile လုပ်ရသည်။
5. **Example 5 — Writing a Clean P1 RFO Report**
   - **Real-Work Issue**: Core Outage ပြီးနောက် Manager က *"ဘာလို့ဖြစ်တာလဲ၊ နောက်မဖြစ်အောင် ဘာလုပ်မလဲ"* ဟု မေးမြန်းသည်။
   - **Detailed Answer**: Blameless RFO တွင် **Timeline (NTP synced)**, **5-Whys Root Cause**, **Customer Impact**, နှင့် **Permanent Fix** (e.g., "Enable BPDU Guard on remaining 12 switches by Friday") ကို တိကျစွာ ရေးသားတင်ပြရသည်။
6. **Example 6 — ISP / Vendor TAC Escalation Ticket**
   - **Real-Work Issue**: ISP Link ခဏခဏ ပြတ်နေ၍ ISP Support ကို ဖုန်းဆက်ရာ "Local ဘက်က စစ်ပါဦး" ဟု အချိန်ဆွဲနေသည်။
   - **Detailed Answer**: Circuit ID, `mtr` Hop Loss Proof, SFP Optical Rx Power (`DOM`), နှင့် NTP-synced Syslog Timestamps များကို တစ်ခါတည်း ပူးတွဲပေးပို့မှ Tier-2 NOC ဆီ ချက်ချင်း ရောက်မည်။
7. **Example 7 — Maintenance Window Communication**
   - **Real-Work Issue**: Core Firmware Upgrade လုပ်ရာ ကြိုတင်အသိမပေးမိ၍ ညဘက် Night-Shift Team အလုပ်ပျက်သွားသည်။
   - **Detailed Answer**: 48h ကြိုတင်၍ Change Scope, Expected Downtime (e.g. 5 mins), Rollback Plan, နှင့် Contact Person တို့ကို Email/Slack ဖြင့် Notice ထုတ်ရသည်။

---

## 🧪 Real Lab to Practice (BGP Local-Pref & QoS Verification)
```cisco
! 1. Verify BGP Path Selection (Local Preference & AS-Path)
show ip bgp summary
show ip bgp 0.0.0.0

! 2. Verify QoS Policy Drops & Queueing
show policy-map interface GigabitEthernet0/1

! 3. Verify vPC / MLAG Peer & Consistency Status (Nexus)
show vpc
show vpc consistency-parameters global
```

👉 **ဂုဏ်ယူပါသည်!** **Network Engineer (Junior → Mid Level)** Master Track ၉ ခန်းလုံးကို ပြီးပြည့်စုံစွာ လေ့လာပြီးစီးပါပြီ။
