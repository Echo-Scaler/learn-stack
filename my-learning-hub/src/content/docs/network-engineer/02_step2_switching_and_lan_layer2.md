---
title: "02. Step 2: Switching & LAN (Layer 2) — Deep-Dive"
description: "VLANs & 802.1Q Trunking, STP/RSTP, PortFast & BPDU Guard, LACP EtherChannel, Copper vs Fiber, SFP & PoE တို့၏ အသေးစိတ် ရှင်းလင်းချက်၊ အသုံးပြုပုံ၊ ဘာကြောင့်သုံးပုံ၊ သတိထားရန်အချက်များနှင့် ဥပမာ ၇ ခုစီ (မြန်မာဘာသာ)"
---

> **Junior Network Engineer များ၏ နေ့စဉ် Ticket အများစုမှာ Office Switch များပေါ်တွင် PC, Printer, IP Phone နှင့် Wi-Fi AP များ ချိတ်ဆက်ခြင်း၊ VLAN ခွဲခြင်းနှင့် Layer 2 Loop မဖြစ်အောင် ကာကွယ်ခြင်းတို့ ဖြစ်ပါသည်။**

---

## 🔀 ၁။ VLANs & 802.1Q Trunking

### 📖 ဘာလဲ? (Detailed Explanation)
```mermaid
flowchart LR
    PC["Staff PC (VLAN 10)"] -->|"Access Port (Untagged)"| ASW["Access Switch"]
    Phone["IP Phone (VLAN 20)"] -->|"Access + Voice VLAN"| ASW
    AP["Wi-Fi AP (Corp 10 + Guest 30)"] -->|"802.1Q Trunk (Tagged)"| ASW
    ASW -->|"802.1Q Trunk (VLAN 10,20,30)"| Core["Core L3 Switch"]
```
- **VLAN (Virtual Local Area Network)**: Physical Switch တစ်လုံးတည်းပေါ်တွင် Logical Network များစွာ (ဥပမာ VLAN 10 Staff, VLAN 20 Voice, VLAN 30 Guest) ခွဲခြားသတ်မှတ်ခြင်း ဖြစ်သည်။ VLAN မတူသော Device ၂ ခုသည် Switch တစ်လုံးတည်းပေါ် ရှိနေသော်လည်း Layer 3 Router / **SVI (Switch Virtual Interface)** မဖြတ်ဘဲ တိုက်ရိုက် စကားပြော၍ မရပါ။
- **802.1Q Trunking (IEEE 802.1Q Standard)**: Switch ၂ လုံးကြား (သို့ Switch ↔ **AP — Access Point** ကြား) Cable တစ်ချောင်းတည်းဖြင့် VLAN အများအပြားကို 4-byte VLAN Tag ကပ်၍ သယ်ဆောင်ပေးသော Standard Protocol ဖြစ်သည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? ဘာကြောင့် လုပ်ရတာလဲ?
- **Security**: Guest Wi-Fi သုံးသူများနှင့် CCTV Camera များက ကုမ္ပဏီ Server/Finance PC များကို Scan/Hack လုပ်၍ မရစေရန်။
- **Performance**: Broadcast Traffic (ARP/DHCP) များ သက်ဆိုင်ရာ VLAN အတွင်းသာ ရှိနေစေရန်။
- **Cost Saving**: ဌာနတိုင်းအတွက် Physical Switch တစ်လုံးစီ ဝယ်စရာမလိုဘဲ Switch ၁ လုံးတည်းပေါ်တွင် VLAN ခွဲသုံးနိုင်ရန်။

### 📍 ဘယ်လိုနေရာမှာ သုံး/လုပ်ရတာလဲ?
- **Access Port**: End-user PC, Printer, IP Phone ချိတ်သော Switch Wall Ports များတွင် သုံးသည်။
- **Trunk Port**: Switch-to-Switch Uplink, Switch-to-Wi-Fi AP, နှင့် Switch-to-VMware/Proxmox Server NIC များတွင် သုံးသည်။

