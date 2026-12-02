---
title: "Step 03: Shared Responsibility Model & IAM Mastery"
description: "AWS Shared Responsibility Model (Security OF vs IN the Cloud), Root Account Security, MFA, IAM Users, Groups, Roles, Policies (JSON), AWS Organizations & SCPs ကို Real-Work Setup နှင့် CLI ဥပမာများဖြင့် မြန်မာလို အဆင့်ဆင့် ရှင်းလင်းချက်"
---

# Step 03: Shared Responsibility Model & IAM Mastery
### 🟢→🟡 Beginner to Intermediate — AWS Security ၏ အခြေခံအုတ်မြစ်

> **Learning Goal:** CLF-C02 စာမေးပွဲ၏ **30% (Domain 2: Security & Compliance)** တွင် အဓိကကျဆုံးဖြစ်သော **Shared Responsibility Model** နှင့် **AWS IAM (Identity and Access Management)** ကို လက်တွေ့ ကုမ္ပဏီတစ်ခု၏ User/Role Setup နှင့်တကွ ကျွမ်းကျင်စွာ နားလည်စေရန် ဖြစ်ပါသည်။

---

## 1. AWS Shared Responsibility Model (တာဝန်ခွဲဝေမှု စနစ်)

AWS Cloud တွင် Security သည် AWS တစ်ဦးတည်း၏ တာဝန်မဟုတ်ဘဲ **AWS နှင့် Customer နှစ်ဦးစလုံး မျှဝေတာဝန်ယူရသော စနစ်** ဖြစ်ပါသည်။

- **AWS = Security OF the Cloud** (Cloud Infrastructure ကိုယ်တိုင်၏ လုံခြုံရေး)
- **Customer = Security IN the Cloud** (Cloud ပေါ်တွင် ကိုယ်တင်ထားသော Data, OS, App, IAM လုံခြုံရေး)

```
+-------------------------------------------------------------------------+
|                  CUSTOMER: Security "IN" the Cloud                      |
|  - Customer Data & Encryption (Client-side / Server-side / In-transit)  |
|  - Platform, Applications, IAM (Users, Roles, MFA, Least Privilege)     |
|  - Operating System, Network & Firewall Config (Security Groups, NACL)  |
|    (Note: PaaS/SaaS များဖြစ်တဲ့ RDS, Lambda, S3 မှာ OS ကို AWS က ယူတယ်)|
+-------------------------------------------------------------------------+
|                  AWS: Security "OF" the Cloud                           |
|  - Hardware & AWS Global Infrastructure (Regions, AZs, Edge Locations)  |
|  - Physical Security (Data Center Guards, Biometrics, Cameras, Fences)  |
|  - Compute, Storage, Database, Networking Virtualization Layer          |
+-------------------------------------------------------------------------+
```

### 🔍 Service Model အလိုက် တာဝန်ခွဲဝေမှု ကွာခြားချက် (Exam Favorite!)
| Task / Responsibility | Amazon EC2 (IaaS) | Amazon RDS (Managed/PaaS) | Amazon S3 (Serverless Storage) |
| :--- | :---: | :---: | :---: |
| Physical Data Center Security | **AWS** | **AWS** | **AWS** |
| Guest OS Patching & Updates | **Customer** | **AWS** | **AWS** |
| Database / Software Patching | **Customer** | **AWS** | **AWS** |
| Firewall / Security Group Rules | **Customer** | **Customer** | **Customer (Bucket Policy)** |
| Data Encryption & IAM Access | **Customer** | **Customer** | **Customer** |

---

## 2. AWS Account Root User vs IAM Users

AWS Account စဖွင့်လိုက်သည်နှင့် အမြင့်ဆုံးအာဏာရှိသော **Root User** ကို ရရှိပါသည်။

### 🚨 Real-Work Rule #1: Day-1 Best Practices
1. **Root User ကို နေ့စဉ်အလုပ်များတွင် ဘယ်တော့မှ မသုံးပါနှင့်!** (Account Billing Setting ပြောင်းခြင်း၊ Support Plan ပြောင်းခြင်း၊ Account ပိတ်ခြင်း စသည့် အထူးကိစ္စများတွင်သာ သုံးပါ။)
2. Root User အတွက် **MFA (Multi-Factor Authentication)** ကို ချက်ချင်း ဖွင့်ပါ။
3. Root User အတွက် **Access Keys (API Keys)** များ ရှိနေပါက ချက်ချင်း ဖျက်ပါ။
4. Admin Permissions ရှိသော **IAM User (သို့) IAM Identity Center User** တစ်ခု ဖန်တီးပြီး ၎င်းဖြင့်သာ နေ့စဉ် Login ဝင်၍ အလုပ်လုပ်ပါ။

