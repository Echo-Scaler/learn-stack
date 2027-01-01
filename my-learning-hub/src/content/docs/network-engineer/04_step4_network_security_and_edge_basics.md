---
title: "04. Step 4: Network Security & Edge Basics — Deep-Dive"
description: "NAT/PAT, ACLs & Firewall Rules, Site-to-Site IPsec vs Remote VPN, Device Hardening & AAA/RADIUS တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ အသုံးပြုပုံ၊ ဘာကြောင့်သုံးပုံ၊ သတိထားရန်အချက်များနှင့် ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Junior မှ Mid-Level Network Engineer များသည် Firewall Rule ဖတ်တတ်ခြင်း၊ Blocked Traffic ရှာဖွေခြင်း၊ VPN ချိတ်ဆက်ခြင်းနှင့် Switch/Router Device Hardening လုပ်ခြင်းတို့ကို နေ့စဉ် လုပ်ဆောင်ရပါသည်။**

---

## 🌐 ၁။ NAT / PAT (Network & Port Address Translation)

### 📖 ဘာလဲ? (Detailed Explanation)
ရုံးတွင်းသုံး Private IPs (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) များသည် Public Internet ပေါ်တွင် Route လုပ်၍ မရပါ။ **NAT (Network Address Translation)** နှင့် **PAT (Port Address Translation)** တို့သည် Edge Router / Firewall ပေါ်တွင် Internal Private IP ကို Public IP အဖြစ် ဘာသာပြန်ပေးသော နည်းပညာဖြစ်သည်:
- **PAT (Port Address Translation / NAT Overload — 95% Usage)**: ဝန်ထမ်း PC ၅၀၀ လုံးက ISP Public IP (`203.0.113.10`) တစ်ခုတည်းကို Source Port (`50001`, `50002`, ...) ခွဲ၍ Internet ထွက်သုံးခြင်း။
- **Static NAT (1-to-1 Network Address Translation)**: Internal **DMZ (Demilitarized Zone — Public မှ ဝင်ခွင့်ပေးသော Server Zone)** Web Server (`172.16.10.20`) ကို Public IP (`203.0.113.20`) နှင့် 1-to-1 ချိတ်၍ Internet မှ ဝင်ခွင့်ပေးခြင်း။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Public IPv4 ရှားပါးမှု/ဈေးကြီးမှုကို ဖြေရှင်းရန်နှင့် Internal IP Structure ကို Internet မှ မမြင်ရအောင် ဖုံးကွယ်ရန် (Office Internet Gateway တွင် PAT, Public DMZ Server တွင် Static NAT)။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
ip access-list standard NAT_LAN
 permit 10.10.0.0 0.0.255.255
