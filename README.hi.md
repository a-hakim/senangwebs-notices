# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

SenangWebs Notices (SWN) एक हल्का जावास्क्रिप्ट लाइब्रेरी है जो नेटिव ब्राउज़र डायलॉग (अलर्ट, कन्फर्म, प्रॉम्प्ट) को अनुकूलन योग्य, आधुनिक दिखने वाले अधिसूचनाओं के साथ बदल देता है। यह विभिन्न स्थिति विकल्पों, एनीमेशन और टेम्पलेट-चालित डिजाइन के साथ स्टाइलिश मोडल संवाद, टोस्ट और प्रॉम्प्ट बनाने का एक लचीला तरीका प्रदान करता है।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## विशेषताएं

- अनुकूलन योग्य विकल्पों के साथ मूल ब्राउज़र संवाद (चेतावनी, पुष्टि, शीघ्र) को प्रतिस्थापित करें
- **Toast अधिसूचनाएँ** — गैर-ब्लॉकिंग, ऑटो-डिस्मिशन, स्टैक करने योग्य टोस्ट
- **`fire()` API**  SweetAlert2 शैली में संरचित परिणाम वस्तुएं
- **`queue()`** — क्रमशः प्रदर्शित सूचनाएं
- कई स्थिति विकल्प (मध्य, शीर्ष, नीचे, कोनों आदि)
- पृष्ठभूमि धुंधला प्रभाव समर्थन
- अनुकूलन योग्य ओवरले रंग और अस्पष्टता
- टेम्पलेट आधारित अनुकूलन  आप HTML लाता है, SWN व्यवहार लाता है
- वादा आधारित async/await सहायता
- वैकल्पिक प्रगति पट्टी के साथ ऑटो-निष्क्रिय टाइमर
- बंद बटन (×) समर्थन
- एचटीएमएल सामग्री रेंडरिंग
- इनपुट प्रकारः पाठ, ईमेल, पासवर्ड, संख्या, पाठ क्षेत्र
- `preConfirm` के साथ एसिंक इनपुट सत्यापन
- सुलभता के लिए फोकस कैप और बहाली
- केवल मोडल स्क्रोल लॉकिंग जो पृष्ठ की पिछली इनलाइन ओवरफ्लो शैली को बहाल करती है
- प्रविष्टि कुंजी शीघ्र प्रविष्टि भेजता है
- विस्तार के लिए कस्टम DOM घटनाएं
- डिफ़ॉल्ट सीएसएस स्टाइलशीट शामिल (वैकल्पिक — पूर्ण नियंत्रण के लिए टेम्पलेट के साथ उपयोग)
- कोई रनटाइम निर्भरता नहीं; वैकल्पिक डिफ़ॉल्ट CSS

<a id="installation"></a>
## स्थापना

<a id="using-npm"></a>
### npm का उपयोग करना

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

आमजेएस उपभोक्ता उपयोग कर सकते हैं `const SWN = require('senangwebs-notices')`. पैकेज में वास्तविक ईएसएम और कॉमनजेएस प्रवेश बिंदु उपलब्ध हैं, जबकि `dist/swn.js` और `dist/swn.min.js` ब्राउज़र को वैश्विक बनाए रखें `window.SWN`. पुराने सीएसएस आयात जैसे `senangwebs-notices/dist/swn.css` काम भी करें।

दोनों मॉड्यूल सिस्टम के लिए टाइपस्क्रिप्ट घोषणाएं शामिल हैंः

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

आयात और निर्माण SWN सर्वर रेंडर के दौरान सुरक्षित है। ब्राउज़र के बाहर या इससे पहले वर्णनात्मक त्रुटि के साथ डिस्प्ले विधियों को अस्वीकार करना `document.body` अस्तित्व में है। `install()` ब्राउज़र की आवश्यकता होती है; `destroy()` और `uninstall()` सर्वर रेंडरिंग के दौरान सुरक्षित हैं। स्टाइलशीट को स्पष्ट रूप से पृष्ठ में इंजेक्ट करने के बजाय आयात किया जाता है।

