# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

SenangWebs Notices (SWN) ist eine leichte JavaScript-Bibliothek, die native Browser-Dialoge (Alerten, Bestätigungen, Anforderung) durch anpassbare, modern aussehende Benachrichtigungen ersetzt. Es bietet eine flexible Möglichkeit, stilvolle Modal-Dialoge, Toasts und Anfragen mit verschiedenen Positionierungsoptionen, Animationen und einem vorlagenbasierten Design zu erstellen.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Eigenschaften

- Native Browser-Dialogs (Alerten, Bestätigungen, Anfragen) durch anpassbare Alternativen ersetzen
- **Toast-Benachrichtigungen** — Nicht-Blocking, automatische Ablehnung, Stapelbare Toasts
- **`fire()` API**  gestructurierte Ergebnisobjekte im Stil SweetAlert2
- **`queue()`** — Anzeigeankündigungen sequentiell
- Mehrere Positionierungsmöglichkeiten (Zentrum, Ober, Unter, Ecken usw.)
- Hintergrundblur-Effektunterstützung
- Anpassungsfähige Überlagerfarben und Opakität
- Vorlagebasierte Anpassung  Sie bringen die HTML, SWN bringt das Verhalten
- Versprechenbasierte async/await-Unterstützung
- Automatischer Abfall-Timer mit optionaler Fortschrittsleiste
- Schließknopf (×) Unterstützung
- HTML-Inhalte-Rendering
- Input-Typen: Text, E-Mail, Passwort, Nummer, Textbereich
- Asynchronisierte Eingabevalidierung mit `preConfirm`
- Konzentrieren Sie sich auf die Festnahme und Wiederherstellung für die Zugänglichkeit
- Modal-nur scroll-verschluss, der den vorherigen inline-überflow-stil der seite wiederherstellt
- Eingabe-Schlüssel sendet schnelle Eingabe
- Custom DOM-Ereignisse für die Erweiterbarkeit
- Standard CSS-Stylesheet enthalten (optional — Verwendung mit Vorlagen für die volle Kontrolle)
- Keine Laufzeit-Abhängigkeiten; CSS-Standardoption

## Installation

<a id="using-npm"></a>
### Mit npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

CommonJS-Verbraucher können `const SWN = require('senangwebs-notices')`. Das Paket bietet echte ESM- und CommonJS-Eingangspunkte. `dist/swn.js` und `dist/swn.min.js` behalten Sie den Browser global `window.SWN`. Vermächtliche CSS-Importe wie `senangwebs-notices/dist/swn.css` Sie arbeiten auch.

Für beide Modulsysteme sind TypeScript-Erklärungen enthalten:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

Import und Bau SWN während der Server-Rendering sicher ist. Anzeigemethoden ablehnen mit einem beschreibenden Fehler außerhalb eines Browsers oder früher `document.body` Es existiert. `install()` erfordert einen Browser; `destroy()` und `uninstall()` sind während der Server-Rendering sicher. Stylesheets werden explizit importiert, anstatt in die Seite injiziert.

<a id="using-a-cdn"></a>
### Verwendung eines CDN

Fügen Sie sowohl die JS als auch CSS ein (oder verwenden Sie Ihre eigenen Stile mit Vorlagen):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**Hinweis:** Die CSS ist optional. Wenn Sie benutzerdefinierte Vorlagen mit Tailwind oder Ihrem eigenen CSS verwenden, können Sie überspringen `swn.min.css`. Die Quellkarten sind als `swn.js.map` und `swn.css.map` für Debugging.

Pin CDN-URLs an die Version, die Sie bereitstellen. Diese Änderungen müssen veröffentlicht werden, bevor sie von einem CDN zur Verfügung gestellt werden; die oben genannte Version ist die aktuelle Paketversion, nicht eine Behauptung, dass unveröffentlichte Änderungen veröffentlicht werden.

<a id="quick-start"></a>
## Ein schneller Start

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