### 🛠️ အသုံးပြုပုံ နှင့် လက်တွေ့ အသုံးချပုံ (Cisco IOS Step-by-Step)
```cisco
! 1. Create VLANs in Switch Database
vlan 10
 name CORP_DATA
vlan 20
 name VOICE_VOIP
vlan 30
 name GUEST_WIFI
vlan 999
 name NATIVE_UNUSED

! 2. Access Port (PC + IP Phone on 1 Wall Jack)
interface GigabitEthernet1/0/5
 description Desk-05
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20

! 3. 802.1Q Trunk Port (Uplink to Core)
interface GigabitEthernet1/0/48
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30
```

> [!CAUTION]
> **သတိထားရန် (What Must Be Cared For)**:
> 1. Trunk Port တွင် VLAN 50 ထပ်တိုးလိုလျှင် `switchport trunk allowed vlan 50` ဟု ရိုက်မိပါက ရှိပြီးသား VLAN 10,20,30 အားလုံး ပြုတ်ကျပြီး Office တစ်ခုလုံး Down သွားမည်! **`switchport trunk allowed vlan add 50`** (`add` keyword!) ကို အမြဲသုံးပါ။
> 2. **Native VLAN** (Untagged traffic on trunk) ကို နှစ်ဖက်စလုံး VLAN `999` တူညီအောင် ထားပါ (Default VLAN 1 ကို Native အဖြစ် မသုံးပါနှင့်)။

### ✅ အသုံးပြုခြင်း၏ အကျိုးကျေးဇူးများ (Advantages)
- Security Segmentation အပြည့်အဝ ရရှိခြင်း, Broadcast Storm ကို VLAN ၁ ခုအတွင်းသာ ထိန်းထားနိုင်ခြင်း, Hardware Switch ကုန်ကျစရိတ် သက်သာခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (VLAN & Trunking)
1. **Standard Staff PC Port**: `switchport mode access` + `access vlan 10` (PC ထံ Untagged Frame ပို့)။
2. **PC + IP Phone (1 Wall Jack)**: `access vlan 10` + `voice vlan 20` (Voice Traffic ကို QoS Priority ပေး)။
3. **Wi-Fi AP Trunk Port**: `mode trunk`, `native vlan 99` (AP Mgmt), `allowed vlan 10,30,99` (Corp + Guest SSIDs)။
4. **Safe Trunk Addition (`add`)**: `switchport trunk allowed vlan add 50` ဖြင့် Production Link မပြတ်စေဘဲ VLAN အသစ်တိုးခြင်း။
5. **Unused Ports Security Parking**: မသုံးသော Switch Ports များကို `shutdown` + `access vlan 999` ထဲ ပိတ်ထားခြင်း။
6. **Native VLAN Mismatch Fix**: Core (`999`) နှင့် Access (`1`) မတူ၍ CDP/STP Error တက်ခြင်းကို ညှိပေးခြင်း။
7. **VMware / Proxmox Hypervisor Trunk**: Server 10G NIC ပေါ်တွင် VM VLAN 10, 20, 50 များ သယ်ရန် Trunk ဖွင့်ခြင်း။

---

## 🛡️ ၂။ Spanning Tree Protocol (STP / RSTP) & PortFast / BPDU Guard

### 📖 ဘာလဲ? (Detailed Explanation)
Switch များကြား Redundant Cable ၂ ချောင်း ချိတ်ထားလျှင် Layer 2 Frame များတွင် TTL (Time-To-Live) မပါသဖြင့် Broadcast Packet များ အဆုံးမရှိ လှည့်ပတ်နေပြီး စက္ကန့်ပိုင်းအတွင်း Switch CPU 100% တက်ကာ Network တစ်ခုလုံး Freeze (**Broadcast Storm**) ဖြစ်သွားတတ်သည်။
- **STP (Spanning Tree Protocol — IEEE 802.1D) / RSTP (Rapid Spanning Tree Protocol — IEEE 802.1w)**: Switch များကြား Redundant Cable ၂ ချောင်း ချိတ်ထားသည့်အခါ **Layer 2 Loop (Broadcast Storm — Packet များ အဆုံးမရှိ လှည့်ပတ်ပိတ်ဆို့ခြင်း)** မဖြစ်စေရန် **Root Bridge** (ဗဟို Switch) တစ်ခု ရွေးချယ်ပြီး Redundant Port တစ်ခုကို **Blocking (ALT)** State တွင် ထားပေးသော Protocol ဖြစ်ပါသည်။
- **PortFast & BPDU Guard**: **PortFast** သည် PC Port များ 30s မစောင့်ဘဲ ချက်ချင်း Up စေပြီး **BPDU Guard (Bridge Protocol Data Unit Guard)** သည် User Wall Jack တွင် Loop ဖြစ်လျှင် BPDU Control Packet ဝင်လာသည်နှင့် Port ကို `err-disabled` ချက်ချင်း ပိတ်ချပေးသည်။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- ဝန်ထမ်းတစ်ဦးက Desk အောက်တွင် Ethernet Cable နှစ်ဖက်ကို Wall Port ၂ ခုထဲ ပြန်ထိုးမိရုံဖြင့် Building တစ်ခုလုံး Down မသွားစေရန် Switch တိုင်းတွင် RSTP + Access Port တိုင်းတွင် PortFast & BPDU Guard သုံးရသည်။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 1-100 priority 4096   ! Core Switch ကို Root Bridge အဖြစ် Pin လုပ်ခြင်း

