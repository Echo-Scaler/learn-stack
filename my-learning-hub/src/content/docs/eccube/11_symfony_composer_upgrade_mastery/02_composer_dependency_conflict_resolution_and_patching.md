---
title: "02. Composer Conflict Resolution & Advanced Patching"
description: "PHP 7.4→8.2 နှင့် Symfony 5.4→6.4 Upgrade လုပ်ချိန် Composer Dependency Conflict ဖြေရှင်းပုံ အဆင့်ဆင့်၊ Platform Config, VCS Fork နှင့် cweagans/composer-patches (မြန်မာဘာသာ)"
---

> **ဂျပန် Genba လုပ်ငန်းခွင်တွင် အမေးအများဆုံး Skill ဖြစ်သော 「Composerを用いた依存関係の調整経験」 (Composer ဖြင့် Dependency Conflict များ ချိန်ညှိဖြေရှင်းခြင်း) ကို 100% လက်တွေ့ Process အတိုင်း Step-by-Step လေ့လာပါမည်။**

---

## ၁။ Real-Work Scenario: PHP 7.4 → 8.2 / Symfony 5.4 → 6.4 Upgrade Error

`composer.json` တွင် `"php": ">=8.2"` သို့မဟုတ် `"symfony/framework-bundle": "6.4.*"` ဟု ပြောင်းပြီး Run လိုက်သည့်အခါ အောက်ပါကဲ့သို့ Error တက်လာတတ်သည်:

```text
Problem 1
  - Root composer.json requires php ^8.2 but your php version (8.2.15) satisfies that requirement.
  - ec-cube/plugin-coupon 4.1.0 requires php ^7.4 -> your php version (8.2.15) does not satisfy that requirement.
Problem 2
  - symfony/framework-bundle[v6.4.0] conflicts with doctrine/annotations[1.13.0].
  - Conclusion: don't install symfony/framework-bundle[v6.4.0].
```

---

## ၂။ Step-by-Step Conflict Resolution Process (လုပ်ငန်းခွင် လုပ်ငန်းစဉ်)

### Step 1: Blocker အားလုံးကို ရှာဖွေစာရင်းပြုစုခြင်း (`composer why-not`)
Error တစ်ခုတည်းကို မကြည့်ဘဲ တစ်ပြိုင်တည်း ငြိနေသော Package အားလုံးကို စာရင်းထုတ်ပါ:
```bash
# Find EVERY package blocking PHP 8.2
composer why-not php 8.2

# Find EVERY package blocking Symfony 6.4
composer why-not symfony/framework-bundle ^6.4
```

### Step 2: Blocker တစ်ခုချင်းစီအတွက် ဖြေရှင်းနည်း ၄ မျိုး (Path A → D)

#### Path A: Compatible Version အသစ် ရှိလျှင် Upgrade လုပ်ခြင်း (အကောင်းဆုံးနည်း)
Packagist သို့မဟုတ် GitHub Release တွင် PHP 8.2 / Symfony 6.4 Support ပေးသော Version အသစ် ရှိ/မရှိ စစ်ပါ:
```bash
# Check available versions of the blocking package
composer show -a ec-cube/plugin-coupon

# Upgrade both Symfony & the plugin together (-W = --with-all-dependencies)
composer require "symfony/framework-bundle:6.4.*" "ec-cube/plugin-coupon:^4.2" -W
```

#### Path B: Local PHP vs Production PHP Version မတူညီခြင်း (`config.platform.php`)
- **When**: သင့် MacBook တွင် PHP 8.3 Run နေသော်လည်း Production Server တွင် PHP 8.1 သာ ရှိနေသည့်အခါ!
- **Why Dangerous**: MacBook တွင် `composer update` လုပ်လိုက်လျှင် PHP 8.3 only package များ `composer.lock` ထဲ ဝင်သွားပြီး Production Deploy လုပ်ချိန် Crash ဖြစ်မည်။
- **Real-Work Fix**: `composer.json` ထဲတွင် Production PHP Version ကို **Lock** ချထားပါ:
  ```json
  {
    "config": {
      "platform": {
        "php": "8.1.27"
      }
    }
  }
  ```

