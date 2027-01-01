---
title: "🌐 Network Engineer (Junior → Mid Level) Master Guide"
description: "Junior မှ Mid-Level Network Engineer အလုပ်လျှောက်ထားလိုသူများအတွက် OSI/IP, Switching, Routing, Security, Operations, Wi-Fi/Cloud/Automation နှင့် Real-Work Tickets အပြည့်အစုံ (မြန်မာဘာသာ)"
---

> **Junior မှ Mid-Level Network Engineer (CCNA 200-301 & Enterprise IT/ISP/Data Center Real-Work) အဖြစ် အလုပ်ဝင်ရောက်လိုသူများအတွက် Step 1 မှ Step 6 အထိ — ဘာကြောင့် သုံးသလဲ (Why)၊ လုပ်ငန်းခွင်မှာ ဘယ်လို တကယ်လုပ်သလဲ (How)၊ ဘာတွေ သတိထားရမလဲ (What to Care) နှင့် ဘယ်နည်းလမ်းက အကောင်းဆုံးလဲ (Best Practice) တို့ကို မြန်မာဘာသာဖြင့် အသေးစိတ် လေ့လာရမည့် Master Track**

---

## 🧭 ၁။ Junior vs Mid-Level Network Engineer — လုပ်ငန်းခွင် တာဝန်ကွာခြားချက်

အင်တာဗျူးများတွင် Junior နှင့် Mid-Level တို့၏ ကွာခြားချက်မှာ **"Command အလွတ်ရခြင်း"** မဟုတ်ဘဲ **"ပြဿနာဖြစ်လျှင် ဘယ်လို စဉ်းစားဖြေရှင်းသလဲ" (Troubleshooting Mindset & Outage Prevention)** ဖြစ်ပါသည်:

| နယ်ပယ် | 🟢 Junior Network Engineer (Day-1 to 1.5 Yrs) | 🟡 Mid-Level Network Engineer (2 to 4+ Yrs) |
| :--- | :--- | :--- |
| **Daily Work** | User Ticket ဖြေရှင်းခြင်း ("Wi-Fi မရဘူး", "Printer IP ပျောက်နေတယ်"), Switch Port **VLAN (Virtual Local Area Network — Logical Network ခွဲခြင်း)** ချိန်းခြင်း, Cable/**SFP (Small Form-factor Pluggable — Fiber Transceiver)** စစ်ခြင်း | Multi-switch/Branch Architecture ဒီဇိုင်းဆွဲခြင်း, **OSPF (Open Shortest Path First)** / **BGP (Border Gateway Protocol)** / **VPN (Virtual Private Network)** ပြဿနာဖြေရှင်းခြင်း, Firewall Policy Review, Redundancy (**HSRP — Hot Standby Router Protocol** / **LACP — Link Aggregation Control Protocol**) တည်ဆောက်ခြင်း |
| **Troubleshooting** | `ping`, `tracert`, `ipconfig`, `arp -a` (**Address Resolution Protocol**), `show interface status` ဖြင့် Layer 1–3 စစ်ဆေးခြင်း | Wireshark Packet Capture ဖတ်ခြင်း, Asymmetric Routing/**MTU (Maximum Transmission Unit — Packet အရွယ်အစားကန့်သတ်ချက်)**/**STP (Spanning Tree Protocol)** Root Loop ရှာဖွေခြင်း, Change Window & Rollback Plan ရေးဆွဲခြင်း |
| **Automation & Cloud** | Switch Config Backup ယူခြင်း, AWS VPC Console ကြည့်တတ်ခြင်း | Python (`Netmiko`) / Ansible ဖြင့် Device ၅၀+ ကို Bulk Audit/Backup လုပ်ခြင်း, On-Premise ↔ AWS Site-to-Site VPN ချိတ်ဆက်ခြင်း |

---

## 🏗️ ၂။ Enterprise Office & Branch Network Topology (Real-World Blueprint)

လုပ်ငန်းခွင်ရှိ ကုမ္ပဏီတစ်ခု၏ တကယ့် Network ဖွဲ့စည်းပုံမှာ အောက်ပါအတိုင်း ဖြစ်ပါသည်:

```mermaid
flowchart LR
    Users["Staff PCs / IP Phones / APs"] -->|"Access Ports (VLAN 10/20/30)"| AccessSW["Access Switches (L2 + PoE + BPDU Guard)"]
    AccessSW -->|"802.1Q Trunk + LACP"| CoreSW["Core L3 Switches (SVIs + OSPF + HSRP/VRRP)"]
    CoreSW -->|"Default Route 0.0.0.0/0"| FW["Next-Gen Firewall (NAT/PAT + ACLs)"]
    FW -->|"ISP Primary + Backup (BGP)"| Internet["Internet / Cloud (AWS VPC)"]
    FW -->|"Site-to-Site IPsec VPN"| Branch["Branch Office / Warehouse"]
```

---

## 📚 ၃။ သင်ခန်းစာ မာတိကာ (9 Chapters — Basic to Mid-Level Real Work)

| Chapter | Step | ခေါင်းစဉ် | အဓိက လေ့လာရမည့် အကြောင်းအရာများ | ဖတ်ရှုရန် |
| :---: | :---: | :--- | :--- | :--- |
| **Ch 01** | **Step 1** | **Networking Fundamentals & IP Addressing** | OSI & TCP/IP Models, IPv4 CIDR (`/24`, `/26`, `/28`), IPv6 Basics, ARP, DHCP DORA, DNS & Real Tickets | [📖 Ch 01 ဖတ်ရှုရန်](/network-engineer/01_step1_networking_fundamentals_and_ip_addressing/) |
| **Ch 02** | **Step 2** | **Switching & LAN (Layer 2)** | VLANs & 802.1Q Trunk, STP/RSTP & PortFast/BPDU Guard, LACP EtherChannel, Cat6 vs Fiber, SFP & PoE | [📖 Ch 02 ဖတ်ရှုရန်](/network-engineer/02_step2_switching_and_lan_layer2/) |
| **Ch 03** | **Step 3** | **Routing & Path Selection (Layer 3)** | Routing Table, Longest Prefix Match, AD, Static/Default Routes, Inter-VLAN (ROAS vs SVI), OSPF, BGP & HSRP/VRRP | [📖 Ch 03 ဖတ်ရှုရန်](/network-engineer/03_step3_routing_and_path_selection_layer3/) |
| **Ch 04** | **Step 4** | **Network Security & Edge Basics** | NAT/PAT, Standard & Extended ACLs, Firewall Rules, Site-to-Site IPsec vs Remote VPN, SSH/Port Security/AAA-RADIUS | [📖 Ch 04 ဖတ်ရှုရန်](/network-engineer/04_step4_network_security_and_edge_basics/) |
| **Ch 05** | **Step 5** | **Operations, Troubleshooting & Change Mgmt** | `ping`/`tracert`/`dig`/`arp`/`ss`, Wireshark Filters, SNMP/Syslog/NTP, Console/Backups, `reload in 10` Change Safety | [📖 Ch 05 ဖတ်ရှုရန်](/network-engineer/05_step5_operations_troubleshooting_and_change_management/) |
| **Ch 06** | **Step 6** | **Modern Wi-Fi, Cloud VPC & Python Automation** | 2.4/5/6 GHz Wi-Fi, WLC, 802.1X, Physical → AWS VPC Mapping, Python Netmiko & Ansible Config Backup | [📖 Ch 06 ဖတ်ရှုရန်](/network-engineer/06_step6_modern_wifi_cloud_and_automation/) |
| **Ch 07** | **Real Work** | **Junior → Mid Real-Work Tickets & Q&A Labs** | လုပ်ငန်းခွင် အဖြစ်အများဆုံး Trouble Tickets ၇ ခု (❓ Question + ✅ Answer) + System Architect Trade-offs | [📖 Ch 07 ဖတ်ရှုရန်](/network-engineer/07_real_work_tickets_and_interview_labs/) |
| **Ch 08** | **🟡 Mid Extras** | **MLAG/Stacking, QoS, BGP, SD-WAN & IPAM/RFO** | Cross-switch LACP (vPC/MLAG), QoS DSCP/VoIP, BGP Local-Pref/Prepend, SD-WAN SLA & RFO (7 Examples Each) | [📖 Ch 08 ဖတ်ရှုရန်](/network-engineer/08_mid_level_mlag_qos_sdwan_and_bgp_deep_dive/) |

👉 **စတင်ရန်**: [Chapter 01: Step 1 — Networking Fundamentals & IP Addressing](/network-engineer/01_step1_networking_fundamentals_and_ip_addressing/) သို့ ဆက်လက်ဖတ်ရှုပါ။
