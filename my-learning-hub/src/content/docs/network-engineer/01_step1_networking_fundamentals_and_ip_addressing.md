---
title: "01. Step 1: Networking Fundamentals & IP Addressing (Deep-Dive)"
description: "OSI & TCP/IP Models, IPv4 Subnetting (/24, /26, /28, /30), IPv6 Basics, ARP, DHCP DORA နှင့် DNS တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ အသုံးပြုပုံ၊ ဘာကြောင့်သုံးပုံ၊ သတိထားရန်အချက်များနှင့် ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Junior မှ Mid-Level Network Engineer တစ်ယောက်အနေဖြင့် Switch/Router များကို မကိုင်မီ "ကွန်ပျူတာတစ်လုံးနှင့်တစ်လုံး ကြိုး/Wi-Fi ပေါ်တွင် မည်သို့ ရှာဖွေဆက်သွယ်ကြသနည်း" ဆိုသည့် အခြေခံယန္တရားကို အတွင်းကျကျ နားလည်ထားရပါမည်။**

---

## 🧭 ၁။ OSI & TCP/IP Models

### 📖 ဘာလဲ? (Detailed Explanation)
ကွန်ပျူတာ A မှ Web Server B သို့ Data ပို့လိုက်သည့်အခါ Data သည် တိုက်ရိုက်ခုန်ကူးသွားခြင်းမဟုတ်ဘဲ **အလွှာ (Layers)** များအတိုင်း အဆင့်ဆင့် ထုပ်ပိုး (**Encapsulation**) ပြီးမှ ကြိုး/လှိုင်းပေါ်သို့ ထွက်သွားပါသည်။ တစ်ဖက် Server B တွင် ထိုအထုပ်များကို အောက်မှ အပေါ်သို့ ပြန်ဖြည် (**Decapsulation**) ဖတ်ယူပါသည်။

```mermaid
flowchart LR
    L7["L7 Application (HTTP/DNS/SSH) -> Data"] --> L4["L4 Transport (TCP/UDP Ports) -> Segment"]
    L4 --> L3["L3 Network (IP Address / Router) -> Packet"]
    L3 --> L2["L2 Data Link (MAC Address / Switch) -> Frame"]
    L2 --> L1["L1 Physical (Cat6 / Fiber / Wi-Fi) -> Bits"]
```

- **Layer 1 (Physical)**: Ethernet Cat6 ကြိုး၊ Fiber Optic၊ SFP Module၊ Wi-Fi Radio Signals များ (1s & 0s)။
- **Layer 2 (Data Link)**: Switch များ အလုပ်လုပ်သော အလွှာ။ **MAC Address** (`AA:BB:CC:11:22:33`) နှင့် VLAN 802.1Q Tag များကို ကြည့်၍ တစ်အိမ်တည်း (Same LAN) အတွင်း Frame များ ပို့ပေးသည်။
- **Layer 3 (Network)**: Router နှင့် Layer 3 Switch များ အလုပ်လုပ်သော အလွှာ။ **IP Address** (`10.10.10.5`) ကို ကြည့်၍ မတူညီသော Subnet/Branch/Internet များကြား Packet များ လမ်းညွှန်ပေးသည်။
- **Layer 4 (Transport)**: **TCP** (Reliable — 3-Way Handshake `SYN → SYN-ACK → ACK`, Packet ပျောက်လျှင် ပြန်ပို့ပေး) နှင့် **UDP** (Fast, Stateless — VoIP/DNS/Video) တို့ ပါဝင်ပြီး **Port Numbers** (`443`, `22`, `53`) ဖြင့် App ခွဲခြားပေးသည်။
- **Layer 7 (Application)**: User မြင်ရသော HTTP/HTTPS, DNS, SSH, SMTP Protocol များ။

### ❓ ဘာကြောင့် သုံးတာလဲ? ဘာကြောင့် လုပ်ရတာလဲ? (Why Use)
- Network ပြဿနာတစ်ခု ဖြစ်လာလျှင် *"အင်တာနက်မရဘူး"* ဟု ယေဘုယျ မစဉ်းစားဘဲ **L1 ကြိုးပြတ်တာလား? L2 Switch/MAC လား? L3 IP/Route လား? L4 Firewall Port လား? L7 DNS လား?** ဟု အဆင့်လိုက် ခွဲခြားအဖြေရှာနိုင်ရန် ဖြစ်ပါသည်။

