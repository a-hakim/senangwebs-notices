# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

SenangWebs Notices (SWN) adalah pustaka JavaScript ringan yang menggantikan dialog pelayar asli (peringatan, mengesahkan, segera) dengan pemberitahuan yang boleh disesuaikan, kelihatan moden. Ia menyediakan cara yang fleksibel untuk membuat dialog modal yang bergaya, toast, dan permintaan dengan pelbagai pilihan kedudukan, animasi, dan reka bentuk yang didorong oleh templat.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## ciri-ciri

- Tukarkan dialog pelayar asli (peringatan, mengesahkan, segera) dengan alternatif yang boleh disesuaikan
- **Tost pemberitahuan** — tidak menyekat, auto-penyingkiran, toast boleh ditumpuk
- **`fire()` API** — Objek hasil terstruktur gaya SweetAlert2
- **`queue()`** — notis paparan secara berturut-turut
- Pilihan penempatan pelbagai (tengah, atas, bawah, sudut, dan lain-lain)
- Sokongan kesan kabur latar belakang
- Warna lapisan yang boleh disesuaikan dan tidak jelas
- Sesuai dengan templat — anda membawa HTML, SWN membawa tingkah laku
- Sokongan async/await berasaskan janji
- Tempoh penyingkiran automatik dengan bar kemajuan pilihan
- Sokongan butang tutup (×)
- Penyenaraian kandungan HTML
- Jenis input: teks, e-mel, kata laluan, nombor, kawasan teks
- Pengesahan input async dengan `preConfirm`
- Pengetatan dan pemulihan fokus untuk kebolehcapaian
- Mengunci scroll hanya modal yang memulihkan gaya overflow dalam baris laman sebelumnya
- Kunci Enter menghantar input segera
- Acara DOM tersuai untuk ekstensibiliti
- Lembar gaya CSS lalai termasuk (opsional — menggunakan templat untuk kawalan penuh)
- Tiada ketergantungan masa berjalan; CSS lalai pilihan

<a id="installation"></a>
## Pemasangan

<a id="using-npm"></a>
### Menggunakan npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

Pengguna CommonJS boleh menggunakan `const SWN = require('senangwebs-notices')`. Paket ini menyediakan titik kemasukan ESM dan CommonJS yang sebenar, sementara `dist/swn.js` dan `dist/swn.min.js` mengekalkan pelayar global `window.SWN`. Import CSS warisan seperti `senangwebs-notices/dist/swn.css` juga bekerja.

Deklarasi TypeScript dimasukkan untuk kedua-dua sistem modul:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

Pengimport dan pembinaan SWN semasa penghantaran pelayan selamat. Kaedah paparan menolak dengan kesilapan penjelas di luar penyemak imbas atau sebelum `document.body` wujud. `install()` memerlukan penyemak imbas; `destroy()` dan `uninstall()` selamat semasa penghantaran pelayan. Lembar gaya secara eksplisit diimport daripada disuntikkan ke dalam halaman.

<a id="using-a-cdn"></a>
### Menggunakan CDN

Termasuk kedua-dua JS dan CSS (atau gunakan gaya anda sendiri dengan templat):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**Nota:** CSS adalah pilihan. Jika anda menggunakan templat tersuai dengan Tailwind atau CSS anda sendiri, anda boleh skip `swn.min.css`. Peta sumber boleh didapati sebagai `swn.js.map` dan `swn.css.map` untuk debugging.

Paskan URL CDN ke versi yang anda pasang. Perubahan repository ini mesti dikeluarkan sebelum mereka boleh didapati dari CDN; versi di atas adalah versi pakej semasa, bukan tuntutan bahawa perubahan yang tidak dikeluarkan diterbitkan.

<a id="quick-start"></a>
## Permulaan Cepat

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

Memasang SWN membuat fungsi dialog asli **asynchronous**. Sentiasa menunggu dialog diganti: `const accepted = await window.confirm('Continue?')`. Sebuah Janji adalah benar, jadi kod sinkron yang ada seperti `if (confirm(...))` mesti dikemas kini. `alert()` juga berhenti menghalang pernyataan berikut. Penginstalan berulang adalah idempotent; menghapuskan pemasangan memulihkan pemilik atau fungsi asal SWN yang telah dipasang sebelumnya, sambil mengekalkan penggantian yang dibuat oleh kod yang tidak berkaitan. `destroy()` menutup pemberitahuan tetapi tidak membatalkan integrasi asli.

<a id="usage"></a>
## Penggunaan

<a id="fire--structured-result-api"></a>
### `fire()` — API Hasil Terstruktur

