# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

SenangWebs Notices (SWN) 는 자바스크립트 라이브러리이며, 네이티브 브라우저 대화 (알르트, 확인, 프롬프트) 를 사용자 정의 가능한, 현대적인 모습의 알림으로 대체합니다. 다양한 위치 옵션, 애니메이션 및 템플릿 기반 디자인으로 스타일리시한 모달 대화, 토스트 및 명령어를 만드는 유연한 방법을 제공합니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 특징

- 네이티브 브라우저 대화서 (알르트, 확인, 프롬프트) 를 사용자 정의 가능한 대안으로 교체
- **Toast 통지** — 차단되지 않는, 자동적으로 폐기되는, 스택 가능한 토스트
- **`fire()` API** — SweetAlert2형 구조화된 결과물
- **`queue()`**  순차적으로 표시 알림
- 여러 위치 옵션 (중, 위, 아래, 각 등)
- 배경 흐릿한 효과 지원
- 커스터마이징 가능한 오버레이 색상 및 불투명성
- 템플릿 기반 사용자 정의 HTML를 가져오면 SWN는 행동을 가져옵니다
- 약속에 기반한 async/await 지원
- 선택적 진행 표시줄을 가진 자동 폐기 타이머
- 닫기 버튼 (×) 지원
- HTML 콘텐츠 렌더링
- 입력 유형: 텍스트, 이메일, 비밀번호, 번호, 텍스트 영역
- `preConfirm`와 동시 입력 검증
- 접근성을 위해 포커스 함정 및 복원
- 페이지의 이전 인라인 overflow 스타일을 복원하는 모달 전용 스크롤 잠금
- 입력 키는 즉시 입력 전송
- 확장성을 위한 사용자 정의 DOM 이벤트
- 기본 CSS 스타일시트 포함 (전용 — 템플릿을 사용하여 완전한 제어)
- 실행 시간 의존성이 없습니다. 선택적 기본 CSS

<a id="installation"></a>
## 설치

<a id="using-npm"></a>
### npm를 사용

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

일반JS 소비자들이 사용할 수 있습니다 `const SWN = require('senangwebs-notices')`. 이 패키지는 실제 ESM 및 CommonJS 입점점을 제공하며, `dist/swn.js` 그리고 `dist/swn.min.js` 브라우저를 global로 유지 `window.SWN`. 기존의 CSS 수입 `senangwebs-notices/dist/swn.css` 또한 일을 합니다.

두 모듈 시스템에 대해 TypeScript 선언이 포함되어 있습니다.

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

수입 및 건설 SWN 서버 렌더링이 안전합니다. 표시 방법은 브라우저 외부 또는 이전 설명 오류로 거부 `document.body` 존재합니다. `install()` 브라우저를 필요로 합니다. `destroy()` 그리고 `uninstall()` 서버 렌더링 중에 안전합니다. 스타일 시트는 페이지에 주입되는 것이 아니라 명시적으로 수입됩니다.

<a id="using-a-cdn"></a>
### CDN 를 사용 하는 것

JS 및 CSS (또는 템플릿과 함께 자신의 스타일을 사용) 을 모두 포함하십시오:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**참고:** CSS는 선택적입니다. 타일윈 (Tailwind) 또는 자신의 CSS를 사용하여 사용자 지정 템플릿을 사용하면 `swn.min.css`. 출처 지도는 `swn.js.map` 그리고 `swn.css.map` 디버깅을 위해

CDN URL를 배포하는 버전에 꽂아주십시오. 이러한 저장소 변경 사항은 CDN에서 사용할 수 있기 전에 공개되어야 합니다. 위의 버전은 현재 패키지 버전이며, 공개되지 않은 변경 사항이 공개된다는 주장이 아닙니다.

<a id="quick-start"></a>
## 빠른 시작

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

SWN를 설치하면 네이티브 대화 기능 **asynchronous**가 됩니다. 항상 교체된 대화 문자를 기다립니다: `const accepted = await window.confirm('Continue?')`. 약속은 사실이기 때문에 `if (confirm(...))`와 같은 기존의 동기화 코드를 업데이트해야 합니다. `alert()`은 또한 다음과 같은 진술을 차단하지 않습니다. 반복된 설치는 무력하다. 제거하는 것은 이전에 설치된 SWN 소유자 또는 원래 기능을 복원하고, 관련없는 코드로 만든 교체 사항을 보존합니다. `destroy()`는 통보를 닫지만 네이티브 통합을 제거하지 않습니다.

<a id="usage"></a>
## 사용

<a id="fire--structured-result-api"></a>
### `fire()` 구조화된 결과 API