### 📍 ဘယ်လိုနေရာမှာ သုံး/လုပ်ရတာလဲ? (Where & When Used)
- Daily Helpdesk / NOC Trouble Tickets တိုင်းတွင် Root Cause ရှာဖွေရာ၌ အသုံးပြုသည်။
- System Team, App Team နှင့် ISP များသို့ Ticket Escalate လုပ်သည့်အခါ Evidence တိတိကျကျ ပြောနိုင်ရန် သုံးသည်။

### 🛠️ အသုံးပြုပုံ နှင့် လက်တွေ့ အသုံးချပုံ (How to Use Step-by-Step)
1. **L1 စစ်ခြင်း**: Switch Port LED မီးကြည့်ခြင်း / `show interface status` (`connected` vs `notconnect`)။
2. **L2 စစ်ခြင်း**: `arp -a` / `show mac address-table` ဖြင့် MAC Address တွေ့/မတွေ့ စစ်ခြင်း။
3. **L3 စစ်ခြင်း**: `ping <Gateway>`, `ping <Dest-IP>`, `tracert <Dest-IP>` စစ်ခြင်း။
4. **L4 စစ်ခြင်း**: `nc -zv <IP> 443` (**Netcat** Command ဖြစ်ပြီး `-z` = Data မပို့ဘဲ Port ပွင့်/မပွင့်စမ်းခြင်း, `-v` = အသေးစိတ်အဖြေပြခြင်း; သို့မဟုတ် Windows တွင် `Test-NetConnection <IP> -Port 443`) ဖြင့် Port ပွင့်/မပွင့် စစ်ခြင်း။
5. **L7 စစ်ခြင်း**: `nslookup <domain>` / `curl -v https://<domain>` ဖြင့် DNS နှင့် App Response စစ်ခြင်း။

> [!WARNING]
> **သတိထားရန် (What Must Be Cared For)**: `ping` သည် **Layer 3 (ICMP)** ဖြစ်ပြီး Website/Database သည် **Layer 4 (TCP 443/3306)** ဖြစ်သည်။ ထို့ကြောင့် *"Ping မိပေမယ့် App ဖွင့်မရဘူး"* ဆိုလျှင် L3 ကောင်းနေပြီး L4 Firewall Port ပိတ်နေခြင်း (သို့ Server Service Down နေခြင်း) ဖြစ်တတ်သည်။

### ✅ အသုံးပြုခြင်း၏ အကျိုးကျေးဇူးများ (Advantages)
- Troubleshooting အချိန် (MTTR) ကို နာရီပိုင်းမှ မိနစ်ပိုင်းသို့ လျှော့ချနိုင်ခြင်း။
- Cisco, Juniper, Linux, Windows, AWS အားလုံးတွင် တူညီသော Framework ဖြင့် စဉ်းစားနိုင်ခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 (L1 Physical — Port `notconnect`)**
   - **Real-Work Issue**: ဝန်ထမ်း PC Network လုံးဝ မရဘဲ Windows Taskbar တွင် Red X (No Cable) ပြနေသည်။
   - **Detailed Answer**: Switch တွင် `show interface Gi1/0/5 status` စစ်ရာ `notconnect` ပြနေသည်။ L1 ပြဿနာဖြစ်၍ Desk အောက် Patch Cord နှင့် Wall Jack ကို ပြန်ထိုး/လဲပေးခြင်းဖြင့် `connected` ပြန်ဖြစ်သည်။
2. **Example 2 (L2 `err-disabled` — Port Shutdown)**
   - **Real-Work Issue**: Cable မီးစိမ်းနေသော်လည်း ချက်ချင်း ပြန်ပိတ်သွားပြီး PC Internet မရပါ။
   - **Detailed Answer**: `show interfaces status err-disabled` စစ်ရာ `bpduguard` ကြောင့် L2 Loop ကာကွယ်ရန် Switch က Port ပိတ်ချထားခြင်းဖြစ်သည်။ Loop ဖြစ်နေသော Cable ဖြုတ်ပြီး `shutdown` → `no shutdown` ဖြင့် ပြန်ဖွင့်ရသည်။
