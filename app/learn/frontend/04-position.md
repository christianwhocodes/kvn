<!-- ramani: app/learn/frontend/04-position.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Position

## Contents

- [What is Positioning?](#what-is-positioning)
- [The Five Position Values](#the-five-position-values)
- [Offset Properties](#offset-properties)
- [z-index and Stacking](#z-index-and-stacking)
- [Common Patterns](#common-patterns)
- [References](#references)

---

## What is Positioning?

By default, elements follow **normal document flow** — block elements stack vertically, inline elements sit in a line. The `position` property lets you step outside that flow and place elements precisely, independently of surrounding content.

Understanding `position` is also a prerequisite for pseudo-element techniques (see [`15-pseudo-elements.md`](15-pseudo-elements.md)), absolute-positioned overlays, sticky navigation, and the classic centring trick used in [`09-transforms.md`](09-transforms.md).

[↑ Back to Contents](#contents)

---

## The Five Position Values

### `position: static`

The default for every element. Elements are placed by the normal document flow; the offset properties (`top`, `right`, `bottom`, `left`) have no effect. A `static` element is **not considered positioned** — which matters when its children try to use `position: absolute`.

```css
.box {
  position: static; /* default — you almost never write this explicitly */
}
```

---

### `position: relative`

The element **stays in the normal flow** — it still occupies its original space and surrounding elements are unaffected. You can then nudge it with offset properties.

```css
.box {
  position: relative;
  top: 20px; /* moves 20px down from its normal position */
  left: 10px; /* moves 10px right */
}
```

The most common use of `position: relative` is **not** to move the element itself, but to create a **positioning context** for absolutely positioned children. Once a parent has `position: relative`, any `position: absolute` child inside it is anchored to that parent.

```css
.card {
  position: relative; /* makes .card the reference point for absolute children */
}
```

---

### `position: absolute`

The element is **removed from the normal flow** — other elements act as if it doesn't exist. It is then positioned relative to the nearest ancestor with a `position` value other than `static`.

If no positioned ancestor exists, it falls back to the **initial containing block** — effectively the `<html>` element.

```css
.card {
  position: relative; /* ← establishes the positioning context */
}

.badge {
  position: absolute;
  top: 8px;
  right: 8px; /* pinned to the top-right corner of .card */
}
```

> **The golden rule:** when using `position: absolute`, always check what it is positioned _relative to_. If no ancestor has a non-static position, the element will jump to an unexpected ancestor — usually `<body>` or `<html>`.

---

### `position: fixed`

Like absolute, but positioned relative to the **viewport** rather than any ancestor. It stays locked in place as the page scrolls.

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
}

.back-to-top {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
}
```

> Fixed elements are removed from normal flow, so content that scrolls behind them needs room. A fixed navbar 60px tall means `<body>` needs `padding-top: 60px` to prevent content from hiding under it.

---

### `position: sticky`

A hybrid of `relative` and `fixed`. The element scrolls normally with the page until it hits a specified threshold (`top`, `bottom`, etc.), then locks in place like a fixed element. Crucially, it can never escape its parent — once the parent scrolls out of view, the sticky element goes with it.

```css
.section-title {
  position: sticky;
  top: 0; /* sticks when it reaches the top of the viewport */
  background: white; /* needs a background — content scrolls behind it */
  z-index: 10;
}
```

`position: sticky` requires the parent to have enough height to scroll through. If the parent is only as tall as the sticky element, nothing will stick. Also, an ancestor with `overflow: hidden` or `overflow: auto` will break stickiness.

[↑ Back to Contents](#contents)

---

## Offset Properties

`top`, `right`, `bottom`, and `left` control where a positioned element sits. They only have effect when `position` is anything other than `static`.

| Property | Distance from...                                              |
| -------- | ------------------------------------------------------------- |
| `top`    | Top edge of the positioning context (or viewport for `fixed`) |
| `right`  | Right edge of the positioning context                         |
| `bottom` | Bottom edge of the positioning context                        |
| `left`   | Left edge of the positioning context                          |

Values can be any CSS length unit — `px`, `%`, `rem`, `vh`, etc.

```css
.box {
  position: absolute;
  top: 0;
  right: 0; /* pinned to the top-right corner */
}

.box {
  position: absolute;
  bottom: 1rem;
  left: 50%; /* 50% from the left edge of the positioned ancestor */
}
```

### `inset` shorthand

`inset` is a shorthand for all four offsets at once, using the same TRouBLe order as `margin` and `padding`:

```css
.overlay {
  position: absolute;
  inset: 0; /* top: 0; right: 0; bottom: 0; left: 0 — covers the whole parent */
}

.box {
  position: absolute;
  inset: 10px 20px; /* top/bottom: 10px | left/right: 20px */
}
```

`inset: 0` on an absolute element is the clean way to make it cover its entire positioned parent.

[↑ Back to Contents](#contents)

---

## z-index and Stacking

When positioned elements overlap, `z-index` controls which one appears on top. Higher values sit closer to the viewer. The default is `auto` (effectively `0`).

```css
.navbar {
  z-index: 100;
}
.modal-overlay {
  z-index: 200;
}
.modal {
  z-index: 201;
} /* above the overlay */
.tooltip {
  z-index: 300;
}
```

> `z-index` only works on **positioned elements** (`relative`, `absolute`, `fixed`, or `sticky`). It has no effect on `static` elements.

### Stacking contexts

A **stacking context** is an independent z-axis layer. Elements inside one are stacked relative to each other, and the entire context is treated as a single unit against the rest of the page — meaning no child can ever appear above or below elements _outside_ its stacking context, regardless of its `z-index` value.

A new stacking context is created by any element that has:

- `position` other than `static` **and** a `z-index` value other than `auto`
- `opacity` less than `1`
- `transform`, `filter`, or `will-change` set to anything other than `none`

**The classic z-index trap:**

```css
/* ❌ The tooltip can never escape .card's stacking context */
.card {
  position: relative;
  z-index: 1;
}
.tooltip {
  position: absolute;
  z-index: 9999;
}
/* .tooltip is still behind any element outside .card with z-index: 2 */

/* ✅ Fix: raise .card's z-index, or move the tooltip outside .card in the HTML */
```

When a `z-index` isn't working as expected, inspect the ancestor chain for stacking contexts that are capping it.

[↑ Back to Contents](#contents)

---

## Common Patterns

**Badge pinned to a card corner:**

```css
.card {
  position: relative;
}

.badge {
  position: absolute;
  top: 12px;
  right: 12px;
}
```

---

**Full-cover overlay:**

```css
.card {
  position: relative;
  overflow: hidden;
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
}
```

---

**Centre a child inside its parent (the translate trick):**

```css
.parent {
  position: relative;
}

.child {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  /* top/left move the child's top-left corner to the parent's centre;
     translate(-50%, -50%) shifts it back by half its own dimensions */
}
```

---

**Fixed navbar with body compensation:**

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 60px;
  z-index: 100;
}

body {
  padding-top: 60px; /* prevents content from hiding under the navbar */
}
```

---

**Sticky section headings:**

```css
.section-heading {
  position: sticky;
  top: 0;
  background: white;
  padding: 0.5rem 0;
  z-index: 10;
}
```

---

**Tooltip above its trigger:**

```css
.trigger {
  position: relative;
  display: inline-block;
}

.tooltip {
  position: absolute;
  bottom: calc(100% + 8px); /* 8px above the trigger element */
  left: 50%;
  transform: translateX(-50%); /* centred horizontally */
  white-space: nowrap;
  z-index: 50;
}
```

[↑ Back to Contents](#contents)

---

## References

- [position — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [top / right / bottom / left — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/top)
- [inset — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/inset)
- [z-index — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)
- [The Stacking Context — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
- [position — CSS-Tricks](https://css-tricks.com/almanac/properties/p/position/)
- [What No One Told You About z-index — Philip Walton](https://philipwalton.com/articles/what-no-one-told-you-about-z-index/)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
