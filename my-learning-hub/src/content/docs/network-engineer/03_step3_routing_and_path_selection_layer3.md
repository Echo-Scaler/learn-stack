---
title: "03. Step 3: Routing & Path Selection (Layer 3) — Deep-Dive"
description: "Routing Table, Longest Prefix Match, AD, Static/Default Routes, Inter-VLAN (ROAS vs SVI), OSPF, BGP Awareness နှင့် HSRP/VRRP တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ အသုံးပြုပုံ၊ ဘာကြောင့်သုံးပုံ၊ သတိထားရန်အချက်များနှင့် ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Subnet တစ်ခုထဲမှ ထွက်၍ အခြား VLAN၊ Branch Office သို့မဟုတ် Internet သို့ Traffic သွားရန် လိုအပ်လာသည့်အခါ Layer 3 Router နှင့် L3 Switch များက အကောင်းဆုံးလမ်းကြောင်း (Path Selection) ကို ရွေးချယ်ပို့ဆောင်ပေးပါသည်။**

---

## 🧭 ၁။ Routing Tables, Static Routes & Inter-VLAN Routing

### 📖 ဘာလဲ? (Detailed Explanation)
Router တစ်လုံးသည် Packet ကို ဘယ် Interface မှ ထုတ်ပေးမည်နည်းကို **Routing Table (`show ip route`)** ကြည့်၍ ဆုံးဖြတ်သည်:
1. **Longest Prefix Match**: Destination `10.10.20.5` အတွက် `/24` နှင့် `/16` ၂ ခုလုံး ရှိနေလျှင် အတိကျဆုံး **`/24`** ကို အမြဲရွေးသည်။
2. **Administrative Distance (AD)**: Prefix Mask တူလျှင် ယုံကြည်ရမှု အမြင့်ဆုံး (AD နံပါတ် အငယ်ဆုံး) Protocol ကို ရွေးသည် (`Connected 0 < Static 1 < eBGP 20 < OSPF 110 < Floating Static 250`)။
3. **Inter-VLAN Routing**: VLAN 10 နှင့် VLAN 20 တို့ စကားပြောနိုင်ရန် Small Office တွင် Router Port ၁ ခုကို Sub-interfaces (`Gi0/0.10`, `Gi0/0.20`) ခွဲသော **Router-on-a-Stick (ROAS)** ကို သုံးပြီး, Enterprise HQ တွင် Core L3 Switch ပေါ် **`interface Vlan10` (SVI)** ဆောက်၍ Hardware Wire-Speed ဖြင့် Route လုပ်သည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- VLAN/Subnet ခွဲထားသော Staff, Servers, Printers နှင့် Internet ကြား Packet များ လမ်းကြောင်းမှန်ကန်စွာ သွားလာနိုင်ရန် (Small Branch → Static/ROAS, Enterprise Campus → L3 Switch SVIs)။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
! Default Route & Floating Static Backup
ip route 0.0.0.0 0.0.0.0 10.0.0.1
ip route 0.0.0.0 0.0.0.0 10.0.1.1 250