3. **Example 3 (L2/L3 Duplicate IP Conflict)**
   - **Real-Work Issue**: ဝန်ထမ်း PC ၂ လုံး Network ၁၀ စက္ကန့်တစ်ခါ ပြတ်တောက်နေသည်။
   - **Detailed Answer**: Terminal တွင် `arp -a` (**Address Resolution Protocol** Cache ထဲရှိ IP နှင့် MAC Address စာရင်းအားလုံးကို `-a` = All ဖြင့် ထုတ်ကြည့်ခြင်း) ရိုက်စစ်ရာ IP တစ်ခုတည်းအတွက် MAC Address ၂ ခု ပြောင်းလဲနေသည်။ Static IP မှားပေးထားသော Device ကို ရှာပြီး DHCP (အလိုအလျောက် IP ပေးသောစနစ်) သို့ ပြောင်းပေးရသည်။
4. **Example 4 (L3 Missing Return Route)**
   - **Real-Work Issue**: HQ (`10.10.10.5`) မှ Branch Server (`10.20.1.10`) ကို `ping` မရဘဲ `tracert` တွင် Gateway မှာတင် `* * *` ရပ်နေသည်။
   - **Detailed Answer**: L3 Routing Table (`show ip route 10.20.1.10`) စစ်ရာ Branch Router တွင် `10.10.0.0/16` သို့ ပြန်လာမည့် Return Route မရှိခြင်းဖြစ်၍ Static/OSPF Route ထည့်ပေးရသည်။
5. **Example 5 (L4 Firewall Port Block)**
   - **Real-Work Issue**: App Server မှ DB Server (`10.20.1.10`) ကို `ping` မိသော်လည်း App က Database ချိတ်မရပါ။
   - **Detailed Answer**: `nc -zv 10.20.1.10 5432` စစ်ရာ Timeout ဖြစ်နေသည်။ L3 ကောင်းသော်လည်း L4 Firewall တွင် TCP Port `5432` ပိတ်ထားခြင်းဖြစ်၍ Firewall Rule Allow ပေးရသည်။
6. **Example 6 (L5/L6 TLS / Session Timeout)**
   - **Real-Work Issue**: Web App ဖွင့်လျှင် "Your connection is not private" သို့မဟုတ် 5s အကြာ `ERR_CONNECTION_RESET` တက်သည်။
   - **Detailed Answer**: `curl -vk https://erp.company.com` စစ်ရာ SSL Certificate Expire ဖြစ်နေခြင်း (သို့) Asymmetric Routing ကြောင့် Firewall က TCP Session ကို `RST` ချခြင်းဖြစ်၍ Cert Renew / Path Fix လုပ်ရသည်။
7. **Example 7 (L7 DNS Failure)**
   - **Real-Work Issue**: `ping 8.8.8.8` ရသော်လည်း Browser တွင် `google.com` ဖွင့်မရပါ။
   - **Detailed Answer**: `nslookup google.com 10.10.99.10` (Timeout) နှင့် `nslookup google.com 8.8.8.8` (Success) ယှဉ်စစ်ခြင်းဖြင့် Internal DNS Service Down နေကြောင်း သိရှိပြီး DNS Service ပြန်တင်ပေးရသည်။

---

## 🔢 ၂။ IPv4 Subnetting & IPv6 Basics

