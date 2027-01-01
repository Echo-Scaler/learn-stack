---
title: "07. Junior → Mid Real-Work Tickets & Q&A Labs (7 Cases)"
description: "လုပ်ငန်းခွင်တွင် အမှန်တကယ် ကြုံတွေ့ရသော Network Trouble Tickets ၇ ခုကို တစ်ခုချင်းစီ မေးခွန်း (Question) နှင့် အဖြေ (Answer) ပုံစံဖြင့် အသေးစိတ် ရှင်းလင်းဖော်ပြထားပါသည် (မြန်မာဘာသာ)"
---

> **Junior မှ Mid-Level Network Engineer အင်တာဗျူးများနှင့် နေ့စဉ်လုပ်ငန်းခွင်တွင် အမှန်တကယ် ကြုံတွေ့ရသော Incident ၇ ခုကို တစ်ခုချင်းစီ "မေးခွန်း (Question) + အဖြေ (Answer)" ပုံစံဖြင့် လေ့ကျင့်နိုင်ရန် စုစည်းထားပါသည်။**

<div class="devlab-stats-grid not-content" style="border: var(--devlab-border); border-radius: 12px; margin: 1.5rem 0;">
<div class="stat-cell">
<div class="stat-number" style="font-size: 1.5rem; font-weight: 800; color: #0284c7;">7 Q&amp;A Cases</div>
<div class="stat-label" style="font-size: 0.85rem; color: var(--sl-color-gray-3);">Real-Work Scenarios</div>
</div>
<div class="stat-cell">
<div class="stat-number" style="font-size: 1.5rem; font-weight: 800; color: #059669;">L1 → L7</div>
<div class="stat-label" style="font-size: 0.85rem; color: var(--sl-color-gray-3);">Step-by-Step Answers</div>
</div>
<div class="stat-cell">
<div class="stat-number" style="font-size: 1.5rem; font-weight: 800; color: #d97706;">Junior → Mid</div>
<div class="stat-label" style="font-size: 0.85rem; color: var(--sl-color-gray-3);">Interview Ready</div>
</div>
</div>

---

## 🎫 Case #1: `ping 8.8.8.8` ရပြီး Website ဖွင့်မရခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #0284c7; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#0284c7; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 1 — Layer 7 / DNS)</div>
<p style="margin:0; font-size:0.95rem;">ဝန်ထမ်း PC အားလုံး Browser တွင် <code>google.com</code> နှင့် <code>erp.company.com</code> တို့ကို ဖွင့်မရတော့ဘဲ <code>DNS_PROBE_FINISHED_BAD_CONFIG</code> ပြနေပါသည်။ သို့သော် Terminal မှ <code>ping 8.8.8.8</code> ရိုက်ကြည့်ရာ Reply ပုံမှန် ပြန်လာပါသည်။ <strong>သင် Junior/Mid Engineer အနေဖြင့် ဘယ်လို စစ်ဆေးပြီး ဘယ်လို ဖြေရှင်းမလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 1 — Root Cause &amp; Step-by-Step Fix)</summary>

1. **ဘာကြောင့် ဖြစ်တာလဲ (Root Cause)**: `ping 8.8.8.8` ရသည်ဆိုခြင်းမှာ **Layer 1, 2, 3 (Cable, Switch, Gateway, NAT, ISP)** အားလုံး ကောင်းမွန်နေကြောင်း သက်သေဖြစ်သည်။ Website Domain ဖွင့်မရခြင်းမှာ **Layer 7 (DNS Server)** က Domain Name ကို IP Address အဖြစ် ဘာသာပြန်မပေးနိုင်ခြင်းကြောင့် ဖြစ်သည်။
2. **ဘယ်လို စစ်ဆေးမလဲ (Commands)**:
   - `ipconfig /all` (Win) သို့ `cat /etc/resolv.conf` (Linux) ဖြင့် Client PC သုံးနေသော DNS Server IP (`10.10.99.10`) ကို ကြည့်ပါ။
   - `nslookup google.com 10.10.99.10` (Timeout ပြ) နှင့် `nslookup google.com 8.8.8.8` (IP ပြန်လာ) ကို နှိုင်းယှဉ်စစ်ပါ။
