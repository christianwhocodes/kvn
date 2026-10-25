<!-- ramani: app/learn/frontend/03-box-model.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# The Box Model

## Contents

- [What is the Box Model?](#what-is-the-box-model)
- [Box Model Properties](#box-model-properties)
- [Shorthand Values (TRouBLe)](#shorthand-values-trouble)
- [Box Model Types](#box-model-types)
- [References](#references)

---

## What is the Box Model?

Every HTML element is a box. The box model describes the layers that surround content, from the inside out:

```
┌─────────────────────────────┐
│           MARGIN            │
│  ┌───────────────────────┐  │
│  │        BORDER         │  │
│  │  ┌─────────────────┐  │  │
│  │  │     PADDING     │  │  │
│  │  │  ┌───────────┐  │  │  │
│  │  │  │  CONTENT  │  │  │  │
│  │  │  └───────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

🔗 [Interactive Box Model Demo on CodePen](https://codepen.io/jen4web/pen/JmweGL?editors=1100)

[↑ Back to Contents](#contents)

---

## Box Model Properties

### `border`

Requires **width**, **style**, and **color** to display. Without all three, nothing renders.

```css
/* Longhand */
.box {
  border-width: 5px;
  border-style: solid;
  border-color: #c02d28;
}

/* Shorthand */
.box {
  border: 1px solid red;
}
```

**Style values:** `solid`, `dotted`, `dashed`, `double`, `groove`, `ridge`, `inset`, `outset`, `none`, `hidden`

Target individual sides: `border-top`, `border-right`, `border-bottom`, `border-left`

---

### `border-radius`

Creates rounded corners. Use a large value for pills or circles.

```css
.rounded {
  border-radius: 10px;
} /* all corners */
.pill {
  border-radius: 999px;
} /* pill shape on a wide element */
.circle {
  border-radius: 50%;
} /* perfect circle on a square element */
.custom {
  border-top-left-radius: 10px;
} /* one corner only */
```

---

### `box-shadow`

Adds a shadow behind or inside an element. Doesn't affect layout — surrounding elements are unaffected.

```css
/* box-shadow: offset-x  offset-y  blur  spread  color */
.card {
  box-shadow: 2px 4px 8px 0px rgba(0, 0, 0, 0.15);
}
```

| Value      | Description                                                 |
| ---------- | ----------------------------------------------------------- |
| `offset-x` | Horizontal shift — positive = right, negative = left        |
| `offset-y` | Vertical shift — positive = down, negative = up             |
| `blur`     | Blur radius — `0` = hard edge, higher = softer              |
| `spread`   | Expands (+) or contracts (-) the shadow. `0` = element size |
| `color`    | Shadow colour — `rgba()` for transparency                   |

```css
.card {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
} /* soft drop shadow  */
.input {
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1);
} /* inset (inside)    */
.glow {
  box-shadow: 0 0 16px rgba(192, 45, 40, 0.5);
} /* glow — zero offset*/

/* Stacked shadows — comma-separated */
.btn {
  box-shadow:
    0 1px 3px rgba(0, 0, 0, 0.12),
    0 4px 12px rgba(0, 0, 0, 0.08);
}
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow)

---

### `padding`

Space **between the content and the border**. Values must always be **positive**.

```css
p {
  padding: 20px;
} /* all four sides */
p {
  padding: 10px 30px;
} /* top/bottom | left/right */
p {
  padding: 5% 0 20px 1rem;
} /* top | right | bottom | left */
p {
  padding-left: 15px;
} /* one side only */
```

---

### `margin`

Space **outside the border**. Unlike padding, values may be positive or negative.

```css
p {
  margin: 20px;
}
p {
  margin: 10px 30px;
}
p {
  margin: 5% 0 20px 1rem;
}
p {
  margin-left: 15px;
}
```

**Centering a block element horizontally:**

```css
.container {
  width: 80%;
  margin: 0 auto; /* top/bottom: 0 | left/right: auto */
}
```

`auto` tells the browser to split the remaining horizontal space evenly between the left and right margins, which centers the element within its parent.

---

### `width` and `height`

Controls the size of the element's content area. When using `box-sizing: border-box` (recommended), padding and border are included in that measurement.

**The cardinal rule for height:** avoid setting an explicit `height` on content containers — let them grow to fit their content. Use `min-height` when you need a floor, and reserve `height` for genuinely fixed-size elements like avatars or hero images.

#### Units at a glance

| Unit   | Relative to                                             | Common use                          |
| ------ | ------------------------------------------------------- | ----------------------------------- |
| `px`   | Nothing — fixed pixels                                  | Borders, icons, fixed-size elements |
| `%`    | Parent element's **same dimension**                     | Responsive widths                   |
| `em`   | Current element's `font-size`                           | Typography-linked sizing            |
| `rem`  | Root `<html>` `font-size`                               | Consistent sizing across components |
| `vw`   | Viewport width                                          | Full-width sections                 |
| `vh`   | Viewport height                                         | Full-screen sections                |
| `svh`  | Small viewport height (browser chrome visible)          | Safe mobile full-screen             |
| `dvh`  | Dynamic viewport height (updates as chrome shows/hides) | Mobile hero sections                |
| `auto` | Computed by the browser                                 | Default — usually the right choice  |

#### `auto`

`auto` lets the browser calculate the value from context:

- **Width on a block element** — expands to fill the parent (the default)
- **Width on an inline or flex/grid item** — shrinks to fit the content
- **Height on anything** — grows to fit the content (the default; almost always correct)
- **Horizontal margins** — splits remaining space evenly, centering the element

#### `%` — the height trap

Width percentages are reliable:

```css
.column {
  width: 50%;
} /* always half the parent's content width */
```

Height percentages are the classic trap: `height: 100%` means "100% of the parent's height" — but **only if the parent has an explicit height set**. When the parent's height is `auto` (the default), `height: 100%` resolves to nothing.

```css
/* ❌ Doesn't work — body has auto height by default */
.full-page {
  height: 100%;
}

/* ✅ Works — every ancestor has an explicit height */
html,
body {
  height: 100%;
}
.full-page {
  height: 100%;
}

/* ✅ Simpler — use viewport units instead */
.full-page {
  min-height: 100vh;
}
```

#### Viewport units — `vh`, `vw`, `svh`, `dvh`

Viewport units are always relative to the browser **window**, not any parent element — making them reliable for full-screen layouts regardless of nesting depth.

```css
.hero {
  min-height: 100vh;
} /* at least one full screen tall */
.strip {
  width: 100vw;
} /* exactly one screen wide */
```

**The mobile browser chrome problem:** on phones, the address bar shows and hides as you scroll, changing the visible viewport height. `100vh` is calculated when the bar is hidden (maximum height), so it can be taller than the visible screen on load. Three modern units solve this:

| Unit  | Measured when...                                    |
| ----- | --------------------------------------------------- |
| `lvh` | Browser chrome **hidden** — largest possible height |
| `svh` | Browser chrome **fully visible** — never overflows  |
| `dvh` | Updates **dynamically** as chrome shows/hides       |

```css
/* Reliable for mobile hero sections */
.hero {
  min-height: 100svh;
}
```

**`height` vs `min-height`:** always prefer `min-height` for full-screen sections. If content grows taller than the viewport, `height: 100vh` clips it; `min-height: 100vh` lets the section expand.

#### Content-based keywords

Three special values let the content itself dictate the size, bypassing the parent entirely:

| Value         | Behaviour                                                                            |
| ------------- | ------------------------------------------------------------------------------------ |
| `min-content` | Shrinks to the smallest size without overflowing (wraps text as tightly as possible) |
| `max-content` | Expands to fit everything on one line, ignoring the parent's width                   |
| `fit-content` | Like `max-content`, but caps at the parent's width                                   |

```css
.tag {
  width: max-content;
} /* always as wide as its text label, never wraps */
.card {
  width: fit-content;
} /* wide as content but can't overflow parent */
```

#### `min-width`, `max-width`, `min-height`, `max-height`

These constrain size while still letting the element respond naturally to its content or container:

```css
.container {
  width: 90%; /* responsive — shrinks on small screens */
  max-width: 1200px; /* but never wider than 1200px */
  margin: 0 auto; /* centred */
}

.sidebar {
  width: 25%;
  min-width: 200px; /* never collapses below a usable size */
}

.card {
  min-height: 120px; /* always at least this tall; grows with content */
}
```

The `width: 90%; max-width: 1200px; margin: 0 auto` combination is the standard page-width container pattern — responsive on small screens, capped at a comfortable reading width on large ones.

---

### `display`

Every HTML tag is either block or inline by default. You can override this with `display`.

| Value          | Behaviour                                  |
| -------------- | ------------------------------------------ |
| `block`        | Starts on a new line, takes full width     |
| `inline`       | Flows within text, only as wide as content |
| `inline-block` | Flows inline but respects width/height     |
| `flex`         | Enables Flexbox layout on the element      |
| `grid`         | Enables CSS Grid layout on the element     |
| `none`         | Removes the element from the page entirely |

> `flex` and `grid` are introduced in their own files — see [`05-flexbox.md`](05-flexbox.md) and [`06-css-grid.md`](06-css-grid.md). For placing elements outside the normal flow, see [`04-position.md`](04-position.md).

[↑ Back to Contents](#contents)

---

## Shorthand Values (TRouBLe)

When a property like `padding` or `margin` takes multiple values, they always go **clockwise starting from the top**: Top → Right → Bottom → Left.

Mnemonic: **TRouBLe**

| Values given               | Applied to                                |
| -------------------------- | ----------------------------------------- |
| `padding: 5em`             | All 4 sides                               |
| `padding: 1em 5em`         | Top/Bottom = 1em, Left/Right = 5em        |
| `padding: 1em 3em 5em`     | Top = 1em, Left/Right = 3em, Bottom = 5em |
| `padding: 1em 3em 5em 7em` | Top, Right, Bottom, Left (clockwise)      |

The same pattern applies to `margin`, `border-width`, `border-radius`, and any other 4-sided shorthand.

[↑ Back to Contents](#contents)

---

## Box Model Types

There are two ways the browser can interpret what `width` means, controlled by `box-sizing`.

### Content Box (default)

`width` refers to the **content area only**. Padding and border are added _on top of_ that width, so the element ends up wider than what you set.

```
Total width = content width + padding-left + padding-right + border-left + border-right
```

This is confusing because setting `width: 200px` with `padding: 20px` gives you a 240px-wide box, not 200px.

### Border Box ✅ (recommended)

`width` refers to the space from **border to border** — it already includes padding and border. The element is exactly as wide as what you set.

```
Total width = what you set as width  (padding and border live inside it)
```

This is much easier to reason about. Apply it globally at the top of every CSS file:

```css
html {
  box-sizing: border-box;
}
*,
*:before,
*:after {
  box-sizing: inherit;
}
```

Using `inherit` instead of setting `border-box` directly on `*` lets third-party components opt out if they need to — a defensive pattern recommended by Paul Irish.

📖 [Why border-box? — Paul Irish](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)

[↑ Back to Contents](#contents)

---

## References

- [The CSS Box Model — CSS-Tricks](https://css-tricks.com/the-css-box-model/)
- [CSS box-sizing — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)
- [Border-box FTW — Paul Irish](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)
- [The Box Model — Interneting Is Hard](https://internetingishard.com/html-and-css/css-box-model/)
- [Viewport units — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/length#viewport-percentage_lengths)
- [The large, small, and dynamic viewport units — web.dev](https://web.dev/blog/viewport-units)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
