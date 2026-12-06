# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

SenangWebs Notices (SWN) は,ネイティブブラウザのダイアログ (アラート,確認,プロンプト) をカスタマイズ可能で現代的な通知に置き換える軽量なJavaScriptライブラリです. スタイリッシュなモダルのダイアログ,トースト,プロンプトを作成するための柔軟な方法を提供し,様々なポジショニングオプション,アニメーション,テンプレートベースのデザインがあります.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 特徴

- ネイティブブラウザダイアログ (アラート,確認,プロンプト) をカスタマイズ可能なオプションに置き換える
- **トースト通知**  auto 不ブロック,自動排行,スタック可能なトースト
- **`fire()` API**  Sweet SweetAlert2型構造化結果オブジェクト
- **`queue()`** — 順序的に表示通知
- 複数の位置設定オプション (中,上,下,角など)
- 背景模糊効果のサポート
- カスタマイズ可能なオーバーレイカラーと不透明性
- テンプレートベースのカスタマイズ  HTML HTML を持ってきて,SWN は行動をもたらします
- 約束に基づくasync/await支援
- オプションの進捗バーを搭載した自動消しタイマー
- 閉じるボタン (×) サポート
- HTMLコンテンツのレンダリング
- 入力タイプ:テキスト,メール,パスワード,番号,テキストエリア
- `preConfirm` で Async 入力認証
- アクセシビリティのための集中キャプティングと復元
- ページの前のインラインオーバーフロースタイルを復元する モダルのスクロールロック
- 入力キーは即時入力を送信します
- 拡張性のためのカスタム DOM イベント
- デフォルト CSS スタイルシートが含まれています (完全な制御のためにテンプレートで使用するオプション)
- 実行時間依存度がない;オプションのデフォルト CSS

<a id="installation"></a>
## 設置

<a id="using-npm"></a>
### npm を使用する

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

CommonJSは消費者が利用できる `const SWN = require('senangwebs-notices')`. パッケージは,実際のESMとCommonJSエントリーポイントを提供し, `dist/swn.js` そして `dist/swn.min.js` ブラウザをグローバルに保存する `window.SWN`. 古いCSS輸入品は `senangwebs-notices/dist/swn.css` また仕事も

2つのモジュールシステムにはTypeScript宣言が含まれています.

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

輸入と製造 SWN サーバーレンダリングが安全です ブラウザの外側または以前の記述エラーで表示方法が拒否されます `document.body` 存在している `install()` ブラウザが必要です. `destroy()` そして `uninstall()` サーバーレンダリング中に安全です スタイルの表は,ページに注入するのではなく,明示的に輸入されます.

<a id="using-a-cdn"></a>
### CDN を使用する

JS と CSS を両方含む (またはテンプレートで独自のスタイルを使用してください):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**注記:** CSSはオプションです スタイルのテンプレートを使用すると,タイルウィンドやCSSをスキップできます. `swn.min.css`. ソースマップは `swn.js.map` そして `swn.css.map` デバッグするために

CDN URL を,展開するバージョンに ピンします. これらのリポジトリ変更は,CDNから利用可能になる前に公開されなければならない.上記のバージョンは現在のパッケージバージョンであり,未公開された変更が公開されるという主張ではありません.

<a id="quick-start"></a>
## 迅速なスタート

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

SWNをインストールすると,ネイティブダイアログ関数 **asynchronous**になります. `const accepted = await window.confirm('Continue?')` を交換するダイアログを常に待ちます. 約束は真実なので `if (confirm(...))`のような既存の同期コードが更新されなければならない. `alert()`は,以下の記述をブロックするのをやめます. 繰り返しインストールすることは無効である.アンインストールすると,以前にインストールされた SWN の所有者または元の機能が復元され,関連のないコードで作成された置き換えが保存されます. `destroy()`は通知を閉じるが,ネイティブ統合を解除しない.

<a id="usage"></a>
## 使用

<a id="fire--structured-result-api"></a>
### `fire()`  API 構造化結果 API

`fire()` メソッドは,常に `SwNResult` オブジェクトを返します.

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

