---
title: "05. Step 5: Operations, Troubleshooting & Change Mgmt — Deep-Dive"
description: "CLI Diagnostics, Wireshark Packet Capture, SNMP/Syslog/NTP, Console/Backups နှင့် Change Management Discipline တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ အသုံးပြုပုံ၊ ဘာကြောင့်သုံးပုံ၊ သတိထားရန်အချက်များနှင့် ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Junior/Mid Network Engineer များသည် အချိန်၏ ၇၀% ကို Ticket စစ်ဆေးခြင်း (`ping`, `tracert`, `Wireshark`), Monitoring Alert ကြည့်ခြင်း (`SNMP`, `Syslog`, `NTP`) နှင့် Safe Change Management (`reload in 10`) တို့တွင် အသုံးပြုကြပါသည်။**

---

## 🔍 ၁။ Command-Line Diagnostics & Wireshark Packet Capture

### 📖 ဘာလဲ? (Detailed Explanation)
```mermaid
flowchart LR
    Ticket["User Ticket: App Slow / Down"] --> L3["1. ping / tracert / mtr (L3 Path)"]
    L3 --> L7["2. nslookup / dig (DNS L7)"]
    L7 --> L4["3. ss -tulnp / nc -zv (Port L4)"]
    L4 --> PCAP["4. tcpdump / Wireshark (Packet Proof)"]
```
- **CLI (Command-Line Interface) Diagnostics**: OS Terminal မှ `ping` (**L3 Reachability**), `tracert`/`mtr` (**My Traceroute** — Hop-by-hop Loss/Latency), `dig`/`nslookup` (**Domain Information Groper / Name Server Lookup** — DNS စစ်ခြင်း), `arp -a` (**Address Resolution Protocol** Cache), နှင့် `ss -tulnp`/`netstat -ano` (**Socket Statistics** — Listening Ports စစ်ခြင်း) တို့ကို စစ်ဆေးခြင်း။
- **Wireshark (Deep Packet Inspection)**: Wire ပေါ်တွင် ဖြတ်သန်းနေသော Packet များကို ဖမ်းယူ၍ **TCP (Transmission Control Protocol)** Handshake, Retransmission, DNS Errors, ARP Conflict များကို မျက်မြင်သက်သေ ရှာဖွေခြင်း။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- ခန့်မှန်းချက် (Guessing) ဖြင့် မပြောဘဲ Packet-level Evidence ဖြင့် Root Cause ကို အတိအကျ သက်သေပြနိုင်ရန် (Intermittent Drops, TCP Resets, Firewall Block Tickets)။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```bash
ping -c 5 10.10.10.1 && traceroute -n 8.8.8.8
dig +short erp.company.com
ss -tulnp | grep 443
sudo tcpdump -i any -n -c 20 port 443
```
> [!WARNING]
> **သတိထားရန်**: Router/Firewall များသည် `ICMP ping` ကို Drop လုပ်ထားတတ်သော်လည်း Web Port `443` ဖွင့်ထားတတ်သည်! ထို့ကြောင့် `ping` မရတိုင်း Server Down ဟု မသတ်မှတ်ဘဲ `nc -zv <IP> 443` ဖြင့် TCP Port ကိုပါ စစ်ပါ။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — Large File/Web Hang Over VPN (MTU Check)**
   - **Real-Work Issue**: VPN ပေါ်တွင် `ping` ရသော်လည်း Large Web Page / File Upload လုပ်လျှင် Hang ဖြစ်နေသည်။
   - **Detailed Answer**: `ping -f -l 1472 10.20.1.10` (Win) / `ping -M do -s 1472` (Linux) Run ၍ Fragmentation Needed ပြလျှင် Tunnel MTU 1400 / TCP MSS 1360 ညှိပေးရသည်။
2. **Example 2 — Proving ISP Packet Loss (`mtr`)**
   - **Real-Work Issue**: Internet နှေးနေသော်လည်း ISP က "သူတို့ဘက်က ကောင်းတယ်" ဟု ငြင်းနေသည်။
   - **Detailed Answer**: `mtr -n -c 100 8.8.8.8` Run ၍ Hop #1–#2 (Local LAN/FW) Loss 0% ဖြစ်ပြီး Hop #5 (ISP Core) တွင် 15% Loss ဖြစ်နေကြောင်း Screenshot Proof ပို့ရသည်။