! L3 Switch SVI
ip routing
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
```
> [!WARNING]
> **သတိထားရန်**: L3 Switch ပေါ်တွင် **`ip routing`** Command မဖွင့်မိပါက SVI များ ရှိသော်လည်း Inter-VLAN Routing လုံးဝ အလုပ်မလုပ်ပါ! ထို့အပြင် `vlan 50` ကို Switch VLAN Database ထဲ မဆောက်ဘဲ `interface Vlan50` ဆောက်မိလျှင် `up/down` ဖြစ်နေတတ်သည်။

### ✅ အကျိုးကျေးဇူးများ (Advantages)
- L3 Switch SVI သည် Hardware ASIC ဖြင့် 10G/40G Wire-speed ရခြင်း, Floating Static Route ဖြင့် Zero-config Backup ISP Failover ရရှိခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Longest Prefix Match Decision**
   - **Real-Work Issue**: Routing Table တွင် `10.10.0.0/16` (OSPF) နှင့် `10.10.20.0/24` (Static) ၂ ခုလုံး ရှိနေရာ `10.10.20.5` Traffic က ဘယ်လမ်းက သွားမလဲ?
   - **Detailed Answer**: Router သည် AD ကို မကြည့်မီ **Longest Prefix Match (`/24` > `/16`)** ကို အမြဲအရင်ရွေးသဖြင့် `/24` Static Route မှ သွားမည်။
2. **Example 2 — Internet Unreachable (Missing Default Route)**
   - **Real-Work Issue**: Core Switch မှ PC များ အချင်းချင်း Ping ရသော်လည်း Internet (`8.8.8.8`) ထွက်မရပါ။
   - **Detailed Answer**: `show ip route 0.0.0.0` စစ်ရာ Default Route မရှိသဖြင့် `ip route 0.0.0.0 0.0.0.0 10.0.0.1` (Firewall Gateway) ထည့်ပေးရသည်။
3. **Example 3 — Backup 4G Router Taking Over Primary Fiber**
   - **Real-Work Issue**: Backup 4G Router Static Default Route ထည့်လိုက်ရာ Primary OSPF Fiber မပြတ်ဘဲ 4G မှ Traffic ထွက်သွားသည်။
   - **Detailed Answer**: Static Default AD (`1`) သည် OSPF (`110`) ထက် ငယ်နေ၍ ဖြစ်သည် → Floating Static `ip route 0.0.0.0 0.0.0.0 10.0.1.1 250` ဟု AD 250 ပေးရသည်။
4. **Example 4 — Routing Loop on Unused Internal Subnets (`Null0`)**
   - **Real-Work Issue**: ဝန်ထမ်းတစ်ဦးက မရှိသေးသော Internal IP (`10.10.88.5`) ကို Ping လိုက်ရာ Core Switch နှင့် Firewall ကြား Packet Loop ပတ်နေသည်။
   - **Detailed Answer**: Core Switch တွင် Summary Blackhole Route `ip route 10.10.0.0 255.255.0.0 Null0` ထည့်ထားခြင်းဖြင့် မရှိသေးသော Subnet များကို ချက်ချင်း Drop ချပေးသည်။
5. **Example 5 — Small Branch Inter-VLAN Bottleneck (ROAS)**
   - **Real-Work Issue**: Branch Office (50 users) တွင် L3 Switch မရှိဘဲ VLAN 10 နှင့် 20 ကြား File Share သုံးရန် လိုအပ်သည်။
   - **Detailed Answer**: Router `Gi0/0.10` (`encapsulation dot1Q 10`) နှင့် `Gi0/0.20` Sub-interfaces ခွဲ၍ Router-on-a-Stick ဖြင့် Route လုပ်ပေးရသည်။
6. **Example 6 — HQ 10G Inter-VLAN Routing (L3 Switch SVI)**
   - **Real-Work Issue**: Server VLAN 20 မှ Backup Traffic 5Gbps ကို Router-on-a-Stick ဖြင့် ဖြတ်ရာ CPU 100% တက်ပြီး နှေးနေသည်။
   - **Detailed Answer**: Core L3 Switch ပေါ်တွင် `ip routing` ဖွင့်ပြီး `interface Vlan10` / `interface Vlan20` (SVI) ဆောက်ခြင်းဖြင့် Hardware Wire-speed 10Gbps ရရှိမည်။
7. **Example 7 — SVI `up/down` Mystery**
   - **Real-Work Issue**: `interface Vlan50` တွင် IP ပေးပြီး `no shutdown` ရိုက်သော်လည်း `show ip int brief` တွင် `up/down` ပြနေသည်။
   - **Detailed Answer**: Switch VLAN Database ထဲတွင် `vlan 50` မဆောက်ရသေးခြင်း သို့မဟုတ် VLAN 50 တွင် Active Access/Trunk Port တစ်ခုမှ Up မဖြစ်သေးခြင်းကြောင့် ဖြစ်သည်။

---

## ⚡ ၂။ Dynamic Routing (OSPF Basics & BGP Awareness)

### 📖 ဘာလဲ? (Detailed Explanation)
```mermaid
flowchart LR
    CoreA["Core-A (OSPF Area 0)"] <-->|"10G Cost 10 (FULL)"| Dist["Dist-SW"]
    CoreB["Core-B (OSPF Area 0)"] <-->|"10G Cost 10 (FULL)"| Dist
    CoreA -->|"eBGP"| ISP1["ISP Primary"]
    CoreB -->|"eBGP"| ISP2["ISP Backup / AWS VPN"]
