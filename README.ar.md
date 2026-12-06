# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

SenangWebs Notices (SWN) هو مكتبة جاوا سكريبت خفيفة الوزن التي تحل محل حوارات المتصفح الأصلي (إشعار، تأكيد، استشارة) بإخطارات قابلة للتخصيص ومثيرة للظهور الحديث. يوفر وسيلة مرنة لإنشاء حوارات مودالية أنيقة، والخبز، والطلبات مع خيارات مختلفة للموقع، والتحفيزات، والتصميم القائم على الشكل.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## الخصائص

- استبدال حوارات المتصفح الأصلي (إشعار، تأكيد، استشارة) بخيارات قابلة للتخصيص
- **إعلامات التوست ** — غير مقفلة، تلقائيًا الرفض، توستات قابلة للتجميع
- **`fire()` API**  أشياء النتيجة المهيكلة على طراز SweetAlert2
- **`queue()`** — إشعارات عرض تسلسلية
- خيارات وضع متعددة (وسط، أعلى، أسفل، الزوايا، إلخ)
- دعم تأثير الضباب الخلفي
- ألوان التغطية المخصصة وغموضها
- التخصيص القائم على العلامات النموذجية — تجلب HTML، SWN يجلب السلوك
- دعم async/await القائم على الوعد
- التوقيت التلقائي مع شريط التقدم الاختياري
- دعم زر الإغلاق (×)
- إصدار محتوى HTML
- أنواع المدخلات: نص، بريد إلكتروني، كلمة مرور، رقم، منطقة النص
- التحقق من الموافقة مع إدخال Async مع `preConfirm`
- التركيز على الحصن واستعادة الوصول
- إغلاق المتحرّك المتداول فقط الذي يعيد أسلوب التدفق الداخلي السابق للصفحة
- أساس إدخال يرسل إدخال سريع
- أحداث DOM المخصصة للتوسع
- تضمن ورقة نمط CSS الافتراضية (اختياري — استخدام مع القوالب للتحكم الكامل)
- لا تعتمد على وقت التشغيل ؛ CSS الافتراضي الاختياري

<a id="installation"></a>
## التثبيت

<a id="using-npm"></a>
### باستخدام npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

يمكن للمستهلكين استخدام CommonJS `const SWN = require('senangwebs-notices')`. توفر الحزمة نقاط دخول ESM و CommonJS الحقيقية، بينما `dist/swn.js` و `dist/swn.min.js` الحفاظ على المتصفح العالمي `window.SWN`. واردات CSS القديمة مثل `senangwebs-notices/dist/swn.css` أيضا العمل.

يتم تضمين إعلانات TypeScript لكل من أنظمة الوحدات:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

الاستيراد والبناء SWN أثناء تقديم الخادم آمن أساليب عرض رفض مع خطأ وصفي خارج المتصفح أو قبل `document.body` هناك. `install()` يتطلب متصفحاً `destroy()` و `uninstall()` تكون آمنة أثناء تقديم الخادم. يتم استيراد صفحات الأساليب صراحة بدلاً من حقنها في الصفحة.

<a id="using-a-cdn"></a>
### استخدام CDN

إضافة كل من JS و CSS (أو استخدام أنماطك الخاصة مع القوالب):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

** ملاحظة:** CSS اختياري. إذا كنت تستخدم نماذج مخصصة مع Tailwind أو CSS الخاص بك، يمكنك تخطي `swn.min.css`. خرائط المصدر متوفرة باسم `swn.js.map` و`swn.css.map` للتحليل.

ضبط عناوين URL CDN إلى الإصدار الذي تقوم بتنفيذه. يجب أن يتم إصدار هذه التغييرات في مخزن قبل أن تصبح متاحة من CDN؛ والنسخة أعلاه هي النسخة الحالية للحزمة، وليس دعوى على نشر التغييرات غير المطبوعة.

<a id="quick-start"></a>
## بداية سريعة

```javascript
const swn = new SWN();

// Simple alert
await swn.show("Hello World!");

// Confirm dialog
const confirmed = await swn.showConfirm("Are you sure?");

// Prompt dialog
const name = await swn.showPrompt("Enter your name:");

// Structured result with fire()
const result = await swn.fire({
  type: "confirm",
  body: "Delete this item?",
  titleText: "Confirm",
});
if (result.isConfirmed) {
  // User clicked OK
}

// Toast notification
await swn.showToast("Saved successfully!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down", duration: 250 },
});

// Replace native dialogs
swn.install();
alert("This uses SWN!");
swn.uninstall(); // restore native dialogs
```