<a id="using-a-cdn"></a>
### सीडीएन का उपयोग करना

JS और CSS दोनों को शामिल करें (या अपने स्वयं के शैलियों का उपयोग टेम्पलेट्स के साथ करें):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**नोटः** सीएसएस वैकल्पिक है। यदि आप Tailwind या अपने स्वयं के CSS के साथ कस्टम टेम्पलेट का उपयोग करते हैं, तो आप छोड़ सकते हैं `swn.min.css`. स्रोत नक्शे उपलब्ध हैं `swn.js.map` और `swn.css.map` डिबगिंग के लिए।

CDN URL को आपके द्वारा तैनात किए गए संस्करण के साथ चिपकाएं। इन रिपॉजिटरी परिवर्तनों को CDN से उपलब्ध होने से पहले जारी किया जाना चाहिए; उपरोक्त संस्करण वर्तमान पैकेज संस्करण है, यह दावा नहीं कि अप्रकाशित परिवर्तन प्रकाशित किए जाते हैं।

<a id="quick-start"></a>
## शीघ्र प्रारंभ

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

SWN स्थापित करने से मूल संवाद कार्यों **asynchronous** बनाता है। हमेशा प्रतिस्थापित संवादों की प्रतीक्षा करें: `const accepted = await window.confirm('Continue?')`. एक वादा सच्चा है, इसलिए `if (confirm(...))` जैसे मौजूदा सिंक्रोनस कोड को अपडेट किया जाना चाहिए। `alert()` निम्नलिखित कथनों को भी रोकना बंद कर देता है। दोहराई गई स्थापना अक्षम है; अनइंस्टॉल करने से पहले स्थापित SWN मालिक या मूल कार्यों को बहाल किया जाता है, जबकि संबंधित कोड द्वारा किए गए प्रतिस्थापन को संरक्षित किया जाता है। `destroy()` सूचनाओं को बंद करता है लेकिन मूल एकीकरण को अनइंस्टॉल नहीं करता है।

<a id="usage"></a>
## उपयोग

<a id="fire--structured-result-api"></a>
### `fire()` — संरचित परिणाम API

`fire()` विधि हमेशा एक `SwNResult` ऑब्जेक्ट लौटाता है, जिससे सभी परिणामों को संभालना आसान हो जाता हैः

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

** परिणाम वस्तु:**

| क्षेत्र | प्रकार | विवरण |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` यदि उपयोगकर्ता ने OK बटन पर क्लिक किया है |
| `isDismissed` | `boolean` | `true` यदि उपयोगकर्ता ने रद्द कर दिया, Escape दबाया, ओवरले पर क्लिक किया, बंद किया या टाइमर समाप्त हो गया |
| `value` | `any` | पुष्टि किए गए संकेतः इनपुट या परिवर्तित मूल्य; पुष्टि करता हैः `true`; अलर्टः `undefined`. अस्वीकार किए गए संकेतः `null`; पुष्टि करता हैः `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### सुविधाजनक तरीके

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### टोस्ट सूचनाएं

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

टोस्ट मोडल से भिन्न होते हैंः
- overlay/backdrop नहीं
- कोई फोकस जाल नहीं
- कोई पृष्ठ स्क्रॉल लॉक नहीं
- स्क्रीन रीडर के लिए `role="status"` + `aria-live="polite"`
- जब कई टोस्ट एक ही स्थिति साझा करते हैं तो ऊर्ध्वाधर ढेर करें
- `timer` के साथ स्वतः विघटन

ढेरों को पार में साझा किया जाता है SWN उदाहरण और लोड किए गए मॉड्यूल प्रारूप, और सामग्री के आकार में परिवर्तन होने पर रिफ्लो। पूर्वनिर्धारित शीर्ष-केंद्र पर टोस्ट जब इंस्टेंस स्थिति है `center`; `left` और `right` संबंधित शीर्ष कोनों के लिए नक्शा। टोस्ट में डिफ़ॉल्ट टाइमर नहीं हैः आपूर्ति `timer` इसे स्वचालित रूप से खारिज करने के लिए। एक सक्रिय मोडल पृष्ठभूमि सामग्री, टोस्ट सहित, गतिहीन बनाता है जब तक मोडल बंद नहीं होता।

