# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

SenangWebs Notices (SWN) 是一个轻量级的JavaScript图书馆,它可以通过可定制,现代化的通知来取代原生浏览器对话框 (警告,确认,提示). 它提供了一个灵活的方式来创建时尚的模拟对话,吐司和提示,

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 特性

- 替换本地浏览器对话框 (警告,确认,提示) 用可定制的替代方案
- **Toast通知** —非封锁,自动排放,可堆叠的托斯特
- **`fire()` API** — SweetAlert2型结构结果对象
- **`queue()`** 按顺序显示通知
- 多个定位选项 (中,上,下,角等)
- 背景模糊效果支持
- 可定制的覆盖颜色和度
- 基于模板的定制  HTML你带来了HTML,SWN带来了行为
- 基于承诺的async/await支持
- 自动放弃计时器,可选的进步
- 关闭按 (×) 支持
- HTML内容染
- 输入类型:文字,电子邮件,密码,号码,文本区
- 通过`preConfirm`进行异步输入验证
- 集中捕获和恢复可访问性
- 仅使用模式的滚动锁定,恢复页面以前的直线溢出风格
- 输入键发送快速输入
- 为可扩展性而定制的DOM事件
- 默认的 CSS 样式表包含 (可选使用模板以获得完全控制)
- 没有运行时间依赖性;可选默认CSS

<a id="installation"></a>
## 安装

<a id="using-npm"></a>
### 使用npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

一般JS消费者可以使用 `const SWN = require('senangwebs-notices')`. 该包提供了真正的ESM和CommonJS入口点, `dist/swn.js` 和 `dist/swn.min.js` 保持浏览器全球 `window.SWN`. 传统的CSS进口 `senangwebs-notices/dist/swn.css` 工作也可以.

对于两个模块系统都包含TypeScript声明:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

进口和制造 SWN 在服务器染过程中安全. 在浏览器外或之前的描述错误中拒绝显示方法 `document.body` 没有. `install()` 需要浏览器; `destroy()` 和 `uninstall()` 在服务器染期间安全. 样式表是明确进口的,而不是注入页面.

<a id="using-a-cdn"></a>
### 使用CDN

包含JS和CSS (或使用自己的风格与模板):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**备注:** CSS 是可选的. 如果您使用 Tailwind 或自己的 CSS 的自定义模板,您可以跳过 `swn.min.css`. 源地图可提供如下: `swn.js.map` 和 `swn.css.map` 为了调试.

将CDNURL粘贴到您部署的版本中. 这些存储库变更必须在它们从CDN上获取之前发布;上面的版本是当前的包装版本,而不是宣称未发布的变更被发布.

<a id="quick-start"></a>
## 快速开始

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

安装SWN使本地对话函数 **asynchronous**. 始终等待取代的对话框:`const accepted = await window.confirm('Continue?')`. 一个承诺是真实的,所以必须更新现有同步代码,如`if (confirm(...))`. `alert()`也停止阻止以下声明. 复制安装是无效的;卸载恢复了之前安装的SWN所有者或原始功能,同时保留了未相关代码的替换. `destroy()`关闭通知,但不会卸载本地集成.

<a id="usage"></a>
## 使用

<a id="fire--structured-result-api"></a>
### `fire()` 结构化结果API

`fire()`方法总是返回一个 `SwNResult` 对象,使所有结果更容易处理:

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

**结果对象:**

