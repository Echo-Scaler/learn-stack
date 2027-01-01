---
title: "01. Composer Basics: composer.json vs composer.lock & Safe Commands"
description: "Composer ၏ အခြေခံမှစ၍ composer.json နှင့် composer.lock ကွာခြားချက်၊ Version Constraints (^, ~), Targeted Update နှင့် Merge Conflict ဖြေရှင်းနည်း (မြန်မာဘာသာ)"
---

> **EC-CUBE 4 နှင့် Symfony Project ကြီးများတွင် `composer install` နှင့် `composer update` ကို မှားသုံးမိပါက Production Server တစ်ခုလုံး Package Version များ ပြောင်းလဲပြီး Bug တက်သွားနိုင်ပါသည်။ ဤအခန်းတွင် 100% လုပ်ငန်းခွင်သုံး Composer အခြေခံနှင့် စည်းမျဉ်းများကို လေ့လာပါမည်။**

---

## ၁။ `composer.json` vs `composer.lock` (ဘာကွာသလဲ? ဘာကြောင့် ၂ ခုလုံး လိုသလဲ?)

| ဖိုင်အမည် | ဘာပါဝင်သလဲ? | Git ထဲ Commit လုပ်ရမလား? | ဘာကြောင့် အရေးကြီးသလဲ? |
| :--- | :--- | :---: | :--- |
| **`composer.json`** | Project တွင် လိုအပ်သော Package များနှင့် **ခွင့်ပြုထားသော Version Range** (ဥပမာ `"symfony/mailer": "^5.4"`) | ✅ Yes | "ဘယ် Library တွေ သုံးမလဲ" ဆိုသည့် စည်းမျဉ်းစာချုပ် ဖြစ်သည် |
| **`composer.lock`** | တကယ် Install လုပ်ထားသော **တိကျသည့် Version အတိအကျ** နှင့် Commit Hash (ဥပမာ `v5.4.38`) | ✅ **Yes (မဖြစ်မနေ!)** | Dev, Staging, Production Server အားလုံးတွင် **တူညီသော Version အတိအကျ** ဖြစ်စေရန် Lock ချထားခြင်း ဖြစ်သည် |

### Version Constraints (`^`, `~`, `*`) နားလည်ခြင်း
- **`^5.4.0` (Caret — အသုံးအများဆုံး)**: `>=5.4.0` မှ `<6.0.0` အထိ (Minor/Patch update ရသည်၊ Breaking change ရှိသော `6.0.0` သို့ မတက်ပါ)။
- **`~5.4.2` (Tilde)**: `>=5.4.2` မှ `<5.5.0` အထိ (Patch bugfix `5.4.3`, `5.4.4` သာ တက်ခွင့်ရှိသည်)။
- **`5.4.38` (Exact)**: ထို Version တစ်ခုတည်းသာ (Security patch တောင် မတက်ချင်သည့်အခါ သုံးသည်)။

---

## ၂။ `composer install` vs `composer update` (What, How, When, Why)

### ၁. `composer install`
- **What & How**: `composer.lock` ဖိုင်ကို ဖတ်ပြီး Lock ချထားသော Exact Versions များကိုသာ `vendor/` ထဲသို့ Download ဆွဲထည့်ပေးသည်။ (`composer.lock` မရှိသေးမှသာ `composer.json` ကို ဖတ်ပြီး lock အသစ်ဆောက်သည်)။
- **When**: Team Member အသစ် Repo Clone လုပ်ချိန်၊ `git pull` လုပ်ပြီးတိုင်း၊ CI/CD Deploy Pipeline နှင့် Production Server တွင် **အမြဲတမ်း** သုံးရမည်။
- **Why**: Production တွင် မထင်မှတ်ဘဲ Library Version အသစ်တွေ ဝင်လာပြီး Bug မတက်စေရန် ဖြစ်သည်။

