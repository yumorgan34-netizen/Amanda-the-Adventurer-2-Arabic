<div dir="rtl" align="center">

# تعريب Amanda the Adventurer 2 — أماندا المغامرة 2

تعريب عربي كامل لِـ **Amanda the Adventurer 2** (Steam AppID 2826800): الحوارات والرسائل والقوائم الداخلية وعناوين القائمة الرئيسية (**لعبة جديدة · متابعة · الخيارات · خروج**) بالعربية، مع ملحق BepInEx 6 يبني خط TextMeshPro عربيًا ديناميكيًا وقت اللعب فلا تظهر مربعات.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Amanda-the-Adventurer-2-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.1**](https://github.com/yumorgan34-netizen/Amanda-the-Adventurer-2-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Amanda-the-Adventurer-2-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Amanda-the-Adventurer-2-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

تبدأ الحكاية من جديد مع **أماندا** في أجزاء VHS جديدة: شريط تعليمي غامض، شخصيات لا تبدو بريئة، وألغاز تنتظر من يتابع حتى النهاية. هذا التعريب ينقل **3,112 نصًا** من نصوص اللعبة القابلة للترجمة إلى العربية الفصحى المبسطة، ويستبدل العمود الإنجليزي في جداول I2 Localization داخل `resources.assets` بالعربي، ثم يضيف طبقة عرض عربية ديناميكية وقت اللعب.

**جديد v1.1:** أُصلحت المشكلتان اللتان ظهرتا في v1.0:

- **لا مربعات بعد اليوم:** الملحق `TMLArabicIL2CPP.dll` (BepInEx 6، الإصدار 0.4.0) يبني `TMP_FontAsset` ديناميكيًا يدويًا عند التشغيل من خط **Vazirmatn** المرفق (`BepInEx/plugins/tml_arabic.ttf`) عبر `FontEngine.LoadFontFace` + `TryAddGlyphToTexture` + `TMP_Character`، ويشكّل العربية ويعيد ترتيبها من اليمين إلى اليسار، ويربطه كخط احتياطي لكل خطوط اللعبة.
- **القائمة الرئيسية صارت عربية:** عناوين `New Game / Options / Quit / Continue` كانت صور `Texture2D` مطبوخة (`T_<LANG>_VHS_Label_*`). يعيد مثبّت TML Studio رسم **32 نسيجًا** (8 لغات × 4) بالعربية بنفس المقاس والخلفية والحبر وموضع الكلمة وحبيبات الفرشاة، ويحفظها بصيغة DXT1 الأصلية.
- **قاموس احتياطي:** `tml_arabic.tsv` (1,873 مدخلًا) بجانب الملحق لاستبدال أي نص ثابت لم يغطّه I2 Localization.

| | |
|---|---|
| **اللعبة** | Amanda the Adventurer 2 |
| **المعرّف على Steam** | [2826800](https://store.steampowered.com/app/2826800) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.1 — 2026-12-27 |
| **نسخة اللعبة المختبرة** | v2.1.6 (Steam) — Unity 2022.3.60f1 IL2CPP · I2 Localization · TextMeshPro |
| **نصوص معرّبة** | 3,112 نصًا قابلًا للترجمة (3,153 وحدة نصية) |
| **صور قوائم معاد رسمها** | 32 نسيجًا (8 لغات × 4 عناوين) |
| **حجم حزمة ZIP** | 42.9 م.ب (42,864,679 بايت) — 233 ملفًا |
| **الخط** | Vazirmatn Regular (رخصة OFL) — ديناميكي داخل TMP |
| **صيغة التوزيع** | لانشر مستقل `AmandatheAdventurer2Arabic.exe` + حزمة ZIP |

## لقطات من الإصدار v1.1

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-menu.png"><img src="docs/screenshots/01-menu.png" width="420"></a><br><sub>القائمة الرئيسية: متابعة · لعبة جديدة · الخيارات · خروج</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-options.png"><img src="docs/screenshots/02-options.png" width="420"></a><br><sub>لوحة الخيارات: اللغة · الصوت · الترجمة الفرعية · الرسومات · الإدخال · رجوع</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-dialogue.png"><img src="docs/screenshots/03-dialogue.png" width="420"></a><br><sub>حوار داخل اللعبة بحروف عربية متصلة بلا مربعات</sub></td>
<td align="center" width="50%"><sub>الخط العربي الديناميكي (Vazirmatn) يُبنى داخل اللعبة بـ FontEngine، وليس خط نظام</sub></td>
</tr>
</table>

## ما الذي يشمله

- **النصوص:** الحوارات والرسائل والقوائم الداخلية ونصوص الشرائط والوثائق ومئات النصوص القصيرة (3,112 نصًا) داخل `resources.assets` (I2 Localization — العمود الإنجليزي صار عربيًا).
- **القائمة الرئيسية:** النسيجات الأربعة لكل لغة من لغات اللعبة الثماني تُرسم بالعربية أثناء التثبيت: **لعبة جديدة · متابعة · الخيارات · خروج**.
- **الخط العربي الديناميكي:** `TMLArabicIL2CPP.dll` + `tml_arabic.ttf` (Vazirmatn) — يُنشئ حروف TMP وقت التشغيل، يشكّل الكلمات ويعكس اتجاهها للعرض، ويخدم كل عناصر TMP (UGUI و TextMesh 3D).
- **قاموس إضافي:** `tml_arabic.tsv` (1,873 مدخلًا) لاستبدال النصوص الثابتة التي لا تمرّ على I2.
- **البيئة:** BepInEx 6.0.0-be.794 (مضمّن في الحزمة، مع Doorstop)، يُثبَّت في مجلد اللعبة فقط.

## التثبيت

**الطريقة الأسهل (اللانشر):**

1. نزّل `AmandatheAdventurer2Arabic.exe` من [الإصدارات](https://github.com/yumorgan34-netizen/Amanda-the-Adventurer-2-Arabic/releases/latest) (أو حزمة ZIP).
2. شغّله واختر مجلد اللعبة (يُكتشف تلقائيًا من مكتبة Steam).
3. اضغط **«ثبّت التعريب»** ثم افتح اللعبة.

> اللانشر يأخذ نسخة احتياطية من كل ملف أصلي قبل تعديله. **الإزالة** من الزر «أزل التعريب» تعيد كل شيء إلى أصله.

**أسطر الأوامر:**

```text
AmandatheAdventurer2Arabic.exe --check     --game "F:\SteamLibrary\steamapps\common\Amanda the Adventurer 2"
AmandatheAdventurer2Arabic.exe --install   --game "…"
AmandatheAdventurer2Arabic.exe --uninstall --game "…"
AmandatheAdventurer2Arabic.exe --preview preview.png
```

**ماذا تعدّل الحزمة؟** `resources.assets` (استبدال) + إضافة `BepInEx/` و `winhttp.dll` و `doorstop_config.ini` و `.doorstop_version` والملحق والقاموس والخط. لا تُلمس ملفات الحفظ ولا `resources.assets.resS`.

## التحقق

- **TML Studio — التحقق الآلي (`runtime_verify`): PASSED.** الملف المرقّع مطابق للبصمة، الملحق والقاموس وبيئة BepInEx 6 موجودة، 32 صورة قوائم، وقرأ Windows OCR من لقطة القائمة الرئيسية **21 حرفًا عربيًا** وطابق 3 عبارات من الترجمات («لعبة جديدة»، «الخيارات»، «خروج») دون أي نص إنجليزي متبقٍ.
- **السجل داخل اللعبة:** `TMLArabic RTL plugin ready. hooks=3` · `font init=Success load=Success` · `face='Vazirmatn' style='Regular' pt=90` · `Arabic dynamic font ready` · `fallback linked to 'Roboto-Regular SDF' total=1` · `glyphs total=84 chars=84`.
- **تحقق بصري:** القائمة الرئيسية، لوحة الخيارات، والحوار داخل اللعبة (سطور صفراء عربية متصلة).
- **اختبارات TML Studio:** 47 اختبارًا ناجحًا بعد إضافة اختبارات صور الملصقات وفحص IL2CPP.

## ملاحظات وحدود معروفة

- ترجمة غير رسمية من إنتاج **The Missing Level**؛ تتطلب نسخة أصلية من اللعبة على Steam.
- النصوص المطبوخة داخل نسيج المشاهد ثلاثية الأبعاد (أغلفة الكتب والملصقات والصور الداخلية) تبقى بلغتها الأصلية عدا عناوين القائمة الرئيسية الأربعة.
- الصوت والفيديو (شرائط VHS) باللغة الإنجليزية.
- أي تحديث للعبة يغيّر `resources.assets` قد يتطلب إعادة تثبيت التعريب.
- الصور المستبدلة حُوّلت إلى بيانات مضمّنة DXT1، فيكبر `resources.assets` من ~4.9 م.ب إلى ~12.3 م.ب.

## الحقوق والتراخيص

- **BepInEx 6** (LGPL-2.1) — يُوزَّع كما هو لتشغيل الملحق.
- **Vazirmatn** (SIL Open Font License 1.1) — خطّ عربي حر.
- **TML Studio** — أداة التعريب والتحزيم المستخدمة (وحدة `texture_labels`، ملحق `TMLArabicIL2CPP`، البناء والتحقق).

تفاصيل إضافية في [NOTICE.md](NOTICE.md) و[ملاحظات الإصدار](docs/RELEASE_NOTES_v1.1.md).

</div>