### 📖 ဘာလဲ? (Detailed Explanation)
**IPv4 Address** (32-bit, e.g., `192.168.10.75`) တွင် **Network Portion** (ဘယ်ရပ်ကွက်လဲ) နှင့် **Host Portion** (ဘယ်အိမ်နံပါတ်လဲ) ဟူ၍ ၂ ပိုင်း ပါဝင်သည်။ **CIDR (`/24`, `/26`, `/28`, `/30`)** သည် Network Portion တွင် Bit ဘယ်နှစ်လုံး ပါဝင်ကြောင်း သတ်မှတ်ပေးသည်။
**IPv6** သည် IPv4 ကုန်ခမ်းမှုကို ဖြေရှင်းရန် 128-bit Hexadecimal (`2001:db8:10:1::/64`) ဖြင့် တည်ဆောက်ထားပြီး Interface တိုင်းတွင် Local ဆက်သွယ်ရေးအတွက် **`fe80::/10` (Link-Local)** ရှိသည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? ဘာကြောင့် လုပ်ရတာလဲ?
- IP 500 ရှိသော Network ကြီးတစ်ခုလုံးကို `/16` တစ်ခုတည်း ထားပါက Broadcast Packet များ အားလုံးဆီ ရောက်ပြီး Network နှေးကွေးမည်။ ထို့အပြင် Router ၂ လုံးကြား IP ၂ ခုပဲ လိုသည့်နေရာတွင် `/24` ပေးမိပါက IP 252 ခု အလဟဿ ဆုံးရှုံးမည်။

### 📍 ဘယ်လိုနေရာမှာ သုံး/လုပ်ရတာလဲ?
- ရုံးခန်းအထပ်သစ်/ဌာနအသစ် IP Plan ဆွဲသည့်အခါ (`/24`, `/25`, `/26`)။
- Router-to-Router Point-to-Point WAN Link ချိတ်သည့်အခါ (`/30`, `/31`)။
- AWS VPC Subnets နှင့် Firewall ACL Rules များ ရေးသည့်အခါ (`/28`, `/32`)။

### 🛠️ အသုံးပြုပုံ နှင့် တွက်ချက်ပုံ (Step-by-Step: `192.168.10.75/28`)
1. `/28` = `255.255.255.240` → Block Size = `256 - 240 = 16` (`0, 16, 32, 48, 64, 80...`)။
2. `75` သည် `64` နှင့် `80` ကြားထဲတွင် ရှိသဖြင့် **Network ID = `192.168.10.64`**။
3. **First Usable IP** = `.65` (Gateway ထားလေ့ရှိ) | **Last Usable IP** = `.78` | **Broadcast** = `.79` (Usable `14` IPs)။

> [!CAUTION]
> **သတိထားရန် (What Must Be Cared For)**: Network ID (`.64`) နှင့် Broadcast IP (`.79`) ကို ဘယ် Device မှာမှ IP အဖြစ် ပေး၍ မရပါ! ထို့အပြင် PC ပေါ်တွင် Subnet Mask မှားရိုက်မိပါက (ဥပမာ `/24` အစား `/25` ရိုက်မိ) တခြား PC များနှင့် Broadcast/ARP မမိဘဲ တစ်ဝက်တစ်ပျက်သာ ချိတ်ဆက်နိုင်မည်။

### ✅ အသုံးပြုခြင်း၏ အကျိုးကျေးဇူးများ (Advantages)
- Broadcast Domain သေးသွား၍ LAN Speed မြန်ဆန်ခြင်း။
- IP Address ဖြုန်းတီးမှု မရှိခြင်း နှင့် Security Firewall ဖြင့် ဌာနအလိုက် တိကျစွာ ခွဲခြားထိန်းချုပ်နိုင်ခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Standard Office Floor (`/24`, 254 IPs)**
   - **Real-Work Issue**: Floor 2 တွင် ဝန်ထမ်း 180 ဦး + Printers 20 လုံး ရှိပြီး Broadcast Storm မဖြစ်အောင် Subnet ချထားပေးရမည်။
   - **Detailed Answer**: `10.10.10.0/24` (`255.255.255.0`) သတ်မှတ်ပြီး Gateway `.1`၊ Printers Static `.10–.30`၊ DHCP Pool `.50–.250` ခွဲပေးခြင်းဖြင့် Collision မရှိဘဲ Manage လုပ်ရလွယ်သည်။
2. **Example 2 — Small Dept (`/26`, 62 usable IPs)**
   - **Real-Work Issue**: HR Dept (40 PCs) အတွက် `/24` ပေးလျှင် IP 200 ကျော် ဖြုန်းတီးရာကျမည်။
   - **Detailed Answer**: `10.10.12.64/26` (`255.255.255.192`) ပေးပါ (Network `.64`, Gateway `.65`, Last `.126`, Broadcast `.127`)။ 40 PCs + 50% Growth အတွက် အတိအကျ ဖြစ်သည်။
