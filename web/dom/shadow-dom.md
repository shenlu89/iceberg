# Shadow DOM

Shadow DOM is a browser API that lets an element host a separate, encapsulated DOM tree.
It is the part of the Web Components standard that provides **DOM and style encapsulation**.
The other two parts are Custom Elements and HTML Templates.

## Why Shadow DOM Exists

- **DOM encapsulation**: internal nodes of a component are hidden from outside selectors like
  `document.querySelector`, avoiding accidental coupling to internal structure.
- **Style encapsulation**: styles defined inside a shadow tree do not leak out, and outside
  styles do not leak in (except inherited properties and CSS custom properties).
- **Composability**: components can be nested and reused without class-name collisions.

## Core Concepts

- **Shadow host**: the regular element to which a shadow tree is attached.
- **Shadow root**: the root node of the shadow tree; a `DocumentFragment`-like boundary.
- **Shadow tree**: the DOM subtree inside the shadow root.
- **Light DOM**: the host's ordinary child nodes, written by the consumer.
- **Flat tree**: the rendered result after light DOM nodes are distributed into slots.

## Creating a Shadow Root

Use `attachShadow()` on a host element. Each element can have at most one shadow root.

```js
const host = document.createElement('div');
const shadow = host.attachShadow({ mode: 'open' });

shadow.innerHTML = `
  <style>p { color: teal; }</style>
  <p>Inside the shadow tree</p>
`;

document.body.append(host);
```

`mode` controls visibility of the shadow root:

- `open`: `host.shadowRoot` is accessible from outside.
- `closed`: `host.shadowRoot` returns `null`; the reference must be kept internally.

```js
const closed = document.createElement('div');
const root = closed.attachShadow({ mode: 'closed' });

console.log(closed.shadowRoot); // null
```

> `closed` is a convenience, not a security boundary. The root remains reachable via DevTools,
> and any code holding an internal reference can still use it, so do not rely on it for secrets.

Valid hosts are custom elements, `div`, `span`, `section`, `article`, `aside`, `header`,
`footer`, `nav`, `main`, `p`, `blockquote`, `body`, and other HTML elements — but **not**
elements like `a`, `input`, `img`, or `textarea`.

## Composition with Slots

Slots let the shadow tree declare where the host's light DOM children should render.

```html
<my-card>
  <h2 slot="title">Hello</h2>
  <p>Body content from the light DOM.</p>
</my-card>
```