### ၂. `composer update` (⚠️ ဘာကြောင့် တစ်ခုလုံး Run ခွင့်မရှိသလဲ?)
- **Danger**: Argument မပါဘဲ `composer update` ဟု Run လိုက်ပါက `composer.json` ထဲက Package **အားလုံး** ကို Latest version အထိ ဆွဲတင်ပစ်လိုက်ပြီး `composer.lock` တစ်ခုလုံး ပြောင်းသွားမည်။
- **Real-Work Rule (Targeted Update — ကွက်ပြီး Update လုပ်ခြင်း)**:
  Package တစ်ခုတည်းကိုသာ Update လုပ်ချင်လျှင် အောက်ပါအတိုင်း **Package နာမည် တိတိကျကျ** ထည့် Run ရမည်:
  ```bash
  # Good: Update ONLY symfony/mailer and its direct/transitive dependencies
  composer update symfony/mailer --with-all-dependencies
  ```
  - `--with-all-dependencies` (သို့ `-W`): ထို Package နှင့် ချိတ်ဆက်နေသော Sub-libraries များကိုပါ လိုက်လျောညီထွေ Update လုပ်ခွင့်ပေးခြင်း ဖြစ်သည်။

### ၃. `composer require` & `composer remove`
```bash
# Add a new package (updates composer.json + composer.lock automatically)
composer require predis/predis:^2.2

# Add a dev-only tool (PHPUnit, PHPStan — never installed in Prod with --no-dev)
composer require --dev phpstan/phpstan

# Production deploy command (skips dev tools + optimizes classmap autoloader)
composer install --no-dev --optimize-autoloader
```

---

## ３။ Diagnostic Commands (Conflict ရှာရန် မဖြစ်မနေ သိရမည့် Commands)

```bash
# 1. Show installed version of a specific package
composer show symfony/framework-bundle

# 2. Check which direct packages have newer versions available
composer outdated --direct

# 3. WHY is this package installed? (Shows who depends on it)
composer why doctrine/annotations

# 4. WHY NOT can't I upgrade to PHP 8.2 or Symfony 6.4? (Most important!)
composer why-not php 8.2
composer why-not symfony/framework-bundle ^6.4

# 5. Validate composer.json & composer.lock sync before committing
composer validate --strict
```

---

## ၄။ Real-Work Scenario: `composer.lock` Git Merge Conflict ဖြေရှင်းနည်း

Team Member ၂ ယောက်က Branch ၂ ခုခွဲပြီး Package အသစ် ကိုယ်စီ Install လုပ်ပြီးနောက် `git merge` လုပ်လျှင် `composer.lock` တွင် **content-hash conflict** ဖြစ်တတ်သည်။
- ❌ **ဘယ်တော့မှ** `composer.lock` ထဲက `<<<<<<< HEAD` ကို Text Editor ဖြင့် ကိုယ်တိုင် မပြင်ပါနှင့် (Hash ပျက်သွားမည်)။
- ✅ **100% Real-Work Fix**:
  1. `composer.json` Conflict ကို အရင် Manual ညှိပြီး Save လုပ်ပါ (Package ၂ ခုလုံး ပါအောင်)။
  2. `git checkout --theirs composer.lock` (သို့ `--ours`) ဖြင့် တစ်ဖက်ဖက်ကို ယူလိုက်ပါ။
  3. **`composer update --lock`** (သို့ `composer update <new-pkg> -W`) ကို Run ပါ — Composer က Hash နှင့် Lock ကို အသစ် ပြန်တွက်ပေးပါလိမ့်မည်။

👉 **နောက်တစ်ဆင့်**: [02. Composer Dependency Conflict Resolution & Patching](/eccube/11_symfony_composer_upgrade_mastery/02_composer_dependency_conflict_resolution_and_patching/) တွင် PHP 7.4→8.2 / Symfony 5.4→6.4 Upgrade Conflict များကို လက်တွေ့ ဖြေရှင်းနည်း အဆင့်ဆင့် လေ့လာပါမည်။