Die Installation von SWN erzeugt native Dialogfunktionen **asynchron**. Warten Sie immer auf ersetzte Dialoge: `const accepted = await window.confirm('Continue?')`. Ein Versprechen ist wahr, so dass vorhandener synchroner Code wie `if (confirm(...))` aktualisiert werden muss. `alert()` blockiert auch nicht mehr die folgenden Aussagen. Wiederholte Installation ist unempotent; die Entfernung stellt den vorher installierten SWN-Besitzer oder die ursprünglichen Funktionen wieder her, während Ersatz durch unabhängigen Code erhalten bleibt. `destroy()` schließt Benachrichtigungen, löscht aber die native Integration nicht.

<a id="usage"></a>
## Verwendung

<a id="fire--structured-result-api"></a>
### `fire()` — API für strukturierte Ergebnisse

Die `fire()`-Methode gibt immer ein `SwNResult` -Objekt zurück, wodurch alle Ergebnisse einfach zu verarbeiten sind:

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

** Ergebnis Objekt:**

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` wenn der Benutzer auf den OK-Button geklickt hat |
| `isDismissed` | `boolean` | `true` wenn Benutzer abgesagt, Escape gedrückt, überlagern geklickt, geschlossen oder der Timer abgelaufen ist |
| `value` | `any` | Bestätigte Hinweise: Eingabe- oder veränderter Wert; bestätigt: `true`• Warnungen: `undefined`. Abgelehnt: `null`; bestätigt: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### Bequemlichkeitsverfahren

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### Mitteilungen für Toast

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

Toasts unterscheiden sich von Modalen:
- Keine overlay/backdrop
- Keine Fokusfalle
- Keine Schließung der Seite
- `role="status"` + `aria-live="polite"` für Bildschirmleser
- Stecken Sie sich vertikal auf, wenn mehrere Toasts die gleiche Position teilen
- Automatisierte Entfernung mit `timer`

Die Stapel werden überall geteilt SWN In diesem Zusammenhang wird die Einführung von Modulen in Form von Inhaltsgrößen geändert. Toasts sind standardmäßig in oberem Zentrum, wenn die Instanzposition `center`; `left` und `right` Karte zu den entsprechenden oberen Ecken. Ein Toast hat keinen Standard-Timer: Versorgung `timer` - Ich will es automatisch ablehnen. Ein aktives Modal macht Hintergrundinhalte, einschließlich Toasts, bis das Modal schließt inert.

<a id="auto-dismiss-timer"></a>
### Automatisierte Abgabezeit

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

Der Timer pausiert, wenn der Benutzer über die Benachrichtigung schwebt oder den Schlüsselbordfokus in ihr bewegt, und setzt dann nach dem Verlassen wieder auf. Der erste Modalfokus pausiert den Timer nicht. Mit `timerProgressBar: true`, SWN Lieferungen a `[data-swn-timer-bar]` Element, wenn eines fehlt; fügen Sie die Standard-CSS ein oder stilen Sie dieses Element selbst.

<a id="close-button"></a>
### Schließen

Set `showCloseButton: true` um einen ×-Button anzuzeigen. Es benutzt die `[data-swn-close]` Attribut — wenn Ihre Vorlage eine hat, wird sie angezeigt; ansonsten SWN erstellt automatisch eine für keine Vorlage-Benachrichtigungen.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### HTML-Inhalte

Standardmäßig wird `body`-Text als einfacher Text (XSS-sicher) eingefügt. Setzen Sie `html: true` auf HTML:

**`html: true` ist der vertrauenswürdige Inhaltmodus.** SWN HTML nicht entweiht. Entsaugen Sie un vertrauenswürdige Inhalte, bevor Sie sie an SWN; Vorlagen und Eingabeattributkonfiguration müssen ebenfalls aus vertrauenswürdigem Anwendungscode stammen.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### Eingabetypen und Validierung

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

Unterstützt `inputType` Werte: `"text"` (Standard), `"email"`, `"password"`, `"number"`, `"textarea"`

Die Funktion `preConfirm` läuft, nachdem der Benutzer auf OK geklickt hat. Wenn ein Fehler auftritt, bleibt die Benachrichtigung offen und wird die Nachricht im Element `[data-swn-validation]` angezeigt. Gib ein Versprechen für die Asynchronisierung zurück.

Einheimische Einschränkungen (`required`, E-Mail-Format, `min`, `max`, `pattern`, usw.) sind vor `preConfirm`. Die Async-Bestätigung deaktiviert OK und unterdrückt wiederholte Einreichungen, einschließlich Enter. Die Stornierung oder Zerstörung ignoriert die späte Validierung. Zurückkehr `undefined`, synchron oder asynchron, behält den Eingangswert. Die Vorlage-Steuerungen werden ersetzt, wenn zwischen einem Eingabe- und Textbereich wechselt. Fehlermeldungen werden sichtbar und werden mit dem Eingang für die Hilfstechnologie verbunden.

<a id="queue"></a>
### Schlange

Anzeigen in Folge:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

Die ordentliche Entlassung geht weiter zum nächsten Schritt. `destroy()` stellt jede Warteschlange, die derzeit auf dieser Instanz läuft, ein, schließt ihre Benachrichtigungen sofort und lässt jede Wartschlange mit den bisher gesammelten Ergebnissen, einschließlich des abgeleiteten aktuellen Schritts, lösen. Die Instanz kann dann wieder verwendet werden. Bezeichnete Anmerkungen beenden ihren Ausgang, bevor die nächste Schlange eröffnet wird.

<a id="custom-events"></a>
### Gewohnte Veranstaltungen

SWN versendet `CustomEvent`s auf dem Bekanntmachungscontainer:

| Ereignis | Wenn |
|-------|------|
| `swn:open` | Anmerkung wird dem DOM hinzugefügt. |
| `swn:close` | Unmittelbar vor der Entfernung des DOM, nach jeder Ausgangs-Animierung |
| `swn:confirm` | Ein Versuch der Übermittlung durch OK oder Enter vor der Validierung |
| `swn:cancel` | Benutzer klickt auf Stornieren, vor Schließung |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

Ereignisse bilden sich, während der Benachrichtigungsbehälter angeschlossen ist und `{ type }` in `detail` aufbewahrt wird. `swn:confirm` beschreibt einen Vorlageversuch; verwenden Sie das gelöste Ergebnis, um festzustellen, ob die Validierung erfolgreich war. Das Display Promise wird nach dem Entfernen aktiviert. `onOpen`-Fehler schließen die Bekanntmachung ab und verwerfen ihr Versprechen. `onClose` wird nach dem Entfernen einmal ausgeführt; geworfenen Fehler werden registriert, ohne die Reinigung oder Versprechungsabwicklung zu verhindern.

<a id="custom-templates"></a>
### Maßgeschneiderte Vorlagen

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

Vorlagen müssen genau eine Spitzenstufe enthalten `[data-swn]` Ein Element. Modalvorlagen erfordern `[data-swn-ok]`• Anforderungsschablonen erfordern auch einen Eingabe- oder Textbereich mit `[data-swn-input]`. Verwenden Sie tatsächliche Tasten für keyboard-zugängliche Aktionen. Ein fehlender Selektor fällt auf die eingebaute Benachrichtigung zurück, während fehlerhafte Selektoren, nicht-Template-Ziele und ungültige Template-Strukturen vor dem Montieren abgelehnt werden. SWN wenn angefordert, fehlende Schlussknopfen, schnelle Validierungselemente und aktivierte Fortschrittsbalken hinzufügt. Bereitstellen Sie eine benutzerdefinierte Gestaltung für diese Elemente, wenn die Standard-CSS ausgelassen wird.

Custom-Templates steuern Eingabebreiten und Margen. Für ein Feld mit voller Breite in einem gepolsterten Wrapper verwenden `width: 100%` (oder Tailwind) `w-full`); SWN reserviert seine Standard-Eingabeauflagen für integrierte Anrufe.

<a id="auto-initialization-via-html-attributes"></a>
### Automatische Initialisierung über HTML-Attribute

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

**Supported Trigger Attribute:**

- `data-swn-title`: Titeltext
- `data-swn-ok-text`: OK-Taste-Text
- `data-swn-cancel-text`: Text der Schaltfläche zu stornieren
- `data-swn-template`: Vorlage-Selektor
- `data-swn-position`: Dialogposition
- `data-swn-bg-color`: Farbe der Überlagerung
- `data-swn-bg-opacity`: Überlagerungsunsicherheit
- `data-swn-bg-blur`: Überlagerung (px)
- `data-swn-z-index`: Z-index
- `data-swn-close-on-overlay-click`: `"true"` auf Überlagerungsklick zu schließen
- `data-swn-show-close-button`: `"true"` zum Anzeigen ×-Button
- `data-swn-html`: `"true"` zur Darstellung von HTML-Inhalten
- `data-swn-timer`: Automatischer Abtrieb (ms)
- `data-swn-timer-progress-bar`: `"true"` zum Anzeigen der Timerfortschrittsleiste
- `data-swn-input-type`: Eingabetyp für die Anforderung
- `data-swn-animation`: Animationskonfiguration (JSON oder Typschnur)

<a id="configuration-options"></a>
## Konfigurationsoptionen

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
### Unterstützte Positionen

`center` (Standard), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### Animationen

`fade`, `slide-up`, `slide-down`, `scale` jeder akzeptiert eine optionelle `duration` (Standard) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### Datenattribute (Vorlage)

- `data-swn`: Hauptanmeldungscontainer
- `data-swn-title`: Titelbehälter
- `data-swn-body`: Nachrichtenkörper (Einfachtext oder HTML, wenn `html: true`)
- `data-swn-buttons`: Buttonscontainer
- `data-swn-ok`: OK-Taste
- `data-swn-cancel`: Schaltfläche für die Absage
- `data-swn-input`: Eingabefeld (für Anforderung)
- `data-swn-close`: Schließenknopf (×)
- `data-swn-validation`: Validierungsfehlernachricht
- `data-swn-timer-bar`: Element der Zeitvorgangsleiste

<a id="methods"></a>
## Methoden

| Methode | Rückkehr | Beschreibung |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | Anzeige einer Warnung |
| `showConfirm(message, options?)` | `Promise<boolean>` | Anzeige eines Bestätigungsdialogs |
| `showPrompt(message, options?)` | `Promise<string\|null>` | Anzeigen Sie einen schnellen Dialog |
| `showToast(message, options?)` | `Promise<SwNResult>` | Anzeige einer Toastmeldung |
| `showNotice(message, type, options?)` | `Promise<any>` | Anzeige einer Benachrichtigung nach Typ |
| `fire(options)` | `Promise<SwNResult>` | Anzeige einer Mitteilung mit strukturiertem Ergebnis |
| `queue(steps)` | `Promise<SwNResult[]>` | Anzeigen in Folge |
| `install()` | `void` | Native Dialogfunktionen ersetzen |
| `uninstall()` | `void` | Wiederherstellen von Native-Dialogfunktionen |
| `destroy()` | `void` | Schließen Sie alle aktiven Mitteilungen und lösen Sie die noch ausstehenden Versprechen |

<a id="default-css"></a>
## Standard-CSS

Einfügen Sie `dist/swn.css` für einen einsatzbereiten Standardstil. Dies bietet den Stil für alle SWN-Elemente, einschließlich der Toast-Variante, Schließenknopf, Validierungsfehler und Timerfortschrittsleiste. Sie können einen dieser Stile übertreffen oder die CSS vollständig überspringen und Ihre eigenen Klassen mit benutzerdefinierten Vorlagen verwenden.

<a id="accessibility"></a>
## Zugänglichkeit

- **ARIA-Attribute**: Dialogcontainer haben `role="dialog"` + `aria-modal="true"`. Gebrauch von Toasts `role="status"` + `aria-live="polite"`
- **Focus trapping**: Tab und Shift+Tab-Zyklus innerhalb offener Dialoge (nicht Toasts)
- **Focus-Restauration**: Fokus kehrt zum zuvor aktiven Element bei Schließung zurück
- **Scroll-Restauration**: Modals Schließkörper scrollen; das letzte Modal, um zu schließen, stellt den vorherigen Inline-Überfluss-Stil wieder her. Toasts beeinflussen das Scrollen nicht.
- **Keyboard**: Escape schließt Dialoge; Enter sendet sofortige Eingabe
- **Etiketten**: `aria-labelledby` und `aria-describedby` Link-Titel und Körper

Nur das oberste Modal empfängt Tastatur-Eingabe, auch über mehrere Instanzen oder Modulformate hinweg. Verborgene und abgeschaltete Steuerelemente sind vom Fokus-Fahrrad ausgeschlossen. Hintergrundkarosserielemente und unteren Dialogs werden mit ihren ursprünglichen `inert`- und `aria-hidden` -Attributen, die bei Schließung wiederhergestellt werden, inert. Zusätzliche Körperelemente werden auch isoliert, während ein Modal geöffnet ist. Die Anforderung erhält einen zugänglichen Eingabenamen und gibt Validierungsfehler an. Lange Dialoge scrollen innerhalb des Ansichtsbereichs; Animationen ehren `prefers-reduced-motion`.

<a id="browser-support"></a>
## Browserunterstützung

SWN richtet sich an die beiden neuesten großen Versionen von Chrome/Edge, Firefox und Safari, einschließlich mobiler Safari. Es verwendet moderne Browser-Funktionen wie `inert`, ResizeObserver und dynamische Ansichtsport-Einheiten. `backdrop-filter` ist für Verblendungseffekte optional. Internet Explorer wird nicht unterstützt. Automatisierte Überprüfungen decken Chromium, Firefox und WebKit ab; mobile Safari- und Bildschirmleserüberprüfungen auf echtem Gerät bleiben Teil der Release-Review.

<a id="development-and-release-checks"></a>
## Entwicklungs- und Freisetzungskontrollen

Verwenden Sie für die Entwicklungswerkzeuge Node 22.22.2+ auf der Linie 22.x oder Node 24.15+ auf der 24.x-Linie.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

Die Einheitssuite umfasst den Lebenszyklus, die Validierung, die Stornierung und die Integration des Eigentums. Browserregressionen umfassen den realen Fokus, die Hintergrund-Hit-Tests, die Toast-Geometrie, schmale Bildschirme, reduzierte Bewegung, die ESM-Integration und automatisierte Zugänglichkeitsprüfungen. Bei der Packageprüfung wird ein Npm-Tarrball extrahiert und die SSR überprüft. ESM/CommonJS, CSS-Exporte, vergangene Bündel und Typescript-Verbrauch. `npm pack` und `npm publish` die Verteilung durch `prepack`; `dist/` bleibt verfolgt. CI führt die Freisetzungskontrollen in Knoten 22 und 24 durch und verweigert den Verteilungsdrift und high/critical Abhängigkeitsberatungen. Das Veröffentlichen ist eine separate Aufrechterhaltungsaktion nach der Auswahl der Release-Version und dem Aktualisieren von festgelegten CDN-Beispielen.

<a id="contributing"></a>
## Mitwirkung

Beiträge sind willkommen! Bitte fühlen Sie sich frei, einen Rücktrittsantrag einzureichen.

<a id="license"></a>
## Lizenz

MIT-Lizenz — siehe die Datei [LICENSE.md](LICENSE.md) für Details.