```
- **OSPF (Open Shortest Path First)**: ကုမ္ပဏီအတွင်း (IGP) Switch/Router များကြား Link State ဖလှယ်၍ အမြန်ဆုံးလမ်းကို Auto ရှာပေးသော Protocol (`DOWN → INIT → 2-WAY → EXSTART → EXCHANGE → LOADING → FULL`)။
- **BGP (Border Gateway Protocol)**: ISP ၂ ခုနှင့် AWS Direct Connect/VPN ကြား Policy-based Routing (AS Path, Local Preference) အတွက် သုံးသော Internet Edge Protocol။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Switch/Router 3 လုံးအထက် ရှိသော Campus/WAN တွင် Link တစ်ခုပြတ်တိုင်း Static Route Manual လိုက်ပြင်နေစရာမလိုဘဲ 2 seconds အတွင်း Auto-reroute ဖြစ်စေရန် **OSPF** ကို သုံးပြီး, ISP/Cloud Edge တွင် **BGP** ကို သုံးသည်။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
router ospf 1
 router-id 10.255.0.1
 auto-cost reference-bandwidth 100000
 passive-interface default
 no passive-interface GigabitEthernet1/0/47
 network 10.10.0.0 0.0.255.255 area 0
```
> [!CAUTION]
> **သတိထားရန်**:
> 1. **`passive-interface default`** မပိတ်ထားပါက User VLAN ပေါ်သို့ OSPF Hello ထွက်ပြီး Rogue Router Attack ခံရနိုင်သည်။
> 2. **`auto-cost reference-bandwidth 100000`** မပြောင်းပါက OSPF Default (100M) ကြောင့် 1G နှင့် 10G Link ၂ ခုလုံး Cost = `1` ဖြစ်နေပြီး 1G ဘက်မှ Traffic ဖြတ်သွားတတ်သည်။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Single-Area OSPF Core Failover**
   - **Real-Work Issue**: Core-A နှင့် Dist-SW ကြား Fiber ၁ ချောင်းပြတ်သွားသော်လည်း Static Route ကြောင့် Backup Path သို့ မပြောင်းဘဲ Down နေသည်။
   - **Detailed Answer**: Core-A, Core-B, Dist-SW များကို OSPF `area 0` ထဲ ထည့်ခြင်းဖြင့် Link ပြတ်သည်နှင့် 2s အတွင်း Backup Path သို့ Auto-reroute ဖြစ်မည်။
2. **Example 2 — Rogue OSPF Router Prevention (`passive-interface`)**
   - **Real-Work Issue**: User VLAN 10 ထဲသို့ ဝန်ထမ်းတစ်ဦးက Lab Router ထိုးပြီး Fake Default Route ကြေညာနိုင်နေသည်။
   - **Detailed Answer**: `passive-interface default` ပိတ်ပြီး Router-to-Router Uplinks များကိုသာ `no passive-interface Gi1/0/47` ဖွင့်ထားရသည်။
3. **Example 3 — 10G Link Ignored in Favor of 1G Link (`reference-bandwidth`)**
   - **Real-Work Issue**: 10G Fiber နှင့် 1G Backup Link ၂ ခုရှိသော်လည်း OSPF က 1G Link ကို Equal-Cost ဟု မြင်ပြီး Traffic 50% ပို့နေသည်။
   - **Detailed Answer**: OSPF Default Reference Bandwidth (100M) ကြောင့် 1G ရော 10G ပါ Cost=1 ဖြစ်နေခြင်း → Router အားလုံးတွင် **`auto-cost reference-bandwidth 100000`** ပြောင်းပေးရသည်။
4. **Example 4 — OSPF Neighbor Stuck in `EXSTART`**
   - **Real-Work Issue**: Metro-E/Tunnel Link ပေါ်တွင် `show ip ospf neighbor` စစ်ရာ `EXSTART` တွင် ကပ်နေပြီး Route မဝင်ပါ။
   - **Detailed Answer**: နှစ်ဖက် MTU Size (1500 vs 1400) မတူညီ၍ DBD Packet Reject ဖြစ်နေခြင်း → `ip mtu` ညှိပေးရသည်။
