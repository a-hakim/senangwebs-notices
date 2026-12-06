# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

SenangWebs Notices (SWN) é uma biblioteca JavaScript leve que substitui os diálogos nativos do navegador (alerta, confirmação, prompt) com notificações personalizáveis de aparência moderna. Ele fornece uma maneira flexível de criar diálogos modais elegantes, brindes e pedidos com várias opções de posicionamento, animações e um design baseado em modelos.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Características

- Substitua os diálogos nativos do navegador (alerta, confirmação, prompt) por alternativas personalizáveis
- **Notificações de toast** — Toasts não bloqueados, auto-desmissos, empilháveis
- **`fire()` API** — Objetos de resultado estruturados em estilo SweetAlert2
- **`queue()`** — Anúncios de exibição sequencialmente
- Opções de posicionamento múltiplas (centro, cima, fundo, cantos, etc.)
- Apoio ao efeito de fundo borroso
- Colores e opacidade de revestimento personalizáveis
- Personalização baseada em modelo — você traz o HTML, SWN traz o comportamento
- Apoio à async/await baseado em promessas
- Tempo de descartamento automático com barra de progresso opcional
- Suporte do botão fechado (x)
- Renderado de conteúdo HTML
- Tipos de entrada: texto, e-mail, senha, número, área de texto
- Validação de entrada de sincronização com `preConfirm`
- A captura e restauração focalizadas para a acessibilidade
- Bloqueio de rolagem apenas para modais que restaura o estilo anterior de transbordamento de linha da página
- A chave de inserção envia entrada imediata
- Eventos DOM personalizados para extensão
- Incluído folha de estilo CSS padrão (opcional — uso com modelos para controle completo)
- Sem dependências de tempo de execução; CSS padrão opcional

<a id="installation"></a>
## Instalação

<a id="using-npm"></a>
### Usando npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

Os consumidores podem utilizar o CommonJS `const SWN = require('senangwebs-notices')`. O pacote fornece pontos de entrada reais para o MSE e o CommonJS, enquanto `dist/swn.js` e `dist/swn.min.js` manter o navegador global `window.SWN`. Importações legais de CSS, tais como `senangwebs-notices/dist/swn.css` Também trabalha.

As declarações de TypeScript são incluídas para ambos os sistemas de módulos:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

Importação e construção SWN durante o renderizado do servidor é seguro. Métodos de exibição rejeitam com um erro descritivo fora de um navegador ou antes `document.body` Não existe. `install()` Requer um navegador; `destroy()` e `uninstall()` são seguros durante a renderização do servidor. As folhas de estilo são explicitamente importadas em vez de injetadas na página.

<a id="using-a-cdn"></a>
### Usando um CDN

Incluir os JS e CSS (ou usar seus próprios estilos com modelos):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**Nota:** O CSS é opcional. Se você usar modelos personalizados com Tailwind ou seu próprio CSS, você pode pular `swn.min.css`. Os mapas de origem estão disponíveis como: `swn.js.map` e `swn.css.map` para depuração.

Pin URLs CDN para a versão que você implementa. Estas alterações no repositório devem ser divulgadas antes de se tornarem disponíveis em um CDN; a versão acima é a versão atual do pacote, não uma alegação de que as alterações inéditas são publicadas.

<a id="quick-start"></a>
## Começo rápido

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

A instalação do SWN faz com que as funções de diálogo nativas **asynchronous**. Esperar sempre os diálogos substituídos: `const accepted = await window.confirm('Continue?')`. Uma promessa é verdadeira, por isso o código sincrônico existente como `if (confirm(...))` deve ser atualizado. O `alert()` também deixa de bloquear as seguintes declarações. A instalação repetida é impotente; a desinstalação restaura o proprietário ou as funções originais SWN instalados anteriormente, preservando as substituições feitas por código não relacionado. O `destroy()` fecha os avisos, mas não desinstala a integração nativa.

<a id="usage"></a>
## Utilização

<a id="fire--structured-result-api"></a>
### `fire()` — API de resultados estruturados

O método `fire()` sempre retorna um objeto `SwNResult`, facilitando o tratamento de todos os resultados:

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

