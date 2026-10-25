<!-- ramani: app/learn/frontend/15-pseudo-elements.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Pseudo-elements

## Contents

- [Pseudo-elements vs Pseudo-classes](#pseudo-elements-vs-pseudo-classes)
- [`::before` and `::after`](#before-and-after)
- [The `content` Property](#the-content-property)
- [Styling Pseudo-elements](#styling-pseudo-elements)
- [Common Patterns](#common-patterns)
- [`::first-letter` and `::first-line`](#first-letter-and-first-line)
- [`::placeholder` and `::selection`](#placeholder-and-selection)
- [References](#references)

---

## Pseudo-elements vs Pseudo-classes

These two look similar but do different jobs:

| Type               | Syntax                             | What it does                                                            |
| ------------------ | ---------------------------------- | ----------------------------------------------------------------------- |
| **Pseudo-class**   | `:hover`, `:focus`, `:nth-child()` | Targets an element in a particular **state or position**                |
| **Pseudo-element** | `::before`, `::after`              | Targets a **virtual part** of an element that doesn't exist in the HTML |

The double colon `::` is the modern, correct syntax for pseudo-elements. Older CSS used a single colon for both, and browsers still support it for backward compatibility, but `::` is preferred — it makes the distinction visually clear.

[↑ Back to Contents](#contents)

---

## `::before` and `::after`

`::before` inserts generated content **before** an element's first child. `::after` inserts it **after** its last child. Both are inserted _inside_ the element — not before or after the element itself in the page.

```html
<p class="note">This is important.</p>
```

```css
.note::before {
  content: "⚠️ ";
}

.note::after {
  content: " (read carefully)";
}
```

What the browser renders (the HTML is unchanged):

> ⚠️ This is important. (read carefully)

**Three things to know upfront:**

1. `content` is **required**. Without it, the pseudo-element won't render. If you want it for layout only, set `content: ""`.
2. Generated content is **not in the DOM** — it can't be selected, copied by the user, or reliably read by screen readers. Use it for decorative or supplemental content, not essential information.
3. They're `display: inline` by default. Set `display: block`, `display: flex`, or `position: absolute` as needed.

[↑ Back to Contents](#contents)

---

## The `content` Property

`content` controls what the pseudo-element renders. It accepts several value types:

| Value          | Example                     | Output                                 |
| -------------- | --------------------------- | -------------------------------------- |
| A string       | `content: "New: "`          | Literal text                           |
| Empty string   | `content: ""`               | Nothing visible — element still exists |
| `attr(name)`   | `content: attr(href)`       | The value of an HTML attribute         |
| Unicode escape | `content: "\2665"`          | ♥                                      |
| `counter()`    | `content: counter(section)` | Auto-incrementing number               |

```css
/* Text */
.label::before {
  content: "Sale! ";
}

/* Empty — for layout or decoration with no text */
.clearfix::after {
  content: "";
  display: table;
  clear: both;
}

/* Attribute value — prints the URL next to each link when printing */
@media print {
  a::after {
    content: " (" attr(href) ")";
    font-size: 0.85em;
    color: #555;
  }
}

/* Unicode character */
.external-link::after {
  content: " \2197"; /* ↗ northeast arrow */
}
```

### Auto-numbering sections with `counter()`

CSS counters let pseudo-elements display an auto-incrementing number without any JavaScript.

```css
/* 1. Initialise the counter on a parent element */
article {
  counter-reset: section;
}

/* 2. Increment and display it on each heading */
article h2::before {
  counter-increment: section;
  content: counter(section) ". ";
  font-weight: bold;
  color: var(--accent);
}
```

Result: headings automatically label themselves "1. ", "2. ", "3. "…

📖 [CSS Counters — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_counter_styles/Using_CSS_counters)

[↑ Back to Contents](#contents)

---

## Styling Pseudo-elements

Pseudo-elements support all the same CSS properties as regular elements.

```css
/* Decorative left bar on a heading */
h2::before {
  content: "";
  display: inline-block;
  width: 4px;
  height: 1em;
  background-color: #c02d28;
  margin-right: 0.5rem;
  vertical-align: middle;
}

/* A "New" badge on a button */
.btn-new::after {
  content: "New";
  display: inline-block;
  background: #c02d28;
  color: white;
  font-size: 0.625rem;
  font-weight: bold;
  padding: 2px 6px;
  border-radius: 999px;
  margin-left: 0.5rem;
  vertical-align: middle;
}
```

### Positioning pseudo-elements

The most powerful technique: combine `position: absolute` on the pseudo-element with `position: relative` on the parent to place generated content anywhere inside the element.

```css
.card {
  position: relative; /* establishes the positioning context */
}

/* A coloured bar pinned to the top edge of every card */
.card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background-color: var(--accent);
}
```

```css
/* A "Featured" ribbon in the top-right corner */
.card--featured::after {
  content: "Featured";
  position: absolute;
  top: 12px;
  right: -8px;
  background: #c02d28;
  color: white;
  font-size: 0.75rem;
  font-weight: bold;
  padding: 4px 12px;
  border-radius: 2px 0 0 2px;
  box-shadow: -2px 2px 4px rgba(0, 0, 0, 0.2);
}
```

[↑ Back to Contents](#contents)

---

## Common Patterns

### Clearfix

The **clearfix** is a classic pattern that uses `::after` to force a container to wrap its floated children. It demonstrates how pseudo-elements can solve layout problems without touching the HTML:

```css
.group::after {
  content: "";
  display: table;
  clear: both;
}
```

### Decorative quotation marks

```css
blockquote::before {
  content: "\201C"; /* " left double quotation mark */
  font-size: 4em;
  color: #ccc;
  line-height: 0;
  vertical-align: -0.4em;
  margin-right: 0.05em;
}

blockquote::after {
  content: "\201D"; /* " right double quotation mark */
}
```

### Hover overlay / tint

A translucent colour layer that fades in over an image or card on hover, without touching the element's background:

```css
.card {
  position: relative;
  overflow: hidden;
}

.card::after {
  content: "";
  position: absolute;
  inset: 0; /* shorthand for top/right/bottom/left: 0 */
  background: rgba(0, 0, 0, 0);
  transition: background 0.3s ease;
  pointer-events: none; /* so clicks pass through to the card */
}

.card:hover::after {
  background: rgba(0, 0, 0, 0.3);
}
```

### Divider lines without extra HTML

```css
/* A centred line either side of a heading */
.section-title {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.section-title::before,
.section-title::after {
  content: "";
  flex: 1;
  height: 1px;
  background: currentColor;
  opacity: 0.25;
}
```

[↑ Back to Contents](#contents)

---

## `::first-letter` and `::first-line`

These target specific parts of an element's text content directly — no `content` property needed.

### `::first-letter`

Styles the very first letter of a block element. Classic use: drop caps.

```css
p::first-letter {
  font-size: 3.5em;
  font-weight: bold;
  float: left;
  line-height: 0.8;
  margin-right: 0.1em;
  color: var(--accent);
}
```

Only a subset of CSS properties work: `font`, `color`, `background`, `border`, `padding`, `margin`, `float`, `text-decoration`, `vertical-align`, `text-transform`, `line-height`.

`::first-letter` only matches on block-level elements (`p`, `div`, etc.), not inline elements.

### `::first-line`

Styles the first rendered line — however much text fits on that line at the current viewport width. Unlike `::first-letter`, it reflows dynamically when the browser window is resized.

```css
p::first-line {
  font-variant-caps: small-caps;
  color: #333;
}
```

[↑ Back to Contents](#contents)

---

## `::placeholder` and `::selection`

### `::placeholder`

Styles the placeholder text inside form inputs and textareas.

```css
input::placeholder,
textarea::placeholder {
  color: #aaa;
  font-style: italic;
  opacity: 1; /* Firefox reduces placeholder opacity by default — reset it here */
}
```

Supported properties: `color`, `font`, `opacity`, `text-decoration`, `text-transform`, `letter-spacing`.

### `::selection`

Styles text the user has highlighted by clicking and dragging.

```css
/* Global selection colour */
::selection {
  background-color: #c02d28;
  color: white;
}

/* Scoped to a specific element */
.code-block::selection {
  background-color: #264f78;
  color: white;
}
```

Only `color`, `background-color`, and `text-shadow` are supported inside `::selection`.

[↑ Back to Contents](#contents)

---

## References

- [Pseudo-elements — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
- [::before — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::before)
- [::after — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::after)
- [::first-letter — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::first-letter)
- [::placeholder — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::placeholder)
- [::selection — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::selection)
- [CSS Counters — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_counter_styles/Using_CSS_counters)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