`fire()` 방법은 항상 `SwNResult` 객체를 반환하여 모든 결과를 쉽게 처리합니다.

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

** 결과 객체:**

| 필드 | 종류 | 설명 |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` 사용자가 OK 버튼을 누르면 |
| `isDismissed` | `boolean` | `true` 사용자가 취소하거나, 탈출을 누르거나, 오버레이를 클릭하거나, 닫거나, 타이머가 만료되면 |
| `value` | `any` | 확인된 명령어: 입력값 또는 변환된 값; 확인: `true`알림: `undefined`. 거부된 명령어: `null`; 다음을 확인합니다: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### 편리 한 방법

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### 토스트 통지

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

토스트는 모달과 다르다.
- overlay/backdrop가 없습니다
- 집중 함정이 없습니다
- 페이지 스크롤 잠금 없이
- 스크린 리더를 위한 `role="status"` + `aria-live="polite"`
- 여러 개의 토스트가 같은 위치를 공유할 때 수직적으로 쌓여
- `timer`로 자동 처리

스택은 서로 공유됩니다 SWN 인스턴스 및 로드된 모듈 형식, 그리고 콘텐츠 크기가 변경될 때 다시 흐른다. 이스턴스 포지션은 `center`; `left` 그리고 `right` 상위 각에 대한 지도. 토스트에는 기본 타이머가 없습니다: 공급 `timer` 자율적으로 배제하기 위해서입니다. 활성 모달은 토스트를 포함한 배경 콘텐츠를 모달이 닫을 때까지 무효로 만듭니다.

<a id="auto-dismiss-timer"></a>
### 자동 처리 타이머

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

타이머는 사용자가 알림 위에 떠돌거나 키보드 중심을 이동시키면 멈추고, 출발 후 다시 시작됩니다. 초기 모달 포커스는 타이머를 멈추지 않습니다. 그리고 `timerProgressBar: true`, SWN 공급 A `[data-swn-timer-bar]` 요소가 빠진 경우 기본 CSS를 포함하거나 이 요소를 직접 스타일링하십시오.

<a id="close-button"></a>
### 버튼을 닫아

세트 `showCloseButton: true` x 버튼을 표시하기 위해 이 방법은 `[data-swn-close]` 속성 — 만약 당신의 템플릿이 하나 있다면, 그것은 표시됩니다. 그렇지 않으면 SWN 템플릿이 아닌 통보에 대해 자동으로 생성합니다.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### HTML 컨텐츠

기본적으로, `body` 텍스트는 평정 텍스트 (XSS 안전) 로 삽입된다. `html: true`를 HTML 렌더링으로 설정:

**`html: true` 신뢰할 수 있는 컨텐츠 모드입니다.** SWN HTML를 해독하지 않습니다. 신뢰할 수 없는 콘텐츠를 처리하기 전에 SWN; 템플릿과 입력 속성 구성 또한 신뢰할 수 있는 응용 프로그램 코드에서 가져야 합니다.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### 입력 유형 및 검증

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

지원 `inputType` 값: `"text"` (전기적으로) `"email"`, `"password"`, `"number"`, `"textarea"`

`preConfirm` 함수는 사용자가 OK를 클릭하면 실행됩니다. 오류가 발생하면 알림이 열려 있고 메시지는 `[data-swn-validation]` 요소에 표시됩니다. 아싱크 검증을 위한 약속을 반환하십시오.

본국적 제약 (`required`, 이메일 형식, `min`, `max`, `pattern`, 등) 을 확인하기 전에 `preConfirm`. Async 검증은 OK를 비활성화하고 Enter를 포함한 반복된 제출을 억제합니다. 취소 또는 파괴는 늦은 검증 완료를 무시합니다. 복귀 `undefined`, 동기 또는 비동동적으로 입력값을 유지합니다. 입력 및 텍스트 영역 사이에 전환할 때 템플릿 컨트롤이 대체됩니다. 오류 메시지는 눈에 띄게 되고 보조기술의 입력과 연관된다.

<a id="queue"></a>
### 순차

디스플레이 알림은 순차적으로:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

보통의 해고가 다음 단계로 이어집니다. `destroy()`는 해당 인스턴스에서 현재 실행 중인 모든 줄을 중지하고, 즉시 알림을 닫고, 각 줄을 약속하여 지금까지 수집된 결과와 함께 해결하도록 허용합니다. 이 경우 재사용이 가능합니다. 애니메이션 알림은 다음 줄을 잇는 알림이 열리기 전에 출시를 끝낸다.

<a id="custom-events"></a>
### 사용자 정의 이벤트

SWN는 알림 컨테이너에 `CustomEvent`를 파견합니다.

| 사건 | 언제 |
|-------|------|
| `swn:open` | DOM에 통보가 추가된다 |
| `swn:close` | DOM 제거 직전, 모든 출력 애니메이션 후 |
| `swn:confirm` | 확인 전에 OK 또는 Enter를 통해 제출 시도 |
| `swn:cancel` | 사용자 클릭 취소, 종료 전에 |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

알림 컨테이너가 연결되는 동안 이벤트 거품이 `{ type }`에 `detail`를 유지합니다. `swn:confirm`는 제출 시도를 설명합니다. 검증이 성공했는지 여부를 결정하기 위해 해결된 결과를 사용하십시오. Promise 디스플레이는 제거 후 설정됩니다. `onOpen` 오류는 통보를 종료하고 그 약속을 거부합니다. `onClose`는 제거 후 한 번 실행됩니다. 던진 오류는 청소 또는 약속 결제를 방해하지 않고 기록됩니다.

<a id="custom-templates"></a>
### 사용자 정의 템플릿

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

템플릿은 꼭대기 레벨 1개를 포함해야 합니다. `[data-swn]` 요소. 모달 템플릿은 `[data-swn-ok]`; 프롬프트 템플릿은 또한 `[data-swn-input]`. 키보드 액세스 가능한 동작을 위해 실제 버튼을 사용하십시오. 실종된 선택자는 내장된 통지로 돌아갑니다. 잘못된 선택자, 비템플릿 목표 및 무효의 템플릿 구조는 설치 전에 거부됩니다. SWN 요청할 때 부족한 닫기 버튼, 신속한 검증 요소 및 활성화 된 진행 바를 추가합니다. 기본 CSS를 생략할 경우 이러한 요소에 대한 사용자 지정 스타일링을 제공하십시오.

사용자 지정 템플릿은 입력 너비와 소변을 제어합니다. 형 포장지의 내부의 전체 너비 필드에서는 `width: 100%` (또는 Tailwind) `w-full`); SWN 내장된 프롬프트를 위한 기본 입력 입력을 보유합니다.

<a id="auto-initialization-via-html-attributes"></a>
### HTML 속성을 통해 자동 초기화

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

** 지원되는 트리거 속성:**

- `data-swn-title`: 제목 텍스트
- `data-swn-ok-text`: OK 버튼 텍스트
- `data-swn-cancel-text`: 버튼을 취소하는 텍스트
- `data-swn-template`: 템플릿 선택기
- `data-swn-position`: 대화 위치
- `data-swn-bg-color`: 오버레이 색상
- `data-swn-bg-opacity`: 덮개 불투명성
- `data-swn-bg-blur`: 덮개 흐릿 (px)
- `data-swn-z-index`: Z 지표
- `data-swn-close-on-overlay-click`: `"true"`는 덮개 클릭으로 닫아야 합니다
- `data-swn-show-close-button`: `"true"` 표시 × 버튼
- `data-swn-html`: HTML 콘텐츠를 렌더링하기 위해 `"true"`
- `data-swn-timer`: 자동 폐기 타이머 (ms)
- `data-swn-timer-progress-bar`: `"true"`는 타이머 진행 표시선을 표시합니다
- `data-swn-input-type`: 프롬프트를 위한 입력 타입
- `data-swn-animation`: 애니메이션 구성 (JSON 또는 타입 문자열)

<a id="configuration-options"></a>
## 구성 옵션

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
### 지원 된 위치

`center` (전기적으로) `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### 애니메이션