```js
class MyCard extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.innerHTML = `
      <style>
        .card { border: 1px solid #ccc; padding: 1rem; }
      </style>
      <div class="card">
        <slot name="title"></slot>
        <slot></slot> <!-- default slot -->
      </div>
    `;
  }
}

customElements.define('my-card', MyCard);
```

- `<slot></slot>` is the **default slot** and receives children without a `slot` attribute.
- `<slot name="title">` receives children with `slot="title"`.
- **Fallback content**: content inside `<slot>` is shown when no matching node is assigned.

```html
<slot name="title"><em>Untitled</em></slot>
```

Slots are live: adding or removing light DOM children automatically re-distributes them.

## Styling

Styles inside the shadow tree are scoped to that tree. A few selectors cross the boundary.

### `:host` and friends

```css
:host { display: block; }               /* the shadow host element */
:host(.active) { border: 2px solid; }   /* host when it matches .active */
:host-context(.dark) { background: #222; } /* host inside a .dark ancestor */
```

### `::slotted()` — style slotted light DOM

```css
::slotted(p) { margin: 0; }             /* only top-level slotted nodes */
```

- Matches elements **assigned to a slot**, not their descendants.
- Only the slotted element itself can be targeted (no `::slotted(p) span`).
- The outer page's own styles also apply to light DOM, so `::slotted` competes with them.

### Style hooks for consumers

Expose controlled styling entry points instead of breaking encapsulation:

- **CSS custom properties** inherit into the shadow tree — the standard theming mechanism.

```css
/* inside component */
.box { color: var(--box-color, black); }
```

```css
/* consumer */
my-card { --box-color: crimson; }
```

- **`::part()`** exposes named internal parts for external styling.

```js
shadow.innerHTML = `<span part="label">Text</span>`;
```

```css
my-card::part(label) { font-weight: 700; }
```

### Inherited styles

Inheritable properties (`color`, `font`, `line-height`, etc.) still cross the boundary.
Non-inherited properties from the outer page do not.

## Events

Events behave differently across the shadow boundary.

- **Retargeting**: when an event bubbles out of a shadow tree, its `target` is retargeted to
  the shadow host so internal nodes are not exposed.

```js
// A click on an inner shadow node, observed outside:
host.addEventListener('click', (e) => {
  console.log(e.target); // the host, not the internal node
});
```

- **`composed`**: only events with `composed: true` cross the shadow boundary. Most built-in
  UI events (click, keydown, etc.) are composed. Custom events created with `new CustomEvent`
  must set `composed: true` to escape the shadow tree.

```js
this.dispatchEvent(new CustomEvent('change', {
  bubbles: true,
  composed: true,
  detail: { value: 1 },
}));
```

- **`composedPath()`** returns the full path including shadow internals.

```js
host.addEventListener('click', (e) => {
  console.log(e.composedPath()); // [inner, slot, host, ..., document, window]
});
```

## Declarative Shadow DOM

Shadow trees can be created from HTML without JavaScript using `<template shadowrootmode>`.
This enables server-side rendering of components and avoids a flash of unstyled content.

```html
<my-card>
  <template shadowrootmode="open">
    <style>.card { padding: 1rem; }</style>
    <div class="card"><slot></slot></div>
  </template>
  <p>Light DOM content</p>
</my-card>
```

- The attribute is `shadowrootmode` (an older `shadowroot` attribute is deprecated).
- Requires HTML parsing support; JS fallback may be needed for older browsers.

```js
// Fallback for browsers without declarative Shadow DOM support
document.querySelectorAll('template[shadowrootmode]').forEach((tpl) => {
  const host = tpl.parentElement;
  const mode = tpl.getAttribute('shadowrootmode');
  if (host && !host.shadowRoot) {
    host.attachShadow({ mode }).append(tpl.content);
  }
  tpl.remove();
});
```

## Accessibility Notes

- Shadow DOM does **not** automatically give components ARIA roles. Give the host an
  appropriate role/semantics when needed: `<my-button role="button">`.
- Use the `ElementInternals` API for a11y and form participation:

```js
class MyInput extends HTMLElement {
  constructor() {
    super();
    this._internals = this.attachInternals(); // set form value, ARIA, etc.
    this._internals.role = 'textbox';
  }
}
```

- Native semantics still cross the boundary, but label/`aria-labelledby` relationships must be
  wired explicitly when the referenced content lives in another tree.

## Common Gotchas

- An element can host only one shadow root; calling `attachShadow` twice throws.
- Light DOM is not moved into the shadow tree — it is *distributed*; `querySelector` on the
  host still finds light DOM nodes.
- `document.querySelector` cannot see inside an `open` shadow root; you must start from
  `host.shadowRoot`.
- Outside non-inherited styles do not apply to shadow internals — use custom properties or
  `::part`.
- `::slotted` only matches assigned top-level elements, and the consumer's own page styles can
  override it.
- Custom events need `composed: true` to bubble past the shadow boundary.
- `closed` mode hides `host.shadowRoot` but is not a true security boundary.

## Minimal End-to-End Example

```js
class FancyButton extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.innerHTML = `
      <style>
        :host { display: inline-block; }
        button {
          background: var(--btn-bg, #1f6feb);
          color: white; border: 0; border-radius: 6px;
          padding: 0.5rem 1rem; cursor: pointer;
        }
        button:hover { filter: brightness(1.1); }
      </style>
      <button part="button"><slot></slot></button>
    `;

    this._button = shadow.querySelector('button');
    this._button.addEventListener('click', () => {
      this.dispatchEvent(new CustomEvent('pressed', {
        bubbles: true,
        composed: true,
      }));
    });
  }
}

customElements.define('fancy-button', FancyButton);
```

```html
<fancy-button style="--btn-bg: crimson;">Click me</fancy-button>

<script>
  document.querySelector('fancy-button')
    .addEventListener('pressed', () => console.log('pressed'));
</script>
```

## Browser Support

- Shadow DOM v1 (slots, `attachShadow`) is supported in all modern browsers.
- Declarative Shadow DOM is supported in recent Chrome, Edge, Safari, and Firefox.
- `::part()` and `ElementInternals` may need feature detection for older targets.

```js
if ('shadowRoot' in Element.prototype) {
  // Shadow DOM v1 available
}
```