<a id="auto-dismiss-timer"></a>
### ऑटो-डिस्कास्ट टाइमर

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

टाइमर तब रुकता है जब उपयोगकर्ता नोटिस के ऊपर तैरता है या इसके अंदर कीबोर्ड फोकस को स्थानांतरित करता है, फिर जाने के बाद फिर से शुरू होता है। प्रारंभिक मोडल फोकस टाइमर को रोकता नहीं है। के साथ `timerProgressBar: true`, SWN आपूर्ति `[data-swn-timer-bar]` तत्व यदि कोई गायब है; डिफ़ॉल्ट CSS शामिल करें या स्वयं इस तत्व शैली।

<a id="close-button"></a>
### बंद बटन

सेट `showCloseButton: true` एक × बटन दिखाने के लिए। यह उपयोग करता है `[data-swn-close]` विशेषता — यदि आपके टेम्पलेट में एक है, तो यह दिखाया जाएगा; अन्यथा SWN बिना टेम्पलेट सूचनाओं के लिए स्वचालित रूप से एक बनाता है।

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### एचटीएमएल सामग्री

डिफ़ॉल्ट रूप से, `body` पाठ सादे पाठ (XSS-सुरक्षित) के रूप में डाला जाता है। `html: true` को HTML प्रस्तुत करने के लिए सेट करेंः

**`html: true` विश्वसनीय सामग्री मोड है।** SWN HTML को साफ नहीं करता है। अवांछित सामग्री को स्थानांतरित करने से पहले साफ करें SWN; टेम्पलेट और इनपुट एट्रिब्यूट कॉन्फ़िगरेशन भी विश्वसनीय एप्लिकेशन कोड से आए होंगे।

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### इनपुट प्रकार और सत्यापन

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

समर्थन `inputType` मूल्य: `"text"` (पूर्वनिर्धारित), `"email"`, `"password"`, `"number"`, `"textarea"`

`preConfirm` फ़ंक्शन उपयोगकर्ता OK पर क्लिक करने के बाद चलाया जाता है. यदि यह त्रुटि देता है, तो सूचना खुली रहती है और संदेश `[data-swn-validation]` तत्व में दिखाया जाता है। असिंक्रोनस सत्यापन के लिए एक वादा लौटाएं।

स्थानीय प्रतिबंध (`required`, ईमेल प्रारूप, `min`, `max`, `pattern`, आदि) से पहले जाँच की जाती है `preConfirm`. Async सत्यापन OK को अक्षम करता है और Enter सहित दोहराए गए सबमिशन को दबाता है। रद्द या नष्ट करने से देर से सत्यापन पूरा होने की अनदेखी होती है। वापसी `undefined`, सिंक्रोनस या असिनक्रोनस, इनपुट मान को बनाए रखता है। इनपुट और पाठ क्षेत्र के बीच स्विच करते समय टेम्पलेट कंट्रोल को बदल दिया जाता है। त्रुटि संदेश दिखाई देते हैं और सहायक प्रौद्योगिकी के लिए इनपुट से जुड़े होते हैं।

<a id="queue"></a>
### कतार

अनुक्रमिक रूप से डिस्प्ले नोटिसः

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

सामान्य बर्खास्तगी अगले चरण तक जारी है। `destroy()` उस उदाहरण पर वर्तमान में चल रही हर कतार को रोकता है, तुरंत अपनी सूचनाओं को बंद करता है, और प्रत्येक कतार को अब तक एकत्र किए गए परिणामों के साथ हल करने देता है। इस मामले को फिर से इस्तेमाल किया जा सकता है। एनिमेटेड नोटिस अगले कतार सूचना के खुलने से पहले अपने प्रस्थान को समाप्त करते हैं।