إعداد SWN يجعل وظائف الحوار الأصلية **asynchronous**. استمر في انتظار المحادثات المبدلة: `const accepted = await window.confirm('Continue?')`. الوعد صحيح، لذلك يجب تحديث الرمز المزامن القائم مثل `if (confirm(...))`. كما توقف `alert()` عن حجب البيانات التالية. إن التثبيت المتكرر غير فعال؛ إزالة التثبيته يعيد المالك السابق الذي تم تثبيته من SWN أو الوظائف الأصلية، مع الحفاظ على البدائل التي أجريت بواسطة رمز غير مرتبط. `destroy()` يغلق الإشعارات ولكنه لا يقوم بإزالة التكامل الأصلي.

<a id="usage"></a>
## استخدام

<a id="fire--structured-result-api"></a>
### `fire()` — API النتيجة المهيكلة

طريقة `fire()` تعيد دائمًا كائن `SwNResult` ، مما يسهل التعامل مع جميع النتائج:

```javascript
const result = await swn.fire({
  type: "confirm",          // "alert" | "confirm" | "prompt" | "toast"
  body: "Are you sure?",
  titleText: "Confirm",
  buttonText: "Delete",
  cancelText: "Cancel",
  animation: { type: "scale", duration: 200 },
  showCloseButton: true,
});

// result: { isConfirmed: boolean, isDismissed: boolean, value: any }
```

** النتيجة الموضوع:**