3. **ဘယ်လို ဖြေရှင်းပြီး ကာကွယ်မလဲ (Fix & Prevention)**:
   - Internal DNS Server (`10.10.99.10`) Service (`named`/`dnsmasq`) Down နေလျှင် ပြန်တင်ပါ (သို့ Firewall တွင် `UDP/TCP 53` Allow စစ်ပါ)။
   - နောက်မဖြစ်စေရန် DHCP Scope ထဲတွင် Primary DNS (`10.10.99.10`) အပြင် **Secondary DNS (`10.10.99.11`)** ကို အမြဲတွဲပေးထားပါ။

</details>

```mermaid
flowchart LR
    PC["Staff PC"] -->|"1. ping 8.8.8.8 (OK!)"| FW["Firewall -> Internet"]
    PC -->|"2. DNS Query (UDP 53) -> TIMEOUT"| DNS["Internal DNS (10.10.99.10)"]
```

---

## 🎫 Case #2: Floor 3 တစ်ထပ်လုံး Network ရုတ်တရက် ပြတ်ကျခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #dc2626; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#dc2626; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 2 — Layer 2 / P1 Outage)</div>
<p style="margin:0; font-size:0.95rem;">Floor 3 တစ်ထပ်လုံး ရုတ်တရက် Internet ရော Internal Server ပါ ဝင်မရဖြစ်သွားပြီး Switch Port LED မီးများ အဆက်မပြတ် မြန်မြန်လင်းနေကာ Switch CPU 99% တက်နေပါသည်။ <strong>ဘာဖြစ်နေတာလဲ? ဘယ်လို ချက်ချင်း ဖြေရှင်းပြီး နောက်မဖြစ်အောင် ဘာလုပ်မလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 2 — Layer 2 Loop &amp; BPDU Guard)</summary>

1. **ဘာဖြစ်နေတာလဲ (Root Cause)**: **Layer 2 Switching Loop (Broadcast Storm)** ဖြစ်နေခြင်း ဖြစ်သည်။ ဝန်ထမ်းတစ်ဦးက Desk အောက်တွင် Ethernet Cable နှစ်ဖက်ကို Wall Port ၂ ခုထဲ ပြန်ထိုးမိခြင်း (သို့) Mini-Switch တွင် Loop ဖြစ်နေခြင်းကြောင့် Broadcast Frame များ အဆုံးမရှိ လှည့်ပတ်နေခြင်းဖြစ်သည်။
2. **ဘယ်လို စစ်ဆေးမလဲ (Commands)**:
   - `show logging | include FLAPPING|BPDUGUARD`
   - `show spanning-tree detail | include ieee|occur|from` (Topology Change Count တစ်စက္ကန့်တိုင်း တက်နေသော Port ကို ရှာပါ)။
3. **ဘယ်လို ဖြေရှင်းပြီး ကာကွယ်မလဲ (Fix & Prevention)**:
   - Loop ဖြစ်နေသော Port/Cable ကို ဖြုတ်လိုက်သည်နှင့် စက္ကန့်ပိုင်းအတွင်း Network ပြန်တက်လာမည် (`err-disabled` ဖြစ်နေပါက `shutdown` → `no shutdown` လုပ်ပါ)။
   - နောက်မဖြစ်စေရန် End-user Access Port အားလုံးပေါ်တွင် **`spanning-tree portfast`** နှင့် **`spanning-tree bpduguard enable`** ဖွင့်ထားပါ (Loop ထိုးမိသည်နှင့် Switch က ထို Port ၁ ခုတည်းကိုသာ ပိတ်ချပြီး တစ်ထပ်လုံးကို ကာကွယ်ပေးမည်)။

</details>

---

