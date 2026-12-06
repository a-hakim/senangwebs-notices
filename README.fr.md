# SenangWebs Notices (SWN)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

SenangWebs Notices (SWN) est une bibliothèque JavaScript légère qui remplace les dialogues natifs du navigateur (alerte, confirmation, prompt) par des notifications personnalisables et modernes. Il offre un moyen flexible de créer des dialogues modaux élégants, des toasts et des invites avec diverses options de positionnement, des animations et une conception basée sur un modèle.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Caractéristiques

- Remplacer les dialogues natifs du navigateur (alerte, confirmation, prompt) par des alternatives personnalisables
- **Notifications de toast** — toasts non bloqués, rejetés automatiquement, empilés
- **`fire()` API** — Objets de résultat structurés de style SweetAlert2
- **`queue()`** — avis d'affichage en séquence
- Options de positionnement multiples (centre, haut, bas, coins, etc.)
- Appui à l'effet flou de fond
- Couleurs et opacité de revêtement personnalisables
- La personnalisation basée sur des modèles  vous apportez le HTML, SWN apporte le comportement
- Un soutien async/await basé sur la promesse
- Températeur de démarrage automatique avec barre d'avancement facultative
- Appui du bouton fermé (×)
- Rendering du contenu HTML
- Types d'entrée: texte, courrier électronique, mot de passe, numéro, zone texte
- Validation des entrées de synchronisation avec `preConfirm`
- La mise en pièces et le rétablissement de l'accessibilité
- Blocage du défilement en mode unique qui restaure le style de débordement en ligne précédent de la page
- Entrer la clé envoie une entrée rapide
- Événements DOM personnalisés pour l'extension
- Fiche de style CSS par défaut incluse (optionnelle — utilisation avec des modèles pour un contrôle complet)
- Aucune dépendance à l'heure d'exécution; CSS par défaut optionnel

## Installation

<a id="using-npm"></a>
### En utilisant npm

```bash
npm install senangwebs-notices
```

```javascript
import SWN from 'senangwebs-notices';
import 'senangwebs-notices/style.css'; // optional default styles

const notices = new SWN();
await notices.show('Hello!');
```

Les consommateurs peuvent utiliser CommonJS `const SWN = require('senangwebs-notices')`. Le paquet fournit de vrais points d'entrée du MES et du CommonJS, tandis que `dist/swn.js` et `dist/swn.min.js` conserver le navigateur global `window.SWN`. Les importations de CSS héritées telles que `senangwebs-notices/dist/swn.css` Il y a aussi du travail.

Les déclarations TypeScript sont incluses pour les deux systèmes de modules:

```typescript
import SWN from 'senangwebs-notices';

const options: SWN.Options<number> = {
  inputType: 'number',
  preConfirm: value => Number(value),
};
const notices = new SWN();
const result = await notices.fire<number>({ ...options, type: 'prompt', body: 'Enter a number' });
```

Importation et construction SWN pendant le rendu du serveur est sécurisé. Les méthodes d'affichage refusent avec une erreur descriptive en dehors d'un navigateur ou avant `document.body` Il existe. `install()` nécessite un navigateur; `destroy()` et `uninstall()` sont sûres pendant le rendu du serveur. Les feuilles de style sont explicitement importées plutôt que injectées dans la page.

<a id="using-a-cdn"></a>
### En utilisant un CDN

