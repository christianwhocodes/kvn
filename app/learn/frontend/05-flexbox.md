<!-- ramani: app/learn/frontend/05-flexbox.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Flexbox

## Contents

- [What is Flexbox?](#what-is-flexbox)
- [Core Concept: Axes](#core-concept-axes)
- [Setting Up Flexbox](#setting-up-flexbox)
- [Flex Container Properties](#flex-container-properties)
- [Flex Item Properties](#flex-item-properties)
- [Common Flexbox Patterns](#common-flexbox-patterns)
- [References](#references)

---

## What is Flexbox?

Flexbox is a **one-dimensional** layout system — it arranges items in either a row _or_ a column at a time, but not both simultaneously. It excels at distributing space and aligning items along a single axis.

For two-dimensional layouts (rows and columns together), use CSS Grid — see [`06-css-grid.md`](06-css-grid.md).

[↑ Back to Contents](#contents)

---

## Core Concept: Axes

Every flex layout has two axes that work together:

- **Main axis** — the direction items are placed, controlled by `flex-direction`
- **Cross axis** — perpendicular to the main axis

```
flex-direction: row (default)

Main axis  →→→→→→→→→→→→→→→→→
┌──────────────────────────────────┐
│  [Item 1]  [Item 2]  [Item 3]   │  ↕ Cross axis
└──────────────────────────────────┘

flex-direction: column

Cross axis →→→
┌────────────┐
│  [Item 1]  │
│  [Item 2]  │  ↓ Main axis
│  [Item 3]  │
└────────────┘
```

Understanding which axis is which is the key to understanding `justify-content` (main axis) and `align-items` / `align-content` (cross axis).

[↑ Back to Contents](#contents)

---

## Setting Up Flexbox

Flexbox always requires a **parent-child relationship**:

- The **flex container** is the parent — set `display: flex` on it
- **Flex items** are the direct children — they are automatically arranged by the container

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container {
  display: flex; /* this is all you need to activate flexbox */
}
```

By default, items line up in a row, don't wrap, and stretch to the container's height.

[↑ Back to Contents](#contents)

---

## Flex Container Properties

These are set on the **parent** element.

---

### `flex-direction`

Sets which direction the main axis runs — in other words, which way items flow.

```css
.container {
  flex-direction: row; /* → default: left to right */
  flex-direction: row-reverse; /* ← right to left */
  flex-direction: column; /* ↓ top to bottom */
  flex-direction: column-reverse; /* ↑ bottom to top */
}
```

---

### `flex-wrap`

Controls whether items are forced onto one line or allowed to wrap when they don't all fit.

```css
.container {
  flex-wrap: nowrap; /* default — one line, items may overflow */
  flex-wrap: wrap; /* wrap to the next line when needed */
  flex-wrap: wrap-reverse; /* wraps upward instead of downward */
}
```

---

### `flex-flow`

Shorthand for `flex-direction` + `flex-wrap` in one line.

```css
.container {
  flex-flow: row wrap; /* most common combination */
  flex-flow: column nowrap;
}
```

---

### `justify-content`

Aligns items along the **main axis**. This is about distributing space in the same direction items flow.

```css
.container {
  justify-content: flex-start; /* pack items at start (default) */
  justify-content: flex-end; /* pack items at end */
  justify-content: center; /* center items */
  justify-content: space-between; /* [item]——[item]——[item] — no space at edges */
  justify-content: space-around; /* -[item]--[item]--[item]- — half space at edges */
  justify-content: space-evenly; /* -[item]-[item]-[item]- — equal space everywhere */
}
```

---

### `align-items`

Aligns items along the **cross axis** within a single line.

```css
.container {
  align-items: stretch; /* default — items stretch to fill container height */
  align-items: flex-start; /* items align to the top/start of the cross axis */
  align-items: flex-end; /* items align to the bottom/end */
  align-items: center; /* items centered on the cross axis */
  align-items: baseline; /* items aligned by their text baseline */
}
```

---

### `align-content`

Aligns **the rows themselves** along the cross axis when there are multiple rows.

> **`align-items` vs `align-content`:** These two are commonly confused. `align-items` controls how individual items sit within their row. `align-content` controls how multiple rows are distributed across the container — it only has any effect when `flex-wrap: wrap` is active and items have actually wrapped into more than one row. With a single row of items, `align-content` does nothing.

```css
.container {
  align-content: stretch; /* rows stretch to fill the container (default) */
  align-content: flex-start; /* all rows packed at the top */
  align-content: flex-end; /* all rows packed at the bottom */
  align-content: center; /* all rows centered */
  align-content: space-between; /* first row at top, last at bottom, rest distributed */
  align-content: space-around; /* equal space above and below each row */
}
```

---

### `gap`

Sets spacing between items — cleaner than using margins on individual items.

```css
.container {
  gap: 1rem; /* same gap in all directions */
  gap: 1rem 2rem; /* row-gap  col-gap */
  row-gap: 1rem;
  column-gap: 2rem;
}
```

[↑ Back to Contents](#contents)

---

## Flex Item Properties

These are set on the **children** of the flex container.

---

### `flex-grow`

How much the item expands relative to its siblings when there is extra space in the container.

```css
.item {
  flex-grow: 0; /* default — item stays its natural size, doesn't grow */
  flex-grow: 1; /* item claims a share of any leftover space */
}
```

The value is a ratio, not a percentage. If three items have `flex-grow: 1`, `2`, and `1`, the middle item gets twice as much of the extra space as either sibling.

---

### `flex-shrink`

How much the item shrinks relative to its siblings when the container is too small.

```css
.item {
  flex-shrink: 1; /* default — item can shrink proportionally */
  flex-shrink: 0; /* item won't shrink — it keeps its full size */
}
```

---

### `flex-basis`

The item's **starting size** before any growing or shrinking is applied.

```css
.item {
  flex-basis: auto; /* uses the item's natural width/height (default) */
  flex-basis: 200px; /* starts at 200px, then flex adjusts from there */
  flex-basis: 30%; /* starts at 30% of the container */
  flex-basis: 0; /* item starts at 0 and takes only grown space */
}
```

> Prefer `flex-basis` over `width` inside flex containers — it integrates correctly with the flex algorithm and ignores the main axis vs cross axis distinction automatically.

---

### `flex` shorthand

Combines `flex-grow`, `flex-shrink`, and `flex-basis` in one line. Use this over the individual properties.

```css
/* flex: grow  shrink  basis */
.item {
  flex: 0 1 auto;
} /* default */
.item {
  flex: 1;
} /* grow=1, shrink=1, basis=0 — takes equal share of all space */
.item {
  flex: 2;
} /* gets twice as much space as a flex:1 sibling */
.item {
  flex: 0 0 200px;
} /* fixed 200px — won't grow or shrink */
.item {
  flex: 1 200px;
} /* at least 200px, grows if space is available */
```

---

### `align-self`

Overrides `align-items` for a single item, letting it sit differently from the rest.

```css
.item {
  align-self: auto; /* inherits from container (default) */
  align-self: flex-start;
  align-self: flex-end;
  align-self: center;
  align-self: stretch;
}
```

---

### `order`

Visually reorders items without changing the HTML. Default is `0` for all items — lower numbers appear first.

```css
.item {
  order: 0;
} /* default position */
.item {
  order: -1;
} /* moves before all 0-order items */
.item {
  order: 1;
} /* moves after all 0-order items */
```

> Use `order` sparingly — it creates a disconnect between visual order and DOM order, which can confuse keyboard navigation and screen readers.

[↑ Back to Contents](#contents)

---

## Common Flexbox Patterns

**Perfect centering (horizontal + vertical):**

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh; /* needs a defined height to center vertically */
}
```

**Equal-width columns:**

```css
.container {
  display: flex;
  gap: 1rem;
}
.column {
  flex: 1; /* all columns share space equally */
}
```

**Sidebar + main content:**

```css
.container {
  display: flex;
  gap: 1rem;
}
.sidebar {
  flex: 0 0 250px; /* fixed 250px, won't grow or shrink */
}
.main {
  flex: 1; /* takes all remaining space */
}
```

**Sticky footer:**

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
main {
  flex: 1; /* expands to push the footer to the bottom */
}
```

**Navigation bar:**

```css
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 1rem;
}
```

**Card row that wraps:**

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.card {
  flex: 1 1 250px; /* at least 250px wide, grows to fill */
}
```

[↑ Back to Contents](#contents)

---

## References

- [Complete Guide to Flexbox — CSS-Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [MDN CSS Flexible Box Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout)
- [Flexbox — Interneting Is Hard](https://internetingishard.com/html-and-css/flexbox/)
- 🔗 [Flexbox Froggy (game)](http://flexboxfroggy.com/) — learn by playing
- 🔗 [Flexbox Defense (game)](http://www.flexboxdefense.com/) — another game

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