3. **Example 3 — DNS Split-Brain Cache Bug**
   - **Real-Work Issue**: Web Server IP ပြောင်းပြီးသော်လည်း ရုံးတွင်း PC များက Server အဟောင်းဆီ ဆက်ရောက်နေသည်။
   - **Detailed Answer**: `dig @10.10.99.10 erp.co` (Old IP) နှင့် `dig @8.8.8.8 erp.co` (New IP) ယှဉ်စစ်၍ Internal DNS Record Update + Cache Flush လုပ်ရသည်။
4. **Example 4 — App Team Blaming Firewall (`ss -tulnp`)**
   - **Real-Work Issue**: Developer က *"Firewall မှာ Port 8080 ပိတ်နေလို့ App ဝင်မရဘူး"* ဟု Ticket တင်လာသည်။
   - **Detailed Answer**: App Server ပေါ်တွင် `ss -tulnp | grep 8080` စစ်ရာ Empty (Service Down/Listening on `127.0.0.1` only) ဖြစ်နေကြောင်း Evidence ပြန်ပေးရသည်။
5. **Example 5 — Wireshark SYN-Only Firewall Drop**
   - **Real-Work Issue**: Client က Payment Gateway Port `443` ချိတ်မရဘဲ Timeout တက်နေသည်။
   - **Detailed Answer**: Wireshark Filter `tcp.port == 443 && tcp.flags.syn == 1` ကြည့်ရာ `SYN` ပဲ ထွက်ပြီး `SYN,ACK` ပြန်မလာ၍ Upstream Firewall Drop ဖြစ်ကြောင်း သက်သေပြနိုင်သည်။
6. **Example 6 — Wireshark Retransmission Storm**
   - **Real-Work Issue**: File Server Copy ကူးလျှင် 100KB/s ပဲ ရပြီး အလွန်နှေးနေသည်။
   - **Detailed Answer**: Wireshark `tcp.analysis.retransmission` တွင် Packet အနီ/အမည်းများစွာ တက်နေ၍ Switch Port Duplex Mismatch သို့ Bad Cable ရှာတွေ့နိုင်သည်။
7. **Example 7 — Wireshark Duplicate IP Detection**
   - **Real-Work Issue**: Finance PC တစ်လုံး ခဏခဏ Network ပြတ်နေသည်။
   - **Detailed Answer**: Wireshark Filter `arp.duplicate-address-detected` ဖြင့် IP Conflict ဖြစ်စေသော Rogue Device MAC Address ကို ချက်ချင်း ဖမ်းနိုင်သည်။

---

## 📊 ၂။ Monitoring (SNMP, Syslog, NTP) & Change Management Discipline

### 📖 ဘာလဲ? (Detailed Explanation)
- **SNMPv3 (Simple Network Management Protocol Version 3 — Encrypted)**: **NMS (Network Management System)** (Zabbix/LibreNMS) က Switch/Router များ၏ CPU, RAM, Interface Bandwidth, **CRC (Cyclic Redundancy Check — Cable/Fiber ချို့ယွင်းမှုကြောင့် Error ဖြစ်သော Packet များ)** Errors များကို Poll လုပ်၍ Graph & Alert ထုတ်ပေးခြင်း။
- **Syslog (System Logging Protocol)**: Switch Port Up/Down, OSPF Neighbor Flap, Failed SSH Login Events များကို Central Log Server သို့ Real-time ပို့သိမ်းခြင်း။
- **NTP (Network Time Protocol)**: Device အားလုံး၏ Clock ကို တစ်ပြေးညီ ညှိပေးခြင်း (Log Correlation အတွက် မဖြစ်မနေ လိုအပ်)။
- **Change Management (`reload in 10`) & OOB (Out-of-Band Console)**: Remote Config Change မလုပ်မီ Backup ယူခြင်း, `reload in 10` Safety Net ချထားခြင်း, နှင့် SSH ပြတ်သွားလျှင် USB-to-RJ45 Console Cable ဖြင့် **OOB (Out-of-Band)** တိုက်ရိုက်ဝင်ပြင်နိုင်ခြင်း။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- User မတိုင်ခင် ပြဿနာကို Proactive ကြိုသိနိုင်ရန် (SNMP/Syslog) နှင့် Remote Change ကြောင့် Network Lockout မဖြစ်စေရန် (`reload in 10`)။

> [!CAUTION]
> **Change Safety Golden Rule**: Remote Router/Switch တွင် ACL/Routing မပြင်မီ **`reload in 10`** ကို အမြဲ Run ထားပါ။ SSH ပြုတ်ကျသွားလျှင် 10 mins အကြာ Unsaved Config များ ပျက်ပြီး Auto-reboot ပြန်တက်လာမည်! အားလုံးကောင်းမှ **`reload cancel`** + **`write memory`** လုပ်ပါ။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (Real-Work Issue & Detailed Answer)