Incluez à la fois le JS et le CSS (ou utilisez vos propres styles avec des modèles):

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.css">
<script src="https://unpkg.com/senangwebs-notices@2.0.2/dist/swn.min.js"></script>
```

**Note:** Le CSS est facultatif. Si vous utilisez des modèles personnalisés avec Tailwind ou votre propre CSS, vous pouvez sauter `swn.min.css`. Les cartes sources sont disponibles sous la forme de `swn.js.map` et `swn.css.map` pour le débogage.

Pin URL CDN à la version que vous déployez. Ces modifications du référentiel doivent être publiées avant qu'elles ne deviennent disponibles à partir d'un CDN; la version ci-dessus est la version actuelle du paquet, et non une affirmation selon laquelle des modifications non publiées sont publiées.

<a id="quick-start"></a>
## Un début rapide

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

L'installation de SWN rend les fonctions de dialogue natives **asynchronous**. Attendez toujours les dialogues remplacés: `const accepted = await window.confirm('Continue?')`. Une promesse est vraie, donc le code synchrone existant tel que `if (confirm(...))` doit être mis à jour. `alert()` cesse également de bloquer les déclarations suivantes. L'installation répétée n'est pas possible; la désinstallation restaure le propriétaire ou les fonctions originales précédemment installés de SWN, tout en préservant les remplacements effectués par un code non lié. `destroy()` ferme les notifications mais ne désinstalle pas l'intégration native.

<a id="usage"></a>
## Utilisation

<a id="fire--structured-result-api"></a>
### `fire()`  API de résultats structurés

La méthode `fire()` renvoie toujours un objet `SwNResult`, ce qui facilite la gestion de tous les résultats:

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

**Résultat Objet:**

| champs | Type | Définition |
|-------|------|-------------|
| `isConfirmed` | `boolean` | `true` si l' utilisateur a cliqué sur le bouton OK |
| `isDismissed` | `boolean` | `true` si l'utilisateur a annulé, appuyé sur Escape, cliqué sur superposition, fermé ou expiré |
| `value` | `any` | Indicateurs confirmés: valeur d'entrée ou de transformation; confirme: `true`; alertes: `undefined`. Les demandes de renseignements rejetées: `null`; confirme: `false`; alerts/toasts: `undefined`. |

<a id="convenience-methods"></a>
### Les méthodes de commodité

```javascript
await swn.show("Hello!");                      // → undefined
const ok = await swn.showConfirm("Continue?"); // → true | false
const name = await swn.showPrompt("Name?");    // → string | null
```

<a id="toast-notifications"></a>
### Notifications de toast

```javascript
await swn.showToast("File saved!", {
  position: "top right",
  timer: 3000,
  animation: { type: "slide-down" },
  showCloseButton: true,
});
```

Les toasts diffèrent des modals:
- Aucun overlay/backdrop
- Pas de piège de concentration
- Pas de verrouillage des pages
- `role="status"` + `aria-live="polite"` pour les lecteurs d'écran
- En pile verticale lorsque plusieurs toasts partagent la même position
- Remplacement automatique avec `timer`

Les piles sont partagées SWN les instances et les formats des modules chargés, et le reflux lorsque les tailles du contenu changent. Toasts par défaut au centre supérieur lorsque la position de l'instance est `center`; `left` et `right` carte vers les coins supérieurs correspondants. Un toast n'a pas de temporiseur par défaut: `timer` pour le rejeter automatiquement. Un modal actif rend inerte le contenu de fond, y compris les toasts, jusqu'à ce que le modal se ferme.

<a id="auto-dismiss-timer"></a>
### Timer de démarrage automatique

```javascript
await swn.fire({
  type: "alert",
  body: "This will close in 3 seconds",
  timer: 3000,
  timerProgressBar: true,
});
```

Le chronomètre s'arrête lorsque l'utilisateur flotte au-dessus de l'avis ou déplace la mise au point du clavier à l'intérieur, puis reprend après avoir quitté. La mise au point initiale ne fait pas la pause du chronomètre. Avec `timerProgressBar: true`, SWN fournitures a `[data-swn-timer-bar]` élément si l'un est manquant; inclure le CSS par défaut ou style cet élément vous-même.

<a id="close-button"></a>
### Bouton de fermeture

Ensemble `showCloseButton: true` pour afficher un bouton ×. Il utilise les `[data-swn-close]` attribut — si votre modèle en possède un, il sera affiché; sinon SWN crée automatiquement une liste pour les notifications non conformes au modèle.

```javascript
await swn.show("Click × to close", { showCloseButton: true });
```

<a id="html-content"></a>
### Contenu HTML

Par défaut, le texte `body` est inséré en tant que texte ordinaire (XSS-safe). Définir `html: true` pour rendre HTML:

**`html: true` est le mode de contenu de confiance.** SWN ne désinfecte pas le HTML. Désinfecter le contenu non fiable avant de le transmettre à SWN; les modèles et la configuration des attributs d'entrée doivent également provenir de code d'application fiable.

```javascript
await swn.fire({
  body: "<strong>Bold</strong> and <em>italic</em> text",
  html: true,
});
```

<a id="input-types--validation"></a>
### Types d'entrée et validation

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

Soutenue `inputType` les valeurs: `"text"` (par défaut), `"email"`, `"password"`, `"number"`, `"textarea"`

La fonction `preConfirm` est exécutée après que l'utilisateur a cliqué sur OK. En cas d'erreur, l'avis reste ouvert et le message est affiché dans l'élément `[data-swn-validation]`. Retournez une promesse pour la validation de l'async.

Réservation de l'emploi`required`, format de courriel, `min`, `max`, `pattern`, etc.) sont vérifiées avant `preConfirm`. La validation Async désactive OK et supprime les soumissions répétées, y compris Enter. L'annulation ou la destruction ignorent les travaux de validation tardifs. Le retour `undefined`, synchrone ou asynchrone, conserve la valeur d'entrée. Les contrôles de modèle sont remplacés lors du passage entre une zone d'entrée et un espace de texte. Les messages d'erreur deviennent visibles et sont associés à l'entrée de la technologie d'assistance.

<a id="queue"></a>
### Résultats

Avertissements d'affichage en séquence:

```javascript
const results = await swn.queue([
  { type: "confirm", body: "Step 1: Agree to terms?" },
  { type: "prompt", body: "Step 2: Enter your name:", inputType: "text" },
  { type: "alert", body: "Step 3: All done!" },
]);
// results is an array of SwNResult objects
```

Le licenciement ordinaire passe à l'étape suivante. `destroy()` arrête chaque file d'attente en cours d'exécution sur cette instance, ferme immédiatement ses notifications et permet à chaque file de rendez-vous Promise de résoudre avec les résultats recueillis jusqu'à présent, y compris l'étape actuelle rejetée. L'instance peut alors être réutilisée. Les avis animés terminent leur sortie avant l'ouverture de la prochaine annonce en file d'attente.

<a id="custom-events"></a>
### Événements personnalisés

SWN envoie les `CustomEvent` sur le conteneur d'avis:

| Événement | Quand ? |
|-------|------|
| `swn:open` | L'avis est ajouté à la DOM |
| `swn:close` | Immédiatement avant le retrait du DOM, après toute animation de sortie |
| `swn:confirm` | Une tentative de soumission via OK ou Enter, avant la validation |
| `swn:cancel` | Cliques de l'utilisateur Annuler, avant la fermeture |

```javascript
document.addEventListener("swn:confirm", (e) => {
  console.log("Confirmed!", e.detail);
});
```

Les événements se produisent pendant que le conteneur d'avertissement est connecté et conservent `{ type }` dans `detail`. `swn:confirm` décrit une tentative de soumission; utiliser le résultat résolu pour déterminer si la validation a réussi. L'affichage Promise s'arrête après suppression. `onOpen` erreurs clôture l'avis et rejette sa promesse. `onClose` est exécuté une fois après le retrait; les erreurs lancées sont enregistrées sans empêcher le nettoyage ou le règlement Promise.

<a id="custom-templates"></a>
### Templates personnalisés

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

Les modèles doivent contenir exactement un niveau supérieur `[data-swn]` l'élément. Les modèles modaux nécessitent `[data-swn-ok]`; les modèles de prompt nécessitent également une zone d'entrée ou de texte avec `[data-swn-input]`. Utilisez des boutons réels pour les actions accessibles au clavier. Un sélecteur manquant revient à l'avis intégré, tandis que des sélecteurs malformés, des cibles non-templates et des structures de modèle invalides sont rejetés avant leur monture. SWN ajoute les boutons de fermeture manquants à la demande, des éléments de validation rapides et des barres d'avancement activées. Fournir un style personnalisé pour ces éléments en omettant le CSS par défaut.

Les modèles personnalisés contrôlent les largeurs et les marges d'entrée. Pour un champ à largeur complète à l'intérieur d'une enveloppe rembourrée, utiliser `width: 100%` (ou Le vent de la queue) `w-full`); SWN réserve ses entrées par défaut pour les instructions intégrées.

<a id="auto-initialization-via-html-attributes"></a>
### Initialisation automatique via des attributs HTML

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

**Actifs de déclenchement pris en charge:**

- `data-swn-title`: texte du titre
- `data-swn-ok-text`: texte du bouton OK
- `data-swn-cancel-text`: Le texte du bouton d'annulation
- `data-swn-template`: sélecteur de modèle
- `data-swn-position`: position de dialogue
- `data-swn-bg-color`: couleur de superposition
- `data-swn-bg-opacity`: opacité de revêtement
- `data-swn-bg-blur`: déformation de la couche (px)
- `data-swn-z-index`: indice Z
- `data-swn-close-on-overlay-click`: `"true"` à fermer en cliquant sur la superposition
- `data-swn-show-close-button`: `"true"` à afficher × bouton
- `data-swn-html`: `"true"` pour rendre le contenu HTML
- `data-swn-timer`: Températeur de rejet automatique (ms)
- `data-swn-timer-progress-bar`: `"true"` pour afficher la barre d'avancement du compteur
- `data-swn-input-type`: type d'entrée pour le prompt
- `data-swn-animation`: Configuration d'animation (JSON ou chaîne de type)

<a id="configuration-options"></a>
## Options de configuration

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
### Positions soutenues

`center` (par défaut), `top`, `top left`, `top right`, `bottom`, `bottom left`, `bottom right`, `left`, `right`

### Animations

`fade`, `slide-up`, `slide-down`, `scale` chacun accepte une option `duration` (par défaut) `200ms`):

```javascript
await swn.show("Hello!", { animation: { type: "fade", duration: 300 } });
```

<a id="data-attributes-template"></a>
### Attributs de données (modèle)

- `data-swn`: conteneur d'avis principal
- `data-swn-title`: conteneur titre
- `data-swn-body`: corps du message (texte brut ou HTML si `html: true`)
- `data-swn-buttons`: conteneur à boutons
- `data-swn-ok`: bouton OK
- `data-swn-cancel`: bouton d'annulation
- `data-swn-input`: champ d'entrée (pour le prompt)
- `data-swn-close`: bouton de fermeture (×)
- `data-swn-validation`: Message d'erreur de validation
- `data-swn-timer-bar`: élément de la barre de progression du temporisateur

<a id="methods"></a>
## Les méthodes

| Méthode | Retour | Définition |
|--------|---------|-------------|
| `show(message, options?)` | `Promise<undefined>` | Afficher une alerte |
| `showConfirm(message, options?)` | `Promise<boolean>` | Afficher un dialogue de confirmation |
| `showPrompt(message, options?)` | `Promise<string\|null>` | Afficher une boîte de dialogue |
| `showToast(message, options?)` | `Promise<SwNResult>` | Afficher une notification de toast |
| `showNotice(message, type, options?)` | `Promise<any>` | Afficher un avis par type |
| `fire(options)` | `Promise<SwNResult>` | Afficher un avis avec un résultat structuré |
| `queue(steps)` | `Promise<SwNResult[]>` | Affichage d'avis en séquence |
| `install()` | `void` | Remplacer les fonctions de dialogue natives |
| `uninstall()` | `void` | Restaurer les fonctions de dialogue natives |
| `destroy()` | `void` | Fermer toutes les notifications actives et résoudre les promesses en attente |

<a id="default-css"></a>
## CSS par défaut

Incluez `dist/swn.css` pour un style par défaut prêt à l'emploi. Cela fournit un style pour tous les éléments SWN, y compris la variante de toast, le bouton de fermeture, les erreurs de validation et la barre de progression du temporisateur. Vous pouvez annuler l'un de ces styles ou sauter le CSS entièrement et utiliser vos propres classes avec des modèles personnalisés.

<a id="accessibility"></a>
## L'accessibilité

- **Les attributs ARIA**: Les conteneurs de dialogue ont `role="dialog"` + `aria-modal="true"`. Utilisation de toasts `role="status"` + `aria-live="polite"`
- **Focus trapping**: cycle Tab et Shift+Tab dans les dialogues ouverts (pas des toasts)
- **Focus restauration**: Le focus revient à l'élément précédemment actif à la fermeture
- **Scroll restauration**: Models verrouillage de roulement de la carrosserie; le dernier modal à fermer rétablit le style de débordement en ligne précédent. Les toasts n'affectent pas le défilement.
- **Keyboard**: Escape ferme les dialogues; Entrer envoie une entrée rapide
- **Étiquettes**: `aria-labelledby` et `aria-describedby` titre et corps du lien

Seul le modal supérieur reçoit l'entrée du clavier, même sur plusieurs instances ou formats de module. Les commandes cachées et désactivées sont exclues du cycle de mise au point. Les éléments de fond et les dialogues inférieurs deviennent inertes avec leurs attributs `inert` et `aria-hidden` originaux restaurés à la fermeture. Les éléments du corps ajoutés sont également isolés pendant qu'un modal est ouvert. Les instructions reçoivent un nom d'entrée accessible et annoncent des erreurs de validation. De longs dialogues se déroulent à l'intérieur du port de vue; les animations honorent `prefers-reduced-motion`.

<a id="browser-support"></a>
## Soutien au navigateur

SWN cible les deux dernières versions majeures de Chrome/Edge, Firefox et Safari, y compris Safari mobile. Il utilise des fonctionnalités de navigateur modernes, y compris `inert`, ResizeObserver et unités de vue dynamiques. `backdrop-filter` est facultatif pour les effets flou. Internet Explorer est pas pris en charge. Les vérifications automatisées couvrent Chromium, Firefox et WebKit; les vérifications mobiles Safari et lecteur d'écran sur un appareil réel restent une partie de l'examen de la version.

<a id="development-and-release-checks"></a>
## Contrôles de développement et de libération

Utilisez le nœud 22.22.2+ sur la ligne 22.x, ou le nœu 24.15+ sur la droite 24.x, pour les outils de développement.

```bash
npm ci
npm run build
npm test
npm run test:package
npx playwright install chromium firefox webkit
npm run test:browser
npm audit --audit-level=high
```

La suite d'unités couvre le cycle de vie, la validation, l'annulation et la propriété d'intégration. Les régressions du navigateur couvrent la mise au point réelle, les tests d'impact en arrière-plan, la géométrie des toasts, les écrans étroits, le mouvement réduit, l'intégration ESM et les contrôles automatisés d'accessibilité. La vérification de l'emballage extrait un tarball npm et vérifie la SSR, ESM/CommonJS, les exportations CSS, les paquets d'héritage et la consommation de TypeScript. `npm pack` et `npm publish` de reconstruire la distribution par `prepack`; `dist/` reste tracé. CI effectue les contrôles de dégagement sur les noeuds 22 et 24 et rejette la dérive de distribution et high/critical les avis de dépendance. La publication est une action de maintenance séparée après avoir choisi la version de sortie et mis à jour des exemples de CDN fichés.

<a id="contributing"></a>
## Contribution

Les contributions sont les bienvenues ! S'il vous plaît, n'hésitez pas à soumettre une demande de retrait.

<a id="license"></a>
## La licence

Licence MIT — voir le fichier [LICENSE.md](LICENSE.md) pour plus de détails.