ip nat inside source list NAT_LAN interface GigabitEthernet0/1 overload
```
> [!WARNING]
> **သတိထားရန်**: Site-to-Site VPN ချိတ်ထားသော Branch Traffic များကို PAT မလုပ်မိစေရန် **NAT Exemption (No-NAT)** Rule ထည့်ပေးရမည်! ထို့အပြင် User 5,000+ ရှိသော Office တွင် Public IP ၁ ခုတည်းသာ PAT လုပ်ပါက Port Exhaustion (~64k ports) ဖြစ်တတ်၍ NAT Pool သုံးပါ။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Office PAT Port Exhaustion**
   - **Real-Work Issue**: User 5,000+ Campus တွင် ISP Public IP ၁ ခုတည်းကို PAT လုပ်ထားရာ နေ့လယ်ပိုင်း Website များ Timeout တက်နေသည်။
   - **Detailed Answer**: Public IP ၁ ခုတွင် ~64,000 Ports သာ ရှိ၍ PAT Table ပြည့်သွားခြင်း → `ip nat pool` ဖြင့် Public IP 4 ခု ခွဲပေးရသည်။
2. **Example 2 — DMZ Web Server Unreachable (Static 1-to-1 NAT)**
   - **Real-Work Issue**: Internal Server `172.16.10.20` ကို Internet မှ ဝင်ခွင့်ပေးရန် လိုအပ်သည်။
   - **Detailed Answer**: `ip nat inside source static 172.16.10.20 203.0.113.20` ဖြင့် Public IP နှင့် 1-to-1 ချိတ်ပေးပြီး Firewall Port `443` ဖွင့်ပေးရသည်။
3. **Example 3 — Site-to-Site VPN Broken by PAT (No-NAT)**
   - **Real-Work Issue**: HQ မှ Branch Server (`10.20.10.20`) ကို Ping မရဘဲ Firewall Session တွင် Public IP ဖြင့် ထွက်သွားနေသည်။
   - **Detailed Answer**: NAT Table အပေါ်ဆုံးတွင် `10.10.0.0/16 → 10.20.0.0/16` အတွက် **NAT Exemption (No-NAT)** Rule ထည့်ပေးရသည်။
4. **Example 4 — Port Forwarding (VIP)**
   - **Real-Work Issue**: Public IP `203.0.113.10:8443` ကို Internal App `10.10.20.5:443` သို့ ဝင်စေလိုသည်။
   - **Detailed Answer**: `ip nat inside source static tcp 10.10.20.5 443 203.0.113.10 8443` ဖြင့် Port Mapping လုပ်ပေးရသည်။
5. **Example 5 — Hairpin NAT (NAT Loopback)**
   - **Real-Work Issue**: ရုံးတွင်း PC က Company Web Server ၏ Public Domain (`203.0.113.20`) ကို ရိုက်ခေါ်လျှင် ဝင်မရပါ (အပြင် Internet မှတော့ ရသည်)။
   - **Detailed Answer**: Inside Interface မှ ထွက်ပြီး Inside Server ဆီ ပြန်ဝင်မည့် **Hairpin NAT** (သို့ Split-Horizon DNS) ထည့်ပေးရသည်။
6. **Example 6 — P2P / Torrent Exhausting NAT Table**
   - **Real-Work Issue**: User ၁ ဦးတည်းက Torrent ဖွင့်ထား၍ `show ip nat translations` တွင် Sessions 30,000 ပြည့်နေသည်။
   - **Detailed Answer**: Firewall တွင် Per-User Max Session Limit (e.g., 1,000 sessions/IP) နှင့် Application Control ပိတ်ပေးရသည်။
7. **Example 7 — Asymmetric NAT on Dual-ISP**
   - **Real-Work Issue**: Traffic က ISP-A မှ ထွက်ပြီး ISP-B မှ ပြန်ဝင်လာ၍ Connection Drop ဖြစ်နေသည်။
   - **Detailed Answer**: ISP-A Interface တွင် ISP-A Public IP နှင့်သာ NAT လုပ်ပြီး Policy-Based Routing (PBR) ဖြင့် Outbound/Inbound Symmetric ဖြစ်အောင် ညှိရသည်။

---

## 🛡️ ၂။ Access Control Lists (ACLs) & Firewall Rules

### 📖 ဘာလဲ? (Detailed Explanation)
**ACL (Access Control List)** နှင့် Firewall Rules များသည် Network Interface ပေါ်သို့ ဝင်/ထွက်လာသော Packet များကို **Source IP, Destination IP, Protocol, Port** များ စစ်ဆေး၍ `PERMIT` သို့မဟုတ် `DENY` လုပ်ပေးသော Security Gatekeeper များဖြစ်သည်:
- **Top-Down Processing**: Rule များကို အပေါ်မှ အောက်သို့ စစ်ပြီး ပထမဆုံး Match ဖြစ်သော Rule တွင် ရပ်သွားသည်။
- **Implicit Deny**: ACL တိုင်း၏ အောက်ဆုံးတွင် မမြင်ရသော **`deny ip any any`** ပါရှိသည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Guest Wi-Fi မှ Corporate Server ထဲ မဝင်နိုင်စေရန်၊ App Server မှ DB Port `5432` တစ်ခုတည်းသာ ဝင်ခွင့်ပေးရန် (Zero-Trust Segmentation)။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
ip access-list extended GUEST_WIFI_IN
 permit udp 192.168.30.0 0.0.0.255 any eq 53
 permit tcp 192.168.30.0 0.0.0.255 any eq 443
 deny   ip 192.168.30.0 0.0.0.255 10.0.0.0 0.255.255.255 log
 permit ip any any
```
> [!CAUTION]
> **သတိထားရန်**: `deny` Rule တစ်ကြောင်းတည်း ရေးပြီး `permit ip any any` (သို့ Specific Permit) မထည့်ဘဲ Interface ပေါ် Apply လုပ်မိပါက **Implicit Deny ကြောင့် Traffic အားလုံး ပြတ်သွားမည်!**

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Guest Wi-Fi Accessing Finance Server**
   - **Real-Work Issue**: ဧည့်သည်တစ်ဦးက `Guest-WiFi` (`192.168.30.0/24`) မှ Internal Finance Server (`10.10.20.10`) ကို Ping/Scan လုပ်နိုင်နေသည်။
   - **Detailed Answer**: Guest VLAN Inbound ACL တွင် `permit udp ... eq 53`, `permit tcp ... eq 443`, `deny ip 192.168.30.0 0.0.0.255 10.0.0.0 0.255.255.255 log`, `permit ip any any` ထည့်ပေးရသည်။