## 🎫 Case #3: Printer / PC အသစ် `169.254.x.x` (APIPA) ရနေခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #d97706; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#d97706; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 3 — Layer 2/3 DHCP)</div>
<p style="margin:0; font-size:0.95rem;">VLAN 15 (Printers) Wall Port ထဲသို့ Network Printer အသစ် ချိတ်လိုက်ရာ Switch Link Light စိမ်းနေသော်လည်း Printer တွင် IP Address မှာ <code>169.254.44.12</code> ဖြစ်နေပြီး Print ထုတ်မရပါ။ <strong>ဖြစ်နိုင်သော အကြောင်းရင်း ၃ ခုနှင့် ဖြေရှင်းနည်းကို ပြောပြပါ။</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 3 — DHCP Relay, PortFast &amp; Scope Pool)</summary>

1. **ဘာကြောင့် `169.254.x.x` ရသလဲ**: Device က **DHCP (Dynamic Host Configuration Protocol)** Server ထံမှ IP မရသည့်အခါ Windows/Printers များက Auto-assign လုပ်သော **APIPA (Automatic Private IP Addressing)** IP ဖြစ်သည်။
2. **ဖြစ်နိုင်သော အကြောင်းရင်း ၃ ခု နှင့် ဖြေရှင်းနည်း**:
   - **Cause 1 (Missing `ip helper-address`)**: DHCP Server (`10.10.99.10`) သည် အခြား VLAN 99 ထဲတွင် ရှိနေလျှင် Core L3 Switch ၏ `interface Vlan15` ပေါ်တွင် **`ip helper-address 10.10.99.10`** မေ့ကျန်နေခြင်း → ထည့်ပေးပါ။
   - **Cause 2 (Missing PortFast)**: Switch Port တွင် `spanning-tree portfast` မဖွင့်ထား၍ STP Listening/Learning 30s စောင့်နေတုန်း DHCP Timeout ဖြစ်သွားခြင်း → `spanning-tree portfast` ဖွင့်ပါ။
   - **Cause 3 (DHCP Pool Exhausted)**: DHCP Server တွင် VLAN 15 IP Pool ပြည့်နေခြင်း → Unused Leases ရှင်းခြင်း (သို့) Printer များကို MAC-based DHCP Reservation ပေးပါ။

</details>

---

## 🎫 Case #4: VLAN 50 အသစ်ထည့်ပြီး Gateway Ping မရခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #0284c7; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#0284c7; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 4 — 802.1Q Trunking)</div>
<p style="margin:0; font-size:0.95rem;">Access Switch Port <code>Gi1/0/20</code> ကို VLAN 50 (<code>10.10.50.0/24</code>) အဖြစ် ပြောင်းပြီး Server အသစ် <code>10.10.50.10</code> ကို ချိတ်လိုက်သော်လည်း Core Switch Gateway <code>10.10.50.1</code> ကို Ping မရပါ။ <strong>ဘာကျန်ခဲ့တာ ဖြစ်နိုင်သလဲ? ဘယ်လို Safe ဖြစ်အောင် ပြင်မလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 4 — Trunk Allowed List &amp; `add` Keyword)</summary>

1. **ဘာကျန်ခဲ့တာလဲ**: Access Switch တွင် `vlan 50` ဆောက်ပြီးသော်လည်း Core Switch နှင့် ချိတ်ထားသော **Uplink Trunk Port (`Po1`)** ၏ `allowed vlan` list ထဲတွင် VLAN 50 ထည့်ဖို့ ကျန်ခဲ့ခြင်း (သို့ Core Switch တွင် `vlan 50` မဆောက်ရသေးခြင်း) ဖြစ်သည်။
2. **စစ်ဆေးရန် Command**: `show interfaces trunk` (Allowed & Forwarding list ထဲ `50` ပါ/မပါ ကြည့်ပါ)။
3. **⚠️ Safe Fix (အရေးကြီးသည်!)**:
   - နှစ်ဖက် Trunk Port များတွင် **`switchport trunk allowed vlan add 50`** ဟု **`add`** keyword ထည့်၍ ရိုက်ပါ (`add` မပါဘဲ `allowed vlan 50` ရိုက်မိပါက ရှိပြီးသား VLAN 10, 20, 30 အားလုံး ပြုတ်ကျပြီး Office တစ်ခုလုံး Down သွားမည်!)။

</details>

---