| 领域 | 类型 | 描述 |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` 如果用户点击OK按 |
| `isDismissed` | `boolean` | `true` 如果用户取消,按 Escape,点击覆盖,关闭或计时时间过期 |
| `value` | `any` | 确认提示:输入或转换值;确认: `true`警报: `undefined`. 拒绝提示: `null`确认: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### 方便的方法

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### 烤肉通知

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

酒与模特不同:
- 没有overlay/backdrop
- 没有聚焦陷
- 没有页面滚动锁
- 屏幕阅读器的`role="status"` + `aria-live="polite"`
- 在多个酒分享相同的位置时,垂直堆叠
- 随着`timer`的自动放弃

堆被分开 SWN 实例和加载模块格式,并且当内容尺寸发生变化时重新流动. 当实例位置是 `center`; `left` 和 `right` 映射到相应的顶角. 一个吐司没有默认计时器:供应 `timer` 为了自动放弃它. 一个活跃的模特使背景内容,包括吐司,直到模特关闭,无效.

<a id="auto-dismiss-timer"></a>
### 自动放弃时间表

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

当用户在通知上浮动或移动键盘焦点时,计时器停顿,然后离开后恢复. 开始的模特焦点不会暂停计时器. 在 `timerProgressBar: true`, SWN 供应 `[data-swn-timer-bar]` 如果缺少一个元素; 包含默认的CSS或自行样式这个元素.

<a id="close-button"></a>
### 关闭按

设置 `showCloseButton: true` 显示一个 × 按. 它使用 `[data-swn-close]` —属性,如果您的模板有一个,则会显示;否则 SWN 为非模板通知自动创建一个.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### HTML内容

默认情况下,将`body`文本插入为普通文本 (XSS安全). 设置`html: true`将HTML呈现:

**`html: true` 是可信的内容模式.** SWN 没有净化HTML. 在传输到其他网站之前,清除不值得信赖的内容 SWN;模板和输入属性配置也必须来自可靠的应用程序代码.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### 输入类型和验证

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

支持 `inputType` 价值: `"text"` (默认), `"email"`, `"password"`, `"number"`, `"textarea"`

在用户点击OK后,`preConfirm`函数会运行. 如果出现错误,则通知保持开放,并且信息显示在`[data-swn-validation]`元素中. 返回一个承诺,以验证异步.

国内限制 (`required`,电子邮件格式, `min`, `max`, `pattern`之前进行检查 `preConfirm`. 同步验证会禁用OK并删除反复提交,包括Enter. 取消或破坏忽略了延迟验证完成. 返回 `undefined`,同步或异步,保留输入值. 在输入和文本区之间切换时,模板控制器被取代. 错误信息变得可见,并与辅助技术输入有关.

<a id="queue"></a>
### 排队

按顺序显示通知:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

常见的解雇继续到下一步. 在此时,`destroy()`停止了目前在该实例上运行的每个队列,立即关闭其通知,并让每个队列的承诺与迄今收集到的结果解决,包括被驳回的当前步骤. 然后可以重新使用实例. 动画通告在下一个排队通讯开幕前完成出口.

<a id="custom-events"></a>
### 定制活动

在通知容器上,SWN发送`CustomEvent`:

| 事件 | 当 |
|-------|------|
| `swn:open` | 通知加入DOM |
| `swn:close` | 在DOM移除之前,在任何出口动画后,|
| `swn:confirm` | 在验证之前通过 OK 或 Enter 提交尝试 |
| `swn:cancel` | 用户点击取消,在关闭之前 |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

在通知容器连接时发生事件泡,保持`{ type }`在`detail`中. `swn:confirm`描述了提交尝试;使用已解决的结果来确定验证是否成功. 在移除后显示 Promise 设置. 错误 `onOpen` 关闭通知并拒绝承诺. 在删除后,`onClose` 运行一次;丢失错误会被记录下来,而不妨碍清理或承诺结算.

<a id="custom-templates"></a>
### 定制模板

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

模板必须包含一个最高级别 `[data-swn]` 一个元素 模拟模板需要 `[data-swn-ok]`提示模板还需要一个输入或文本区 `[data-swn-input]`. 使用实际按进行键盘可访问的操作. 缺失的选择器回到内置通知中,而错误的选择器,非模板目标和无效的模板结构在安装之前会被拒绝. SWN 在要求时添加缺失的关闭按,提示验证元素和启用进度条. 如果省略默认CSS,请为这些元素提供自定义风格.

定制模板控制输入宽度和边缘. 对于装包装内全宽场,使用`width: 100%` (或 Tailwind `w-full`);SWN保留其默认输入插入用于内置提示.

<a id="auto-initialization-via-html-attributes"></a>
### 通过HTML属性自动启动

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

**支持的触发器属性:**

- `data-swn-title`标题文本
- `data-swn-ok-text`: OK按文本
- `data-swn-cancel-text`:取消按的文字
- `data-swn-template`: 模板选择器
- `data-swn-position`:对话位置
- `data-swn-bg-color`:叠加颜色
- `data-swn-bg-opacity`:覆盖不透明度
- `data-swn-bg-blur`: 覆盖模糊 (px)
- `data-swn-z-index`:Z指数
- 关闭在覆盖点击时的`data-swn-close-on-overlay-click`:`"true"`
- `data-swn-show-close-button`:`"true"`显示 × 按
- `data-swn-html`: `"true"` 转载HTML内容
- `data-swn-timer`:自动放弃计时器 (ms)
- `data-swn-timer-progress-bar`:`"true"`显示计时器进步
- `data-swn-input-type`:提示输入类型
- `data-swn-animation`:动画配置 (JSON或字符串)

<a id="configuration-options"></a>
## 配置选项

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
### 支持的位置

`center` (默认), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### 动画

`fade`, `slide-up`, `slide-down`, `scale` 每个人都接受可选的 `duration` (默认情况下 `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### 数据属性 (模板)