<a id="custom-events"></a>
### कस्टम इवेंट्स

SWN सूचना कंटेनर पर `CustomEvent`s भेजता हैः

| घटना | जब |
|-------|------|
| `swn:open` | DOM में अधिसूचना जोड़ी जाती है |
| `swn:close` | DOM हटाने से तुरंत पहले, किसी भी आउटपुट एनीमेशन के बाद |
| `swn:confirm` | सत्यापन से पहले OK या Enter के माध्यम से एक सबमिट प्रयास |
| `swn:cancel` | उपयोगकर्ता क्लिक करता है रद्द, बंद होने से पहले |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

घटनाओं के बुलबुले जब सूचना कंटेनर कनेक्ट है और `{ type }` में `detail` बनाए रखें। `swn:confirm` एक सबमिशन प्रयास का वर्णन करता है; सत्यापन सफल हुआ या नहीं यह निर्धारित करने के लिए हल परिणाम का उपयोग करें। हटाए जाने के बाद प्रदर्शन वादा सेट होता है। `onOpen` त्रुटियों ने सूचना को बंद कर दिया और इसकी प्रतिज्ञा को खारिज कर दिया। `onClose` हटाने के बाद एक बार चलाया जाता है; फेंकने वाली त्रुटियों को सफाई या वादा निपटान को रोकने के बिना लॉग किया जाता है।

<a id="custom-templates"></a>
### कस्टम टेम्पलेट्स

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

टेम्पलेट्स में एक शीर्ष स्तर होना चाहिए `[data-swn]` तत्व। मोडल टेम्पलेट्स की आवश्यकता `[data-swn-ok]`; शीघ्र टेम्पलेट्स के लिए इनपुट या पाठ क्षेत्र की आवश्यकता होती है `[data-swn-input]`. कीबोर्ड-उपलब्ध कार्यों के लिए वास्तविक बटन का उपयोग करें। एक गायब चयनकर्ता अंतर्निहित सूचना में वापस आता है, जबकि गलत रूप से तैयार चयनकर्ता, गैर-टेम्पलेट लक्ष्य और अमान्य टेम्पलेट संरचनाएं स्थापना से पहले अस्वीकार कर देती हैं। SWN जब अनुरोध किया जाता है तो गायब बंद बटन, शीघ्र सत्यापन तत्व और सक्षम प्रगति बार जोड़ता है। डिफ़ॉल्ट CSS को छोड़ने पर इन तत्वों के लिए कस्टम स्टाइलिंग प्रदान करें।

कस्टम टेम्पलेट इनपुट चौड़ाई और मार्जिन को नियंत्रित करते हैं। पैड वाले रैपर के अंदर पूर्ण चौड़ाई वाले क्षेत्र के लिए, उपयोग करें `width: 100%` (या Tailwind) `w-full`); SWN अंतर्निहित संकेतों के लिए अपने डिफ़ॉल्ट इनपुट इनसेट को आरक्षित रखता है।

<a id="auto-initialization-via-html-attributes"></a>
### एचटीएमएल गुणों के माध्यम से स्वचालित आरंभिकरण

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

** समर्थित ट्रिगर विशेषताएं:**

- `data-swn-title`: शीर्षक पाठ
- `data-swn-ok-text`: ठीक बटन पाठ
- `data-swn-cancel-text`: रद्द बटन पाठ
- `data-swn-template`: टेम्पलेट चयनकर्ता
- `data-swn-position`: संवाद स्थिति
- `data-swn-bg-color`: ओवरले रंग
- `data-swn-bg-opacity`: ओवरलैप अस्पष्टता
- `data-swn-bg-blur`: ओवरलैप धुंधला (px)
- `data-swn-z-index`: Z सूचकांक
- `data-swn-close-on-overlay-click`: `"true"` ओवरले क्लिक पर बंद करने के लिए
- `data-swn-show-close-button`: `"true"` दिखाएँ × बटन
- `data-swn-html`: HTML सामग्री प्रस्तुत करने के लिए `"true"`
- `data-swn-timer`: ऑटो डिस्पोजेबल टाइमर (ms)
- `data-swn-timer-progress-bar`: टाइमर प्रगति पट्टी दिखाने के लिए `"true"`
- `data-swn-input-type`: शीघ्र के लिए इनपुट प्रकार
- `data-swn-animation`: एनिमेशन कॉन्फ़िग (JSON या टाइप स्ट्रिंग)