3. **Example 3 — IT Mgmt / DMZ Subnet (`/28`, 14 usable IPs)**
   - **Real-Work Issue**: Switch/Firewall Management IPs 8 ခုအတွက် သီးသန့် Isolated Subnet လိုအပ်သည်။
   - **Detailed Answer**: `172.16.5.16/28` (`255.255.255.240`) → Usable `.17–.30` (14 IPs) ထားပြီး Firewall တွင် ထို `/28` မှသာ SSH ဝင်ခွင့်ပေးရသည်။
4. **Example 4 — Router-to-Router WAN Link (`/30`, 2 usable IPs)**
   - **Real-Work Issue**: HQ Router နှင့် Branch Router ကြား Fiber Link တွင် IP ၂ ခုပဲ လိုသည်။
   - **Detailed Answer**: `10.254.0.0/30` (`255.255.255.252`) → HQ `.1`, Branch `.2` ပေးခြင်းဖြင့် IP ဖြုန်းတီးမှု အနည်းဆုံး ဖြစ်သည်။
5. **Example 5 — Modern ISP/Core P2P Link (`/31` RFC 3021)**
   - **Real-Work Issue**: Core Switch နှင့် Router ကြား Link 20 ခုအတွက် `/30` သုံးလျှင် IP 80 ခု ကုန်မည်။
   - **Detailed Answer**: `/31` (`255.255.255.254`) သုံးခြင်းဖြင့် `.0` နှင့် `.1` ၂ ခုလုံး Usable ဖြစ်ပြီး IP 50% သက်သာသည်။
6. **Example 6 — Loopback / Bastion Host Whitelist (`/32`)**
   - **Real-Work Issue**: Production DB Port `5432` ကို Admin Laptop တစ်လုံးတည်းသာ ဝင်ခွင့်ပေးလိုသည်။
   - **Detailed Answer**: `10.10.99.5/32` (`255.255.255.255`) ဖြင့် Firewall Rule ရေးခြင်းဖြင့် ထို IP တစ်ခုတည်းကိုသာ အတိအကျ ခွင့်ပြုနိုင်သည်။
7. **Example 7 — IPv6 Dual-Stack Office (`2001:db8:10:1::/64`)**
   - **Real-Work Issue**: Mobile/Cloud App Team က IPv6 Testing လုပ်ရန် Office LAN တွင် IPv6 လိုအပ်သော်လည်း Legacy Software များက IPv4 ကိုသာ သုံးနေဆဲ ဖြစ်သည်။
   - **Detailed Answer**: **Dual-Stack** (Switch/Router နှင့် PC များပေါ်တွင် **IPv4 နှင့် IPv6 နှစ်မျိုးလုံးကို တပြိုင်တည်း တွဲဖွင့်သုံးခြင်း**) စနစ်သုံး၍ Core SVI တွင် `ipv6 address 2001:db8:10:1::1/64` ထည့်ပေးလိုက်ရုံဖြင့် PC များက IPv4 ဆက်သုံးနိုင်သလို SLAAC (Stateless Address Autoconfiguration) ဖြင့် IPv6 ပါ Auto-assign ရရှိမည်။

---

## ⚙️ ၃။ Core Network Services: ARP, DHCP & DNS