---

## 3. AWS IAM (Identity and Access Management) Core Components

IAM သည် **Global Service** (Region ရွေးစရာမလို) ဖြစ်ပြီး AWS Resources များကို **မည်သူက (Authentication)**၊ **ဘာတွေလုပ်ခွင့်ရှိသလဲ (Authorization)** ကို ထိန်းချုပ်ပေးပါသည်။

| Component | ရှင်းလင်းချက် | Real-Work Usage |
| :--- | :--- | :--- |
| **IAM User** | လူတစ်ဦးချင်း (သို့) Application တစ်ခုချင်းစီကို ကိုယ်စားပြုသော Identity (Username + Password / Access Key)။ | Developer `kyaw-dev` အတွက် Login Account တစ်ခု ဖန်တီးပေးခြင်း။ |
| **IAM Group** | IAM Users များကို စုစည်းထားသော အဖွဲ့ (Group ထဲသို့ User ထည့်၍ Permission ပေးခြင်း)။ *(Group တစ်ခုထဲသို့ နောက် Group တစ်ခု ထည့်၍ မရပါ)*။ | `Developers`, `QA-Team`, `Finance-Admins` ဟူ၍ Group ခွဲပြီး Policy တွဲပေးခြင်း။ |
| **IAM Policy** | ခွင့်ပြုချက် (`Allow` / `Deny`) များကို ရေးသားထားသော **JSON Document**။ | `AmazonS3ReadOnlyAccess` Policy ကို `QA-Team` Group သို့ Attach လုပ်ခြင်း။ |
| **IAM Role** | Permanent Password/Keys မရှိဘဲ **Temporary Credentials** ကို ယာယီရယူအသုံးပြုနိုင်သော Identity။ | **EC2 Instance** မှ **S3 Bucket** ထဲသို့ File တင်ရန် Hardcoded Access Key မထည့်ဘဲ IAM Role တွဲပေးခြင်း။ |

### 📜 IAM Policy (JSON) ဖွဲ့စည်းပုံ ဥပမာ
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadOnlyS3Bucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-company-app-assets",
        "arn:aws:s3:::my-company-app-assets/*"
      ]
    }
  ]
}
```
- **Principle of Least Privilege:** လူတစ်ဦး သို့မဟုတ် Service တစ်ခုအား ၎င်း၏အလုပ်ပြီးမြောက်ရန် **အနည်းဆုံး လိုအပ်သော Permission ကိုသာ** ပေးအပ်ခြင်း (ဥပမာ- Read-only သာ လိုအပ်သူကို `AdministratorAccess` မပေးဘဲ `s3:GetObject` သာ ပေးခြင်း)။

---

## 4. Multi-Account Governance: AWS Organizations, SCPs & IAM Identity Center

ကုမ္ပဏီကြီးလာသည်နှင့်အမျှ Environment များကို **AWS Account တစ်ခုတည်းတွင် မထားဘဲ** (`Dev`, `Staging`, `Production`, `Security` ဟူ၍) Multi-Account ခွဲထားလေ့ရှိသည်။

- **AWS Organizations:** AWS Accounts အများအပြားကို ဗဟိုတစ်နေရာတည်းမှ စီမံခန့်ခွဲခြင်းနှင့် **Consolidated Billing (ငွေပေးချေမှု စုစည်းခြင်း + Volume Discount ရရှိခြင်း)** ဝန်ဆောင်မှု။
- **OUs (Organizational Units):** Accounts များကို Folder ကဲ့သို့ အုပ်စုခွဲထားခြင်း (ဥပမာ- `Prod-OU`, `Sandbox-OU`)။
- **SCPs (Service Control Policies):** Organization/OU Level တွင် ချမှတ်ထားသော **Guardrails (အမြင့်ဆုံး ခွင့်ပြုနိုင်သော Boundary)**။ ဥပမာ- `Sandbox-OU` ထဲရှိ Developer များ Root User ပင်ဖြစ်စေကာမူ S3 Bucket များကို Public ဖွင့်ခွင့်မရှိအောင် SCP ဖြင့် ပိတ်ထားနိုင်သည်။
- **AWS IAM Identity Center (ယခင် AWS SSO):** ဝန်ထမ်းများအတွက် Single Sign-On (Username/Password တစ်ခုတည်းဖြင့် Multi-Account များသို့ ဝင်ရောက်နိုင်ခြင်း)။
- **AWS Control Tower:** Multi-account Landing Zone ကို Best Practices များအတိုင်း အလိုအလျောက် တည်ဆောက်ပေးသော Service။

---

## 5. Real-Work Hands-On: ကုမ္ပဏီအသစ်အတွက် IAM Setup (Console + AWS CLI)

### 💼 Scenario
သင့်ကုမ္ပဏီတွင် Backend Developer `mgmg` အတွက် S3 Bucket ဖတ်ခွင့်နှင့် EC2 ကြည့်ခွင့်သာ ရှိသော Account တစ်ခုကို **Least Privilege** အတိုင်း တည်ဆောက်ပေးရမည်။

#### Step 1: Group တည်ဆောက်ခြင်း (AWS CLI)
```bash
# 1. 'Developers' IAM Group တည်ဆောက်ခြင်း
aws iam create-group --group-name Developers

