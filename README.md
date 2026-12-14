# RecipeScale

**Scale a recipe up or down, and turn cups into grams. Web app (PWA) that works offline.**
إنشاء أحمد سيد

<p align="center">
  <img src="screenshot-phone.jpg" width="250" alt="Phone">
  <img src="screenshot-desktop.jpg" width="540" alt="Desktop">
</p>

## What it does
- Type the recipe as it is, then set how many people it serves and how many you want. Every amount is recalculated as you type: the big number is what you should use.
- Amounts keep proper kitchen fractions: 1 ½ cups, ¾ cup, ⅓ cup, not 1.4999.
- Under each ingredient you get the equivalents: 2 cups of flour shows 480 ml and 250 g, using the density of that ingredient.
- Ingredient densities are built in for the common ones (flour, sugar, butter, milk, oil, honey, cocoa, oats, rice, salt, yogurt, dates, almonds and more), in Arabic and English names.
- Any unit you type converts both ways: cups, tablespoons, teaspoons, millilitres, litres, fluid ounces, grams, kilograms, ounces, pounds, plus pieces and pinches for things you count.
- Add and remove ingredients, change any amount or unit, and the conversions follow.
- Quick scale buttons (½×, 1×, 1.5×, 2×, 3×) for doubling a recipe at a glance.
- **Copy** turns the scaled recipe into plain text you can paste anywhere. **Save** keeps recipes on the device and **My recipes** opens them again.
- English and Arabic (right to left), dark and light. No account, no ads, no tracking, nothing leaves the device.

## Open it
- **Online:** https://fbi0ninja.github.io/RecipeScale/
- On an iPhone, open it in Safari, tap Share, then **Add to Home Screen**. On Android, use the browser menu, **Install app**.
- After the first visit it works with no internet.
- Or download `RecipeScale.zip` from the [Releases](../../releases) page and host the files anywhere.

This is a web app. It is not a native iPhone app and it is not in the App Store.

## What was tested
- A scripted check in desktop Chrome on the served page: the scale factor from servings (4 to 6 gives 1.5, 4 to 8 gives 2), fractions (1.5 cups shows as 1 ½, 0.25 as ¼, 0.333 as ⅓), volume to weight (2 cups of flour = 250 g), millilitres to grams (240 ml of milk = 240 g), an unknown ingredient returning no conversion, a counted unit returning no conversion, editing an amount, adding and deleting a row, saving a recipe and reopening it from the list, the copied text, the language switch to English with right-to-left turned off, and the recipe still being there after a reload.
- The screenshots come from Chrome at phone and desktop size.
- **Not tested** on a real iPhone, in Safari, or as an installed app on a phone. The densities are typical cooking values, not measured here, so a cup of a specific brand of flour can weigh a little more or less.

---

## بالعربي
**كبّر الوصفة أو صغّرها، وحوّل الأكواب إلى جرامات. تطبيق ويب يعمل بدون إنترنت.**
إنشاء أحمد سيد

- اكتب الوصفة كما هي، ثم حدّد كم شخصًا تكفي وكم تريد. كل الكميات تتغير مع الكتابة، والرقم الكبير هو ما تستخدمه.
- الكسور تبقى كسور مطبخ حقيقية: ١ ½ كوب، ¾ كوب، ⅓ كوب.
- تحت كل مكوّن تجد المكافئ: كوبان من الطحين يظهران ٤٨٠ مل و٢٥٠ جم، باستخدام كثافة المكوّن.
- كثافات جاهزة للمكونات الشائعة (طحين، سكر، زبدة، حليب، زيت، عسل، كاكاو، شوفان، أرز، ملح، زبادي، تمر، لوز وغيرها) بالاسم العربي والإنجليزي.
- تحويل في الاتجاهين: أكواب، ملاعق كبيرة وصغيرة، مل، لتر، أونصة سائلة، جم، كجم، أونصة، باوند، وحتى الحبات والرشات.
- أزرار سريعة للتكبير (×0.5، ×1، ×1.5، ×2، ×3).
- **نسخ** يحوّل الوصفة بعد التكبير إلى نص عادي، و**حفظ** يبقيها على الجهاز و**وصفاتي** يفتحها مرة أخرى.
- عربي وإنجليزي، ونهاري وليلي، وبدون حساب ولا إعلانات ولا يخرج شيء من جهازك.

**الفتح:** https://fbi0ninja.github.io/RecipeScale/ وعلى الآيفون من سفاري اختر مشاركة ثم إضافة إلى الشاشة الرئيسية. هذا تطبيق ويب وليس تطبيق آيفون أصلي.

**الاختبار:** فحص آلي في كروم على الكمبيوتر: معامل التكبير، الكسور، تحويل الأكواب إلى جرامات، تحويل المل إلى جرامات، مكوّن غير معروف، الإضافة والحذف والتعديل، حفظ وصفة وفتحها، النص المنسوخ، تبديل اللغة، وبقاء الوصفة بعد إعادة التحميل. لم يُجرَّب على آيفون حقيقي أو سفاري، والكثافات قيم مطبخية معتادة وليست مقاسة هنا.

## License
MIT
