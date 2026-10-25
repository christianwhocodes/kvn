<!-- ramani: app/learn/frontend/06-css-grid.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Grid

## Contents

- [What is CSS Grid?](#what-is-css-grid)
- [Core Concept: Lines and Tracks](#core-concept-lines-and-tracks)
- [Setting Up a Grid](#setting-up-a-grid)
- [Grid Container Properties](#grid-container-properties)
- [Grid Item Properties](#grid-item-properties)
- [Common Grid Patterns](#common-grid-patterns)
- [Flexbox vs Grid — When to Use Which](#flexbox-vs-grid--when-to-use-which)
- [References](#references)

---

## What is CSS Grid?

CSS Grid is a **two-dimensional** layout system — it handles rows **and** columns at the same time. Where Flexbox arranges items along a single axis, Grid lets you define a full structure and place items anywhere within it.

For one-dimensional layouts (navbars, button groups, centering), Flexbox is often simpler — see [`05-flexbox.md`](05-flexbox.md).

[↑ Back to Contents](#contents)

---

## Core Concept: Lines and Tracks

A grid is defined by **tracks** (the rows and columns themselves). Each track is separated by numbered **lines**, starting at 1. You place items by referring to those line numbers.

```
Grid lines:  1      2      3      4
             |      |      |      |
   Row 1:   [ col 1  ][ col 2  ][ col 3  ]
   Row 2:   [ col 1  ][ col 2  ][ col 3  ]
   Row 3:   [ col 1  ][ col 2  ][ col 3  ]
```

An item told to go from column line 1 to column line 3 spans two columns. Line `-1` always refers to the last line, so `1 / -1` means "span all columns."

[↑ Back to Contents](#contents)

---

## Setting Up a Grid

```html
<div class="grid">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
  <div>Item 4</div>
</div>
```

```css
.grid {
  display: grid;
}
```

By itself, `display: grid` gives you a single-column grid where each item is on its own row. You define the actual column (and row) structure with the properties below.

[↑ Back to Contents](#contents)

---

## Grid Container Properties

These are set on the **parent** element.

---

### `grid-template-columns`

Defines how many columns the grid has and how wide each one is.

```css
.grid {
  /* Three fixed-width columns */
  grid-template-columns: 200px 200px 200px;

  /* Three equal columns using fr (fraction of available space) */
  grid-template-columns: 1fr 1fr 1fr;

  /* Sidebar (fixed) + main content (flexible) */
  grid-template-columns: 250px 1fr;

  /* repeat() shorthand — same as 1fr 1fr 1fr */
  grid-template-columns: repeat(3, 1fr);

  /* Responsive: as many columns as fit, each at least 200px wide */
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

> **The `fr` unit** represents a fraction of the _leftover_ space after fixed-size columns are placed. In `1fr 2fr 1fr`, the middle column gets twice as much of the remaining space as either side column.

---

### `grid-template-rows`

Defines the row tracks. Works the same way as `grid-template-columns`.

```css
.grid {
  grid-template-rows: 80px 1fr 60px; /* header, flexible content, footer */
  grid-template-rows: repeat(3, auto); /* 3 rows that size to their content */
}
```

If you don't define rows explicitly, the browser creates them automatically (called **implicit rows**) sized to their content.

---

### `gap`

Spacing between rows and columns.

```css
.grid {
  gap: 1rem; /* same gap everywhere */
  gap: 1rem 2rem; /* row-gap  column-gap */
  row-gap: 1rem;
  column-gap: 2rem;
}
```

---

### `grid-template-areas`

A visual way to name and arrange regions of your grid. Write the layout as quoted strings — each string is a row, each word is a column cell.

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
}
```

Then assign each element to its named area on the item itself:

```css
header {
  grid-area: header;
}
aside {
  grid-area: sidebar;
}
main {
  grid-area: main;
}
footer {
  grid-area: footer;
}
```

Use `.` for an empty cell:

```css
grid-template-areas:
  "header header"
  ".      main"
  "footer footer";
```

This is one of the clearest ways to write page layouts — the CSS reads almost like a picture of the design.

[↑ Back to Contents](#contents)

---

## Grid Item Properties

These are set on the **children** of the grid container.

---

### `grid-column`

Places an item across column lines.

```css
.item {
  grid-column: 1 / 3; /* start at line 1, end at line 3 (spans 2 cols) */
  grid-column: 1 / span 2; /* same result — span 2 from line 1 */
  grid-column: 1 / -1; /* span ALL columns (-1 = last line) */
}
```

---

### `grid-row`

Places an item across row lines. Same syntax as `grid-column`.

```css
.item {
  grid-row: 1 / 3; /* start at row line 1, end at row line 3 */
  grid-row: 2 / span 3; /* start at row 2, span 3 rows downward */
}
```

---

### `grid-area`

Either assigns an item to a named area (from `grid-template-areas`), or is a compact shorthand for row and column placement.

```css
.item {
  grid-area: sidebar; /* matches a name from grid-template-areas */
}

/* Longhand shorthand: row-start / col-start / row-end / col-end */
.item {
  grid-area: 1 / 2 / 3 / 4;
}
```

[↑ Back to Contents](#contents)

---

## Common Grid Patterns

**Basic 3-column card grid:**

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}
```

**Responsive card grid (no media queries needed):**

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}
```

This is one of the most powerful patterns in CSS. `auto-fit` creates as many columns as fit, and `minmax(250px, 1fr)` ensures each column is at least 250px wide — the grid re-flows automatically as the viewport changes.

**Classic page layout (header / sidebar / main / footer):**

```css
.page {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  min-height: 100vh;
  gap: 1rem;
}
header {
  grid-area: header;
}
aside {
  grid-area: sidebar;
}
main {
  grid-area: main;
}
footer {
  grid-area: footer;
}
```

**Holy Grail (header / left sidebar / main / right sidebar / footer):**

```css
.page {
  display: grid;
  grid-template-columns: 180px 1fr 180px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header  header"
    "sidebar main    aside"
    "footer  footer  footer";
  min-height: 100vh;
}
```

**Feature span (first card spans 2 of 3 columns):**

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
.featured {
  grid-column: span 2;
}
```

[↑ Back to Contents](#contents)

---

## Flexbox vs Grid — When to Use Which

|                    | Flexbox                                     | CSS Grid                                       |
| ------------------ | ------------------------------------------- | ---------------------------------------------- |
| **Dimensions**     | One-dimensional (row **or** column)         | Two-dimensional (rows **and** columns)         |
| **Control**        | Content drives size                         | You define the structure                       |
| **Best for**       | Navbars, toolbars, button groups, centering | Page layouts, card grids, complex arrangements |
| **Alignment**      | Excellent — especially along one axis       | Excellent — across both axes simultaneously    |
| **Item placement** | Items flow in order                         | Items can be placed anywhere on the grid       |

> They're not competing tools — use **Grid for the overall page layout** and **Flexbox for the components** within it. They compose well together.

[↑ Back to Contents](#contents)

---

## References

- [Complete Guide to Grid — CSS-Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [MDN CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [Flexbox — Interneting Is Hard](https://internetingishard.com/html-and-css/flexbox/)
- 🔗 [Grid Garden (game)](https://cssgridgarden.com/) — learn grid by playing

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