# 2. Group သို့ AmazonS3ReadOnlyAccess Managed Policy တွဲပေးခြင်း
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

#### Step 2: User ဖန်တီးပြီး Group ထဲ ထည့်ခြင်း
```bash
# 3. User 'mgmg' ဖန်တီးခြင်း
aws iam create-user --user-name mgmg

# 4. 'mgmg' ကို 'Developers' Group ထဲ ထည့်ခြင်း
aws iam add-user-to-group \
  --user-name mgmg \
  --group-name Developers
```

#### Step 3: EC2 အတွက် IAM Role ဖန်တီးခြင်း (No Hardcoded Keys!)
- Console တွင် **IAM → Roles → Create Role → AWS Service → EC2** ကို ရွေးပါ။
- `AmazonS3ReadOnlyAccess` ကို တွဲပေးပြီး EC2 Instance Launch လုပ်ချိန်တွင် ၎င်း Role ကို Attach လုပ်ပါ။
- ယခုအခါ EC2 Server ထဲတွင် `.env` ဖိုင်၌ `AWS_ACCESS_KEY_ID` နှင့် `AWS_SECRET_ACCESS_KEY` ထည့်စရာမလိုဘဲ S3 ကို လုံခြုံစွာ ခေါ်ယူနိုင်ပြီ ဖြစ်ပါသည်။

---

## 6. CLF-C02 Exam Traps & Mini Quiz

### ⚠️ Common Exam Traps
1. **Trap:** *"EC2 Instance ပေါ်က App က DynamoDB ကို ဖတ်ချင်ရင် Access Key ကို Code ထဲ ထည့်သင့်သလား?"* → **လုံးဝ မထည့်သင့်ပါ!** **IAM Role** ကို EC2 Instance Profile အဖြစ် တွဲပေးရပါမည်။
2. **Trap:** *"Amazon RDS မှာ OS Security Patching ကို Customer က လုပ်ရသလား?"* → **မဟုတ်ပါ!** RDS သည် Managed Service ဖြစ်သဖြင့် OS Patching ကို **AWS** က လုပ်ပေးပါသည်။
3. **Trap:** *"IAM သည် Regional Service လား?"* → **မဟုတ်ပါ!** IAM သည် **Global Service** ဖြစ်ပါသည်။

### 📝 Practice Checkpoint
1. **Q:** AWS Shared Responsibility Model အရ Physical Security of Data Centers နှင့် Virtualization Layer ကို မည်သူက တာဝန်ယူသနည်း?
   - **A:** **AWS (Security OF the Cloud)**။
2. **Q:** Organization တစ်ခုလုံးရှိ Member Accounts များအားလုံးတွင် မည်သည့် Region ကိုမှ အသုံးမပြုရန် (ဥပမာ- US Regions များကိုသာ ခွင့်ပြုရန်) မည်သည့် Feature ဖြင့် ကန့်သတ်နိုင်သနည်း?
   - **A:** **AWS Organizations Service Control Policies (SCPs)**။

---

> ➡️ **Next Step:** Encryption, DDoS Protection, Threat Detection နှင့် Compliance Services များကို [**Step 04: Security, Compliance & Protection Services**](/aws-cloud-practitioner/04_security_compliance_and_governance/) တွင် ဆက်လက်လေ့လာပါ။
