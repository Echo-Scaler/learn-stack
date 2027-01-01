---
title: "03. PHP & Symfony Upgrade: Impact Analysis & Compatibility Fixes"
description: "PHP 7.4→8.2 နှင့် Symfony 4.4/5.4→6.4 Version Upgrade လုပ်သည့်အခါ 影響調査 (Impact Analysis) လုပ်ပုံ၊ Breaking Changes များ ပြင်ဆင်ပုံနှင့် Rector/PHPStan Automated Upgrade (မြန်မာဘာသာ)"
---

> **ဂျပန် Genba တွင် 「PHPやフレームワークのバージョンアップに伴う影響調査、互換性改修経験」 (PHP နှင့် Framework Version Upgrade ကြောင့် ထိခိုက်မှု စစ်ဆေးခြင်းနှင့် တွဲဖက်သုံးနိုင်အောင် ပြင်ဆင်ခြင်း) သည် Mid-Level / Senior Engineer တိုင်း မဖြစ်မနေ ကျွမ်းကျင်ရမည့် Process ဖြစ်ပါသည်။**

---

## ၁။ Real-Work Upgrade Process (အဆင့် ၄ ဆင့်)

```mermaid
flowchart LR
    P1["1. Impact Analysis<br/>(Deprecations & PHPCS)"] --> P2["2. Composer Resolution<br/>(Upgrade / Patch Dependencies)"]
    P2 --> P3["3. Code Compatibility Fix<br/>(Manual + Rector + PHPStan)"]
    P3 --> P4["4. Regression Test<br/>(PHPUnit + Staging E2E)"]
```

---

## ၂။ Phase 1: Impact Analysis (影響調査 — Code ဘယ်နေရာတွေ ပျက်နိုင်လဲ အရင်ရှာခြင်း)

Code မပြင်ခင် လက်ရှိ Environment မှာတင် Breaking Changes များကို Tools ၃ ခုဖြင့် စာရင်းထုတ်ရသည်:

### Tool 1: Symfony Deprecation Detector (`SYMFONY_DEPRECATIONS_HELPER`)
Symfony 5.4 တွင် Run နေစဉ် `6.4` ၌ ဖျက်သိမ်းမည့် Method များကို ကြိုတင်စစ်ဆေးခြင်း:
```bash
# Run PHPUnit showing ALL Symfony deprecations with exact file & line numbers
SYMFONY_DEPRECATIONS_HELPER=verbose ./vendor/bin/phpunit
```

### Tool 2: PHPCompatibility (PHP 7.4 → 8.2 Breaking Changes Scan)
`src/`, `app/Customize/`, `app/Plugin/` ထဲရှိ File အားလုံးကို PHP 8.2 နှင့် ညီ/မညီ Scan ဖတ်ခြင်း:
```bash
./vendor/bin/phpcs -p app/Customize --standard=PHPCompatibility --runtime-set testVersion 8.2
```

### Tool 3: PHPStan (Static Type & Missing Method Analysis)
```bash
./vendor/bin/phpstan analyse app/Customize --level=5
```

---

## ３။ Phase 2: Top Real-World Breaking Changes & Exact Code Fixes

### A. PHP 7.4 → 8.2 Breaking Changes (EC-CUBE / Symfony တွင် အဖြစ်အများဆုံး)

1. **Dynamic Properties Deprecated (`Creation of dynamic property ... is deprecated`)**:
   - **Why**: PHP 8.2 တွင် Class ထဲ၌ Property ကြိုမကြေညာဘဲ `$this->foo = 'bar';` ဟု ထည့်သုံးပါက Deprecation Error တက်သည်။
   - **Fix**: Class ထဲတွင် `private string $foo;` ဟု တိကျစွာ ကြေညာပါ (သို့) Legacy DTO ဖြစ်ပါက `#[AllowDynamicProperties]` Attribute ထည့်ပါ။
2. **`count(null)` / `strlen(null)` TypeError**:
   - **Why**: PHP 7.4 တွင် `strlen(null)` က `""` ဟု ခွင့်လွှတ်သော်လည်း PHP 8.1+ တွင် **Fatal `TypeError`** တက်သည်။
   - **Fix**: `strlen((string) $value)` သို့မဟုတ် Null Coalescing `strlen($value ?? '')` ဖြင့် ကာကွယ်ပါ။
3. **Deprecated `${var}` String Interpolation**:
   - ❌ `"Order ID: ${orderId}"` → ✅ `"Order ID: {$orderId}"`
4. **`implode()` Parameter Order Removed**:
   - ❌ `implode($array, ',')` → ✅ `implode(',', $array)`

### B. Symfony 4.4 / 5.4 → 6.4 Breaking Changes

1. **`EventDispatcher::dispatch()` Argument Order Swapped**:
   - ❌ Symfony 4: `$dispatcher->dispatch(EccubeEvents::FRONT_CART_INDEX, $event);`
   - ✅ Symfony 5.4/6.4: `$dispatcher->dispatch($event, EccubeEvents::FRONT_CART_INDEX);`
2. **Annotations (`@Route`) → PHP 8 Attributes (`#[Route]`)**:
   - Symfony 6.4 တွင် `doctrine/annotations` ကို ဖယ်ရှားပြီး Native PHP 8 Attributes ကိုသာ သုံးသည်:
   ```php
   // ❌ Old (Symfony 4/5 Annotation)
   /**
    * @Route("/custom/export", name="custom_export", methods={"GET"})
    */
   public function export(): Response { ... }

   // ✅ New (Symfony 6.4 PHP 8 Attribute)
   #[Route('/custom/export', name: 'custom_export', methods: ['GET'])]
   public function export(): Response { ... }
   ```
3. **Controller `SessionInterface` Injection Removed**:
   - Symfony 6 တွင် `SessionInterface` ကို Constructor/Method မှာ တိုက်ရိုက် Inject မရတော့ဘဲ `RequestStack` မှတဆင့် ယူရသည်:
   ```php
   public function index(RequestStack $requestStack): Response
   {
       $session = $requestStack->getSession();
       $session->set('cart_note', 'gift');
       return $this->render('...');
   }
   ```
4. **`$this->get('service_id')` Removed in `AbstractController`**:
   - Symfony 6 တွင် `$this->get(...)` လုံးဝ မရှိတော့သဖြင့် Constructor Dependency Injection ဖြင့်သာ Inject လုပ်ရမည်။

---

## ４။ Phase 3 (Advanced): Automated Refactoring with Rector

File ၅၀၀ ကျော်ကို လက်ဖြင့် `@Route` → `#[Route]` ပြောင်းနေမည့်အစား Enterprise Team များတွင် **Rector** ကို သုံးကြသည်:

```bash
composer require --dev rector/rector
```
```php
// rector.php
use Rector\Config\RectorConfig;
use Rector\Set\ValueObject\LevelSetList;
use Rector\Symfony\Set\SymfonySetList;

return RectorConfig::configure()
    ->withPaths([__DIR__ . '/app/Customize'])
    ->withSets([
        LevelSetList::UP_TO_PHP_82,
        SymfonySetList::SYMFONY_64,
        SymfonySetList::ANNOTATIONS_TO_ATTRIBUTES,
    ]);
```
```bash
# Preview changes safely before modifying files
./vendor/bin/rector process --dry-run

# Apply automated refactoring
./vendor/bin/rector process
```

👉 **နောက်တစ်ဆင့်**: [04. Symfony Auth, Session Handling & Service/DI Container Deep Dive](/eccube/11_symfony_composer_upgrade_mastery/04_symfony_auth_session_and_service_calls_deep_dive/) သို့ ဆက်လက်လေ့လာပါ။
