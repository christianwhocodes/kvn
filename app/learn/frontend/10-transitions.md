<!-- ramani: app/learn/frontend/10-transitions.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Transitions

## Contents

- [What are Transitions?](#what-are-transitions)
- [Pseudo-classes](#pseudo-classes)
- [The Transition Properties](#the-transition-properties)
- [Transition Shorthand](#transition-shorthand)
- [Multiple Transitions](#multiple-transitions)
- [Real-World Challenge](#real-world-challenge)
- [References](#references)

---

## What are Transitions?

A **transition** smoothly animates a CSS property change from one value to another over a set period of time.

Without a transition, changes are instantaneous — properties snap from their old value to the new one. With a transition, the browser interpolates between values so the change looks smooth.

**Example:** a button that changes colour when hovered — without a transition it snaps, with one it fades.

```css
/* Without transition — snaps instantly */
button:hover {
  background-color: blue;
}

/* With transition — fades over 0.3s */
button {
  background-color: green;
  transition: background-color 0.3s ease;
}
button:hover {
  background-color: blue;
}
```

> **Key rule:** The `transition` property is **always placed on the base element**, not on the pseudo-class. That way, the transition plays both when entering the hover state _and_ when leaving it (un-hovering). If you put it on `:hover` instead, the animation would only play on the way in — the change would snap back instantly.

[↑ Back to Contents](#contents)

---

## Pseudo-classes

A **pseudo-class** applies styles based on the current **state** of an element, not its position in the HTML. It is what tells CSS _when_ to trigger a style change — and therefore _when_ a transition should play.

```css
/* Formula: selector:pseudo-class { properties } */
.heading:hover {
  color: brown;
  font-size: 25px;
}
```

Common pseudo-classes for triggering transitions:

| Pseudo-class | When it activates                        |
| ------------ | ---------------------------------------- |
| `:hover`     | Mouse moves over the element             |
| `:focus`     | Element receives keyboard or click focus |
| `:active`    | Element is being clicked                 |
| `:checked`   | A checkbox or radio is selected          |

> **Note:** You write the pseudo-class rule to define _what_ changes. You write the `transition` on the base element to define _how_ that change is animated. The two work together.

[↑ Back to Contents](#contents)

---

## The Transition Properties

There are four individual transition properties. Together they fully describe one animated change.

### `transition-property`

Specifies **which CSS property** to animate. Use `all` to target every property that changes simultaneously.

```css
.box {
  transition-property: color; /* only animate color */
  transition-property: color, font-size; /* animate both */
  transition-property: all; /* animate everything that changes */
}
```

> Not every CSS property can be transitioned — only properties that have a clear numeric midpoint the browser can interpolate, such as `color`, `font-size`, `opacity`, `width`, `transform`, and `background-color`. Properties like `display` or `font-family` cannot be transitioned.

### `transition-duration`

How long the transition takes to complete. This is **required** — without it, the default is `0s` and nothing animates.

```css
.box {
  transition-duration: 0.5s;
} /* half a second */
.box {
  transition-duration: 2s;
} /* two seconds */
```

### `transition-delay`

How long to **wait** before the transition starts. Useful when you want a pause before an animation begins.

```css
.box {
  transition-delay: 1s;
} /* wait 1 second, then animate */
.box {
  transition-delay: 0s;
} /* no delay (default) */
```

### `transition-timing-function`

Controls the **speed curve** of the transition — how it accelerates and decelerates across its duration.

```css
.box {
  transition-timing-function: linear;
} /* constant speed throughout */
.box {
  transition-timing-function: ease;
} /* slow start, fast middle, slow end (default) */
.box {
  transition-timing-function: ease-in;
} /* slow start, speeds up toward end */
.box {
  transition-timing-function: ease-out;
} /* fast start, slows down toward end */
.box {
  transition-timing-function: ease-in-out;
} /* slow start and slow end */
```

A helpful way to think about `ease-out`: it starts at full speed and gently decelerates to a stop — like a car braking smoothly. This tends to feel the most natural for hover effects.

[↑ Back to Contents](#contents)

---

## Transition Shorthand

All four properties can be written in one line using the `transition` shorthand:

```css
/* transition: property  duration  timing-function  delay */
.box {
  transition: color 0.5s ease 0s;
}

/* The delay can be omitted when it is 0 */
.box {
  transition: color 0.5s ease;
}

/* Use `all` to transition every changing property at once */
.box {
  transition: all 0.5s ease;
}
```

**Full example — an animated button:**

```css
.btn {
  background-color: #c02d28;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  transition: all 0.3s ease; /* ← on the base element */
}

.btn:hover {
  background-color: #8b1f1c;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
```

Because `all` is used, every property that changes on hover (`background-color`, `transform`, `box-shadow`) is animated together with the same timing.

[↑ Back to Contents](#contents)

---

## Multiple Transitions

When different properties need different timings, separate each transition definition with a comma:

```css
.box {
  /* color fades in 0.5s, font-size grows over 1s */
  transition:
    color 0.5s ease,
    font-size 1s ease;
}
```

**Equivalent written longhand:**

```css
.box {
  transition-property: color, font-size;
  transition-duration: 0.5s, 1s;
  transition-timing-function: ease, ease;
  transition-delay: 0s, 0s;
}
```

The values in each longhand list correspond by position — the first duration applies to the first property, the second duration to the second property, and so on.

[↑ Back to Contents](#contents)

---

## Real-World Challenge

This section walks through a practical exercise that puts all of the above together. The full source files are in [`src/06-transitions/`](src/06-transitions/).

### The brief

You have a small webpage with a large title and a navigation menu. Your job is to add hover transitions to both:

| Element                  | What changes on hover | Target value        | Duration | Timing     |
| ------------------------ | --------------------- | ------------------- | -------- | ---------- |
| `.title` (the `<h1>`)    | `color`               | `#1f93ff`           | `1s`     | `ease-out` |
| `.menu-link` (nav links) | `color` + `font-size` | `#1f93ff` / `2.5em` | `1s`     | `ease-out` |

### Starting point

The HTML structure (the key parts):

```html
<!-- begin.html -->
<div class="title-wrapper">
  <h1 class="title">The Website!</h1>
</div>

<div class="menu">
  <div class="menu-item">
    <a href="#" class="menu-link">Home</a>
  </div>
  <div class="menu-item">
    <a href="#" class="menu-link">About Us</a>
  </div>
  <!-- … more items … -->
</div>
```

The relevant starting CSS (from `begin.css`):

```css
.title {
  color: black;
  font-size: 4em;
  /* no transition yet */
}

.menu-link {
  color: black;
  font-size: 2em;
  /* no transition yet */
}
```

### Step-by-step solution

#### Step 1 — Add the pseudo-class rules

Before adding any transition, you need to tell CSS what properties should change and when. That means writing `:hover` rules for both elements.

```css
/* What happens to the title on hover */
.title:hover {
  color: #1f93ff;
}

/* What happens to the menu links on hover */
.menu-link:hover {
  color: #1f93ff;
  font-size: 2.5em;
}
```

At this point the changes work, but they still snap — no animation yet.

#### Step 2 — Add the transitions to the base selectors

Now add the `transition` property to the **base** classes (not the `:hover` rules), so the animation plays in both directions.

```css
/* Transition only the color property */
.title {
  color: black;
  font-size: 4em;
  transition: color 1s ease-out;
}

/* Transition both color and font-size */
.menu-link {
  color: black;
  font-size: 2em;
  transition:
    color 1s ease-out,
    font-size 1s ease-out;
}
```

### Complete solution CSS (`end.css`)

```css
/* ---- Title ---- */
.title {
  margin: 0;
  width: 100%;
  font-weight: 800;
  font-family: Roboto, sans-serif;
  color: black;
  text-transform: uppercase;
  font-size: 4em;
  text-align: center;
  transition: color 1s ease-out; /* ← added */
}

.title:hover {
  color: #1f93ff; /* ← added */
}

/* ---- Menu links ---- */
.menu-link {
  text-decoration: none;
  font-size: 2em;
  text-transform: uppercase;
  font-weight: 800;
  font-family: Roboto, sans-serif;
  color: black;
  transition:
    color 1s ease-out,
    font-size 1s ease-out; /* ← added */
}

.menu-link:hover {
  color: #1f93ff; /* ← added */
  font-size: 2.5em; /* ← added */
}
```

### Why not use `transition: all`?

You _could_ use `transition: all 1s ease-out` on `.menu-link` and it would work here. The reason to be specific (`color`, `font-size`) is intentionality — if you later add other styles to `.menu-link:hover` that you do _not_ want animated, `all` would unexpectedly animate those too. Being explicit keeps things predictable.

### What to notice when you run it

- Hover over the title: the colour fades from black to blue over one second.
- Hover over a menu item: the text colour fades _and_ the text grows simultaneously.
- Move the mouse away: both animate smoothly back to their original state — because the `transition` is on the base element, not the `:hover`.

[↑ Back to Contents](#contents)

---

## References

- [CSS Transitions — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
- [Transition — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)
- [CSS Transitions — CSS-Tricks](https://css-tricks.com/almanac/properties/t/transition/)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