1. **Example 1 — ISP Link 95% Saturated Without Anyone Knowing**
   - **Real-Work Issue**: နေ့တိုင်း 2 PM ရောက်တိုင်း Office Internet နှေးနေသော်လည်း ဘယ်သူသုံးနေမှန်း မသိပါ။
   - **Detailed Answer**: SNMPv3 + LibreNMS/Zabbix Bandwidth Graph တွင် 2 PM ၌ Backup/Cloud Sync Traffic 95% ပြည့်နေသည်ကို မြင်တွေ့ပြီး QoS / Schedule ညှိနိုင်သည်။
2. **Example 2 — Proactive Fiber Failure Detection (`CRC Errors`)**
   - **Real-Work Issue**: Core Switch Uplink Port တွင် ညဘက် CRC Errors 1,000+ တက်နေသည်။
   - **Detailed Answer**: SNMP Interface Error Alert ကြောင့် Fiber လုံးဝ မပြတ်ခင် Maintenance Window တွင် SFP/Patch Cord ကြိုလဲပေးနိုင်သည်။
3. **Example 3 — Syslog Port Flapping Hunt**
   - **Real-Work Issue**: ဝန်ထမ်းတစ်ဦး *"Zoom Call ခဏခဏ ပြုတ်ကျတယ်"* ဟု တိုင်လာသည်။
   - **Detailed Answer**: Syslog Server တွင် `%LINEPROTO-5-UPDOWN: Interface Gi1/0/14` မိနစ်တိုင်း Up/Down ဖြစ်နေသည်ကို တွေ့၍ ချောင်နေသော Patch Cord ကို လဲပေးရသည်။
4. **Example 4 — Syslog SSH Brute-Force Alert**
   - **Real-Work Issue**: Core Switch CPU 40% တက်နေပြီး Syslog တွင် `SEC_LOGIN-4-LOGIN_FAILED` ရာချီ တက်နေသည်။
   - **Detailed Answer**: Source IP ကို ခြေရာခံပြီး Infected PC ကို Quarantine လုပ်ကာ VTY ACL ဖြင့် SSH Access ကန့်သတ်ရသည်။
5. **Example 5 — Unsynced Clocks Breaking Incident RCA (`NTP`)**
   - **Real-Work Issue**: Security Incident ဖြစ်ချိန် Firewall Log (2:00 PM) နှင့် Switch Log (1:53 PM) အချိန် 7 minutes လွဲနေ၍ တိုက်စစ်မရပါ။
   - **Detailed Answer**: Device အားလုံးတွင် `ntp server 10.10.99.5` ထည့်၍ Central NTP နှင့် Sync ထားရသည်။
6. **Example 6 — SSH Locked Out Recovery (Console Cable)**
   - **Real-Work Issue**: Switch Management VLAN IP မှားပြောင်းမိ၍ SSH ဝင်မရတော့ပါ။
   - **Detailed Answer**: Server Room ထဲသို့ USB-to-RJ45 Console Cable (9600-8-N-1) ဖြင့် တိုက်ရိုက်ချိတ်ဝင်ပြီး Config ပြန်ပြင်ရသည်။
7. **Example 7 — `reload in 10` Remote Outage Rescue**
   - **Real-Work Issue**: Remote Branch Router ACL ပြင်ရင်း ကိုယ့် Admin IP ကိုယ်တိုင် Block မိပြီး SSH ပြုတ်ကျသွားသည်။
   - **Detailed Answer**: မပြင်မီ **`reload in 10`** ရိုက်ထားခဲ့သဖြင့် 10 minutes အကြာ Router Auto-reboot ဖြစ်ပြီး Unsaved ACL ပျက်ကာ SSH ပြန်ဝင်နိုင်သည်။

---

## 🧪 Real Lab to Practice
```bash
ping -c 3 1.1.1.1
traceroute -n 1.1.1.1
nc -zv -w 3 1.1.1.1 443
dig +short cloudflare.com
```

👉 **နောက်တစ်ဆင့်**: [Chapter 06: Step 6 — Enterprise Wi-Fi, Cloud VPC & Automation](/network-engineer/06_step6_modern_wifi_cloud_and_automation/) သို့ ဆက်လက်လေ့လာပါ။