| الحقل | النوع | وصف |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` إذا ضغط المستخدم على زر OK |
| `isDismissed` | `boolean` | `true` إذا قام المستخدم بإلغاء، أو اضغط على Escape، أو نقلت على overlay، أو أغلق، أو انتهت صلاحية التوقيت |
| `value` | `any` | الإشارات المؤكدة: قيمة المدخل أو المحوّل؛ تؤكد: `true`؛ التحذيرات: `undefined`. إعلانات رفض: `null`؛ يؤكد: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### طرق الراحة

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### إشعارات الخبز

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

الخبز يختلف عن المودال:
- لا overlay/backdrop
- بدون فخ التركيز
- لا يوجد مقفل لتحويل الصفحة
- `role="status"` + `aria-live="polite"` لقراء الشاشة
- التراكم عمودي عندما يتشارك العديد من نخب نفس الموقف
- إزالة تلقائية مع `timer`

يتم تقسيم الكتل عبر SWN الحالات وتنسيقات الوحدات المحمولة، وإعادة التدفق عند تغيير حجم المحتوى. النشوة الافتراضية إلى المركز العلوي عندما يكون موقع الحالة `center`; `left` و `right` خريطة إلى الزوايا العليا المقابلة. لا يوجد توقيت افتراضي لخبز الخبز `timer` لتنفيذها تلقائيًا. يجعلها المحتوى الخلفي، بما في ذلك النخب، عاجزاً حتى يغلق المودال.

<a id="auto-dismiss-timer"></a>
### التوقيت التلقائي

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

يتوقف التوقيت عندما يطير المستخدم فوق الإشعار أو يحرك تركيز لوحة المفاتيح داخلها، ثم يستأنف بعد مغادرة. التركيز المبدئي لم يوقف التايمر. مع `timerProgressBar: true`, SWN الإمدادات `[data-swn-timer-bar]` العنصر إذا كان هناك واحد مفقود؛ إضافة CSS الافتراضي أو النمط هذا العنصر بنفسك.

<a id="close-button"></a>
### إغلاق الزر

المجموعة `showCloseButton: true` لإظهار زر × يستخدم `[data-swn-close]` سمة — إذا كان لديك نموذج واحد ، فسيتم عرضه ؛ وإلا SWN يقوم بإنشاء واحدة تلقائيًا لإشعارات غير نموذجية.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### محتوى HTML

يتم إدخال نص `body` كنص بسيط (XSS-safe). حدد `html: true` لتقديم HTML:

**`html: true` هو وضع المحتوى الموثوق به.** SWN لا تنظيف HTML. تنظيف المحتوى غير الموثوق به قبل نقله إلى SWN؛ يجب أن تأتي أيضاً القوالب وتكوين صفات المدخلات من رمز التطبيق الموثوق به.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### أنواع الإدخال والتحقق من الصلاحية

```javascript
const result = await swn.fire({
  type: "prompt",
  body: "Enter your email:",
  inputType: "email",
  inputPlaceholder: "you@example.com",
  inputAttributes: { maxlength: "100", required: "" },
  preConfirm: (value) => {
    if (!value || !value.includes("@")) {
      throw new Error("Please enter a valid email");
    }
    return value.trim();
  },
});
```

دعم `inputType` القيم: `"text"` (بالتعيين) `"email"`, `"password"`, `"number"`, `"textarea"`

يتم تشغيل وظيفة `preConfirm` بعد أن ينقر المستخدم على OK. إذا ألقيت خطأً، تبقى الإخطار مفتوحاً وتظهر الرسالة في عنصر `[data-swn-validation]`. اعيد الوعد للتحقق من التزامن

القيود المحلية (`required`، صيغة البريد الإلكتروني `min`, `max`, `pattern`، إلخ) يتم التحقق من قبل `preConfirm`. يؤدي التحقق من التزامن إلى تعطيل OK ويقوم بإزالة الإرسال المتكرر، بما في ذلك Enter. الإلغاء أو التدمير يتجاهل استكمال التحقق من التحقق في وقت متأخر. العودة `undefined`، متزامن أو غير متزامن، تحتفظ بقيمة المدخل. يتم استبدال عناصر التحكم في الشكل عند التبديل بين مساحة المدخل والنص. تصبح رسائل الخطأ مرئية ويرتبط مع المدخلات للتكنولوجيا المساعدة.

<a id="queue"></a>
### الصف

إشعارات العرض بشكل متسلسل:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

الرفض العادي يستمر إلى الخطوة التالية. `destroy()` يوقف كل صف يجري حاليا على تلك الحالة، يغلق إشعاراتها على الفور، ويسمح لكل صف الوعد لحل النتائج التي تم جمعها حتى الآن، بما في ذلك الخطوة الحالية التي تم رفضها. يمكن إعادة استخدام المثال بعد ذلك. الإشعارات المتحركة تنتهي من خروجها قبل فتح الإشعار التالي في الصف.

<a id="custom-events"></a>
### الأحداث المخصصة

إرسال SWN `CustomEvent`s على حاوية الإخطار:

| الحدث | عندما |
|-------|------|
| `swn:open` | إضافة إشعار إلى DOM |
| `swn:close` | مباشرة قبل إزالة DOM، بعد أي تحفيز خروج |
| `swn:confirm` | محاولة إرسال من خلال OK أو Enter، قبل التحقق |
| `swn:cancel` | النقرات المستخدمة إلغاء قبل الإغلاق |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

الأحداث تتفجير أثناء اتصال حاوية الإشعار وتحتفظ `{ type }` في `detail`. يصف `swn:confirm` محاولة الإرسال؛ استخدم النتيجة المحللة لتحديد ما إذا كان التحقق من المصادقة ناجحا. يعقد الشاشة وعد بعد إزالة. أخطاء `onOpen` تغلق الإخطار وترفض وعدها. يتم تشغيل `onClose` مرة واحدة بعد إزالة ؛ يتم تسجيل الأخطاء الملقية دون منع التنظيف أو تسوية الوعد.

<a id="custom-templates"></a>
### نماذج مخصصة

```html
<template id="custom-template">
  <div data-swn class="your-custom-classes">
    <div data-swn-title></div>
    <div data-swn-body></div>
    <input type="text" data-swn-input class="custom-input" />
    <div data-swn-validation class="text-red-500 text-sm"></div>
    <div data-swn-buttons>
      <button data-swn-cancel>Cancel</button>
      <button data-swn-ok>OK</button>
    </div>
    <button data-swn-close aria-label="Close">&times;</button>
    <div data-swn-timer-bar></div>
  </div>
</template>

<script>
  const notices = new SWN({ template: "#custom-template" });
</script>
```

يجب أن تتضمن الشكلات مستوى واحد `[data-swn]` عنصر الشكلات المودية تتطلب `[data-swn-ok]`· الشكلات المطلوبة تتطلب أيضاً مساحة إدخال أو نص مع `[data-swn-input]`. استخدم أزرار فعلية للأفعال التي يمكن الوصول إليها بواسطة لوحة المفاتيح. يعود الاختيار المفقود إلى الإشعار المدمج، في حين يتم رفض الاختيارات الخاطئة والهدف غير القوالب والهياكل غير صالحة للقوالب قبل تركيبها. SWN يضيف أزرار إغلاق مفقودة عند الطلب، عناصر التحقق السريع، وشرائح التقدم الممكنة. توفير التصميم المخصص لهذه العناصر إذا تم حذف CSS الافتراضي.

القوالب المخصصة تحكم عرض المدخلات والحواف. بالنسبة لحقل عرض كامل داخل غطاء مغلي، استخدم `width: 100%` (أو ريح الذيل) `w-full`); SWN يحتفظ بإدخال المدخلات الافتراضي الخاص به للاستعلامات المدمجة.

<a id="auto-initialization-via-html-attributes"></a>
### التشغيل الآلي عبر صفات HTML

```html
<template id="my-notice">
  <div data-swn class="custom-modal">
    <div data-swn-title></div>
    <div data-swn-body></div>
    <button data-swn-close aria-label="Close">&times;</button>
    <div data-swn-buttons>
      <button data-swn-cancel>Cancel</button>
      <button data-swn-ok>OK</button>
    </div>
  </div>