`fade`, `slide-up`, `slide-down`, `scale` 각자는 선택적으로 `duration` (전기적으로) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### 데이터 속성 (템플릿)

- `data-swn`: 주요 통지 컨테이너
- `data-swn-title`: 타이틀 컨테이너
- `data-swn-body`: 메시지의 몸체 (`html: true`)
- `data-swn-buttons`: 버튼 컨테이너
- `data-swn-ok`: OK 버튼
- `data-swn-cancel`: 취소 버튼
- `data-swn-input`: 입력 필드
- `data-swn-close`: 닫기 버튼 (×)
- `data-swn-validation`: 검증 오류 메시지가
- `data-swn-timer-bar`: 타이머 진행 바 요소

<a id="methods"></a>
## 방법

| 방법 | 환불 | 설명 |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | 경고 표시 |
| `showConfirm(message, options?)` | `Promise<boolean>` | 확인 대화 상을 표시 |
| `showPrompt(message, options?)` | `Promise<string\|null>` | 신속한 대화 상을 표시 |
| `showToast(message, options?)` | `Promise<SwNResult>` | 토스트 알림을 표시 |
| `showNotice(message, type, options?)` | `Promise<any>` | 기종별 통지 표시 |
| `fire(options)` | `Promise<SwNResult>` | 구조화된 결과를 가진 알림을 표시 |
| `queue(steps)` | `Promise<SwNResult[]>` | 순차적으로 표시 알림 |
| `install()` | `void` | 네이티브 대화 함수를 교체 |
| `uninstall()` | `void` | 네이티브 대화 기능을 복원 |
| `destroy()` | `void` | 모든 활성 통보를 종료하고, 대기 중인 약속들을 해결 |