** Resultado Objeto:**

| Campo | Tipo | Descrição |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` se o usuário clicar no botão OK |
| `isDismissed` | `boolean` | `true` Se o usuário cancelar, pressionar Escape, clicar sobrelaçamento, fechar ou expirar o tempo |
| `value` | `any` | Indicações confirmadas: valor de entrada ou transformado; confirma: `true`Alertas: `undefined`. Instruções descartadas: `null`Confirma: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### Métodos de conveniência

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### Notificações de brindes

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

Os brindes diferem dos modais:
- Não overlay/backdrop
- Sem armadilha de foco
- Sem bloqueio de rolagem de página
- `role="status"` + `aria-live="polite"` para leitores de tela
- Apilação vertical quando vários brindes compartilham a mesma posição
- Descarga automática com `timer`

As pilhas são divididas SWN Instanças e formatos de módulos carregados e refluxo quando os tamanhos do conteúdo mudam. Toasts padrão para centro superior quando a posição da instância é `center`; `left` e `right` Mapa para os cantos superiores correspondentes. Um toast não tem temporizador padrão: fornecimento `timer` Para o descartar automaticamente. Um modal ativo torna o conteúdo de fundo, incluindo brindes, inerte até que o modal feche.

<a id="auto-dismiss-timer"></a>
### Término automático

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

O temporizador faz uma pausa quando o usuário balança sobre o aviso ou move o foco do teclado dentro dele, e retoma depois de sair. O foco modal inicial não pausa o temporizador. Com `timerProgressBar: true`, SWN Fornecedores a `[data-swn-timer-bar]` elemento se um está faltando; inclua o CSS padrão ou estilo este elemento você mesmo.

<a id="close-button"></a>
### Fechar o botão

Set `showCloseButton: true` Para mostrar um botão ×. Utiliza o `[data-swn-close]` atributo — se o seu modelo tem um, ele será mostrado; caso contrário SWN cria automaticamente uma para notificações que não sejam de modelo.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### Conteúdo HTML

Por padrão, o texto `body` é inserido como texto simples (seguro XSS). Configure `html: true` para render HTML:

**`html: true` é o modo de conteúdo de confiança.** SWN não desinfecta o HTML. Desinfectar conteúdo não confiável antes de passá-lo para SWN; os modelos e a configuração dos atributos de entrada devem também ser provenientes de código de aplicação confiável.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### Tipos de entrada e validação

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

Apoio `inputType` Valores: `"text"` (default), `"email"`, `"password"`, `"number"`, `"textarea"`

A função `preConfirm` é executada após o usuário clicar em OK. No caso de um erro, o aviso permanece aberto e a mensagem é exibida no elemento `[data-swn-validation]`. Retorna uma Promessa para validação de sincronização.

Constrangimentos nativos (`required`, formato de e-mail, `min`, `max`, `pattern`, etc.) são verificados antes `preConfirm`. A validação de sincronização desativa o OK e suprime as submissões repetidas, incluindo o Enter. O cancelamento ou a destruição ignoram a conclusão tardia da validação. Retorno `undefined`, de forma sincrónica ou assíncrona, mantém o valor de entrada. Os controles de modelo são substituídos ao alternar entre uma entrada e uma área de texto. As mensagens de erro tornam-se visíveis e estão associadas à entrada para a tecnologia assistiva.

<a id="queue"></a>
### Cotação

Anúncios de exibição sequencialmente:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

A demissão ordinária continua para o próximo passo. A `destroy()` interrompe todas as filas atualmente executadas nessa instância, fecha imediatamente os seus avisos e permite que cada fila Promete resolver com os resultados coletados até agora, incluindo a etapa atual descartada. A instância pode então ser reutilizada. Os avisos animados terminam a sua saída antes da abertura do próximo aviso de fila.

<a id="custom-events"></a>
### Eventos personalizados

O SWN envia os `CustomEvent`s no recipiente de aviso:

| Evento | Quando |
|-------|------|
| `swn:open` | É adicionado o aviso ao DOM |
| `swn:close` | Imediatamente antes da remoção do DOM, após qualquer animação de saída |
| `swn:confirm` | Uma tentativa de submissão através de OK ou Enter, antes da validação |
| `swn:cancel` | Cliques do usuário Cancelar, antes do fechamento |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

Eventos burbulha enquanto o recipiente de aviso está ligado e retém `{ type }` em `detail`. O `swn:confirm` descreve uma tentativa de submissão; use o resultado resolvido para determinar se a validação foi bem sucedida. A tela Promessa se instala após a remoção. Erros `onOpen` encerram o aviso e rejeitam a sua promessa. O `onClose` é executado uma vez após a remoção; os erros lançados são registados sem impedir a limpeza ou a liquidação da promessa.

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

Os modelos devem conter exatamente um nível superior `[data-swn]` elemento. Modelos móveis exigem `[data-swn-ok]`• os modelos de prompt também exigem uma entrada ou área de texto com `[data-swn-input]`. Use botões reais para ações acessíveis ao teclado. Um selector faltante retorna ao aviso embutido, enquanto selectores mal formados, alvos não-template e estruturas de modelo inválidas rejeitam antes da montagem. SWN Adiciona os botões de fechamento faltantes quando solicitado, elementos de validação imediatos e barras de progresso habilitadas. Fornecer estilo personalizado para esses elementos se omitir o CSS padrão.

Os modelos personalizados controlam as larguras e margens de entrada. Para um campo de largura completa dentro de uma embalagem empolhada, utilizar `width: 100%` (ou Tailwind) `w-full`); SWN reserva as suas entradas padrão para as instruções embutidas.

<a id="auto-initialization-via-html-attributes"></a>
### Inicialização automática através de atributos HTML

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

**Atributos de desencadeamento suportados:**

- `data-swn-title`: Texto do título
- `data-swn-ok-text`: texto do botão OK
- `data-swn-cancel-text`: Cancelar o botão
- `data-swn-template`: Selector de modelo
- `data-swn-position`: posição de diálogo
- `data-swn-bg-color`: cor de sobreposição
- `data-swn-bg-opacity`: opacidade de revestimento
- `data-swn-bg-blur`: Desfoque de sobreposição (px)
- `data-swn-z-index`: índice Z
- `data-swn-close-on-overlay-click`: `"true"` para fechar no clique de sobreposição
- `data-swn-show-close-button`: `"true"` para exibir × botão
- `data-swn-html`: `"true"` para render conteúdo HTML
- `data-swn-timer`: Tempo de descartamento automático (ms)
- `data-swn-timer-progress-bar`: `"true"` para exibir a barra de progresso do temporizador
- `data-swn-input-type`: Tipo de entrada para o prompt
- `data-swn-animation`: Configuração de animação (JSON ou string de tipo)

<a id="configuration-options"></a>
## Opções de configuração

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
### Posições apoiadas

`center` (default), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

<a id="animations"></a>
### Animações

`fade`, `slide-up`, `slide-down`, `scale` cada um aceita uma opção `duration` (default) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### Atributos de dados (Template)

- `data-swn`: Container principal de aviso
- `data-swn-title`: Container de título
- `data-swn-body`: Corpo de mensagem (texto plano ou HTML se `html: true`)
- `data-swn-buttons`: recipiente de botões
- `data-swn-ok`: botão OK
- `data-swn-cancel`: botão de cancelamento
- `data-swn-input`: Campo de entrada (para instrução)
- `data-swn-close`: botão de fechamento (×)
- `data-swn-validation`: Mensagem de erro de validação
- `data-swn-timer-bar`: Elementos da barra de progresso do cronógrafo

<a id="methods"></a>
## Métodos

| Método | Retorno | Descrição |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | Mostrar um alerta |
| `showConfirm(message, options?)` | `Promise<boolean>` | Exibir um diálogo de confirmação |
| `showPrompt(message, options?)` | `Promise<string\|null>` | Exibir um diálogo rápido |
| `showToast(message, options?)` | `Promise<SwNResult>` | Visualizar uma notificação de brindes |
| `showNotice(message, type, options?)` | `Promise<any>` | Exibir um aviso por tipo |
| `fire(options)` | `Promise<SwNResult>` | Exibir um aviso com resultado estruturado |
| `queue(steps)` | `Promise<SwNResult[]>` | Anúncios de exibição em sequência |
| `install()` | `void` | Substituir as funções de diálogo nativas |
| `uninstall()` | `void` | Restaurar funções de diálogo nativas |
| `destroy()` | `void` | Fechar todos os avisos ativos e resolver as promessas pendentes |

<a id="default-css"></a>
## CSS padrão

Incluir o `dist/swn.css` para um estilo padrão pronto para uso. Isso fornece estilo para todos os elementos SWN, incluindo a variante de toast, botão de fechamento, erros de validação e barra de progresso do temporizador. Você pode anular qualquer um desses estilos ou ignorar o CSS inteiramente e usar suas próprias classes com modelos personalizados.

<a id="accessibility"></a>
## Accessibilidade

- **Atributos ARIA**Os contêineres de diálogo têm: `role="dialog"` + `aria-modal="true"`. Utilização de brindes `role="status"` + `aria-live="polite"`
- **Focus trapping**: Ciclo Tab e Shift+Tab dentro de diálogos abertos (não brindes)
- **Focus restore**: O foco retorna ao elemento anteriormente ativo no fechamento
- **Scroll restauração**: Modals bloqueiam o rolamento do corpo; o último modal para fechar restaura o estilo anterior de transbordamento em linha. Os brindes não afetam o rolamento.
- **Keyboard**: Escape fecha os diálogos; Enter envia entrada imediata
- **Etiquetas**: `aria-labelledby` e `aria-describedby` título e corpo do link

Apenas o módulo superior recebe a entrada do teclado, mesmo em múltiplas instâncias ou formatos de módulos. Os controles ocultos e desactivados são excluídos do ciclo de foco. Os elementos do corpo de fundo e os diálogos inferiores tornam-se inertes com seus atributos originais `inert` e `aria-hidden` restaurados no fechamento. Os elementos do corpo adicionados também são isolados enquanto um modal está aberto. As instruções recebem um nome de entrada acessível e anunciam erros de validação. Longos diálogos rolam dentro do ponto de vista; animações honram o `prefers-reduced-motion`.

<a id="browser-support"></a>
## Suporte de navegador

O SWN visa as duas últimas versões principais do Chrome/Edge, o Firefox e o Safari, incluindo o Safari móvel. Ele usa recursos modernos do navegador, incluindo `inert`, ResizeObserver e unidades de vista dinâmicas. O `backdrop-filter` é opcional para efeitos de borboleta. O Internet Explorer não é suportado. As verificações automatizadas cobrem Chromium, Firefox e WebKit; Safari móvel de dispositivo real e verificações de leitor de tela continuam a fazer parte da revisão de lançamento.

<a id="development-and-release-checks"></a>
## Verificações de desenvolvimento e de liberação

Use Node 22.22.2+ na linha 22.x, ou Node 24.15+ na linha 24.x, para as ferramentas de desenvolvimento.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

O conjunto de unidades abrange o ciclo de vida, a validação, o cancelamento e a integração. As regressões do navegador cobrem foco real, testes de impacto de fundo, geometria de toast, telas estreitas, movimento reduzido, integração ESM e verificações de acessibilidade automatizadas. A verificação do pacote extrai um tarball npm e verifica o SSR, ESM/CommonJS, exportações de CSS, bundles legacy e consumo de TypeScript. `npm pack` e `npm publish` Reconstruir a distribuição através `prepack`; `dist/` permanece rastreado. A CI realiza os controles de liberação nos nós 22 e 24 e rejeita a deriva de distribuição e high/critical Conselhos de dependência. A publicação é uma ação de manutenção separada após a escolha da versão de lançamento e atualização de exemplos de CDN afixados.

<a id="contributing"></a>
## Contribuição

As contribuições são bem-vindas! Por favor, sinta-se à vontade para apresentar um pedido de retirada.

<a id="license"></a>
## Licença

Licença MIT — ver o arquivo [LICENSE.md](LICENSE.md) para detalhes.