</template>

<button
  onclick="alert('Hello!')"
  data-swn-trigger
  data-swn-template="#my-notice"
  data-swn-title="Hello"
  data-swn-position="top right"
  data-swn-show-close-button="true"
  data-swn-timer="5000"
  data-swn-timer-progress-bar="true"
>
  Show Alert
</button>
```

**صفات المحفز المدعومة:**

- `data-swn-title`: نص العنوان
- `data-swn-ok-text`: رسالة زر OK
- `data-swn-cancel-text`: نص زر إلغاء
- `data-swn-template`: اختيار العلامات
- `data-swn-position`: موقف الحوار
- `data-swn-bg-color`: لون الغلاف
- `data-swn-bg-opacity`: عدم وضوح التغطية
- `data-swn-bg-blur`: غامضة التغطية (px)
- `data-swn-z-index`: مؤشر Z
- `data-swn-close-on-overlay-click`: إغلاق `"true"` على النقر فوق
- `data-swn-show-close-button`: `"true"` لإظهار × زر
- `data-swn-html`: `"true"` لتقديم محتوى HTML
- `data-swn-timer`: توقيت الإفراج التلقائي (ms)
- `data-swn-timer-progress-bar`: `"true"` لإظهار شريط تقدم التوقيت
- `data-swn-input-type`: نوع الدخول للمساعدة
- `data-swn-animation`: تشكيل الرسوم المتحركة (JSON أو سلسلة النمط)

<a id="configuration-options"></a>
## خيارات الإعداد

```javascript
const swn = new SWN({
  titleText: "Notice",
  buttonText: "OK",
  cancelText: "Cancel",
  template: "#custom-template",
  position: "center",
  bgColor: "#000000",
  bgOpacity: 0.5,
  bgBlur: 0,
  zIndex: 9999,
  inputPlaceholder: "Enter your response...",
  defaultValue: "",
  inputType: "text",
  inputAttributes: {},
  preConfirm: null,
  closeOnOverlayClick: false,
  showCloseButton: false,
  html: false,
  animation: null,
  timer: null,
  timerProgressBar: false,
  onOpen: null,
  onClose: null,
});
```

<a id="supported-positions"></a>
### المواقف المدعومة

`center` (بالتعيين) `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### الرسوم المتحركة

`fade`, `slide-up`, `slide-down`, `scale` كل واحد يقبل اختياري `duration` (بالتعيين) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### صفات البيانات (مثال)

- `data-swn`: حاوية الإشعار الرئيسي
- `data-swn-title`: حاوية العنوان
- `data-swn-body`: جسم الرسالة (نص صافي أو HTML إذا كان `html: true`)
- `data-swn-buttons`: حاوية أزرار
- `data-swn-ok`: زر OK
- `data-swn-cancel`: زر إلغاء
- `data-swn-input`: حقل المدخل (للمساعدة)
- `data-swn-close`: زر إغلاق (×)
- `data-swn-validation`: رسالة خطأ التحقق
- `data-swn-timer-bar`: عنصر شريط تقدم التوقيت

<a id="methods"></a>
## الأساليب

| الطريقة | العائدات | وصف |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | عرض تحذير |
| `showConfirm(message, options?)` | `Promise<boolean>` | عرض حوار التأكيد |
| `showPrompt(message, options?)` | `Promise<string\|null>` | عرض حوار سريع |
| `showToast(message, options?)` | `Promise<SwNResult>` | عرض إشعار نخب |
| `showNotice(message, type, options?)` | `Promise<any>` | عرض إشعار حسب النوع |
| `fire(options)` | `Promise<SwNResult>` | إظهار إشعار مع نتيجة مهيكلة |
| `queue(steps)` | `Promise<SwNResult[]>` | إشعارات عرض متسلسلة |
| `install()` | `void` | استبدال وظائف الحوار الأصلية |
| `uninstall()` | `void` | استعادة وظائف الحوار الأصلية |
| `destroy()` | `void` | إغلاق جميع الإشعارات النشطة وإزالة الوعود المنتظرة |

