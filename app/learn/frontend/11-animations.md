<!-- ramani: app/learn/frontend/11-animations.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Animations

## Contents

- [Transitions vs Animations](#transitions-vs-animations)
- [Defining Keyframes](#defining-keyframes)
- [Applying an Animation](#applying-an-animation)
- [Timing Properties](#timing-properties)
- [Behaviour Properties](#behaviour-properties)
- [Animation Shorthand](#animation-shorthand)
- [Real-World Challenge](#real-world-challenge)
- [References](#references)

---

## Transitions vs Animations

|                | Transitions                             | Animations                            |
| -------------- | --------------------------------------- | ------------------------------------- |
| **Trigger**    | Requires a state change (e.g. `:hover`) | Run automatically — no trigger needed |
| **Steps**      | Two states: before and after            | Can have many steps                   |
| **Looping**    | Can't loop                              | Can repeat any number of times        |
| **Definition** | Inline on the element                   | Defined separately with `@keyframes`  |

[↑ Back to Contents](#contents)

---

## Defining Keyframes

Use `@keyframes` to describe the steps of an animation. You give it a name, then define what the element looks like at each step. The `@keyframes` block is written independently of any element — you apply it to elements separately.

### Two-step animation: `from` / `to`

The simplest form. `from` is the starting state, `to` is the ending state.

```css
@keyframes grow {
  from {
    width: 50px;
    height: 50px;
    background-color: red;
  }
  to {
    width: 50px;
    height: 100px;
    background-color: green;
  }
}
```

### Multi-step animation: percentages

Use percentages to add intermediate steps. `0%` = start, `100%` = end. You can add as many steps between them as you need.

```css
@keyframes bounce {
  0% {
    transform: translateY(0);
    background-color: blue;
  }
  50% {
    transform: translateY(-50px);
    background-color: orange;
  }
  100% {
    transform: translateY(0);
    background-color: blue;
  }
}
```

> **Be explicit!** Include all the properties you want to control at each step. If you leave a property out at a step, the browser may interpolate it in unexpected ways.

> **Naming:** `from`/`to` and `0%`/`100%` are interchangeable — `from` is just an alias for `0%` and `to` for `100%`. You can mix them if you like, though using one style consistently is clearer.

[↑ Back to Contents](#contents)

---

## Applying an Animation

Add the animation to an element with `animation-name` and `animation-duration`. These two are the minimum required — without a duration the default is `0s` and nothing plays.

```css
.box {
  animation-name: grow; /* must match the @keyframes name exactly */
  animation-duration: 2s; /* required — without this, nothing plays */
}
```

The `animation-name` value must match the name you gave in `@keyframes` exactly — it is case-sensitive.

[↑ Back to Contents](#contents)

---

## Timing Properties

### `animation-duration`

How long one full cycle of the animation takes.

```css
.box {
  animation-duration: 1s;
}
.box {
  animation-duration: 500ms;
}
```

### `animation-delay`

How long to wait before the animation starts. Useful when sequencing multiple animations so they play one after another.

```css
.box {
  animation-delay: 1s;
} /* wait 1 second before starting */
.box {
  animation-delay: 0s;
} /* no delay (default) */
```

> When you have two animations playing in sequence, the delay of the second animation is typically set to match the duration of the first (plus any gap you want between them). For example: first animation takes `1.5s`, you want a `0.5s` gap, so the second animation gets `animation-delay: 2s`.

### `animation-iteration-count`

How many times the animation repeats before stopping.

```css
.box {
  animation-iteration-count: 3;
} /* plays 3 times */
.box {
  animation-iteration-count: infinite;
} /* loops forever */
```

### `animation-timing-function`

Controls the speed curve — how the animation accelerates and decelerates across each cycle. Uses the same values as `transition-timing-function`.

```css
.box {
  animation-timing-function: linear;
} /* constant speed */
.box {
  animation-timing-function: ease;
} /* slow start, fast middle, slow end (default) */
.box {
  animation-timing-function: ease-in;
} /* slow start, speeds up toward end */
.box {
  animation-timing-function: ease-out;
} /* fast start, slows toward end */
.box {
  animation-timing-function: ease-in-out;
} /* slow start and slow end */
```

#### Custom Timing Functions (`cubic-bezier`)

For completely customized timing beyond the standard keywords (like `ease` or `ease-in`), you can define your own progression curve using a `cubic-bezier()` function.

This relies on two points mapped on an x/y axis, where the x-axis represents the time passed and the y-axis represents the animation's progression.

```css
/* Syntax: cubic-bezier(x1, y1, x2, y2) */
.box {
  /* Starts slow, speeds up rapidly, then slows down slightly */
  animation-timing-function: cubic-bezier(0.62, 0.15, 0.4, 0.9);
}
```

- **The Coordinates:** The function takes four values representing the x and y coordinates of two control points: `(x1, y1, x2, y2)`.
- **Overshooting:** While your `x` values (time) must strictly remain between `0` and `1`, your `y` values (progression) _can_ exceed `1` or go below `0`. This forces the progression to go over 100%, creating an elastic or "bounce" effect where the element overshoots its final state before snapping back.
- **Visualizing:** Because these numbers are hard to guess, it's heavily recommended to use a visualizer tool like [cubic-bezier.com](https://cubic-bezier.com) to physically drag the curve and generate the exact CSS values.
- **Where to use it:** You can use `cubic-bezier()` anywhere a standard timing function is expected (both in `animation-timing-function` and `transition-timing-function`).

[↑ Back to Contents](#contents)

---

## Behaviour Properties

### `animation-direction`

Controls the playback direction of each cycle.

```css
.box {
  animation-direction: normal;
} /* default — plays start to end */
.box {
  animation-direction: reverse;
} /* plays end to start */
.box {
  animation-direction: alternate;
} /* plays forward, then backward, then forward… */
.box {
  animation-direction: alternate-reverse;
} /* plays backward first, then forward */
```

### `animation-fill-mode`

Controls what styles apply to the element **before** the animation starts and **after** it ends. This is most noticeable when there is a delay or when the animation runs only once.

```css
.box {
  animation-fill-mode: none;
} /* default — element reverts to its base styles after finishing */
.box {
  animation-fill-mode: forwards;
} /* keeps the final keyframe styles after finishing */
.box {
  animation-fill-mode: backwards;
} /* applies the first keyframe styles during the delay period */
.box {
  animation-fill-mode: both;
} /* applies both: first keyframe during delay, last keyframe after end */
```

**Why this matters — a common problem:**

Without `fill-mode`, a fade-in animation will snap back to invisible once it finishes:

```css
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* ❌ Element fades in, then snaps back to invisible */
.element {
  animation-name: fadeIn;
  animation-duration: 0.5s;
}

/* ✅ Element fades in and stays visible */
.element {
  animation-name: fadeIn;
  animation-duration: 0.5s;
  animation-fill-mode: forwards;
}
```

**When to use `both`:**

If your animation has a delay _and_ you want to retain the end state, use `both`. It applies the `from` keyframe during the delay (preventing a flash of the unstyled element) and keeps the `to` keyframe after the animation ends.

```css
.element {
  animation-name: fadeIn;
  animation-duration: 0.5s;
  animation-delay: 2s;
  animation-fill-mode: both; /* invisible during the 2s wait, stays visible after fading in */
}
```

[↑ Back to Contents](#contents)

---

## Animation Shorthand

All seven main properties in one line:

```css
/* animation: name  duration  timing-function  delay  iteration-count  direction  fill-mode */
.box {
  animation: grow 1s ease-in 0s 4 alternate forwards;
}

/* Shorthand works with cubic-bezier as well */
.circle {
  animation: size-down cubic-bezier(1, 0, 1, 1) 0.5s 1 alternate both;
}
```

Order: **name → duration → timing-function → delay → iteration-count → direction → fill-mode**

> **Duration vs delay:** Both are time values. The browser always reads the **first** time value as `duration` and the **second** as `delay`. If you only supply one, it is the duration.

Common shorthand patterns:

```css
/* Infinite loop, no delay */
.spinner {
  animation: spin 1s linear infinite;
}

/* One-shot fade-in, retain end styles */
.hero {
  animation: fadeIn 0.8s ease-out forwards;
}

/* Fade-in with a 2s delay, retain end styles */
.title {
  animation: fadeIn 1s ease-out 2s both;
}
```

**Full worked example:**

```css
@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

.badge {
  animation: pulse 2s ease-in-out infinite;
}
```

[↑ Back to Contents](#contents)

---

## Real-World Challenge

This section walks through a practical challenge that uses everything above. The full source files are in [`src/07-animations/`](src/07-animations/).

### The brief

You have a full-screen landing page — a hero image with a title centred over it. Your job is to animate it so that:

1. The background **fades in and expands from left to right** (`opacity: 0` → `1`, `width: 0%` → `100%`)
2. After the background animation, **the title fades in** (`opacity: 0` → `1`)

| Animation         | Element          | Keyframes        | Duration | Delay | Timing     | Fill mode |
| ----------------- | ---------------- | ---------------- | -------- | ----- | ---------- | --------- |
| Background reveal | `.image-wrapper` | `expand-fade-in` | `1.5s`   | `0s`  | `ease-out` | `both`    |
| Text fade-in      | `.title`         | `fade-in`        | `1s`     | `2s`  | `ease-out` | `both`    |

**Why is the title delay `2s` when the brief says `0.5s`?**

The 0.5s in the brief is the _gap_ between the two animations, not the title's delay directly. The title must wait for the background to finish (1.5s) plus the gap (0.5s) before it starts: **1.5 + 0.5 = 2s**.

### Starting point

The HTML (relevant part):

```html
<!-- begin.html -->
<div class="image-wrapper">
  <h1 class="title">Be the best version of you.</h1>
</div>
```

The starting CSS (`begin.css`):

```css
.image-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: url("main.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  /* no animation yet */
}

.title {
  font-size: 4em;
  text-transform: uppercase;
  font-family: Sen;
  /* no animation yet */
}
```

### Step-by-step solution

#### Step 1 — Write the `@keyframes`

Define both animations before applying them to any element.

```css
/* Background fades in and expands left to right */
@keyframes expand-fade-in {
  from {
    opacity: 0%;
    width: 0%;
  }
  to {
    opacity: 100%;
    width: 100%;
  }
}

/* Title fades in */
@keyframes fade-in {
  from {
    opacity: 0%;
  }
  to {
    opacity: 100%;
  }
}
```

> `opacity: 0%` and `opacity: 0` (and `opacity: 100%` vs `opacity: 1`) are equivalent — percentages are valid in modern CSS.

#### Step 2 — Apply the background animation

Add the animation to `.image-wrapper`. Use `fill-mode: both` so it starts invisible and stays fully visible after finishing.

```css
.image-wrapper {
  /* … existing styles … */
  animation-name: expand-fade-in;
  animation-duration: 1.5s;
  animation-timing-function: ease-out;
  animation-fill-mode: both;
}
```

#### Step 3 — Apply the title animation

Add the animation to `.title` with a `2s` delay so it waits for the background to finish.

```css
.title {
  /* … existing styles … */
  animation-name: fade-in;
  animation-duration: 1s;
  animation-timing-function: ease-out;
  animation-delay: 2s;
  animation-fill-mode: both;
}
```

**Why `both` on the title, not just `forwards`?**

The title has a 2-second delay. Without `fill-mode: backwards` (which `both` includes), the element would show at its normal opacity during that 2-second wait, then jump to invisible as the fade-in starts — a visible flash. `both` applies the `from` keyframe (`opacity: 0%`) during the delay, keeping it hidden until the animation begins, then retains the `to` state (`opacity: 100%`) at the end.

### Complete solution CSS

```css
/* ---- Keyframes ---- */
@keyframes expand-fade-in {
  from {
    opacity: 0%;
    width: 0%;
  }
  to {
    opacity: 100%;
    width: 100%;
  }
}

@keyframes fade-in {
  from {
    opacity: 0%;
  }
  to {
    opacity: 100%;
  }
}

/* ---- Elements ---- */
.image-wrapper {
  margin: 0;
  padding: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: url("main.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  animation-name: expand-fade-in; /* ← added */
  animation-duration: 1.5s; /* ← added */
  animation-timing-function: ease-out; /* ← added */
  animation-fill-mode: both; /* ← added */
}

.title {
  font-size: 4em;
  text-transform: uppercase;
  margin: 0;
  font-family: Sen;
  text-align: center;
  animation-name: fade-in; /* ← added */
  animation-duration: 1s; /* ← added */
  animation-timing-function: ease-out; /* ← added */
  animation-delay: 2s; /* ← added: 1.5s + 0.5s gap */
  animation-fill-mode: both; /* ← added */
}
```

### The full timeline

```
0s ──────────────── 1.5s ─── 2s ─────────────── 3s
│                    │        │                   │
│  background grows  │  gap   │  title fades in   │
│  and fades in      │ 0.5s   │  over 1s          │
```

[↑ Back to Contents](#contents)

---

## References

- [CSS Animations — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)
- [@keyframes — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/at-rule/keyframes)
- [CSS Animation — CSS-Tricks](https://css-tricks.com/almanac/properties/a/animation/)
- [Animation on Codepen](https://codepen.io/topics/animation) — lots of examples to learn from
- [Cubic-Bezier Visualizer](https://cubic-bezier.com) — a great tool for building custom timing functions

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