### 📖 ဘာလဲ? (Detailed Explanation)
```mermaid
sequenceDiagram
    participant PC as New Staff PC
    participant SW as Core L3 Switch (Relay)
    participant DHCP as DHCP Server (VLAN 99)
    participant DNS as DNS Server

    PC->>SW: 1. DHCP Discover (Broadcast)
    SW->>DHCP: 2. Forward via ip helper-address (Unicast)
    DHCP-->>PC: 3. Offer -> Request -> Ack (IP: 10.10.10.55)
    PC->>SW: 4. ARP Request (Who has 10.10.10.1?)
    SW-->>PC: 5. ARP Reply (MAC: AA:BB:CC:00:01)
    PC->>DNS: 6. DNS Query (erp.company.com?) -> 10.20.1.15
```
- **ARP (Address Resolution Protocol)**: Layer 3 **IP Address** (`10.10.10.1`) မှ Switch များ နားလည်သော Hardware **MAC Address** (`AA:BB:...`) သို့ ပြောင်းလဲရှာဖွေပေးသော Protocol (PC က Broadcast အော်မေးပြီး Router က Unicast ပြန်ဖြေ)။
- **DHCP (Dynamic Host Configuration Protocol — DORA Process)**: Client PC များကို IP, Subnet Mask, Gateway, DNS တို့ကို အလိုအလျောက် ပေးသောစနစ်ဖြစ်ပြီး အဆင့် ၄ ဆင့် (**D**iscover = PC က IP ပေးမယ့်သူ အော်ရှာ → **O**ffer = Server က IP ကမ်းလှမ်း → **R**equest = PC က ယူမယ်ဟု တောင်းခံ → **A**cknowledge = Server က Lease Time ဖြင့် အတည်ပြု) ဖြင့် အလုပ်လုပ်သည်။
- **DHCP Relay (`ip helper-address`)**: Client PC များက VLAN 10 ထဲရှိပြီး DHCP Server က VLAN 99 ထဲ ရှိနေလျှင် DHCP Discover Broadcast သည် Router ကို မဖြတ်နိုင်ပါ။ ထို့ကြောင့် Core Switch `interface Vlan10` ပေါ်တွင် `ip helper-address <DHCP-IP>` ထည့်၍ Broadcast ကို Unicast ပြောင်းပြီး DHCP Server ဆီ ပို့ပေးခြင်းကို **DHCP Relay** ဟု ခေါ်သည်။
- **DNS (Domain Name System)**: လူသားများ မှတ်မိလွယ်သော Domain Name (`erp.company.com`) မှ Server IP (`10.20.1.15`) သို့ ဘာသာပြန်ပေးသော စနစ်။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Laptop ရာချီ/ထောင်ချီ ရှိသော ရုံးတွင် Manual IP ရိုက်ထည့်ပါက IP Conflict ဖြစ်မည် → **DHCP** ဖြင့် Auto ပေးရသည်။
- DHCP Server သည် Server VLAN 99 ထဲတွင် သီးသန့်ရှိနေပါက Client Broadcast များ ရောက်နိုင်ရန် Core Switch တွင် **`ip helper-address`** ထည့်ပေးရသည်။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန် (How to Use & Gotchas)
- **ARP Check**: `arp -a` (Win/Mac) / `ip neigh` (Linux) / `show ip arp` (Cisco)။
- **DHCP Relay**: Core Switch `interface Vlan10` ပေါ်တွင် `ip helper-address 10.10.99.10` ထည့်ပါ။
- **⚠️ Gotcha**: Guest Wi-Fi (`/24` = 254 IPs) တွင် DHCP Lease Time ကို `7 days` ထားမိပါက ဧည့်သည်များ ပြန်သွားသော်လည်း IP မလွတ်ဘဲ Pool ပြည့်သွားတတ်သည် → Guest VLAN တွင် Lease Time ကို **2 hours** ထားပါ!

### ✅ အကျိုးကျေးဇူးများ (Advantages)
- Zero Manual IP Config for Users, IP Conflict ကင်းဝေးခြင်း, Server IP ပြောင်းလျှင် DNS Record ပြောင်းရုံဖြင့် User အားလုံး ဆက်သုံးနိုင်ခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — ARP Gateway Lookup Failure**
   - **Real-Work Issue**: PC `10.10.10.5` က Gateway `10.10.10.1` ကို Ping မရ၊ `arp -a` တွင် `10.10.10.1` ဘေး၌ `incomplete` ပြနေသည်။
   - **Detailed Answer**: Layer 2 VLAN မတူခြင်း သို့ Switch Trunk ပြတ်နေ၍ ARP Broadcast Reply ပြန်မလာခြင်းဖြစ်သည် → Switch Port VLAN ကို စစ်ဆေးပြင်ဆင်ရသည်။
