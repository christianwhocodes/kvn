<!-- ramani: app/learn/frontend/16-advanced-selectors.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Advanced Selectors

## Contents

- [Structural Pseudo-classes](#structural-pseudo-classes)
- [`:nth-child()` In Depth](#nth-child-in-depth)
- [`:nth-of-type()` and Type Selectors](#nth-of-type-and-type-selectors)
- [Filtering with `:not()`](#filtering-with-not)
- [Grouping with `:is()` and `:where()`](#grouping-with-is-and-where)
- [The Parent Selector: `:has()`](#the-parent-selector-has)
- [Attribute Selectors](#attribute-selectors)
- [Specificity of Advanced Selectors](#specificity-of-advanced-selectors)
- [References](#references)

---

## Structural Pseudo-classes

These selectors target elements based on their **position in the DOM** relative to their parent — no class or attribute needed.

### `:first-child` and `:last-child`

Matches an element that is the first (or last) child of its parent.

```css
/* Bold the first list item */
li:first-child {
  font-weight: bold;
}

/* Remove the divider from the last item — avoids a trailing border */
li:last-child {
  border-bottom: none;
}
```

### `:only-child`

Matches an element only if it is the sole child of its parent.

```css
/* Centre a card when it stands alone */
.card:only-child {
  margin: 0 auto;
}
```

### `:empty`

Matches elements with **no children at all** — no elements, no text, no whitespace.

```css
/* Hide a notification badge when there's nothing to show */
.badge:empty {
  display: none;
}
```

> Whitespace (spaces, newlines) counts as a text node and prevents `:empty` from matching. The tag must be completely empty in the HTML: `<span class="badge"></span>`.

[↑ Back to Contents](#contents)

---

## `:nth-child()` In Depth

`:nth-child(n)` matches elements based on their **position among all sibling elements**. It is the most versatile structural selector.

### Keywords: `odd` and `even`

```css
/* Zebra-stripe a table */
tr:nth-child(odd) {
  background-color: #f9f9f9;
}

tr:nth-child(even) {
  background-color: #ffffff;
}
```

`odd` = positions 1, 3, 5, 7 …  
`even` = positions 2, 4, 6, 8 …

### Specific position

```css
/* Only the 3rd list item */
li:nth-child(3) {
  color: var(--accent);
}
```

### The `An+B` formula

The real power of `:nth-child()` is the `An+B` pattern. `n` starts at 0 and counts up (0, 1, 2, 3 …), so the formula generates a sequence of matching positions.

| Formula | Sequence generated | Plain English                    |
| ------- | ------------------ | -------------------------------- |
| `2n`    | 2, 4, 6, 8 …       | Every 2nd (same as `even`)       |
| `2n+1`  | 1, 3, 5, 7 …       | Every 2nd from 1 (same as `odd`) |
| `3n`    | 3, 6, 9, 12 …      | Every 3rd                        |
| `3n+1`  | 1, 4, 7, 10 …      | Every 3rd, starting at 1         |
| `-n+3`  | 3, 2, 1            | First 3 only                     |
| `n+4`   | 4, 5, 6, 7 …       | 4th and beyond                   |

```css
/* Highlight every 3rd card */
.card:nth-child(3n) {
  border-color: var(--accent);
}

/* Show only the first 4 items */
.item:nth-child(-n + 4) {
  display: block;
}

/* Dim everything after the first 3 */
.item:nth-child(n + 4) {
  opacity: 0.5;
}
```

### How to read the formula — step by step

Take `:nth-child(3n+1)` as an example. Substitute n = 0, 1, 2, 3 …:

```
n=0 → 3(0)+1 = 1  ✓
n=1 → 3(1)+1 = 4  ✓
n=2 → 3(2)+1 = 7  ✓
n=3 → 3(3)+1 = 10 ✓
```

So it matches items at positions 1, 4, 7, 10 … — every 3rd item starting from the first.

### `:nth-last-child(n)`

Identical syntax to `:nth-child()`, but **counts from the end** rather than the start.

```css
/* The 2nd-to-last item */
li:nth-last-child(2) {
  color: #888;
}

/* The last 3 items */
li:nth-last-child(-n + 3) {
  font-style: italic;
}
```

[↑ Back to Contents](#contents)

---

## `:nth-of-type()` and Type Selectors

### `:first-of-type` and `:last-of-type`

Like `:first-child`, but only counts **elements of the same tag** among siblings — other tags are ignored.

```html
<article>
  <h2>Title</h2>
  <!-- not a <p> — skipped -->
  <p>First paragraph.</p>
  <!-- :first-of-type matches this -->
  <p>Second paragraph.</p>
</article>
```

```css
/* The first <p>, even when it isn't the first child of its parent */
article p:first-of-type {
  font-size: 1.1rem;
  font-weight: 500;
}
```

**When to use which:**

| Selector         | Use when                                                              |
| ---------------- | --------------------------------------------------------------------- |
| `:first-child`   | You want the literally first child, whatever tag it is                |
| `:first-of-type` | You want the first element of a specific tag, ignoring other siblings |

### `:nth-of-type(n)`

Same `An+B` formula as `:nth-child()`, but only counts elements of the same tag.

```css
/* Every other image in a gallery */
img:nth-of-type(even) {
  transform: rotate(2deg);
}

/* The 2nd paragraph inside every article */
article p:nth-of-type(2) {
  margin-top: 2rem;
}
```

### `:only-of-type`

Matches an element that is the only one of its tag among its siblings.

```css
/* A standalone image that isn't in a gallery — centre it */
img:only-of-type {
  display: block;
  margin: 0 auto;
}
```

[↑ Back to Contents](#contents)

---

## Filtering with `:not()`

`:not(selector)` matches every element that **does not** match the selector inside the parentheses. Think of it as "select everything except…".

```css
/* Every list item except the last — add a divider between items */
li:not(:last-child) {
  border-bottom: 1px solid #eee;
}

/* All inputs except submit buttons and hidden fields */
input:not([type="submit"]):not([type="hidden"]) {
  border: 1px solid #ccc;
  padding: 0.5rem;
  border-radius: 4px;
}

/* All paragraphs that don't have the class .intro */
p:not(.intro) {
  color: #555;
}
```

Modern CSS (Selectors Level 4) lets you put a full selector list inside `:not()`:

```css
/* Combine multiple exclusions in one — same as the chained version */
li:not(:first-child, :last-child) {
  opacity: 0.8;
}
```

> **Specificity note:** `:not()` takes the specificity of its argument. `:not(.intro)` has the same specificity as `.intro` (one class), not zero.

[↑ Back to Contents](#contents)

---

## Grouping with `:is()` and `:where()`

Both accept a **selector list** and match any element that matches any entry in the list. They primarily reduce repetition.

```css
/* Without :is() — repetitive */
h1 a:hover,
h2 a:hover,
h3 a:hover {
  text-decoration: underline;
}

/* With :is() — concise, identical result */
:is(h1, h2, h3) a:hover {
  text-decoration: underline;
}
```

### `:is()` vs `:where()` — the one key difference

The only difference between them is **specificity**:

|                 | `:is()`                                                 | `:where()`                                              |
| --------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| **Specificity** | Takes the specificity of its **most specific argument** | Always **zero specificity**                             |
| **Best for**    | Normal styling where cascade matters                    | Resets and base styles you want to be easily overridden |

```css
/* :is() carries the specificity of .highlight (one class) */
:is(.highlight, p) {
  color: red;
}

/* :where() has zero specificity — any rule with any specificity overrides it */
:where(header, main, footer) p {
  line-height: 1.6;
}
```

`:where()` is ideal for style resets and default stylesheets because any rule — even `p { line-height: 1.4; }` — will override it without specificity fights.

[↑ Back to Contents](#contents)

---

## The Parent Selector: `:has()`

`:has()` answers a question CSS couldn't answer before: "does this element _contain_ something?" It matches an element **if its argument matches any of its descendants** (or direct children).

```css
/* A <figure> that contains an <img> */
figure:has(img) {
  border: 1px solid #eee;
  padding: 1rem;
  border-radius: 8px;
}

/* A form that contains an invalid input — highlight the whole form */
form:has(input:invalid) {
  outline: 2px solid red;
  outline-offset: 4px;
}

/* A card containing a .featured child — give it a gold border */
.card:has(.featured) {
  border-color: gold;
  background: #fff9e6;
}

/* Navigation items that have a nested sub-menu */
nav li:has(ul) > a {
  font-weight: bold;
}
```

`:has()` is supported in all modern browsers. Check [caniuse.com](https://caniuse.com/css-has) if you need to support older environments.

> Like `:is()`, `:has()` takes the specificity of its argument.

[↑ Back to Contents](#contents)

---

## Attribute Selectors

These target elements based on the presence or value of HTML attributes. They pair naturally with the structural selectors above.

| Selector          | Matches                                   |
| ----------------- | ----------------------------------------- |
| `[attr]`          | Element has the attribute, any value      |
| `[attr="value"]`  | Attribute equals `"value"` exactly        |
| `[attr^="value"]` | Attribute **starts with** `"value"`       |
| `[attr$="value"]` | Attribute **ends with** `"value"`         |
| `[attr*="value"]` | Attribute **contains** `"value"` anywhere |

```css
/* All external links */
a[href^="https://"] {
  color: green;
}

/* All links to PDFs — add a label with ::after */
a[href$=".pdf"]::after {
  content: " (PDF)";
  font-size: 0.8em;
  color: #888;
}

/* Required form fields — accent the left border */
input[required] {
  border-left: 3px solid var(--accent);
}

/* Disabled inputs — visually soften them */
input[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Any element with a data-tooltip attribute */
[data-tooltip] {
  position: relative;
  cursor: help;
}
```

[↑ Back to Contents](#contents)

---

## Specificity of Advanced Selectors

| Selector           | Specificity                               |
| ------------------ | ----------------------------------------- |
| `:nth-child(n)`    | Same as one pseudo-class (0, 1, 0)        |
| `:not(selector)`   | Specificity of its argument               |
| `:is(selector)`    | Specificity of its most specific argument |
| `:where(selector)` | Always zero (0, 0, 0)                     |
| `:has(selector)`   | Specificity of its argument               |
| `[attr]`           | Same as one class (0, 1, 0)               |

The practical takeaway: `:where()` is the only selector here that never wins a specificity battle — everything else carries at least the weight of a class.

[↑ Back to Contents](#contents)

---

## References

- [:nth-child — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)
- [:nth-of-type — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-of-type)
- [:not() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:not)
- [:is() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:is)
- [:where() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:where)
- [:has() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- [Attribute Selectors — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)
- [Can I Use: :has()](https://caniuse.com/css-has)
- 🔗 [CSS Diner (game)](https://flukeout.github.io/) — learn selectors by playing

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