5. **Example 5 — Slow 40s OSPF Convergence on P2P Link**
   - **Real-Work Issue**: Router ၂ လုံးကြား Point-to-Point Fiber ပြန်တက်လာတိုင်း DR/BDR Election 40 seconds စောင့်နေရသည်။
   - **Detailed Answer**: P2P Interface ပေါ်တွင် **`ip ospf network point-to-point`** ထည့်ခြင်းဖြင့် DR/BDR Election မလုပ်ဘဲ ချက်ချင်း `FULL` ဖြစ်စေသည်။
6. **Example 6 — BGP Dual-ISP Automatic Failover**
   - **Real-Work Issue**: Primary ISP Fiber ပြတ်တိုင်း Engineer က Manual Default Route ပြောင်းနေရသည်။
   - **Detailed Answer**: ISP A (Local Preference 200) နှင့် ISP B (Local Preference 100) တို့ကို eBGP ချိတ်ထားခြင်းဖြင့် ISP A ပြတ်သည်နှင့် ISP B မှ Auto ထွက်မည်။
7. **Example 7 — AWS VPN Static Route Maintenance Headache**
   - **Real-Work Issue**: AWS Cloud Team က VPC Subnet အသစ်ထပ်တိုးတိုင်း On-Premise Firewall တွင် Static Route လိုက်ထည့်နေရသည်။
   - **Detailed Answer**: On-Premise Firewall နှင့် AWS VGW ကြား **eBGP over IPsec VPN** ချိတ်ခြင်းဖြင့် Subnet အသစ်များ Auto Learn ဖြစ်မည်။

---

## 🔄 ၃။ First-Hop Redundancy (HSRP / VRRP)