interface range GigabitEthernet1/0/1 - 44
 spanning-tree portfast
 spanning-tree bpduguard enable
```
> [!WARNING]
> **သတိထားရန်**: Switch-to-Switch Uplink Port များပေါ်တွင် BPDU Guard ဘယ်တော့မှ မဖွင့်မိစေနှင့် (Switch အချင်းချင်း BPDU ပို့သဖြင့် Uplink Port `err-disabled` ကျပြီး ပြတ်သွားမည်!)။ ထို့အပြင် Root Bridge ကို Core Switch တွင် Manual `priority 4096` မသတ်မှတ်ပါက Access Switch အဟောင်းက Root ဖြစ်သွားတတ်သည်။

### ✅ အကျိုးကျေးဇူးများ (Advantages)
- Layer 2 Loop ကြောင့် Office တစ်ခုလုံး Down ခြင်းမှ 100% ကာကွယ်နိုင်ခြင်း, RSTP ဖြင့် 1–2s အတွင်း Backup Uplink Auto-failover ဖြစ်ခြင်း။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (STP / RSTP)
1. **Core Root Bridge Pinning**: Core-A (`priority 4096`), Core-B (`priority 8192`) ထား၍ Core များကို အမြဲ Root ဖြစ်စေခြင်း။
2. **PortFast for DHCP**: PortFast မပါ၍ PC ဖွင့်ချိန် 30s စောင့်နေပြီး DHCP Timeout ဖြစ်ကာ `169.254.x.x` ရသွားခြင်းကို ဖြေရှင်းခြင်း။
3. **BPDU Guard Loop Rescue**: ဝန်ထမ်းက Desk အောက် Loop Cable ထိုးမိ၍ Port `err-disabled` ကျပြီး Office တစ်ခုလုံး ဘေးကင်းခြင်း။
4. **Auto-Recovery**: `errdisable recovery cause bpduguard` + `interval 300` ဖြင့် Loop ကြိုးဖြုတ်ပြီး 5 mins အကြာ Auto-up ဖြစ်စေခြင်း။
5. **Root Guard**: Edge Switch တစ်လုံးက Priority 0 ဖြင့် Root Bridge လာလုလျှင် `root-inconsistent` အဖြစ် Block ခြင်း။
6. **RSTP Convergence**: Classic STP (50s) အစား Rapid PVST+ (1–2s) ဖြင့် VoIP/Call မပြတ်တောက်စေခြင်း။
7. **TCN Storm Hunting**: `show spanning-tree detail` ဖြင့် Topology Change Count တစ်စက္ကန့်တိုင်း တက်နေသည့် Port ကို ရှာဖွေခြင်း။

---

## 🔗 ၃။ LACP EtherChannel & Physical Layer (Copper, Fiber, SFP, PoE)

### 📖 ဘာလဲ? (Detailed Explanation)
- **LACP (Link Aggregation Control Protocol — IEEE 802.3ad / EtherChannel)**: Physical Cable ၂–၈ ချောင်းကို Logical Port-Channel ၁ ခုတည်းအဖြစ် ပေါင်းစည်းပေးသော Standard Protocol (STP က Loop ဟု မမြင်ဘဲ Cable အားလုံးကို တပြိုင်တည်း Active သုံးနိုင်သည်)။
- **Copper (Cat6/6a)** သည် 100m အထိ (PC/AP/Phone) သုံးပြီး **Fiber** (**MMF — Multi-Mode Fiber** OM3/OM4 `10G-SR` 300m vs **SMF — Single-Mode Fiber** OS2 `10G-LR` 10km+) ကို **SFP / SFP+ (Small Form-factor Pluggable)** Transceiver များဖြင့် Switch Uplinks များတွင် သုံးသည်။ **PoE (Power over Ethernet — `802.3af` 15W, `PoE+` 30W)** သည် Cat6 မှတဆင့် AP/Phone/**CCTV (Closed-Circuit Television)** သို့ Power ပေးသည်။
- **DOM (Digital Optical Monitoring)**: `show interfaces transceiver detail` ဖြင့် Fiber SFP ၏ အလင်းအား (Rx/Tx Optical Power in `dBm`) ကို စစ်ဆေးခြင်း။

### ❓ ဘာကြောင့် သုံးတာလဲ? / 📍 ဘယ်နေရာမှာ သုံးလဲ?
- Uplink Bandwidth ၂ ဆ (20Gbps) တိုးရန်, SFP/Fiber ၁ ချောင်းပြတ်လည်း Zero-Downtime ဖြစ်ရန် (Core ↔ Access Uplinks, Server NIC Bonding)။

### 🛠️ အသုံးပြုပုံ & ⚠️ သတိထားရန်
```cisco
interface range GigabitEthernet1/0/47 - 48
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk
```
> [!WARNING]
> **သတိထားရန်**: Bundle လုပ်မည့် Port ၂ ခုလုံး Speed, Duplex, Native VLAN, Allowed VLAN များ **၁၀၀% တူညီ** ရမည်။ PoE Switch တွင် Total Power Budget (`show power inline`) ကျော်လျှင် နောက်ဆုံးထိုးသော AP များ Reboot ကျတတ်သည်။

### 📌 သက်ဆိုင်ရာ လက်တွေ့ ဥပမာ ၇ ခု (LACP, Fiber, SFP, PoE)
1. **Dual-10G LACP Uplink**: Access ↔ Core ကြား `mode active` ဖြင့် 20G Redundant Link (`show etherchannel summary` → `SU`)။
2. **Linux Server Bonding (`802.3ad`)**: DB Server NIC ၂ ခုကို Switch Port-Channel နှင့် ချိတ်ဆက်ခြင်း။
3. **Load-Balance Hash Tuning**: `port-channel load-balance src-dst-ip` ဖြင့် Traffic Cable ၂ ချောင်းလုံး မျှဝေစေခြင်း။
4. **MMF (`10G-SR`, Aqua) vs SMF (`10G-LR`, Yellow)**: Rack/Floor (100m) တွင် `SR`, Building-to-Building (2km) တွင် `LR` သုံးခြင်း။
5. **Fiber Tx/Rx Polarity Fix**: Fiber အသစ် Link Down ဖြစ်နေလျှင် LC Clip ကို Reverse လှည့်ထိုးခြင်း။
6. **SFP Optical Power (`DOM`)**: `show int transceiver detail` ဖြင့် Rx Power (`-2` to `-12 dBm` OK) စစ်ဆေးခြင်း။
7. **PoE+ Budget Exhaustion**: 370W Switch တွင် 25W AP ၂၀ လုံး (500W) ထိုးမိ၍ Reboot ကျနေခြင်းကို `show power inline` ဖြင့် စစ်ဆေးခြင်း။

---

## 🧪 Real Lab to Practice (Cisco IOS Layer 2 Lab)
```cisco
spanning-tree mode rapid-pvst
interface range Gi0/1 - 2
 channel-group 1 mode active
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20
! Verify:
show vlan brief
show etherchannel summary
show spanning-tree vlan 10
```

👉 **နောက်တစ်ဆင့်**: [Chapter 03: Step 3 — Routing & Path Selection (Layer 3)](/network-engineer/03_step3_routing_and_path_selection_layer3/) သို့ ဆက်လက်လေ့လာပါ။
