<h1 align="center">SambaSMP Skripts</h1>

<p align="center">ثلاثة عشر ملف Skript لتشغيل خادم البقاء SambaSMP في ماينكرافت.</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.tr.md">🇹🇷 Türkçe</a> |
  <a href="README.de.md">🇩🇪 Deutsch</a> |
  <a href="README.es.md">🇪🇸 Español</a> |
  <a href="README.ja.md">🇯🇵 日本語</a> |
  <a href="README.ar.md">🇸🇦 العربية</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skript-2.17.1-blue?style=for-the-badge" alt="Skript 2.17.1">
  <img src="https://img.shields.io/badge/Minecraft-1.21.11-green?style=for-the-badge" alt="Minecraft 1.21.11">
  <img src="https://img.shields.io/badge/server-Paper-yellow?style=for-the-badge" alt="Paper server">
  <img src="https://img.shields.io/badge/scripts-13-purple?style=for-the-badge" alt="13 scripts">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-red?style=for-the-badge" alt="All rights reserved"></a>
</p>

<div dir="rtl">

تضيف هذه الملفات اقتصادًا وسوقًا للاعبين وعشائر وفعاليات ونظام مكافحة غش إلى خادم Paper. كُتبت لخادم SambaSMP ويمكن تكييفها لخوادم أخرى.

## الميزات

- **الاقتصاد:** المال والبيع ومتجر بالقوائم وسوق لاعبين مع الطلبات (<code dir="ltr">/sell</code> و<code dir="ltr">/shop</code> و<code dir="ltr">/ah</code> و<code dir="ltr">/order</code>).
- **المجتمع:** عشائر ومكافآت على اللاعبين ومقايضة آمنة وطلبات انتقال ورتب (<code dir="ltr">/klan</code> و<code dir="ltr">/bounty</code> و<code dir="ltr">/takas</code> و<code dir="ltr">/tpa</code>).
- **الفعاليات:** قمر الدم والإنزال الجوي ومعارك الزعماء وألعاب الدردشة والقبور.
- **مكافحة الغش:** نقاط اشتباه وعقوبات متدرجة للرسائل المزعجة وauto totem وauto crystal وboat fly والسرعة والطيران.
- **الردهة:** حقائب منفصلة للبقاء وسكاي بلوك.
- **الأداء:** تنظيف دوري للأغراض وحدود للكائنات (<code dir="ltr">/lag</code>).

## التثبيت

جرى الاختبار على Paper 1.21.11 و[Skript](https://github.com/SkriptLang/Skript) 2.17.1 وSkBee 3.25.4، ولم تُختبر الإصدارات الأقدم. يلزم EssentialsX للحظر المؤقت، وإضافة توفر الأمر <code dir="ltr">/is</code> لسكاي بلوك، و[SkBee](https://github.com/ShaneBeee/SkBee) للوحة النقاط.

</div>

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

<div dir="rtl">

## الاستخدام

انسخ الملفات التي تريدها من <code dir="ltr">skripts/</code> إلى <code dir="ltr">plugins/Skript/scripts/</code> ثم نفّذ هذا على الخادم:

</div>

```bash
/sk reload all
```

<div dir="rtl">

ضع رابط الدعوة الخاص بك في خيار <code dir="ltr">discord</code> داخل <code dir="ltr">sambasmp.sk</code>، وراجع الإحداثيات في <code dir="ltr">sambalobi.sk</code>.

</div>

<div dir="rtl">

## بنية المشروع

</div>

```text
skripts/
  samba_anticheat.sk
  sambaekstra.sk
  sambakit.sk
  sambalobi.sk
  sambamekanik.sk
  sambapazar.sk
  sambashop.sk
  sambasistem.sk
  sambasmp.sk
  sistem.sk
  ayarlar.sk
  optimizasyon.sk
  tabrank.sk
```

<div dir="rtl">

## القيود المعروفة

- جرّب الملفات أولًا على خادم اختبار. لا توجد اختبارات آلية.
- الرسائل ومعظم الأوامر باللغة التركية.
- نظام تسجيل الدخول غير مضمّن لأنه كان يحفظ كلمات المرور كنص واضح. استخدم إضافة تسجيل دخول تتم صيانتها.
- يمنح <code dir="ltr">sambakit.sk</code> حزمة البداية فقط بعد أن يضبط <code dir="ltr">sambalobi.sk</code> وضع البقاء.

## المساهمات والمصادر

من إعداد Efe. استُخدمت أدوات الذكاء الاصطناعي في إعداد المشروع ووثائقه. غير تابع لشركتي Mojang أو Microsoft.

## الترخيص

جميع الحقوق محفوظة. يمكنك قراءة الشيفرة هنا، لكن لا يجوز نسخها أو تعديلها أو توزيعها أو بيعها دون إذن كتابي. راجع [LICENSE](LICENSE).

---

<sub>هذه الترجمة آلية.</sub>

</div>