<a id="configuration-options"></a>
## विन्यास विकल्प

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
### समर्थित पद

`center` (पूर्वनिर्धारित), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### एनिमेशन

`fade`, `slide-up`, `slide-down`, `scale` प्रत्येक वैकल्पिक स्वीकार करता है `duration` (पूर्वनिर्धारित `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### डेटा गुण (टेम्पलेट)

- `data-swn`: मुख्य सूचना कंटेनर
- `data-swn-title`: शीर्षक कंटेनर
- `data-swn-body`: संदेश निकाय (सादा पाठ या HTML यदि `html: true`)
- `data-swn-buttons`: बटन कंटेनर
- `data-swn-ok`: ठीक बटन
- `data-swn-cancel`: रद्द करें बटन
- `data-swn-input`: इनपुट फ़ील्ड (उत्तर के लिए)
- `data-swn-close`: बंद बटन (×)
- `data-swn-validation`: सत्यापन त्रुटि संदेश
- `data-swn-timer-bar`: टाइमर प्रगति पट्टी तत्व

<a id="methods"></a>
## विधि

| विधि | रिटर्न | विवरण |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | चेतावनी प्रदर्शित करें |
| `showConfirm(message, options?)` | `Promise<boolean>` | पुष्टि संवाद प्रदर्शित करें |
| `showPrompt(message, options?)` | `Promise<string\|null>` | शीघ्र संवाद प्रदर्शित करें |
| `showToast(message, options?)` | `Promise<SwNResult>` | टोस्ट अधिसूचना प्रदर्शित करें |
| `showNotice(message, type, options?)` | `Promise<any>` | प्रकार के अनुसार सूचना प्रदर्शित करें |
| `fire(options)` | `Promise<SwNResult>` | संरचित परिणाम के साथ सूचना प्रदर्शित करें |
| `queue(steps)` | `Promise<SwNResult[]>` | अनुक्रमिक रूप से सूचनाएँ प्रदर्शित करें |
| `install()` | `void` | मूल संवाद फ़ंक्शन को प्रतिस्थापित करें |
| `uninstall()` | `void` | मूल संवाद फ़ंक्शंस को बहाल करें |
| `destroy()` | `void` | सभी सक्रिय सूचनाओं को बंद करें और लंबित वादे को समाप्त करें |

<a id="default-css"></a>
## डिफ़ॉल्ट CSS

उपयोग के लिए तैयार डिफ़ॉल्ट शैली के लिए `dist/swn.css` को शामिल करें। यह टोस्ट वेरिएंट, बंद बटन, सत्यापन त्रुटियों और टाइमर प्रगति पट्टी सहित सभी SWN तत्वों के लिए स्टाइल प्रदान करता है। आप इनमें से किसी भी शैली को ओवरराइड कर सकते हैं या पूरी तरह से सीएसएस छोड़ सकते हैं और कस्टम टेम्पलेट्स के साथ अपनी कक्षाओं का उपयोग कर सकते हैं।

<a id="accessibility"></a>
## उपलब्धता

- **एआरआईए विशेषताएं**: संवाद कंटेनरों में `role="dialog"` + `aria-modal="true"`. टोस्ट का उपयोग `role="status"` + `aria-live="polite"`
- **Focus trapping**: खुले संवादों के भीतर टैब और Shift+Tab चक्र (टॉस्ट नहीं)
- **Focus restoration**: फोकस बंद होने पर पहले सक्रिय तत्व पर लौटता है
- **Scroll restoration**: मॉडल्स लॉक बॉडी स्क्रोलिंग; बंद करने के लिए अंतिम मोडल पिछले इनलाइन ओवरफ्लो शैली को बहाल करता है। टोस्ट स्क्रॉलिंग को प्रभावित नहीं करते हैं।
- **Keyboard**: Escape संवाद बंद करता है; Enter शीघ्र प्रविष्टि भेजता है
- **लेबल**: `aria-labelledby` और `aria-describedby` लिंक का शीर्षक और निकाय

केवल ऊपरी मोडल को कई उदाहरणों या मॉड्यूल प्रारूपों में भी कीबोर्ड इनपुट प्राप्त होता है। छिपे हुए और अक्षम नियंत्रण को फोकस साइकिल से बाहर रखा गया है। बैकग्राउंड बॉडी तत्व और निचले संवाद बंद होने पर अपने मूल `inert` और `aria-hidden` गुणों के साथ निष्क्रिय हो जाते हैं। शरीर के अतिरिक्त तत्वों को भी अलग किया जाता है जबकि एक मोडल खुला होता है। प्रॉम्प्ट एक सुलभ इनपुट नाम प्राप्त करते हैं और सत्यापन त्रुटियों की घोषणा करते हैं। दृश्य पोर्ट के भीतर लंबे संवाद स्क्रॉल; एनीमेशन `prefers-reduced-motion` का सम्मान करते हैं।

<a id="browser-support"></a>
## ब्राउज़र समर्थन

SWN मोबाइल सफारी सहित Chrome/Edge, फ़ायरफ़ॉक्स और सफारी के नवीनतम दो प्रमुख संस्करणों को लक्षित करता है। यह `inert`, ResizeObserver और गतिशील व्यूपोर्ट इकाइयों सहित आधुनिक ब्राउज़र सुविधाओं का उपयोग करता है। `backdrop-filter` धुंधला प्रभाव के लिए वैकल्पिक है। इंटरनेट एक्सप्लोरर समर्थित नहीं है। स्वचालित जांच क्रोमियम, फ़ायरफ़ॉक्स और वेबकिट को कवर करती है; वास्तविक डिवाइस मोबाइल सफारी और स्क्रीन रीडर जांच रिलीज समीक्षा का हिस्सा बनी हुई है।

<a id="development-and-release-checks"></a>
## विकास और रिहाई की जांच

विकास उपकरण के लिए 22.22.2+ नोड का उपयोग 22.x लाइन पर करें, या 24.x लाइन पर 24.15+ नोड।

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

इकाई सूट जीवन चक्र, सत्यापन, रद्द और एकीकरण स्वामित्व को कवर करती है। ब्राउज़र प्रतिगमन वास्तविक फोकस, पृष्ठभूमि हिट परीक्षण, टोस्ट ज्यामिति, संकीर्ण स्क्रीन, कम गति, ईएसएम एकीकरण और स्वचालित पहुंच जांच को कवर करता है। पैकेज चेक एक एनपीएम टारबॉल निकालता है और एसएसआर सत्यापित करता है, ESM/CommonJS, सीएसएस निर्यात, विरासत बंडल, और टाइपस्क्रिप्ट खपत. `npm pack` और `npm publish` के माध्यम से वितरण को पुनर्निर्माण `prepack`; `dist/` ट्रैक किया गया है। आईसी नोड 22 और 24 पर रिलीज़ चेक करता है और डिस्ट्रीब्यूशन ड्रीफ को अस्वीकार करता है और high/critical निर्भरता सलाह। प्रकाशन रिलीज़ संस्करण चुनने और पिन किए गए सीडीएन उदाहरणों को अपडेट करने के बाद एक अलग रखरखाव कार्रवाई है।

<a id="contributing"></a>
## योगदान

योगदान का स्वागत है! कृपया एक ड्रॉप अनुरोध प्रस्तुत करने के लिए स्वतंत्र महसूस करें।

<a id="license"></a>
## लाइसेंस

MIT लाइसेंस 0000 विवरण के लिए [LICENSE.md](LICENSE.md) फ़ाइल देखें।