2. **Example 2 — HSRP Failover Slow Convergence (GARP — Gratuitous ARP)**
   - **Real-Work Issue**: Core-A Down ပြီး Core-B Active Gateway ဖြစ်သွားသော်လည်း Switch MAC Table ဟောင်းထဲတွင် Gateway MAC သည် Core-A Port မှာပဲ ကျန်နေသဖြင့် 10 seconds ကြာ Traffic ပျောက်နေသည်။
   - **Detailed Answer**: **HSRP (Hot Standby Router Protocol)** Active ဖြစ်သွားသော Core-B က ဘယ်သူမှ မမေးဘဲ *"ငါ့ MAC Address က ဒီ Port မှာ ရောက်နေပြီ!"* ဟု Switch များဆီ ကြေညာပေးသော **GARP (Gratuitous Address Resolution Protocol)** Packet ပို့ပေးမှသာ Access Switch များက MAC Table ကို ချက်ချင်း Update လုပ်ပေးပြီး Failover မြန်ဆန်မည်။
3. **Example 3 — DHCP Relay (`ip helper-address`) Missing**
   - **Real-Work Issue**: VLAN 10 PC အသစ်များ DHCP IP မရဘဲ `169.254.x.x` ဖြစ်နေသည် (DHCP Server သည် VLAN 99 `10.10.99.10` တွင် ရှိ)။
   - **Detailed Answer**: DHCP Discover Broadcast သည် Router မဖြတ်နိုင်သဖြင့် Core Switch `interface Vlan10` တွင် **`ip helper-address 10.10.99.10`** ထည့်ပေးရသည်။
4. **Example 4 — Guest Wi-Fi DHCP Pool Exhaustion**
   - **Real-Work Issue**: နေ့လယ်ပိုင်းတွင် Guest Wi-Fi ဝင်မရတော့ဘဲ DHCP Pool 254 IPs ပြည့်နေသည်။
   - **Detailed Answer**: Lease Time `7 days` ထားမိ၍ ဧည့်သည်ပြန်သွားသော်လည်း IP မလွတ်ခြင်းဖြစ်သည် → Guest VLAN Lease Time ကို **2 hours** သို့ လျှော့ချရသည်။
5. **Example 5 — Printer IP Changing After Reboot**
   - **Real-Work Issue**: Power ပြတ်ပြီး ပြန်တက်လာတိုင်း Network Printer IP ပြောင်းသွား၍ ဝန်ထမ်းများ Print ထုတ်မရပါ။
   - **Detailed Answer**: DHCP Server တွင် Printer ၏ MAC Address ကို **DHCP Reservation** (Static IP `10.10.10.15`) ချိတ်ပေးထားရသည်။
6. **Example 6 — Split-Horizon DNS for Internal ERP**
   - **Real-Work Issue**: ရုံးတွင်း PC များက `erp.company.com` ခေါ်လျှင် Public IP မှတဆင့် Firewall ပတ်ဝင်နေ၍ နှေးနေသည်။
   - **Detailed Answer**: Internal DNS တွင် `erp.company.com` ကို Private IP (`10.20.1.50`) ထည့်ပေးပြီး External DNS တွင် Public IP (`203.0.113.50`) ထားရသည်။
7. **Example 7 — Zero-Downtime Web Migration (DNS TTL)**
   - **Real-Work Issue**: Web Server IP ပြောင်းလိုက်သော်လည်း Customer တစ်ဝက်က Server အဟောင်းဆီ ဆက်ရောက်နေသည်။
   - **Detailed Answer**: Migration မလုပ်မီ ၂၄ နာရီအလိုတွင် DNS `A` Record TTL ကို `3600s` မှ **`60s`** သို့ ကြိုလျှော့ထားမှ Cutover ချိန် 1 minute အတွင်း အားလုံး Server အသစ်ဆီ ရောက်မည်။

---

## 🧪 Real Lab to Practice (Terminal Verification Lab)
```bash
# 1. Inspect IP, Subnet Mask & Default Gateway
ip addr show || ifconfig
ip route show || netstat -rn

# 2. Check ARP cache (IP -> MAC)
arp -a

# 3. Compare Local DNS vs Public DNS (8.8.8.8)
dig +short google.com
dig @8.8.8.8 +short google.com
```

👉 **နောက်တစ်ဆင့်**: [Chapter 02: Step 2 — Switching & Local Area Networks (Layer 2)](/network-engineer/02_step2_switching_and_lan_layer2/) သို့ ဆက်လက်လေ့လာပါ။