- `data-swn`:主要通知容器
- `data-swn-title`:标题容器
- `data-swn-body`:消息体 (如果是`html: true`,则直文或HTML)
- `data-swn-buttons`:按容器
- `data-swn-ok`按:
- `data-swn-cancel`: 取消按
- `data-swn-input`:输入字段 (用于提示)
- `data-swn-close`关闭按 (×)
- `data-swn-validation`:验证错误信息
- `data-swn-timer-bar`:计时器进步元素

<a id="methods"></a>
## 方法

| 方法 | 返回 | 描述 |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | 显示警报 |
| `showConfirm(message, options?)` | `Promise<boolean>` | 显示确认对话框 |
| `showPrompt(message, options?)` | `Promise<string\|null>` | 显示即时对话 |
| `showToast(message, options?)` | `Promise<SwNResult>` | 显示烤杯通知 |
| `showNotice(message, type, options?)` | `Promise<any>` | 按类型显示通知 |
| `fire(options)` | `Promise<SwNResult>` | 显示结构性结果的通知 |
| `queue(steps)` | `Promise<SwNResult[]>` | 按顺序显示通知 |
| `install()` | `void` | 取代原生对话函数 |
| `uninstall()` | `void` | 恢复原始对话函数 |
| `destroy()` | `void` | 关闭所有活跃的通知,并解决未完成的承诺 |

<a id="default-css"></a>
## 默认 CSS

加入`dist/swn.css`,以提供准备使用的默认风格. 这为所有SWN元素提供了风格,包括烤面包变体,关闭按,验证错误和计时器进展条. 您可以将这些风格中任何一种取消或完全跳过CSS,并使用自定义模板的自己的类.

<a id="accessibility"></a>
## 获取性

- **亚里亚属性**对话容器有 `role="dialog"` + `aria-modal="true"`. 酒使用 `role="status"` + `aria-live="polite"`
- **Focus trapping**:在开放对话框中,Tab和 Shift+Tab周期 (不是烤面包)
- **Focus恢复**:重点返回之前活跃的元素
- **Scroll恢复**:模块锁定车身滚动;最后一个模块将恢复之前的直线溢出风格. 酒不会影响滚动.
- **Keyboard**:逃走关闭对话框;输入即时输入
- **标签**: `aria-labelledby` 和 `aria-describedby` 链接标题和文本

只有顶部模块接收键盘输入,即使在多个实例或模块格式中. 隐藏和禁用控制器被排除在焦点自行车上. 后台体元素和下层对话框在关闭时恢复原始的`inert`和`aria-hidden`属性,变得惰性. 增加的身体元素也在开放时被隔离. 提示接收一个可访问的输入名称并宣布验证错误. 长对话框在视角中滚动;动画是`prefers-reduced-motion`的荣誉.

<a id="browser-support"></a>
## 浏览器支持

SWN针对了最新的两个主要版本的Chrome/Edge,Firefox和Safari,包括移动Safari. 它使用现代浏览器功能,包括`inert`,ResizeObserver和动态视野端单元. 对于模糊效应,`backdrop-filter`是可选的. 互联网探索器不支持. 自动检查覆盖Chromium,Firefox和WebKit;现实设备移动Safari和屏幕阅读器检查仍然是发布审查的一部分.

<a id="development-and-release-checks"></a>
## 开发和释放检查

在22x线上使用 22.22.2+节点,或者在24x线上用 24.15+节点.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

单元套件涵盖生命周期,验证,取消和集成所有权. 浏览器回归包括真实焦点,背景击测试,吐司几何学,窄屏幕,运动减少,ESM集成和自动可访问性检查. 包装检查取出一个npm球并验证SSR, ESM/CommonJS它们的使用方式是: `npm pack` 和 `npm publish` 通过 `prepack`; `dist/` 仍然被追踪. 在 Node 22 和 24 上进行释放检查,并拒绝分布漂移和 high/critical 依赖性咨询. 发布是选择发布版本和更新固定CDN示例后的单独维护行动.

<a id="contributing"></a>
## 贡献

捐款是受欢迎的! 请请随时提交撤销请求.

<a id="license"></a>
## 许可证

查看[LICENSE.md](LICENSE.md)文件详细信息.