<a id="default-css"></a>
## CSS الافتراضي

إدراج `dist/swn.css` لنمط افتراضي جاهز للاستخدام. يقدم هذا التصميم لجميع عناصر SWN بما في ذلك فارقة الخبز، وزر الإغلاق، أخطاء التحقق من الصلاحية، وشريط تقدم التوقيت. يمكنك تجاوز أي من هذه الأساليب أو تخطي CSS بالكامل واستخدام فصولك الخاصة مع نماذج مخصصة.

<a id="accessibility"></a>
## الوصول

- **صفات ARIA**: حاويات الحوار لديها `role="dialog"` + `aria-modal="true"`. استخدام الخبز `role="status"` + `aria-live="polite"`
- **Focus trapping**: دورة علامة التبويب و Shift+Tab داخل الحوارات المفتوحة (لا نخب)
- **Focus restore**: يعود التركيز إلى العنصر النشط السابق عند الإغلاق
- **Scroll restore**: قفل القفل المتحرك الجسمية؛ آخر قلوب لإغلاق يعيد أسلوب التدفق الداخلي السابق. الخبز لا يؤثر على التداول
- **Keyboard**: إغلاق الهروب المحادثات؛ إدخال يقدم إدخال سريع
- **العلامات**: `aria-labelledby` و `aria-describedby` عنوان الرابط والجسم

يتلقى المودال العلوي فقط مدخلات لوحة المفاتيح، حتى عبر حالات متعددة أو تنسيقات وحدات. يتم استبعاد التحكمات الخفية والمعطلة من ركوب الدراجات المركزة. تصبح عناصر الجسم الخلفية والمحادثات السفلية سلبية مع إعادة صفات `inert` الأصلية و `aria-hidden` عند الإغلاق. كما يتم عزل عناصر الجسم المضافة أثناء افتتاح مودال. تتلقى الإشارات اسم إدخال متاحًا وتعلن عن أخطاء التحقق. تتدحرج المحادثات الطويلة داخل منفذ المشاهدة ؛ الرسوم المتحركة تكرم `prefers-reduced-motion`.

<a id="browser-support"></a>
## دعم المتصفح

يستهدف SWN أحدث إصدارين رئيسيين من Chrome/Edge ، Firefox ، و Safari ، بما في ذلك Safari المحمول. يستخدم ميزات المتصفح الحديثة بما في ذلك `inert` ، ResizeObserver ووحدات المشاهدة الديناميكية. `backdrop-filter` اختياري للتأثيرات الضبابية. لا يتم دعم "إنترنت إكسبلورر". تتضمن التحققات الآلية Chromium و Firefox و WebKit ؛ ظل عمليات التحقق من Safari المحمولة على الجهاز الحقيقي والقراءة الشاشة جزءًا من مراجعة الإصدار.

<a id="development-and-release-checks"></a>
## التحقق من التطوير والإفراج

استخدم Node 22.22.2+ على خط 22.x، أو Node 24.15+ على خط 24.x، لأدوات التطوير.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

وتغطي مجموعة الوحدات دورة الحياة والتحقق من التحقق والإلغاء، ومتلكية التكامل. تغطي رجعات المتصفح التركيز الحقيقي، واختبار ضربات الخلفية، هندسة الخبز، الشاشات الضيقة، الحركة المنخفضة، تكامل ESM، والتحقق الآلي من الوصول. فالتحقق من الحزمة يستخرج قنبلة npm ويتحقق من SSR، ESM/CommonJS، تصديرات CSS، حزمة إرث، واستهلاك النموذج. `npm pack` و `npm publish` إعادة بناء التوزيع `prepack`; `dist/` يبقى متتبعًا يقوم مركز التحكم في الإفراجات على العقد 22 و 24 ورفض التنقل التوزيعي high/critical إشعارات الإعتماد النشر هو إجراء حافظ منفصل بعد اختيار إصدار الإصدار وتحديث أمثلة CDN المحمولة.

<a id="contributing"></a>
## المساهمة

المساهمات مرحب بها رجاءً لا تتردد في تقديم طلب السحب

<a id="license"></a>
## الترخيص

ترخيص MIT 0000 انظر ملف [LICENSE.md](LICENSE.md) للحصول على تفاصيل.
