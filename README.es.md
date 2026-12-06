# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

SenangWebs Notices (SWN) es una librería de JavaScript ligera que reemplaza los diálogos nativos del navegador (alerta, confirmación, solicitud) con notificaciones personalizables de aspecto moderno. Proporciona una forma flexible de crear estilosos diálogos modales, brindis y instrucciones con varias opciones de posicionamiento, animaciones y un diseño basado en plantillas.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Características

- Reemplazar los diálogos nativos del navegador (alerta, confirmación, pedido) con alternativas personalizables
- **Notificaciones de toast** — Toasts no bloqueados, descartados automáticamente y apilables
- **`fire()` API** — Objetos de resultado estructurados en el estilo SweetAlert2
- **`queue()`** — avisos de visualización secuencialmente
- Opciones de posicionamiento múltiples (centro, arriba, abajo, esquinas, etc.)
- Soporte de efecto de difusión de fondo
- Colores y opacidad de superposición personalizables
- Personalización basada en plantillas — usted trae el HTML, SWN trae el comportamiento
- Apoyo async/await basado en la promesa
- Timer de descarga automática con barra de progreso opcional
- Soporte de botón cerrado (×)
- Renderado de contenido HTML
- Tipos de entrada: texto, correo electrónico, contraseña, número, área de texto
- Validación de entrada sincronizada con `preConfirm`
- Entrapeamiento y restauración de enfoque para la accesibilidad
- Bloqueo de desplazamiento solo en modales que restaura el estilo anterior de desbordamiento en línea de la página
- La clave de entrada envía la entrada inmediata
- Eventos DOM personalizados para la extensibilidad
- Incluye la hoja de estilo CSS por defecto (opcional — uso con plantillas para el control completo)
- No hay dependencias de tiempo de ejecución; CSS predeterminado opcional

<a id="installation"></a>
## Instalación

<a id="using-npm"></a>
### Utilizando npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

Los consumidores de CommonJS pueden utilizar `const SWN = require('senangwebs-notices')`. El paquete proporciona puntos de entrada reales del MSE y del CommonJS, mientras que `dist/swn.js` y `dist/swn.min.js` mantener el navegador global `window.SWN`. Importes de CSS heredados como `senangwebs-notices/dist/swn.css` también trabajar.

Las declaraciones de TypeScript se incluyen para ambos sistemas de módulos:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

Importar y construir SWN durante el renderizado del servidor es seguro. Los métodos de visualización rechazan con un error descriptivo fuera de un navegador o antes `document.body` existe. `install()` requiere un navegador; `destroy()` y `uninstall()` están seguros durante el renderizado del servidor. Las hojas de estilo se importan explícitamente en lugar de inyectarse en la página.

<a id="using-a-cdn"></a>
### El uso de un CDN

Incluya tanto el JS como CSS (o use sus propios estilos con plantillas):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**Nota:** El CSS es opcional. Si usas plantillas personalizadas con Tailwind o tu propio CSS, puedes saltar `swn.min.css`. Los mapas de origen están disponibles como `swn.js.map` y `swn.css.map` para la depuración.

Pinta las URL de CDN a la versión que despliega. Estos cambios en el repositorio deben publicarse antes de que estén disponibles desde un CDN; la versión anterior es la versión actual del paquete, no una afirmación de que se publiquen cambios inéditos.

<a id="quick-start"></a>
## Un comienzo rápido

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

La instalación de SWN hace que las funciones de diálogo nativas **asynchronous**. Siempre espere los diálogos reemplazados: `const accepted = await window.confirm('Continue?')`. Una promesa es verdadera, por lo que el código sincrónico existente como `if (confirm(...))` debe ser actualizado. `alert()` también deja de bloquear las siguientes declaraciones. La instalación repetida es impotente; la desinstalación restaura el propietario o las funciones originales SWN instaladas anteriormente, mientras se conservan las sustituciones realizadas por código no relacionado. `destroy()` cierra los avisos pero no desinstala la integración nativa.

<a id="usage"></a>
## Utilización

<a id="fire--structured-result-api"></a>
### `fire()`  API de resultados estructurados

El método `fire()` siempre devuelve un objeto `SwNResult`, lo que facilita el manejo de todos los resultados:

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

**Resultado Objeto:**