### 📖 ဘာလဲ? (Detailed Explanation)
User PC တွင် Default Gateway IP ၁ ခုသာ ထည့်နိုင်သဖြင့် Core Switch ၂ လုံး (Active + Standby) ကြား **Virtual IP (`10.10.10.1`)** နှင့် Virtual MAC တစ်ခု မျှဝေထားပြီး Active Switch Down သွားလျှင် Standby Switch က ချက်ချင်း Gateway အဖြစ် ဆက်ခံပေးသော Protocol ဖြစ်ပါသည် (**HSRP = Hot Standby Router Protocol** [Cisco], **VRRP = Virtual Router Redundancy Protocol** [Open Standard])။ Active ပြောင်းသွားချိန် Standby Router က Access Switch များ၏ MAC Table Update ဖြစ်အောင် **GARP (Gratuitous Address Resolution Protocol)** Packet ချက်ချင်း ပို့ပေးခြင်းဖြင့် Slow Convergence (နှေးကွေးမှု) မဖြစ်အောင် ကာကွယ်ပေးသည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Core Switch ၁ လုံး မီးပျက်/Firmware Upgrade လုပ်ချိန်တွင် ဝန်ထမ်း ၅၀၀ လုံး Gateway ပြတ်တောက်မှု မဖြစ်စေရန် Dual-Core Enterprise LAN တိုင်းတွင် သုံးသည်။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
```
> [!TIP]
> **Best Practice**: **HSRP Active Gateway** နှင့် **STP Root Bridge** ကို Core-A တစ်လုံးတည်းပေါ်တွင် အမြဲတွဲထားပါ (Asymmetric L2/L3 path မဖြစ်စေရန်)။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Single Core Switch Failure Outage (Standard Dual-Core HSRP)**
   - **Real-Work Issue**: Core Switch ၁ လုံးတည်း မီးပျက်/Reboot ကျသွားရာ ဝန်ထမ်း ၅၀၀ လုံး Default Gateway `.1` ပျောက်ပြီး Internet/Server ပြတ်သွားသည်။
   - **Detailed Answer**: Core-A (`.2`, Priority 110) နှင့် Core-B (`.3`, Priority 100) ပေါ်တွင် `standby 10 ip 10.10.10.1` ထည့်ခြင်းဖြင့် Core-A Down လျှင် 3s အတွင်း Core-B က Gateway တာဝန်ယူမည်။
2. **Example 2 — Core-A Not Taking Back Active Role (`preempt` Missing)**
   - **Real-Work Issue**: Core-A Maintenance ပြီး၍ ပြန်တက်လာသော်လည်း Priority 100 သာရှိသော Core-B က Active ဖြစ်နေဆဲဖြစ်၍ STP Root နှင့် ကွဲလွဲနေသည်။
   - **Detailed Answer**: HSRP တွင် Default အားဖြင့် `preempt` ပိတ်ထားသဖြင့် Core-A တွင် **`standby 10 preempt`** ထည့်ပေးမှ Active Role ပြန်ယူမည်။
3. **Example 3 — Core-A ISP Uplink Down, Still Holding Active Gateway (`track` Fix)**
   - **Real-Work Issue**: Core-A ကိုယ်တိုင် မီးမပျက်သော်လည်း ၎င်း၏ Firewall/ISP Uplink Port ပြတ်သွားရာ Traffic များ Core-A ဆီ ဆက်သွားပြီး Blackhole ဖြစ်နေသည်။
   - **Detailed Answer**: `track 1 interface Gi1/0/48 line-protocol` + **`standby 10 track 1 decrement 20`** ထည့်ခြင်းဖြင့် Uplink ပြတ်သည်နှင့် Priority `110 → 90` ကျပြီး Core-B (100) ထံ Gateway လွှဲပေးမည်။
4. **Example 4 — Multi-Vendor Core (Cisco + Juniper/Linux VRRP)**
   - **Real-Work Issue**: Core-A သည် Cisco ဖြစ်ပြီး Backup Router သည် Linux/Juniper ဖြစ်နေ၍ Cisco-only HSRP ချိတ်၍ မရပါ။
   - **Detailed Answer**: Open Standard (RFC 5798) ဖြစ်သော **VRRP (`vrrp 10 ip 10.10.10.1`)** ကို နှစ်ဖက်စလုံးတွင် သုံးရသည်။
5. **Example 5 — Core-B Sitting Idle 100% of the Time (VLAN Load-Sharing)**
   - **Real-Work Issue**: ဈေးကြီးသော Core-B Switch သည် Standby သက်သက်သာ ဖြစ်နေပြီး Bandwidth အသုံးမချရပါ။
   - **Detailed Answer**: VLAN 10, 20 ကို Core-A Active (`priority 110`) ထားပြီး VLAN 30, 40 ကို Core-B Active (`priority 110`) ထားခြင်းဖြင့် Active/Active Load-Sharing ရရှိမည် (STP Root Bridge ကိုလည်း ထိုအတိုင်း တွဲထားရမည်)။
6. **Example 6 — 3-Second Failover Drops Live VoIP/Trading Calls (Sub-second Timers)**
   - **Real-Work Issue**: HSRP Default Timers (Hello 3s / Hold 10s) ကြောင့် Failover ဖြစ်ချိန် Trading/VoIP Call များ ပြုတ်ကျသွားသည်။
   - **Detailed Answer**: `standby 10 timers msec 250 msec 750` ထားခြင်းဖြင့် 1 second အောက် (< 750ms) အတွင်း Failover ဖြစ်စေသည်။
7. **Example 7 — Asymmetric Routing Slowness (HSRP vs STP Root Mismatch)**
   - **Real-Work Issue**: HSRP Active သည် Core-A ဖြစ်နေပြီး STP Root Bridge သည် Core-B ဖြစ်နေ၍ Traffic များ Core-B → Trunk → Core-A ပတ်သွားကာ Bottleneck ဖြစ်နေသည်။
   - **Detailed Answer**: VLAN တစ်ခုတည်းအတွက် **HSRP Active Gateway** နှင့် **STP Root Bridge** ကို Core-A တစ်လုံးတည်းပေါ်တွင် အမြဲတွဲထားရသည်။

---

## 🧪 Real Lab to Practice
```cisco
show ip route
show ip ospf neighbor
show standby brief
```

👉 **နောက်တစ်ဆင့်**: [Chapter 04: Step 4 — Network Security & Edge Basics](/network-engineer/04_step4_network_security_and_edge_basics/) သို့ ဆက်လက်လေ့လာပါ။