2. **Example 2 — Brute-Force SSH Attempts on Core Switch**
   - **Real-Work Issue**: Syslog တွင် Unknown Internal IP များမှ Core Switch SSH သို့ Login ကြိုးစားနေကြောင်း တက်နေသည်။
   - **Detailed Answer**: Standard ACL `ADMIN_ONLY` (`permit 10.10.99.0 0.0.0.15`) ဆောက်ပြီး `line vty 0 15` တွင် `access-class ADMIN_ONLY in` တပ်ဆင်ရသည်။
3. **Example 3 — App-to-DB Port Opening**
   - **Real-Work Issue**: App Server (`10.20.1.50`) မှ DB Server (`10.30.1.10`) Port `5432` သို့ ချိတ်မရပါ။
   - **Detailed Answer**: Firewall တွင် Source `10.20.1.50/32`, Dest `10.30.1.10/32`, Port `TCP 5432` တစ်ခုတည်းသာ `ALLOW + LOG` ဖွင့်ပေးရသည် (`Any` မသုံးရ!)။
4. **Example 4 — ACL Rule Order Bug Outage**
   - **Real-Work Issue**: Engineer က `deny ip any any log` ကို Rule #1 မှာ ထည့်မိပြီး `permit tcp ... eq 443` ကို Rule #2 မှာ ထည့်မိ၍ Traffic အားလုံး ပိတ်သွားသည်။
   - **Detailed Answer**: ACL သည် Top-Down စစ်သဖြင့် Specific `permit` Rules များကို အပေါ်ဆုံးထားပြီး `deny` ကို အောက်ဆုံး ထားရမည်။
5. **Example 5 — Stateless Router ACL Dropping Return Traffic**
   - **Real-Work Issue**: Router Interface တွင် Outbound TCP `443` ဖွင့်ထားသော်လည်း Return Packet ပြန်မဝင်နိုင်ပါ။
   - **Detailed Answer**: Router ACL သည် Stateless ဖြစ်၍ Inbound ACL တွင် `permit tcp any 10.10.0.0 0.0.255.255 established` ထည့်ပေးရသည် (Stateful Firewall တွင်မူ Auto ရသည်)။
6. **Example 6 — Implicit Deny Outage**
   - **Real-Work Issue**: Bad IP `10.10.5.5` တစ်လုံးတည်း Block ရန် `deny ip host 10.10.5.5 any` တစ်ကြောင်းတည်း ရေးပြီး Apply လုပ်မိ၍ Subnet တစ်ခုလုံး ပြတ်သွားသည်။
   - **Detailed Answer**: ACL အောက်ဆုံးတွင် မမြင်ရသော `deny ip any any` ရှိသဖြင့် အောက်ဆုံး၌ `permit ip any any` ထည့်ပေးရမည်။
7. **Example 7 — Firewall Rule Audit & Cleanup**
   - **Real-Work Issue**: Firewall တွင် Rule 500 ကျော် ရှိနေပြီး Security Audit တွင် Unused Rules များ ရှင်းခိုင်းသည်။
   - **Detailed Answer**: ၆ လကြာ Hit Count = `0` ဖြစ်နေသော Legacy Rules များကို Disable → 2 weeks စောင့် → Delete လုပ်ရသည်။

---

## 🔐 ၃။ VPN Basics, Device Hardening & AAA/RADIUS

### 📖 ဘာလဲ? (Detailed Explanation)
```mermaid
flowchart LR
    WFH["WFH Staff Laptop"] -->|"Remote-Access VPN (SSL/MFA)"| FW["HQ Firewall"]
    FW <-->|"Site-to-Site IPsec VPN (IKEv2)"| Branch["Branch Office / AWS VPC"]
    FW -->|"RADIUS / TACACS+"| AD["Active Directory / AAA Server"]
```
- **Site-to-Site IPsec VPN (Internet Protocol Security Virtual Private Network)**: HQ ↔ Branch (သို့ **AWS VPC — Amazon Web Services Virtual Private Cloud**) ကြား Public Internet ပေါ်မှ Encrypted Tunnel (**IKEv2 — Internet Key Exchange Version 2** + **ESP — Encapsulating Security Payload**) ဖြင့် ချိတ်ဆက်ခြင်း။
- **Remote-Access VPN**: **WFH (Work From Home)** ဝန်ထမ်း Laptop မှ Client App + **MFA (Multi-Factor Authentication)** ဖြင့် ရုံး Network ထဲ ဝင်ခြင်း။
- **Device Hardening & AAA (Authentication, Authorization, Accounting)**: Telnet (Plaintext) ပိတ်၍ **SSHv2 (Secure Shell Version 2)** ဖွင့်ခြင်း, **Port Security** ဖြင့် MAC ကန့်သတ်ခြင်း, **RADIUS (Remote Authentication Dial-In User Service)** / **TACACS+ (Terminal Access Controller Access-Control System Plus)** ဖြင့် Central User Auth & Audit Logging လုပ်ခြင်း။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Leased Line ဈေးကြီးမှုကို သက်သာစေပြီး Internet ပေါ်တွင် Encrypted Private Link ရရှိရန် (Multi-branch, WFH, Hybrid AWS) နှင့် Switch/Router များ Hack မခံရစေရန်။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — HQ ↔ Branch IPsec Phase 1/2 Mismatch**
   - **Real-Work Issue**: Branch Office VPN Tunnel လုံးဝ မတက်ဘဲ `IKE Proposal Mismatch` ပြနေသည်။
   - **Detailed Answer**: နှစ်ဖက် Firewall တွင် IKEv2 Encryption (`AES-256`), Integrity (`SHA-256`), DH Group (`Group 14`) နှင့် Pre-shared Key များ ၁၀၀% တူညီအောင် ညှိပေးရသည်။