** 結果 オブジェクト:**

| フィールド | タイプ | 記述 |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` ユーザがOKボタンをクリックした場合 |
| `isDismissed` | `boolean` | `true` ユーザがキャンセル,エスケープを押した場合,オーバーレイをクリックした場合,閉じた場合,またはタイマーが終了した場合 |
| `value` | `any` | 確認されたプロンプト:入力または変換された値. `true`警告: `undefined`. 拒否された提示: `null`確認する: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### 便利 な 方法

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### トーストの通知

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

トーストはモダルの違いです
- overlay/backdrop ではない
- 焦点罠はない
- ページスクロールロックなし
- スクリーンリーダーのための`role="status"` + `aria-live="polite"`
- 複数のトーストが同じ位置を共有するときに垂直に積み重ねる
- `timer`で自動廃棄

積み木は横に分けられる SWN インスタンスを表示し,ロードされたモジュールフォーマットを表示し,コンテンツサイズが変化するときにリフローします. インスタンスの位置が設定された場合,デフォルトでトップセンターにトースト `center`; `left` そして `right` 対応する上角の地図 トーストにはデフォルトタイマーがない: 供給 `timer` 自動退却する モダルは,トーストを含む背景コンテンツをモダルの閉じるまで無効にする.

<a id="auto-dismiss-timer"></a>
### 自動退却タイマー

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

タイマーが停止する時,ユーザが通知の上に浮いているとき,またはキーボードの焦点をその中に移動すると,出発後に再開します. 初期モダルの焦点はタイマーを停止しない. `timerProgressBar: true` を使用すると,SWN は `[data-swn-timer-bar]` 要素が欠けている場合,デフォルト CSS を追加するか,この要素を自分でスタイルする.

<a id="close-button"></a>
### ボタンを閉じる

`showCloseButton: true` を × ボタンを表示するように設定します. `[data-swn-close]`属性 —を使用します.テンプレートに1つの属性がある場合は表示されます.そうでない場合,SWNはテンプレート以外の通知のために自動的に1つを作成します.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### HTMLコンテンツ

デフォルトでは,`body`テキストが平文 (XSS-secure) として挿入されます. `html: true` を HTML レンダリングに設定します:

**`html: true` は信頼性のあるコンテンツモードです.** SWNはHTMLを無効化しません. SWN に転送する前に信頼できないコンテンツを消毒する. テンプレートと入力属性設定も信頼できるアプリケーションコードから来なければならない.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### 入力タイプと検証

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

支援 `inputType` 値: `"text"` (デフォルト) `"email"`, `"password"`, `"number"`, `"textarea"`

`preConfirm` 関数は,ユーザがOKをクリックすると実行されます. 誤差が発生した場合,通知は開いており,メッセージは `[data-swn-validation]`要素で表示されます. アシンクロ化認証の約束を返します

国産制約 (`required`,メール形式 `min`, `max`, `pattern`確認される前に `preConfirm`. Async 検証は OK を無効にし,入力を含む繰り返し送信を削除します. キャンセルまたは破壊は,遅い検証完了を無視する. 戻る `undefined`,同期または非同期的に,入力値を保持する. 入力とテキスト領域の間で切り替える時,テンプレート制御が交換されます. エラーメッセージは目に見えるようになり,補助技術への入力に関連付けられます.

<a id="queue"></a>
### 排列

配列の表示通知:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

通常の解雇は次のステップに続きます `destroy()` は,そのインスタンスの上で現在実行されているすべての列を停止し,その通知を直ちに終了し,各列の約束は,削除された現在のステップを含むこれまでに収集した結果で解決できるようにします. その例は再利用可能である. アニメーションの通知は,次の排列の通知が開かれる前に出口を完了します.

<a id="custom-events"></a>
### オーダーメイドイベント

SWNは,通知容器に `CustomEvent`を発送する.

| イベント | いつ |
|-------|------|
| `swn:open` | 通知はDOMに追加される |
| `swn:close` | DOMを削除する直前に,出口アニメーションの後に |
| `swn:confirm` | 検証前に OK または Enter を介して送信する試み |
| `swn:cancel` | ユーザがクリックする キャンセル 終了前に |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

通知容器が接続されている間にイベントバブルが発生し,`{ type }`を`detail`に保持します. `swn:confirm`は,提出試みを記述する.検証が成功したか否かを決定するために,解決された結果を使用する. 削除後 Promise が表示されます. `onOpen`のエラーにより,通知が終了し,その約束は拒否されます. `onClose`は削除後1回実行されます. 投げられたエラーが清掃または約束決済を妨げずに記録されます.

<a id="custom-templates"></a>
### カスタムテンプレート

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

テンプレートには1つのトップレベルが含まれる必要があります `[data-swn]` エレメント モダルのテンプレートが必要 `[data-swn-ok]`提示式テンプレートには,入力またはテキスト領域が `[data-swn-input]`. キーボードでアクセス可能なアクションに実際のボタンを使用します. 欠落したセレクターは内蔵通知に戻り,誤ったセレクター,テンプレート以外のターゲット,無効なテンプレート構造は組み立て前に拒否されます. SWN 要求された場合,欠落した閉じるボタンを追加し,迅速な検証要素と進捗バーを有効にする. デフォルト CSS を省略した場合,これらの要素のカスタムスタイリングを提供します.

カスタマイズされたテンプレートは入力幅と辺を制御します. 包装の内側にある全幅のフィールドについては, `width: 100%` (または尾風) `w-full`); SWN 組み込みプロンプトのためにデフォルト入力インセットを保留する.

<a id="auto-initialization-via-html-attributes"></a>
### HTML アトリビューツで自動初期化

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

**サポートされているトリガー属性:**

- `data-swn-title`:タイトルテキスト
- `data-swn-ok-text`:OKボタンのテキスト
- `data-swn-cancel-text`: ボタンをキャンセルするテキスト
- `data-swn-template`: テンプレートセレクター
- `data-swn-position`: ダイアログ位置
- `data-swn-bg-color`:オーバーレイ色
- `data-swn-bg-opacity`:オーバーレイの不透明性
- `data-swn-bg-blur`: オーバーレイ模糊 (px)
- `data-swn-z-index`: Zインデックス
- `data-swn-close-on-overlay-click`: `"true"`をオーバーレイクリックで閉じる
- `data-swn-show-close-button`: `"true"` を表示する × ボタン
- `data-swn-html`: HTMLコンテンツをレンダリングする `"true"`
- `data-swn-timer`:自動消しタイマー (ms)
- `data-swn-timer-progress-bar`: `"true"`はタイマーの進捗バーを表示する
- `data-swn-input-type`:プロンプトの入力タイプ
- `data-swn-animation`: アニメーション設定 (JSONまたはタイプ文字列)

<a id="configuration-options"></a>
## 構成オプション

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
### サポートされた位置

`center` (デフォルト) `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### アニメーション