| El campo | Tipo | Descripción |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` si el usuario ha hecho clic en el botón OK |
| `isDismissed` | `boolean` | `true` si el usuario cancela, pulsa Escape, hace clic en superposición, cierra o el temporizador expira |
| `value` | `any` | Indicaciones confirmadas: valor de entrada o transformado; confirma: `true`• alertas: `undefined`. Las instrucciones rechazadas: `null`Confirma: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### Métodos de conveniencia

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### Notificaciones de tostadas

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

Los brindes difieren de los modales:
- No overlay/backdrop
- No hay trampa de enfoque
- Sin bloqueo de desplazamiento de página
- `role="status"` + `aria-live="polite"` para lectores de pantalla
- Se apilará verticalmente cuando varios brindis comparten la misma posición
- Descarga automática con `timer`

Las pilas se comparten entre SWN las instancias y formatos de módulos cargados, y el reflujo cuando los tamaños del contenido cambian. Brindis por defecto al centro superior cuando la posición de la instancia es `center`; `left` y `right` mapa a las esquinas superiores correspondientes. Un brindis no tiene temporizador predeterminado: suministro `timer` para descartarlo automáticamente. Un modal activo hace que el contenido de fondo, incluidos los brindes, sea inerte hasta que el modal se cierra.

<a id="auto-dismiss-timer"></a>
### Timer de descarga automática

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

El temporizador se detiene cuando el usuario cuelga sobre el aviso o mueve el foco del teclado dentro de él, y luego se reanuda después de salir. El enfoque modal inicial no detiene el temporizador. Con `timerProgressBar: true`, SWN suministro a `[data-swn-timer-bar]` elemento si falta uno; incluya el CSS predeterminado o estilo este elemento usted mismo.

<a id="close-button"></a>
### El botón cerrado

Conjunto `showCloseButton: true` para mostrar un botón ×. Se utiliza el `[data-swn-close]` atributo — si su plantilla tiene uno, se mostrará; de lo contrario SWN crea una automáticamente para notificaciones no de plantilla.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### Contenido HTML

Por defecto, el texto `body` se inserta como texto plano (XSS-seguro). Configurar `html: true` para renderizar HTML:

**`html: true` es el modo de contenido de confianza.** SWN no desinfecta el HTML. Desinfectar el contenido no confiable antes de pasarlo a SWN; las plantillas y la configuración de los atributos de entrada también deben provenir de código de aplicación confiable.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### Tipo de entrada y validación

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

Consiguió `inputType` valores: `"text"` (por defecto), `"email"`, `"password"`, `"number"`, `"textarea"`

La función `preConfirm` se ejecuta después de que el usuario haga clic en OK. Si se produce un error, el aviso permanece abierto y el mensaje se muestra en el elemento `[data-swn-validation]`. Regresa una promesa para la validación de asíncrono.

Las restricciones nativas (`required`, formato de correo electrónico, `min`, `max`, `pattern`, etc.) se comprueban antes `preConfirm`. La validación de sincronización desactiva OK y suprime las presentaciones repetidas, incluyendo Enter. La cancelación o destrucción ignoran las finalizaciones tardías de la validación. Regreso `undefined`, de forma sincrónica o asíncrona, retiene el valor de entrada. Los controles de plantilla se reemplazan al cambiar entre una entrada y un área de texto. Los mensajes de error se vuelven visibles y se asocian con la entrada para la tecnología de asistencia.

<a id="queue"></a>
### Cuadra

Notificaciones de visualización secuencialmente:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

El despido ordinario continúa hasta el siguiente paso. `destroy()` detiene todas las colas que se ejecutan actualmente en esa instancia, cierra sus avisos inmediatamente y deja que cada cola Promesa resuelva con los resultados recogidos hasta ahora, incluido el paso actual descartado. La instancia se puede reutilizar. Los avisos animados terminan su salida antes de que se abra el siguiente aviso en cola.

<a id="custom-events"></a>
### Eventos personalizados

SWN envía `CustomEvent`s en el contenedor de notificación:

| Evento | ¿Cuándo? |
|-------|------|
| `swn:open` | Se añade la notificación a la DOM |
| `swn:close` | Inmediatamente antes de la eliminación del DOM, después de cualquier animación de salida |
| `swn:confirm` | Un intento de envío a través de OK o Enter, antes de la validación |
| `swn:cancel` | Cliques del usuario Cancela, antes de cerrar |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

Se produce una burbuja mientras el contenedor de aviso está conectado y se mantiene `{ type }` en `detail`. `swn:confirm` describe un intento de presentación; utilice el resultado resuelto para determinar si la validación tuvo éxito. La pantalla Promesa se instala después de su eliminación. Erros `onOpen` cierran el aviso y rechazan su promesa. `onClose` se ejecuta una vez después de la eliminación; los errores arrojados se registran sin impedir la limpieza o la liquidación Promesa.

<a id="custom-templates"></a>
### Modelos personalizados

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

Las plantillas deben contener exactamente un nivel superior `[data-swn]` elemento. Las plantillas módiles exigen `[data-swn-ok]`• las plantillas de solicitud también requieren una entrada o un área de texto con `[data-swn-input]`. Utilice botones reales para acciones accesibles en teclado. Un selector faltante vuelve al aviso incorporado, mientras que selectores malformados, objetivos no de plantilla y estructuras de plantilla invalidas se rechazan antes de montar. SWN añade los botones de cierre faltantes cuando se solicite, elementos de validación urgentes y barras de progreso activadas. Proporcione un estilo personalizado para estos elementos si omite el CSS predeterminado.

Las plantillas personalizadas controlan los anchos y márgenes de entrada. Para un campo de ancho completo dentro de una envoltura acolchada, utilizar `width: 100%` (o Viento de cola) `w-full`); SWN reserva sus insertos de entrada predeterminados para las instrucciones incorporadas.

<a id="auto-initialization-via-html-attributes"></a>
### Inicialización automática a través de atributos HTML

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

** Atributos de desencadenante soportados:**

- `data-swn-title`: texto del título
- `data-swn-ok-text`: texto del botón OK
- `data-swn-cancel-text`: texto del botón de cancelación
- `data-swn-template`: Selector de plantillas
- `data-swn-position`: posición de diálogo
- `data-swn-bg-color`: color de superposición
- `data-swn-bg-opacity`: opacidad de superposición
- `data-swn-bg-blur`: Desdibujo de superposición (px)
- `data-swn-z-index`: índice Z
- `data-swn-close-on-overlay-click`: `"true"` para cerrar en el clic de superposición
- `data-swn-show-close-button`: `"true"` para mostrar el botón ×
- `data-swn-html`: `"true"` para renderizar el contenido de HTML
- `data-swn-timer`: Tiempo de descarga automática (ms)
- `data-swn-timer-progress-bar`: `"true"` para mostrar la barra de progreso del cronómetro
- `data-swn-input-type`: Tipo de entrada para la solicitud
- `data-swn-animation`: Configuración de animación (JSON o cadena de tipo)

<a id="configuration-options"></a>
## Opciones de configuración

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
### Posiciones apoyadas

`center` (por defecto), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### Animaciones

`fade`, `slide-up`, `slide-down`, `scale` cada uno acepta una opción `duration` (por defecto) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### Atributos de datos (plantilla)

- `data-swn`: Contenedor principal de notificación
- `data-swn-title`: Contenedor de título
- `data-swn-body`: Cuerpo de mensaje (texto plano o HTML si `html: true`)
- `data-swn-buttons`: Contenedor de botones
- `data-swn-ok`: botón OK
- `data-swn-cancel`: botón de cancelación
- `data-swn-input`: Campo de entrada (para la solicitud)
- `data-swn-close`: botón de cierre (×)
- `data-swn-validation`: Mensaje de error de validación
- `data-swn-timer-bar`: elemento de la barra de progreso del cronómetro

<a id="methods"></a>
## Métodos

| Método | Las devoluciones | Descripción |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | Muestre una alerta |
| `showConfirm(message, options?)` | `Promise<boolean>` | Muestre un diálogo de confirmación |
| `showPrompt(message, options?)` | `Promise<string\|null>` | Muestre un diálogo rápido |
| `showToast(message, options?)` | `Promise<SwNResult>` | Muestre una notificación de brindis |
| `showNotice(message, type, options?)` | `Promise<any>` | Muestre un aviso por tipo |
| `fire(options)` | `Promise<SwNResult>` | Muestre un aviso con resultado estructurado |
| `queue(steps)` | `Promise<SwNResult[]>` | Notificaciones de visualización secuencialmente |
| `install()` | `void` | Reemplazar las funciones de diálogo nativas |
| `uninstall()` | `void` | Restaurar las funciones de diálogo nativas |
| `destroy()` | `void` | Cierre todos los avisos activos y resuelva las promesas pendientes |

<a id="default-css"></a>
## CSS por defecto

Incluya `dist/swn.css` para un estilo predeterminado listo para usar. Esto proporciona un estilo para todos los elementos de SWN, incluida la variante de tostada, el botón de cierre, errores de validación y la barra de progreso del temporizador. Puedes ignorar cualquiera de estos estilos o saltarte el CSS por completo y usar tus propias clases con plantillas personalizadas.

<a id="accessibility"></a>
## Accesividad

- **Los atributos ARIA**Los contenedores de diálogo tienen: `role="dialog"` + `aria-modal="true"`. Uso de brindes `role="status"` + `aria-live="polite"`
- **Focus trapping**: Ciclo Tab y Shift+Tab dentro de los diálogos abiertos (no tostadas)
- **Focus restauración**: El foco vuelve al elemento previamente activo en el momento de cerrar
- **Scroll restauración**: Los módulos bloquean el desplazamiento del cuerpo; el último módulo para cerrar restaura el estilo anterior de desbordamiento en línea. Los brindes no afectan al desplazamiento.
- **Keyboard**: Escape cierra los diálogos; Entrar envía entradas rápidas
- **Etiquetas**: `aria-labelledby` y `aria-describedby` título y cuerpo del enlace

Sólo el módulo superior recibe la entrada del teclado, incluso en múltiples instancias o formatos de módulos. Los controles ocultos y desactivados están excluidos de la bicicleta de enfoque. Los elementos del cuerpo de fondo y los diálogos inferiores se vuelven inertes con sus atributos originales `inert` y `aria-hidden` restaurados al cierre. Los elementos adicionales del cuerpo también se aislan mientras una modalidad está abierta. Las instrucciones reciben un nombre de entrada accesible y anuncian errores de validación. Los diálogos largos se desplazan dentro del puerto de vista; las animaciones honran a `prefers-reduced-motion`.

<a id="browser-support"></a>
## Soporte para el navegador

SWN se dirige a las dos últimas versiones principales de Chrome/Edge, Firefox y Safari, incluido Safari móvil. Utiliza las características modernas del navegador, incluyendo `inert`, ResizeObserver y unidades dinámicas de puerto de vista. `backdrop-filter` es opcional para los efectos de desdibujo. Internet Explorer no es compatible. Las comprobaciones automáticas cubren Chromium, Firefox y WebKit; Safari móvil de dispositivo real y las comprobaciones del lector de pantalla siguen siendo parte de la revisión de lanzamiento.

<a id="development-and-release-checks"></a>
## Control de desarrollo y liberación

Utilice Node 22.22.2+ en la línea 22.x, o Node 24.15+ en la linea 24.x, para las herramientas de desarrollo.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

El conjunto de unidades cubre el ciclo de vida, la validación, la cancelación y la propiedad de integración. Las regresiones del navegador cubren el enfoque real, las pruebas de impacto en telón de fondo, la geometría de tostadas, las pantallas estrechas, el movimiento reducido, la integración de ESM y las comprobaciones automatizadas de accesibilidad. La verificación del paquete extrae una tarbola npm y verifica la RSS, ESM/CommonJS, exportaciones de CSS, paquetes heredados y consumo de TypeScript. `npm pack` y `npm publish` reconstruir la distribución a través `prepack`; `dist/` permanece rastreado. CI realiza los controles de liberación en los nodos 22 y 24 y rechaza la deriva de distribución y high/critical consejos de dependencia. La publicación es una acción de mantenimiento separada después de elegir la versión de lanzamiento y actualizar ejemplos de CDN fijados.

<a id="contributing"></a>
## Contribución

¡Las contribuciones son bienvenidas! Por favor, siéntase libre de presentar una solicitud de retirada.

<a id="license"></a>
## Licencia

Licencia MIT 0000 ver el archivo [LICENSE.md](LICENSE.md) para más detalles.