2. **Example 2 — AWS VPC Dual-Tunnel VPN**
   - **Real-Work Issue**: On-Premise မှ AWS RDS/EC2 ချိတ်ရာ Tunnel 1 ကျသွားတိုင်း Connection ပြတ်နေသည်။
   - **Detailed Answer**: AWS Virtual Private Gateway (VGW) က Tunnel ၂ ခု ပေးထားသဖြင့် Firewall တွင် Tunnel 1 & Tunnel 2 နှစ်ခုလုံး + eBGP ချိတ်ထားမှ Redundancy ရမည်။
3. **Example 3 — WFH VPN Saturating Office Internet (Split-Tunnel)**
   - **Real-Work Issue**: ဝန်ထမ်း 200 WFH လုပ်ချိန် Zoom/YouTube Traffic များပါ HQ VPN ထဲ ဖြတ်၍ HQ Internet ပြည့်သွားသည်။
   - **Detailed Answer**: **Split-Tunnel** ဖွင့်၍ `10.10.0.0/16` Corporate Traffic ကိုသာ VPN ထဲ ပို့ပြီး ကျန် Internet Traffic ကို အိမ် Internet မှ တိုက်ရိုက်ထွက်စေရသည်။
4. **Example 4 — High-Security Finance WFH (Full-Tunnel + MFA)**
   - **Real-Work Issue**: Finance Team Public Cafe Wi-Fi သုံးလျှင် Man-in-the-Middle Attack မှ ကာကွယ်ရန် လိုအပ်သည်။
   - **Detailed Answer**: **Full-Tunnel VPN + Hardware/App MFA** သုံး၍ Traffic အားလုံး HQ Next-Gen Firewall Inspection မှ ဖြတ်ထွက်စေရသည်။
5. **Example 5 — Overlapping Branch Subnet Failure**
   - **Real-Work Issue**: Branch Office အသစ် ချိတ်ရာ HQ ရော Branch ပါ `192.168.1.0/24` တူနေ၍ VPN Routing ပျက်သွားသည်။
   - **Detailed Answer**: Branch ကို `10.20.0.0/16` သို့ Re-IP လုပ်ခြင်း (သို့ ယာယီ Bi-directional NAT သုံးခြင်း) ဖြင့် ဖြေရှင်းရသည်။
6. **Example 6 — Plaintext Telnet & Rogue Wall Port Security**
   - **Real-Work Issue**: Security Audit တွင် Switch များပေါ်၌ Telnet ဖွင့်ထားခြင်းနှင့် Lobby Port တွင် ခွင့်ပြုချက်မရှိသော Laptop ထိုးနိုင်ခြင်းတို့ Fail ဖြစ်သည်။
   - **Detailed Answer**: `transport input ssh` (SSHv2 only) နှင့် `switchport port-security maximum 2` + `violation restrict` တပ်ဆင်ရသည်။
7. **Example 7 — Ex-Employee Still Having Switch Access (AAA/RADIUS)**
   - **Real-Work Issue**: Admin တစ်ဦး အလုပ်ထွက်သွားသော်လည်း Switch 50 လုံးတွင် Shared Local Password မပြောင်းရသေး၍ Risk ရှိနေသည်။
   - **Detailed Answer**: Switch 50 လုံးကို **TACACS+ / RADIUS (Active Directory)** နှင့် ချိတ်ထားခြင်းဖြင့် AD Account ၁ ခုတည်း Disable လုပ်ရုံဖြင့် Switch အားလုံး Login ပိတ်သွားမည်။

---

## 🧪 Real Lab to Practice
```cisco
show ip nat translations
show access-lists
show ip ssh
```

👉 **နောက်တစ်ဆင့်**: [Chapter 05: Step 5 — Everyday Operations & Troubleshooting](/network-engineer/05_step5_operations_troubleshooting_and_change_management/) သို့ ဆက်လက်လေ့လာပါ။