`fade`, `slide-up`, `slide-down`, `scale` each それぞれ選択式を認める `duration` (デフォルトとして `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### データ属性 (テンプレート)

- `data-swn`: メイン通知容器
- `data-swn-title`:タイトルコンテナ
- `data-swn-body`:メッセージボディ (`html: true`の場合,素文字またはHTML)
- `data-swn-buttons`: ボタンコンテナ
- `data-swn-ok`:OK ボタン
- `data-swn-cancel`: キャンセルボタンは
- `data-swn-input`:入力フィールド (プロンプト)
- `data-swn-close`: 閉じるボタン (×)
- `data-swn-validation`:検証エラーメッセージ
- `data-swn-timer-bar`: タイムアプロスバー要素

<a id="methods"></a>
## 方法

| 方法 | 返金 | 記述 |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | アラート表示 |
| `showConfirm(message, options?)` | `Promise<boolean>` | 確認ダイアログを表示 |
| `showPrompt(message, options?)` | `Promise<string\|null>` | 迅速なダイアログ表示 |
| `showToast(message, options?)` | `Promise<SwNResult>` | トースト通知を表示する |
| `showNotice(message, type, options?)` | `Promise<any>` | 通知をタイプ別に表示する |
| `fire(options)` | `Promise<SwNResult>` | 構造化された結果を持つ通知を表示する |
| `queue(steps)` | `Promise<SwNResult[]>` | 順序的に表示通知 |
| `install()` | `void` | ネイティブダイアログ関数を交換する |
| `uninstall()` | `void` | 本来のダイアログ関数を復元する |
| `destroy()` | `void` | すべてのアクティブ通知を閉じて,待機中の約束を解決する |

<a id="default-css"></a>
## デフォルト CSS

使用準備ができているデフォルトスタイルのために `dist/swn.css` を入れます. これはトースト変数,閉じるボタン,検証エラー,タイマー進行バーを含むすべてのSWN要素のスタイリングを提供します. このスタイルのいずれかをオーバーライドしたり,完全にCSSをスキップしたりし,カスタムテンプレートで自分のクラスを使えます.

<a id="accessibility"></a>
## アクセシビリティ

- **ARIA属性**: ダイアログコンテナには `role="dialog"` + `aria-modal="true"`. トーストの使用 `role="status"` + `aria-live="polite"`
- **Focus trapping**: タブとシフト+タブのサイクル (トーストではなく)
- **Focus復元**: 焦点が閉じる時に以前活性な要素に戻ります
- **Scroll復元**:モダルのロックボディスクロール;最後のモダルの閉じるのは以前のインラインオーバーフロースタイルを復元する. トーストはスクロールに影響しません
- **Keyboard**: エスケープはダイアログを閉じる.入力が迅速な入力を送信します
- **ラベル**: `aria-labelledby` そして `aria-describedby` リンクのタイトルと文字

鍵盤入力は,複数のインスタンスのいずれかモジュール形式でも受けられる. 隠れた制御および無効な制御は,フォーカスサイクリングから除外されています. バックグラウンドボディエレメントと下層ダイアログは,閉鎖時に元の`inert`および`aria-hidden`属性が復元され,無効になります. モダルの開いている間,追加された体要素も隔離されます. 提示はアクセス可能な入力名を受信し,検証エラーを告げる. 長いダイアログはビューポート内でスクロールする. アニメーションは`prefers-reduced-motion`を尊重する.

<a id="browser-support"></a>
## ブラウザサポート

SWNは,モバイルサファリを含む Chrome/Edge,Firefox,Safariの最新の2つの主要なバージョンをターゲットとしています. `inert`,ResizeObserver,およびダイナミックビューポートユニットを含む現代のブラウザ機能を使用しています. `backdrop-filter`は,模糊効果のためにオプションです. Internet Explorer はサポートされていません. 自動チェックはChromium,Firefox,WebKitをカバーする.リアルデバイスのモバイルサファリとスクリーンリーダーチェックはリリースレビューの一部であり続ける.

<a id="development-and-release-checks"></a>
## 開発とリリースチェック

開発ツールでは 22.22.2+ノードを 22.x ラインに,または 24.x ラインの 24.15+ノードを使用します.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

ユニット・スイートはライフサイクル,検証,キャンセル,統合所有権をカバーする. ブラウザレグレーションは,実際の焦点,背景ヒットテスト,トーストジオメトリ,狭いスクリーン,運動減少,ESM統合,自動アクセシビリティチェックをカバーする. パッケージチェックは npm tarball を抽出し,SSR を検証する. ESM/CommonJS,CSS輸出,レガシーバンドル,およびTypeScript消費 `npm pack` そして `npm publish` 配分を再構築する `prepack`; `dist/` 追跡されている CIはノード22と24のリリースチェックを実行し,分布漂移を拒絶し, high/critical 依存症に関するアドバイス 出版はリリースバージョンを選択し,ピンされたCDN例を更新した後の別のメンテナンスアクションです.

<a id="contributing"></a>
## 貢献する

寄付は歓迎です 引き出願書を提出してください.

<a id="license"></a>
## ライセンス

MITライセンス 0000詳細については [LICENSE.md](LICENSE.md)ファイルを参照してください.
