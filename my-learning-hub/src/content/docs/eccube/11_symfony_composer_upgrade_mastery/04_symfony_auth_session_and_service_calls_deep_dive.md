---
title: "04. Symfony Auth, Session & Service/DI Container Deep Dive"
description: "Symfony 認証・セッション処理 (Auth & Session) နှင့် サービス呼び出し (Service/DI Container) များကို လက်တွေ့ စုံစမ်းစစ်ဆေးခြင်းနှင့် ပြင်ဆင်တည်ဆောက်ခြင်း (မြန်မာဘာသာ)"
---

> **ဂျပန် Genba တွင် အတွေ့ရအများဆုံး Ticket ဖြစ်သော 「認証・セッション処理やサービス呼び出しに関する調査、改修経験」 (Login/Auth, Session Bug များနှင့် Service/DI Container ခေါ်ယူမှုများကို စစ်ဆေးပြင်ဆင်ခြင်း) ကို 100% Real-Work Code ဖြင့် လေ့လာပါမည်။**

---

## ၁။ Authentication Investigation & Modification (認証処理の調査・改修)

### Real-Work Case 1: Custom Authenticator (Symfony 4/5 Guard → Symfony 6 `AbstractAuthenticator`)
EC-CUBE 4 သို့မဟုတ် Symfony App တွင် LINE Login, API Token Auth, သို့မဟုတ် 2FA OTP Login ထည့်သည့်အခါ Symfony 6 တွင် Deprecated ဖြစ်သွားသော `AbstractGuardAuthenticator` အစား **`AbstractAuthenticator` (Passport + Badges)** ကို သုံးရသည်:

```php
<?php
namespace Customize\Security;

use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Exception\AuthenticationException;
use Symfony\Component\Security\Http\Authenticator\AbstractAuthenticator;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Passport;
use Symfony\Component\Security\Http\Authenticator\Passport\SelfValidatingPassport;

class ApiTokenAuthenticator extends AbstractAuthenticator
{
    public function supports(Request $request): ?bool
    {
        // Only run this authenticator when X-API-TOKEN header exists
        return $request->headers->has('X-API-TOKEN');
    }

    public function authenticate(Request $request): Passport
    {
        $apiToken = $request->headers->get('X-API-TOKEN');
        // UserBadge loads the User entity via UserProvider (or custom closure)
        return new SelfValidatingPassport(new UserBadge($apiToken));
    }

    public function onAuthenticationSuccess(Request $request, TokenInterface $token, string $firewallName): ?Response
    {
        return null; // Let the request continue to the Controller
    }

    public function onAuthenticationFailure(Request $request, AuthenticationException $exception): ?Response
    {
        return new JsonResponse(['error' => 'Unauthorized'], Response::HTTP_UNAUTHORIZED);
    }
}
```
`config/packages/security.yaml` တွင် ချိတ်ဆက်ခြင်း:
```yaml
security:
  firewalls:
    customer:
      pattern: ^/
      custom_authenticators:
        - Customize\Security\ApiTokenAuthenticator
```

---

## ၂။ Real-World Session Bugs in E-Commerce (セッション処理の調査・改修)

### Bug 1: Payment Gateway (3D Secure / External Redirect) မှ ပြန်လာချိန် Login ပြုတ်သွားခြင်း!
- **ဖြစ်ပွားပုံ**: Customer က Checkout နှိပ်ပြီး GMO / Stripe 3D Secure စာမျက်နှာဆီ Redirect ဖြစ်သွားပြီးနောက် Callback `POST` ဖြင့် EC-CUBE ဆီ ပြန်ဝင်လာချိန် Session Cookie ပျောက်ပြီး "Session Expired" Error တက်သည်။
- **Why**: Chrome/Safari တွင် `SameSite=Lax` Cookie သည် Cross-site `POST` Redirect တွင် Cookie မပို့ပါ။
- **Fix (`framework.yaml`)**:
  ```yaml
  framework:
    session:
      cookie_secure: true
      cookie_samesite: none # Required for cross-site POST 3D-Secure callbacks (HTTPS only!)
  ```