#### Path C (Advanced): Third-Party Package က Abandoned ဖြစ်နေပြီး PHP 8.2 Support မပေးတော့လျှင်
Vendor က Package ကို Update မလုပ်တော့ဘဲ `"php": "^7.4"` ဟု ပိတ်ထားသည့်အခါ Real-Work တွင် ၂ နည်း သုံးကြသည်:
1. **Option 1 — GitHub Fork + `repositories` (VCS)**:
   - ထို Package ကို Company GitHub Organization ထဲသို့ Fork လုပ်ပြီး `composer.json` ထဲတွင် `"php": "^7.4|^8.2"` ဟု ပြင်ကာ Tag (`v1.2.1-php82`) ထုတ်ပါ။
   - Project ၏ `composer.json` ထဲတွင် Repository ချိတ်ပါ:
     ```json
     "repositories": [
       {
         "type": "vcs",
         "url": "https://github.com/my-company/legacy-payment-bundle.git"
       }
     ],
     "require": {
       "vendor/legacy-payment-bundle": "dev-fix-php82 as 1.2.1"
     }
     ```
2. **Option 2 — `cweagans/composer-patches` (Vendor Code ကို Patch ဖိုင်ဖြင့် ပြင်ခြင်း)**:
   - `vendor/` ဖိုင်ကို ကိုယ်တိုင် တိုက်ရိုက်ပြင်လျှင် နောက်တစ်ခါ `composer install` Run တိုင်း ပျောက်သွားမည် *(ဘယ်တော့မှ `vendor/` ကို Git ထဲ မထည့်ရ)*။
   - ထို့ကြောင့် Patch ဖိုင် (`patches/fix-php82.patch`) ထုတ်ပြီး `cweagans/composer-patches` ဖြင့် `composer install` လုပ်တိုင်း အလိုအလျောက် Apply လုပ်ခိုင်းရသည်:
     ```bash
     composer require cweagans/composer-patches
     ```
     ```json
     "extra": {
       "patches": {
         "vendor/legacy-pkg": {
           "Fix PHP 8.2 dynamic property deprecation": "patches/legacy-pkg-php82.patch"
         }
       }
     }
     ```

#### Path D (Advanced): Symfony Flex Version Pinning (`extra.symfony.require`)
Symfony Project များတွင် `symfony/*` Packages ၃၀ ကျော်ကို တစ်ခုချင်း မရေးဘဲ `composer.json` အောက်ခြေရှိ `extra.symfony.require` ကို ပြောင်းပေးရသည်:
```json
"extra": {
  "symfony": {
    "allow-contrib": false,
    "require": "6.4.*"
  }
}
```
ထို့နောက် `composer update "symfony/*" -W` Run လိုက်ပါက Symfony Core Package အားလုံး `6.4.*` သို့ တစ်ပြိုင်တည်း ညှိတက်သွားမည်။

---

## ၃။ Dry-Run Testing (မပြင်ခင် အစမ်း Run ကြည့်ခြင်း)

`composer.lock` ကို တကယ် မပြောင်းသေးဘဲ Upgrade အောင်မြင်/မအောင်မြင် အရင်စစ်ချင်လျှင် `--dry-run` ကို သုံးပါ:
```bash
composer update "symfony/*" -W --dry-run
```

👉 **နောက်တစ်ဆင့်**: [03. PHP & Symfony Version Upgrade: Impact Analysis & Code Fixes](/eccube/11_symfony_composer_upgrade_mastery/03_php_and_symfony_version_upgrade_impact_and_fixes/) တွင် Code Level Impact Analysis နှင့် Compatibility Fixes များကို လေ့လာပါမည်။