<a id="default-css"></a>
## 기본 CSS

사용 준비 된 기본 스타일을 위해 `dist/swn.css`를 포함하십시오. 이것은 토스트 변종, 닫기 버튼, 검증 오류 및 타이머 진행 표시선을 포함한 모든 SWN 요소에 대한 스타일링을 제공합니다. 이 스타일 중 하나를 과장하거나 CSS를 완전히 건너뛰고 사용자 지정 템플릿으로 자신의 클래스를 사용할 수 있습니다.

<a id="accessibility"></a>
## 접근성

- **ARIA 속성**: 대화 컨테이너에는 `role="dialog"` + `aria-modal="true"`. 토스트 사용 `role="status"` + `aria-live="polite"`
- **Focus trapping**: 열린 대화 상에서 탭과 Shift+Tab 사이클 (토스트가 아닌)
- **Focus restore**: 포커스는 종료 시 이전에 활성화된 요소로 돌아옵니다.
- **Scroll 복원**: 모달의 잠금체 scrolling; 마지막 모달을 닫는 것은 이전 인라인 overflow 스타일을 복원합니다. 토스트는 스크롤에 영향을 미치지 않습니다.
- **Keyboard**: Escape는 대화소를 닫습니다. Enter은 즉시 입력합니다
- **라벨**: `aria-labelledby` 그리고 `aria-describedby` 링크 제목 및 본체

최상위 모달은 여러 인스턴스 또는 모듈 형식에서도 키보드 입력을 수신합니다. 숨겨진 제어 장치 및 비활성화된 제어 장치들은 포커스 사이클링에서 제외된다. 백그라운드 인체 요소 및 하위 대화소는 종료 시 원래의 `inert` 및 `aria-hidden` 속성이 복원됨에 따라 비활성화됩니다. 추가된 신체 요소는 모달이 열려있는 동안 또한 격리됩니다. 명령어는 접근 가능한 입력 이름을 수신하고 검증 오류를 발표합니다. 긴 대화소는 뷰포트 내에서 스크롤; 애니메이션은 `prefers-reduced-motion`를 존중합니다.

<a id="browser-support"></a>
## 브라우저 지원

SWN는 모바일 사파리를 포함한 Chrome/Edge, 파이어폭스 및 사파리의 최신 두 가지 주요 버전을 대상으로합니다. `inert`, ResizeObserver, 그리고 동적 뷰포트 유닛을 포함한 현대적인 브라우저 기능을 사용합니다. `backdrop-filter`는 흐릿한 효과를 위해 선택적입니다. 인터넷 익스플로러는 지원되지 않습니다. 자동 확인은 크롬, 파이어폭스, 웹키트를 포함하고 있으며 실제 장치 모바일 사파리 및 스크린 리더 확인은 출시 검토의 일부로 남아 있습니다.

<a id="development-and-release-checks"></a>
## 개발 및 발매 검사

개발 도구를 위해 22.22.2+ 노드를 22.x 라인 또는 24.x 라인 24.15+ 노드를 사용하십시오.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

단위 스위트는 라이프사이클, 검증, 취소 및 통합 소유권을 포함한다. 브라우저 회귀는 실제 중점, 배경 히트 테스트, 토스트 기하학, 좁은 화면, 감소된 움직임, ESM 통합 및 자동 접근성 검사 등을 포함한다. 패키지 검사는 npm 타르볼을 추출하고 SSR를 확인합니다. ESM/CommonJS, CSS 수출, 레거시 팩, 그리고 타입스크립트 소비. `npm pack` 그리고 `npm publish` 배포를 재구성 `prepack`; `dist/` 추적된 상태입니다. CI는 노드 22 및 24에서 방출 검사를 수행하고 배포 파동을 거부하고 high/critical 의존성 자문 퍼블리싱은 출시 버전을 선택하고 핑 된 CDN 예제를 업데이트한 후 별도의 유지 관리자 작업입니다.

<a id="contributing"></a>
## 공헌

기증은 환영합니다! 당첨 신청서를 제출할 수 있습니다.

<a id="license"></a>
## 라이센스

MIT 라이선스 — 자세한 내용은 [LICENSE.md](LICENSE.md) 파일을 참조하십시오.