### Bug 2: Load Balancer (AWS ALB + ECS 2+ Servers) တွင် Login ဝင်မရဘဲ ပြုတ်နေခြင်း
- **ဖြစ်ပွားပုံ**: Local မှာ အလုပ်လုပ်သော်လည်း Production Server ၂ လုံး ဖြစ်သွားချိန် Login ဝင်ပြီး Page တစ်ခုနှိပ်လိုက်တိုင်း Logout ပြန်ဖြစ်နေသည်။
- **Why**: PHP Default Session သည် Server Local Disk (`/var/lib/php/sessions`) တွင် သိမ်းသဖြင့် Server A တွင် Login ဝင်ပြီး နောက် Request Server B ရောက်သွားလျှင် Session ရှာမတွေ့တော့ပါ။
- **Fix**: Session Storage ကို **ElastiCache Redis** (သို့ Database `PdoSessionHandler`) သို့ ပြောင်းပါ:
  ```yaml
  # config/packages/framework.yaml
  framework:
    session:
      handler_id: 'Symfony\Component\HttpFoundation\Session\Storage\Handler\RedisSessionHandler'
  ```

---

## ၃။ Service Calls & DI Container Investigation (サービス呼び出しの調査・改修)

### Step 1: Terminal မှ Service များကို စစ်ဆေးခြင်း (`bin/console`)
Code ထဲတွင် Service တစ်ခု ဘယ် Class ကို ခေါ်နေသလဲ၊ ဘယ် Arguments တွေ Inject လုပ်ထားသလဲ သိလိုလျှင်:
```bash
# Inspect a specific service in the DI Container
php bin/console debug:container Eccube\Service\CartService

# Find which type-hint interfaces are available for Autowiring
php bin/console debug:autowiring Session

# Inspect all EventListeners / Subscribers on a specific event (e.g., Login or Order)
php bin/console debug:event-dispatcher security.interactive_login
```

### Step 2 (Advanced): Core Service Behavior ကို `vendor/` မထိဘဲ ပြင်ဆင်ခြင်း (**Service Decoration**)
EC-CUBE Core `CartService` သို့မဟုတ် `MailService` ၏ Method တစ်ခုကို ပြင်ချင်သော်လည်း `vendor/` ကို တိုက်ရိုက်ပြင်လျှင် Upgrade လုပ်တိုင်း ပျောက်သွားမည်။
- **100% Real-Work Solution — Service Decoration**:
  `app/Customize/config/services.yaml`:
  ```yaml
  services:
    Customize\Service\CustomCartService:
      decorates: Eccube\Service\CartService
      arguments:
        - '@Customize\Service\CustomCartService.inner'
  ```
  ```php
  namespace Customize\Service;

  use Eccube\Service\CartService;

  class CustomCartService extends CartService
  {
      public function __construct(private CartService $inner) {}

      public function addProduct($ProductClass, $quantity = 1): bool
      {
          // Custom business logic before calling core CartService
          if ($quantity > 10) {
              throw new \InvalidArgumentException('Max 10 items per order');
          }
          return $this->inner->addProduct($ProductClass, $quantity);
      }
  }
  ```

### Step 3: Why `ServiceNotFoundException` Happens in Symfony 6
Symfony 4/5 တွင် `$container->get(MyService::class)` ဟု ခေါ်ခဲ့သော်လည်း Symfony 6 တွင် Service အားလုံး Default `public: false` ဖြစ်သွားသဖြင့် Error တက်မည်။
- **Fix**: Controller သို့မဟုတ် Service ၏ `__construct()` ထဲတွင် **Type-hint Constructor Injection** ဖြင့်သာ ခေါ်သုံးပါ (`public function __construct(private CartService $cartService) {}`)။

---

## 🎉 ဂုဏ်ယူပါသည်!

**Section 6: Symfony Engineering, Version Upgrades & Composer Dependency Mastery** အခန်း (၄) ခန်းလုံးကို အောင်မြင်စွာ လေ့လာပြီးစီးပါပြီ။