## 🎫 Case #5: Site-to-Site IPsec VPN UP နေသော်လည်း Branch Server ဝင်မရခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #7c3aed; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#7c3aed; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 5 — Mid-Level VPN &amp; NAT)</div>
<p style="margin:0; font-size:0.95rem;">HQ Firewall နှင့် Branch Firewall ကြား Site-to-Site IPsec VPN သည် Phase 1 &amp; Phase 2 <code>UP</code> ဖြစ်နေပါသည်။ သို့သော် HQ PC (<code>10.10.10.5</code>) မှ Branch ERP (<code>10.20.10.20</code>) သို့ Ping/HTTPS ဝင်မရပါ။ <strong>ဘာကြောင့် ဖြစ်နိုင်သလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 5 — Missing NAT Exemption / No-NAT &amp; Policy)</summary>

1. **ဘာကြောင့် ဖြစ်တာလဲ**: HQ Firewall တွင် Branch Subnet (`10.20.0.0/16`) သို့ သွားမည့် Traffic ကို Internet ထွက်သည့် **PAT (NAT Overload)** Rule က ဖမ်းပြီး Public IP အဖြစ် ပြောင်းပစ်လိုက်သောကြောင့် IPsec Tunnel ထဲ မဝင်တော့ဘဲ ISP ဘက်သို့ ထွက်သွားခြင်း (သို့မဟုတ် VPN Zone → LAN Zone Policy Allow မပေးထားခြင်း) ဖြစ်သည်။
2. **ဘယ်လို ဖြေရှင်းမလဲ**:
   - Firewall NAT Table ၏ **အပေါ်ဆုံး** တွင် **NAT Exemption (No-NAT)** Rule (`Source: 10.10.0.0/16`, `Dest: 10.20.0.0/16`, `NAT: None`) ထည့်ပေးပါ။
   - နှစ်ဖက် Firewall Policies တွင် `LAN ↔ IPsec-VPN` Zone Traffic Allow ရှိ/မရှိ စစ်ဆေးပြီး `esp_out` / `esp_in` Encrypt Packet Counter တက်လာကြောင်း Confirm လုပ်ပါ။

</details>

```mermaid
flowchart LR
    HQ["HQ PC (10.10.10.5)"] -->|"1. Dest: 10.20.10.20"| FW["HQ Firewall"]
    FW -->|"BUG: PAT changed Src to Public IP! (Not sent to VPN)"| ISP["Public Internet (Dropped)"]
    FW -.->|"FIX: No-NAT Rule -> Send to IPsec Tunnel"| Branch["Branch Server (10.20.10.20)"]
```

---

## 🎫 Case #6: OSPF Neighbor က `FULL` မဖြစ်ဘဲ `EXSTART` တွင် ကပ်နေခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #7c3aed; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#7c3aed; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 6 — Mid-Level OSPF)</div>
<p style="margin:0; font-size:0.95rem;">Router A နှင့် Router B ကြား OSPF ချိတ်ဆက်ရာ <code>show ip ospf neighbor</code> တွင် <code>FULL</code> မဖြစ်ဘဲ <code>EXSTART</code> State တွင် အမြဲကပ်နေပြီး Route များ မဖလှယ်နိုင်ပါ။ <strong>ဘာကြောင့် `EXSTART` မှာ ရပ်နေတာလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 6 — Interface MTU Mismatch)</summary>

1. **ဘာကြောင့် ဖြစ်တာလဲ**: OSPF Neighbor များသည် `2-WAY` ပြီးနောက် `EXSTART` အဆင့်တွင် Database Description (DBD) Packet များ ဖလှယ်ကြသည်။ ထို DBD Packet ထဲတွင် Interface ၏ **MTU Size** ပါရှိပြီး Router A (`MTU 1500`) နှင့် Router B / Tunnel (`MTU 1400`) တို့ MTU မတူညီပါက Reject လုပ်ကာ `EXSTART` တွင် ကပ်နေခြင်း ဖြစ်သည်။
2. **ဘယ်လို စစ်ဆေးပြီး ဖြေရှင်းမလဲ**:
   - `show interfaces Gi0/1 | include MTU` ဖြင့် နှစ်ဖက် MTU စစ်ပါ။
   - နှစ်ဖက်စလုံး `ip mtu 1400` (သို့ `1500`) တူညီအောင် ညှိပေးပါ (သို့ `ip ospf mtu-ignore` ဖြင့် ယာယီ Bypass စစ်ဆေးပါ)။

