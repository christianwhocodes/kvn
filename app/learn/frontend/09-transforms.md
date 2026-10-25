<!-- ramani: app/learn/frontend/09-transforms.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Transforms

## Contents

- [The `transform` Property](#the-transform-property)
- [Scaling](#scaling)
- [Translation](#translation)
- [Rotation](#rotation)
- [Skew](#skew)
- [Transform Origin](#transform-origin)
- [Combining Transforms](#combining-transforms)
- [Mini Challenges](#mini-challenges)
- [Real-World Challenge](#real-world-challenge)
- [References](#references)

---

## The `transform` Property

The `transform` property lets you visually change an element — moving it, resizing it, or rotating it — by applying one or more **transform functions**.

```css
/* Syntax: transform: function(value); */
.box {
  transform: scale(2);
}
.box {
  transform: translateX(50px);
}
.box {
  transform: rotate(45deg);
}
```

A few key things to understand upfront:

**Transforms don't affect layout.** When you transform an element, surrounding elements are completely unaffected — the transformed element still occupies its original space in the page. This is different from changing `width`, `margin`, or `position`, which can push other elements around. Because of this, transforms are ideal for animations.

**Transforms are GPU-accelerated.** The browser hands transform calculations to the graphics card rather than recalculating the page layout on every frame, making them significantly more performant than animating layout properties like `width` or `left`.

**Multiple transforms are separated by spaces** — not commas (commas would be a syntax error):

```css
/* ✅ Correct */
.box {
  transform: scaleX(2) translateY(50px);
}

/* ❌ Wrong */
.box {
  transform: scaleX(2), translateY(50px);
}
```

[↑ Back to Contents](#contents)

---

## Scaling

Scaling changes the **size** of an element. Values are multipliers of the element's original size.

| Value                   | Effect                    |
| ----------------------- | ------------------------- |
| `> 1` (e.g. `2`)        | Larger than original      |
| `1`                     | No change                 |
| `0` to `1` (e.g. `0.5`) | Smaller than original     |
| `0`                     | Invisible (zero size)     |
| Negative (e.g. `-1`)    | Flipped and original size |

### `scaleX(n)` — horizontal axis only

```css
.box {
  transform: scaleX(2);
} /* doubles width */
.box {
  transform: scaleX(0.5);
} /* halves width */
```

### `scaleY(n)` — vertical axis only

```css
.box {
  transform: scaleY(2);
} /* doubles height */
.box {
  transform: scaleY(0.5);
} /* halves height */
```

### `scale(x, y)` — shorthand for both axes

```css
.box {
  transform: scale(2, 0.5);
} /* double width, half height */
.box {
  transform: scale(2);
} /* if only one value: scales both axes equally */
```

> When only one value is given to `scale()`, it applies to both X and Y — so `scale(2)` doubles the element in all directions.

**Equivalent ways to write the same thing:**

```css
/* These produce identical results */
.box {
  transform: scale(2, 4);
}
.box {
  transform: scaleX(2) scaleY(4);
}
```

[↑ Back to Contents](#contents)

---

## Translation

Translation **moves** an element from its original position along the X (horizontal) or Y (vertical) axis. Think of it like sliding the element around its starting point.

### Axis directions

```
         ↑  negative Y (up)
         │
← neg X ─┼─ pos X → (right)
         │
         ↓  positive Y (down)
```

### Accepted units

Unlike `scale()` which uses unitless multipliers, `translate()` accepts any CSS length unit: `px`, `%`, `em`, `rem`, `vh`, `vw`, and so on.

**Important:** when using percentages in `translate()`, they are relative to the **element's own dimensions**, not the parent container. So `translateX(50%)` moves the element by 50% of its own width.

### `translateX(value)` — horizontal only

```css
.box {
  transform: translateX(50px);
} /* 50px to the right */
.box {
  transform: translateX(-50px);
} /* 50px to the left */
```

### `translateY(value)` — vertical only

```css
.box {
  transform: translateY(50px);
} /* 50px downward */
.box {
  transform: translateY(-50px);
} /* 50px upward */
```

### `translate(x, y)` — shorthand for both axes

```css
.box {
  transform: translate(10px, 50px);
} /* 10px right, 50px down */
.box {
  transform: translate(-10%, 20%);
} /* 10% left, 20% down (of element's own size) */
```

**Equivalent ways to write the same thing:**

```css
/* These produce identical results */
.box {
  transform: translate(50%, 25%);
}
.box {
  transform: translateX(50%) translateY(25%);
}
```

### The classic centering trick

You may have noticed this pattern already in the lesson code:

```css
.box {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

`top: 50%` and `left: 50%` place the element's **top-left corner** at the centre of the screen. The element itself is still offset to the right and down by its own size. `translate(-50%, -50%)` then nudges it back by half its own width and half its own height, so the element's **centre** lands at the centre of the screen. This is one of the most common uses of `translate()` in real CSS.

[↑ Back to Contents](#contents)

---

## Rotation

Rotation spins an element around a fixed point (by default, the element's centre). In 2D CSS, there is only one rotation function — no separate X/Y variants.

### `rotate(angle)`

```css
.box {
  transform: rotate(90deg);
} /* quarter turn clockwise */
.box {
  transform: rotate(-90deg);
} /* quarter turn counter-clockwise */
.box {
  transform: rotate(180deg);
} /* half turn (same end result as -180deg) */
.box {
  transform: rotate(360deg);
} /* full turn — looks the same as 0deg */
```

**Clockwise is positive; counter-clockwise is negative.** Think of a clock face: rotating `90deg` moves the 12 o'clock position to where 3 o'clock was.

The unit `deg` stands for degrees. It is always required — writing just `90` without `deg` will not work.

> There are also `rotateX()`, `rotateY()`, and `rotateZ()` functions, but these work in 3D space and are outside the scope of these notes. In 2D CSS, `rotate()` is equivalent to `rotateZ()`.

[↑ Back to Contents](#contents)

---

## Skew

Skew **shears** an element along an axis — it tilts the element's sides while keeping its dimensions the same. It is easiest to understand by contrast with rotation:

- **Rotation** spins the element's face — like clock hands moving from 12 to 6.
- **Skew** tilts along an axis — like spinning the entire clock so it leans sideways.

The result looks like a parallelogram or an italic letter.

```css
/* No skew */         →  ▭  (rectangle)
/* skewX(30deg) */    →  ▱  (leaning right)
/* skewY(30deg) */    →  tilts along the vertical axis
```

Skew uses the same degree units as rotation.

### `skewX(angle)` — tilt along the horizontal axis

Pushes the top and bottom edges in opposite horizontal directions, making the element look like it leans left or right.

```css
.box {
  transform: skewX(30deg);
} /* leans right */
.box {
  transform: skewX(-30deg);
} /* leans left */
```

### `skewY(angle)` — tilt along the vertical axis

Pushes the left and right edges in opposite vertical directions, creating a different kind of slant — the element appears to tip forward or backward.

```css
.box {
  transform: skewY(30deg);
} /* tips downward on the left */
.box {
  transform: skewY(-30deg);
} /* tips upward on the left */
```

### `skew(x, y)` — shorthand for both axes

```css
.box {
  transform: skew(30deg, 20deg);
} /* skew X by 30deg, Y by 20deg */
```

> **Tip:** When you only need to skew on one axis, prefer `skewX()` or `skewY()` explicitly rather than `skew()` with one value. The shorthand `skew(angle)` with a single argument applies to X only and sets Y to 0, which can be confusing — using the named single-axis function makes your intent clear.

**Skew can look drastically different on different axes** — switching from `skewX` to `skewY` on the same element produces a completely different visual result, not just a rotated version of the same effect. If a skew looks wrong, check which axis you're targeting.

[↑ Back to Contents](#contents)

---

## Transform Origin

By default, all transforms — rotation, scaling, and skew — happen relative to the element's **centre point**. `transform-origin` lets you change that anchor.

```css
.box {
  transform-origin: top left;
} /* transform from the top-left corner */
.box {
  transform-origin: bottom center;
} /* transform from the bottom edge */
.box {
  transform-origin: 0% 50%;
} /* left-centre edge, using percentages */
.box {
  transform-origin: 20px 80px;
} /* an exact pixel coordinate */
```

The default is `50% 50%` (the element's centre). You can use keyword pairs (`top`, `bottom`, `left`, `right`, `center`), percentages, or length values.

**How it affects each transform type:**

- **Rotation** — the element spins around the origin point instead of its centre. Setting `transform-origin: top left` makes it spin from the corner like a clock hand.
- **Scale** — the element grows or shrinks toward/away from the origin point. With `transform-origin: top left`, scaling up expands to the right and downward.
- **Skew** — the element shears away from the origin point.

```css
/* A clock-hand spin from the top-left corner */
.hand {
  transform-origin: top left;
  animation: sweep 2s linear infinite;
}

@keyframes sweep {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
```

[↑ Back to Contents](#contents)

---

## Combining Transforms

Multiple transform functions can be applied to one element by listing them **separated by spaces** on the same `transform` property.

```css
/* Move right 50px, then double the size */
.box {
  transform: translateX(50px) scale(2);
}

/* Rotate 45° and shrink to half size */
.box {
  transform: rotate(45deg) scale(0.5);
}

/* All three at once */
.box {
  transform: translateX(100px) scaleY(2) rotate(90deg);
}
```

### Order matters

Transform functions are applied **right to left** (like mathematical function composition). This means the order you write them in changes the result:

```css
/* Rotates first, then translates along the rotated axis */
.box {
  transform: rotate(45deg) translateX(100px);
}

/* Translates first along the original axis, then rotates */
.box {
  transform: translateX(100px) rotate(45deg);
}
```

For most beginner use cases this distinction isn't noticeable, but keep it in mind if a combined transform ever produces an unexpected result.

### Using combined transforms inside `@keyframes`

```css
@keyframes spin-and-grow {
  0% {
    transform: rotate(0deg) scale(1);
  }
  50% {
    transform: rotate(180deg) scale(1.5);
  }
  100% {
    transform: rotate(360deg) scale(1);
  }
}

.box {
  animation: spin-and-grow 2s ease-in-out infinite;
}
```

> **Gotcha — centering + keyframe transforms:** If your element is centred using `transform: translate(-50%, -50%)` on the base element, adding a `transform` inside `@keyframes` will **override** the centering (you can only have one `transform` value active at a time). To keep the element centred while animating it, include the `translate` inside every keyframe step:
>
> ```css
> @keyframes grow {
>   from {
>     transform: translate(-50%, -50%) scale(1);
>   }
>   to {
>     transform: translate(-50%, -50%) scale(2);
>   }
> }
> ```

[↑ Back to Contents](#contents)

---

## Mini Challenges

These are the exercises from lessons 14–18. Each has its own subfolder inside `src/08-transforms/`. Try each one before reading the solution.

---

### Challenge 1 — Scaling (Lesson 14)

_Source files: [`src/08-transforms/01-scaling/`](src/08-transforms/01-scaling/)_

**Task:** Animate a box so that it scales by a factor of **2 on the X axis** and **4 on the Y axis** by the end of the animation.

**Starting keyframe:**

```css
@keyframes transform {
  100% {
    /* add your transform here */
  }
}
```

**Solution:**

```css
/* Shorthand */
@keyframes transform {
  100% {
    transform: scale(2, 4);
  }
}

/* Longhand — identical result */
@keyframes transform {
  100% {
    transform: scaleX(2) scaleY(4);
  }
}
```

---

### Challenge 2 — Translation (Lesson 15)

_Source files: [`src/08-transforms/02-translation/`](src/08-transforms/02-translation/)_

**Task:** Animate a box so that by the end of the animation it has moved by **half its own width** on the X axis and **a quarter of its own height** on the Y axis.

_Hint: percentages in `translate()` are relative to the element itself — so half its own width = 50%, a quarter of its own height = 25%._

**Solution:**

```css
/* Shorthand */
@keyframes transform {
  100% {
    transform: translate(50%, 25%);
  }
}

/* Longhand — identical result */
@keyframes transform {
  100% {
    transform: translateX(50%) translateY(25%);
  }
}
```

---

### Challenge 3 — Rotation (Lesson 16)

_Source files: [`src/08-transforms/03-rotation/`](src/08-transforms/03-rotation/)_

**Task:** Animate a box so that the **top face ends up on the bottom** when the rotation finishes.

_Hint: think of a clock. To move the 12 o'clock position to 6 o'clock, you need a half turn._

**Solution:**

```css
@keyframes transform {
  100% {
    transform: rotate(180deg); /* clockwise half-turn */
    /* transform: rotate(-180deg); also valid — counter-clockwise, same end position */
  }
}
```

Both `180deg` and `-180deg` arrive at the same end state (top face at the bottom), but the direction of spin is opposite. Either is correct.

---

### Challenge 4 — Skew (Lesson 17)

_Source files: [`src/08-transforms/04-skew/`](src/08-transforms/04-skew/)_

**Task:** Animate a box so that it is skewed **25 degrees on the vertical axis** by the end of the animation.

**Solution:**

```css
@keyframes transform {
  100% {
    transform: skewY(25deg);
  }
}
```

The shorthand `skew(0deg, 25deg)` would also work, but `skewY(25deg)` is clearer when only one axis is involved.

---

### Challenge 5 — Combined Transforms (Lesson 18)

**Task:** Build a complete animation on a box from scratch. It should:

- Be named `transform`, last **2 seconds**, and loop **infinitely**
- At the end of each cycle: **shrink to half its size**, move **50px to the right**, and **rotate 45 degrees**

_Note: "scale by a factor of 2" here means halving the size, so the multiplier is `0.5` — not `2`._

**Starting CSS:**

```css
.box {
  position: fixed;
  width: 50px;
  height: 50px;
  background: red;
  /* add animation and keyframes */
}
```

**Solution:**

```css
.box {
  position: fixed;
  width: 50px;
  height: 50px;
  background: red;
  animation-name: transform;
  animation-duration: 2s;
  animation-iteration-count: infinite;
}

@keyframes transform {
  100% {
    transform: scale(0.5, 0.5) rotate(45deg) translateX(50px);
  }
}
```

**Longhand equivalents for the same result:**

```css
/* scale longhand */
transform: scaleX(0.5) scaleY(0.5) rotate(45deg) translateX(50px);

/* translate with explicit Y = 0 */
transform: scale(0.5, 0.5) rotate(45deg) translate(50px, 0px);
```

[↑ Back to Contents](#contents)

---

## Real-World Challenge

This challenge brings everything together — animations, multiple transforms, and skew — to build a logo animation using pure CSS. The source files are in [`src/08-transforms/`](src/08-transforms/).

### The brief

You have four coloured boxes stacked on a dark background. Your animation should:

- **Translate** the boxes to the centre of the screen
- **Stretch** them horizontally on the X axis (elongate, like a flag)
- **Skew** them so they appear tilted roughly 80° counter-clockwise from the 12 o'clock position
- **Run once**, retaining all styles when the animation completes

The specific transform values are intentionally left open — experiment to find what looks best to you.

### Starting point

```html
<!-- begin.html -->
<div class="logo">
  <div class="box box-red"></div>
  <div class="box box-blue"></div>
  <div class="box box-green"></div>
  <div class="box box-orange"></div>
</div>
```

```css
/* begin.css */
.box {
  height: 30px;
  width: 30px;
}

.box-red {
  background: #ff4d4d;
}
.box-blue {
  background: #738cff;
}
.box-green {
  background: #46ff36;
}
.box-orange {
  background: #ffaf24;
}
```

### Step-by-step solution

#### Step 1 — Define the `@keyframes`

Since we only care about the end state (not intermediate steps), a single `to` keyframe is enough. `to` is an alias for `100%` and works identically.

```css
@keyframes move {
  to {
    transform: translate(50vw, 50vh) scaleX(10) skewY(60deg);
  }
}
```

**Why `vw` and `vh` instead of `%`?**

`translate()` percentages are relative to the **element's own size**. But here we want to move the boxes to the centre of the **viewport**, which is unrelated to the boxes' own 30×30px size. `vw` (viewport width) and `vh` (viewport height) are always relative to the browser window: `50vw` = 50% of the viewport width, `50vh` = 50% of the viewport height.

**Why `skewY` and not `skewX`?**

This is a case where the axis really matters. `skewX` pushes the top and bottom edges apart horizontally — on these horizontal boxes it looks stretched and distorted. `skewY` tilts the left and right edges vertically, which creates the counter-clockwise lean described in the brief. The value `60deg` was found by experimentation to look closest to the ~80° target.

#### Step 2 — Apply the animation to `.box`

Target `.box` (not `.logo`) so each of the four coloured boxes animates individually.

```css
.box {
  height: 30px;
  width: 30px;
  animation: move 2s ease-in-out 1s 1 normal both;
}
```

The shorthand breaks down as:

- `move` — keyframes name
- `2s` — duration
- `ease-in-out` — timing function (starts slow, ends slow; gives the animation a polished feel)
- `1s` — delay before starting
- `1` — run once
- `normal` — play forward
- `both` — apply `from` keyframe during delay (boxes invisible at start) and keep `to` keyframe after end

### Complete solution CSS

```css
body {
  margin: 0;
  background: #242423;
}

.box {
  height: 30px;
  width: 30px;
  animation: move 2s ease-in-out 1s 1 normal both; /* ← added */
}

.box-red {
  background: #ff4d4d;
}
.box-blue {
  background: #738cff;
}
.box-green {
  background: #46ff36;
}
.box-orange {
  background: #ffaf24;
}

@keyframes move {
  /* ← added */
  to {
    transform: translate(50vw, 50vh) scaleX(10) skewY(60deg);
  }
}
```

### Making it loop (optional)

Once the one-shot animation plays, you can change it to loop back and forth using `infinite` and `alternate`. This makes a satisfying continuous logo animation:

```css
.box {
  animation: move 2s ease-in-out 1s infinite alternate both;
}
```

`alternate` means the animation plays forward on odd cycles and backward on even cycles, so the logo smoothly expands and contracts.

[↑ Back to Contents](#contents)

---

## References

- [transform — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
- [scale() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/scale)
- [translate() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/translate)
- [rotate() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate)
- [skew() — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/skew)
- [transform-origin — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin)
- [CSS Transforms — CSS-Tricks](https://css-tricks.com/almanac/properties/t/transform/)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