Kaedah `fire()` sentiasa mengembalikan objek `SwNResult`, menjadikannya mudah untuk mengendalikan semua hasil:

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

** Hasil Objek:**

| Lapangan | Jenis | Penerangan |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` jika pengguna mengklik butang OK |
| `isDismissed` | `boolean` | `true` jika pengguna membatalkan, menekan Escape, klik overlay, ditutup, atau timer tamat tempoh |
| `value` | `any` | Tanda-tanda yang disahkan: input atau transformasi nilai; mengesahkan: `true`; amaran: `undefined`. Permintaan yang ditolak: `null`; mengesahkan: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### Kaedah-kaedah yang Mudah

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### Pemberitahuan Toast

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

Toast berbeza dengan modal:
- Tiada overlay/backdrop
- Tiada perangkap fokus
- Tiada kunci scroll halaman
- `role="status"` + `aria-live="polite"` untuk pembaca skrin
- Dilengkapi secara menegak apabila pelbagai toast berkongsi kedudukan yang sama
- Penghapusan automatik dengan `timer`

Tumpukan dikongsi di SWN instansi dan format modul yang dimuatkan, dan mengalir semula apabila saiz kandungan berubah. Toasts lalai ke pusat atas apabila kedudukan contoh adalah `center`; `left` dan `right` peta ke sudut atas yang sesuai. Tast tidak mempunyai penanti masa lalai: bekalan `timer` untuk menolaknya secara automatik. Modal aktif menjadikan kandungan latar belakang, termasuk toast, tidak aktif sehingga modal ditutup.

<a id="auto-dismiss-timer"></a>
### Pemisahan Otomatik

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

Timer berhenti apabila pengguna melayang di atas notis atau memindahkan fokus papan kekunci di dalamnya, kemudian dilanjutkan selepas pergi. Fokus modal awal tidak menghalang pemasangan. Dengan `timerProgressBar: true`, SWN bekalan a `[data-swn-timer-bar]` elemen jika salah satu hilang; sertakan CSS lalai atau gaya elemen ini sendiri.

<a id="close-button"></a>
### Tutup Button

Set `showCloseButton: true` untuk menunjukkan butang ×. Ia menggunakan `[data-swn-close]` atribut — jika templat anda mempunyai satu, ia akan ditunjukkan; jika tidak SWN mencipta satu secara automatik untuk notis bukan templat.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### Kandungan HTML

Secara lalai, teks `body` dimasukkan sebagai teks biasa (XSS-aman). Set `html: true` untuk memaparkan HTML:

**`html: true` adalah mod kandungan yang dipercayai.** SWN tidak membersihkan HTML. Menghapuskan kandungan yang tidak dipercayai sebelum menghantarnya ke SWN; templat dan konfigurasi atribut input juga mesti berasal dari kod aplikasi yang dipercayai.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### Jenis input & Validasi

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

Dibantu `inputType` nilai: `"text"` (diasaskan), `"email"`, `"password"`, `"number"`, `"textarea"`

Fungsi `preConfirm` dijalankan selepas pengguna mengklik OK. Sekiranya ia mengeluarkan ralat, notis tetap terbuka dan mesej ditunjukkan dalam elemen `[data-swn-validation]`. Kembalikan janji untuk pengesahan async.

Kesan-kesan asli (`required`, format email, `min`, `max`, `pattern`, dll) diperiksa sebelum `preConfirm`. Pengesahan async menghalang OK dan memadamkan pengajuan berulang, termasuk Enter. Pembatalan atau pemusnahan mengabaikan penyelesaian pengesahan terlambat. Kembali `undefined`, secara sinkron atau tidak, mengekalkan nilai input. Kawalan templat digantikan apabila beralih antara input dan kawasan teks. mesej ralat menjadi kelihatan dan dikaitkan dengan input untuk teknologi bantuan.

<a id="queue"></a>
### Barisan

Nota paparan secara berurutan:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

Pengunduran biasa terus ke langkah seterusnya. `destroy()` menghentikan setiap barisan yang sedang berjalan pada contoh itu, menutup pemberitahannya dengan serta-merta, dan membiarkan setiap barisan Janji menyelesaikan dengan hasil yang dikumpulkan setakat ini, termasuk langkah semasa yang ditolak. Instansi itu kemudian boleh digunakan semula. Pemberitahuan animasi selesai keluar sebelum pemberitahuan barisan seterusnya dibuka.

<a id="custom-events"></a>
### Acara Sesuai

SWN menghantar `CustomEvent`s di dalam bekas pemberitahuan:

| Acara | Bila |
|-------|------|
| `swn:open` | Pemberitahuan ditambahkan ke DOM |
| `swn:close` | Sejurus sebelum penghapusan DOM, selepas sebarang animasi keluar |
| `swn:confirm` | Percubaan menghantar melalui OK atau Enter, sebelum pengesahan |
| `swn:cancel` | Pengguna mengklik Batalkan, sebelum ditutup |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

Terjadi gelembung semasa bekas pemberitahuan disambungkan dan mengekalkan `{ type }` dalam `detail`. `swn:confirm` menerangkan percubaan pengajuan; gunakan hasil yang diselesaikan untuk menentukan sama ada pengesahan berjaya. Tampilan Promise akan diselesaikan selepas dikeluarkan. Kesilapan `onOpen` menutup pemberitahuan dan menolak Janjinannya. `onClose` dijalankan sekali selepas penghapusan; kesilapan yang dibuang direkodkan tanpa menghalang pembersihan atau penyelesaian janji.

<a id="custom-templates"></a>
### Templat Sesuai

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

Templat mesti mengandungi satu tahap tertinggi `[data-swn]` unsur. Templat modal memerlukan `[data-swn-ok]`; templat prompt juga memerlukan input atau text area dengan `[data-swn-input]`. Gunakan butang sebenar untuk tindakan yang boleh diakses oleh papan kekunci. Selector yang hilang kembali ke pemberitahuan terbina dalam, sementara selector yang cacat, sasaran bukan templat, dan struktur templat yang tidak sah ditolak sebelum dipasang. SWN menambah butang tutup yang hilang apabila diminta, elemen pengesahan segera, dan bar kemajuan yang diaktifkan. Menyediakan gaya tersuai untuk elemen ini jika meninggalkan CSS lalai.

Templat tersuai mengawal lebar input dan margin. Untuk medan lebar penuh di dalam pembungkus padded, gunakan `width: 100%` (atau Tailwind) `w-full`); SWN menyimpan input input lalai untuk arahan terbina dalam.

<a id="auto-initialization-via-html-attributes"></a>
### Pembuatan automatik melalui Atribut HTML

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

**Supported Trigger Attribut:**

- `data-swn-title`: Teks tajuk
- `data-swn-ok-text`: Ok teks butang
- `data-swn-cancel-text`: Teks butang Batalkan
- `data-swn-template`: Pemilih templat
- `data-swn-position`: Kedudukan dialog
- `data-swn-bg-color`: Warna overlay
- `data-swn-bg-opacity`: Ketidakselesaan lapisan
- `data-swn-bg-blur`: Lampu overlay (px)
- `data-swn-z-index`: Indeks Z
- `data-swn-close-on-overlay-click`: `"true"` untuk ditutup pada klik overlay
- `data-swn-show-close-button`: `"true"` untuk menunjukkan × butang
- `data-swn-html`: `"true"` untuk membuat kandungan HTML
- `data-swn-timer`: Tempoh pembuangan automatik (ms)
- `data-swn-timer-progress-bar`: `"true"` untuk menunjukkan bar kemajuan pemasangan
- `data-swn-input-type`: Jenis input untuk prompt
- `data-swn-animation`: Konfigurasi animasi (JSON atau string jenis)

<a id="configuration-options"></a>
## Pilihan konfigurasi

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
### Kedudukan yang Dibantu

`center` (diasaskan), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### Animasi

`fade`, `slide-up`, `slide-down`, `scale` — masing-masing menerima pilihan `duration` (default) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### Atribut Data (Templat)

- `data-swn`: bekas pemberitahuan utama
- `data-swn-title`: Kontainer tajuk
- `data-swn-body`: Badan mesej (teks biasa atau HTML jika `html: true`)
- `data-swn-buttons`: bekas butang
- `data-swn-ok`: butang OK
- `data-swn-cancel`: butang Batalkan
- `data-swn-input`: Lapangan input (untuk segera)
- `data-swn-close`: butang tutup (×)
- `data-swn-validation`: mesej ralat pengesahan
- `data-swn-timer-bar`: Elemen bar kemajuan masa

<a id="methods"></a>
## Kaedah

| Kaedah | Kembali | Penerangan |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | Tunjukkan amaran |
| `showConfirm(message, options?)` | `Promise<boolean>` | Tampilkan dialog konfirmasi |
| `showPrompt(message, options?)` | `Promise<string\|null>` | Tampilkan dialog segera |
| `showToast(message, options?)` | `Promise<SwNResult>` | Tampilkan pemberitahuan toast |
| `showNotice(message, type, options?)` | `Promise<any>` | Tampilkan notis mengikut jenis |
| `fire(options)` | `Promise<SwNResult>` | Tampilkan pemberitahuan dengan hasil terstruktur |
| `queue(steps)` | `Promise<SwNResult[]>` | Tampilkan pemberitahuan secara berurutan |
| `install()` | `void` | Menggantikan fungsi dialog asli |
| `uninstall()` | `void` | Mengembalikan fungsi dialog asli |
| `destroy()` | `void` | Tutup semua pemberitahuan aktif dan menyelesaikan janji yang sedang menunggu |

<a id="default-css"></a>
## CSS lalai

Masukan `dist/swn.css` untuk gaya lalai yang sedia digunakan. Ini menyediakan gaya untuk semua elemen SWN termasuk varian toast, butang tutup, kesilapan pengesahan, dan bar kemajuan pemasangan. Anda boleh membatalkan gaya ini atau melangkau CSS sepenuhnya dan menggunakan kelas anda sendiri dengan templat tersuai.

<a id="accessibility"></a>
## Aksesibiliti

- **Atribut ARIA**: Kontainer dialog mempunyai `role="dialog"` + `aria-modal="true"`. Penggunaan toast `role="status"` + `aria-live="polite"`
- **Focus trapping**: Tab dan Shift+Tab kitaran dalam dialog terbuka (bukan toast)
- **Focus restoration**: Fokus kembali ke elemen aktif sebelum ini pada penutupan
- Pemulihan **Scroll**: Modal mengunci badan menggerakkan; modal terakhir untuk ditutup memulihkan gaya overflow dalam talian sebelumnya. Toast tidak mempengaruhi scrolling.
- **Keyboard**: Escape menutup dialog; Enter menghantar input segera
- **Label**: `aria-labelledby` dan `aria-describedby` tajuk dan badan pautan

Hanya modal atas yang menerima input papan kekunci, walaupun di pelbagai contoh atau format modul. Pengendalian tersembunyi dan yang tidak berfungsi dikecualikan daripada bersepeda fokus. Elemen badan latar belakang dan dialog bawah menjadi inert dengan atribut `inert` dan `aria-hidden` asal mereka dipulihkan pada penutupan. Elemen badan tambahan juga diisolasi semasa modal terbuka. Prompt menerima nama input yang boleh diakses dan mengumumkan kesilapan pengesahan. Dialog panjang bergulir dalam viewport; animasi menghormati `prefers-reduced-motion`.

<a id="browser-support"></a>
## Sokongan penyemak imbas

SWN menargetkan dua versi utama terbaru dari Chrome/Edge, Firefox, dan Safari, termasuk Safari mudah alih. Ia menggunakan ciri penyemak imbas moden termasuk `inert`, ResizeObserver, dan unit viewport dinamik. `backdrop-filter` adalah pilihan untuk kesan kabur. Internet Explorer tidak disokong. Pemeriksaan automatik meliputi Chromium, Firefox, dan WebKit; Safari mudah alih peranti sebenar dan pemeriksaan pembaca skrin tetap menjadi sebahagian daripada kajian pelepasan.

<a id="development-and-release-checks"></a>
## Pemeriksaan pembangunan dan pelepasan

Gunakan Node 22.22.2+ pada baris 22.x, atau Node 24.15+ pada baris 24.x, untuk alat pembangunan.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

Unit suite meliputi kitaran hayat, pengesahan, pembatalan, dan integrasi pemilikan. Regresi penyemak imbas merangkumi fokus sebenar, ujian hit latar belakang, geometri toast, skrin sempit, pergerakan yang dikurangkan, integrasi ESM, dan pemeriksaan kebolehcapaian automatik. Pemeriksaan pakej mengeluarkan tarball npm dan mengesahkan SSR, ESM/CommonJS, eksport CSS, bundel warisan, dan penggunaan TypeScript. `npm pack` dan `npm publish` membina semula pengedaran melalui `prepack`; `dist/` masih dijejaki. CI menjalankan pemeriksaan pelepasan di Node 22 dan 24 dan menolak drift pengedaran dan high/critical nasihat bergantung. Penerbitan adalah tindakan penyelenggara berasingan selepas memilih versi pelepasan dan mengemas kini contoh CDN yang ditanam.

<a id="contributing"></a>
## Mempunyai sumbangan

Sumbangan dialu-alukan! Sila bebaskan untuk menghantar Permintaan Putar.

<a id="license"></a>
## Lesen

Lisensi MIT 0000 lihat fail [LICENSE.md](LICENSE.md) untuk butiran.