</details>

---

## 🎫 Case #7: Meeting Room ထဲ ဝင်တိုင်း Wi-Fi နှေးပြီး ပြုတ်ကျခြင်း

<div class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 1rem 0; background: var(--sl-color-bg-nav);">
<div style="font-weight:700; color:#059669; margin-bottom:0.4rem;">❓ မေးခွန်း (Question 7 — Enterprise Wi-Fi)</div>
<p style="margin:0; font-size:0.95rem;">အစည်းအဝေးခန်းထဲတွင် AP တပ်ထားသော်လည်း Zoom Video Call များ ထစ်နေပြီး Laptop က အပြင်ဘက် ဝေးနေသော 2.4 GHz AP ဟောင်းကို ဆက်ချိတ်နေပါသည်။ <strong>ဘာကြောင့် ဖြစ်ရတာလဲ? ဘယ်လို ပြင်ဆင်မလဲ?</strong></p>
</div>

<details open class="not-content" style="border: 1px solid var(--sl-color-gray-5); border-left: 4px solid #059669; border-radius: 8px; padding: 1rem 1.25rem; margin: 0.75rem 0 1.5rem;">
<summary style="cursor:pointer; font-weight:700; color:#059669; margin-bottom:0.5rem;">✅ အဖြေ (Answer 7 — Sticky Client &amp; 2.4 GHz Interference Fix)</summary>

1. **ဘာကြောင့် ဖြစ်တာလဲ**: AP များ၏ 2.4 GHz Tx Power ကို Max (20 dBm) ထားမိသဖြင့် Signal ဝေးဝေးရောက်ပြီး Laptop က အနီးဆုံး AP သို့ မပြောင်းဘဲ ("Sticky Client") အဝေးက 2.4 GHz AP ကို ဆက်ချိတ်နေခြင်းနှင့် 2.4 GHz Channel Overlap ဖြစ်နေခြင်းကြောင့် ဖြစ်သည်။
2. **ဘယ်လို ဖြေရှင်းမလဲ**:
   - WLC တွင် 2.4 GHz Tx Power ကို Low/Medium (`8–11 dBm`) သို့ လျှော့ချပြီး **5 GHz Band Steering** ဖွင့်ပေးပါ (Laptop များ 5 GHz သို့ ဦးစားပေး ချိတ်မည်)။
   - 2.4 GHz Channels များကို Non-overlapping **`1, 6, 11`** သာ ခွဲထားပါ။

</details>

---

## 🏗️ Mid-Level System Architect Trade-Offs & Interview Checklist

| Component | ❌ Single Point of Failure | ✅ Production Redundant Design |
| :--- | :--- | :--- |
| **Uplink Cable** | Switch-to-Core 1G Cable ၁ ချောင်းတည်း | **LACP (2x 10G)** Across Dual Core Switches |
| **Default Gateway** | Core Switch ၁ လုံးတည်း | **Dual Core L3 Switches + HSRP / VRRP** |
| **Internet / WAN** | ISP ၁ ခုတည်း | **Dual ISPs (Primary Fiber + Backup 5G/Fiber) + BGP / SLA Track** |
| **Switch Power** | Single PSU | **Dual Redundant PSUs + UPS** |

### ✅ Interview Readiness Quick Check
- [ ] `/24`, `/26`, `/28`, `/30` Usable IP Range များကို ၃၀ စက္ကန့်အတွင်း တွက်ပြနိုင်ပြီလား?
- [ ] PC A မှ Google (`8.8.8.8`) သို့ Packet Walk (ARP → Switch MAC → SVI/HSRP → NAT/PAT → DNS) ရှင်းပြနိုင်ပြီလား?
- [ ] Remote Config Change လုပ်တိုင်း `reload in 10` နှင့် Config Backup ဘာကြောင့် သုံးရသလဲ ပြောပြနိုင်ပြီလား?
