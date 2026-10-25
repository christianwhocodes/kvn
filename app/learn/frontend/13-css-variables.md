<!-- ramani: app/learn/frontend/13-css-variables.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS Variables

> Notes from the provided video script

## Contents

- [What are CSS Variables?](#what-are-css-variables)
- [Why Use Variables?](#why-use-variables)
- [Defining Variables](#defining-variables)
- [Using Variables](#using-variables)
- [Real-World Challenge](#real-world-challenge)
- [References](#references)

---

## What are CSS Variables?

CSS variables (officially known as **custom properties**) are a way of storing specific values—like colors, sizes, or font families—in a centralized placeholder. You can then use that placeholder multiple times throughout your stylesheet.

[↑ Back to Contents](#contents)

---

## Why Use Variables?

Using variables streamlines the styling process and makes your code significantly more efficient. The two main advantages are:

1. **Reusability:** If you want to use a single value (like a specific hex code or a set pixel width) on multiple elements, you only have to assign it to a variable once, then reference that variable over and over.
2. **Maintainability:** If you need to update a value later, you don't have to hunt down and change it for every single element. You simply update the variable definition in one place, and it automatically updates everywhere it is used.

[↑ Back to Contents](#contents)

---

## Defining Variables

To make a variable globally available to all elements in your stylesheet, you define it inside the `:root` pseudo-class.

If you define a variable inside a specific element (like `.box`), it will only be applicable to that element and its children, which often defeats the purpose of a reusable variable.

### Syntax

Variable names must always begin with **two dashes** (`--`). Multiple words should be separated by dashes.

```css
:root {
  --box-unit: 50px;
  --main-theme-color: #290000;
}
```

| Component    | Example    | Description                                      |
| ------------ | ---------- | ------------------------------------------------ |
| **Selector** | `:root`    | The highest-level parent, ensuring global scope. |
| **Prefix**   | `--`       | Required before the variable name.               |
| **Name**     | `box-unit` | The custom name you choose (case-sensitive).     |
| **Value**    | `50px`     | The CSS value assigned to the variable.          |

[↑ Back to Contents](#contents)

---

## Using Variables

To apply a variable to a CSS property, you cannot just type the variable name. You must wrap it inside the `var()` function.

```css
.box {
  /* Using the variable instead of explicitly writing 50px */
  width: var(--box-unit);
  height: var(--box-unit);
}
```

If you ever need to change the size of the box, you only need to change `--box-unit: 50px;` to `--box-unit: 100px;` in the `:root`, and both the width and height will update automatically.

### Fallback Values

`var()` accepts an optional second argument — a fallback used if the variable isn't defined:

```css
p {
  color: var(--primary-color, black);
} /* uses black if --primary-color isn't set */

.card {
  padding: var(--card-padding, 1rem);
}
```

This is useful for component defaults or situations where a variable may conditionally not exist.

[↑ Back to Contents](#contents)

---

## Real-World Challenge

This challenge refactors an existing stylesheet to use CSS variables, making it easier to maintain and update the primary color.

### The Brief

You have a webpage with a hover effect and a looping box animation. Both of these rely on the same dark red color (`#290000`). Your job is to:

1. Define a variable called `--main-color` and assign it the value `blue`.
2. Replace all instances of `#290000` with your new variable.

### Starting Point

The HTML structure:

```html
<p class="hover-text">Hover over me!</p>
<div class="box"></div>
```

The starting CSS (`begin.css`):

```css
.hover-text {
  transition: all 0.5s;
}

/* Hardcoded color */
.hover-text:hover {
  color: #290000;
  font-size: 20px;
}

.box {
  position: fixed;
  width: 50px;
  height: 50px;
  background: red;
  border: 1px solid black;
  animation: size-down ease-out 0.5s infinite alternate both;
}

/* Hardcoded color */
@keyframes size-down {
  100% {
    transform: scale(0.3, 0.3);
    background: #290000;
  }
}
```

### Step-by-Step Solution

#### Step 1 — Define the root selector and variable

At the very top of your CSS file, add the `:root` selector and declare your new variable using the double-dash syntax. Set its value to `blue` (or the original hex code if you prefer to keep the dark red).

```css
:root {
  --main-color: blue;
}
```

#### Step 2 — Replace the explicit values with the `var()` function

Locate the hardcoded `#290000` values inside `.hover-text:hover` and the `@keyframes size-down` block. Replace them with `var(--main-color)`.

```css
.hover-text:hover {
  color: var(--main-color);
  font-size: 20px;
}

@keyframes size-down {
  100% {
    transform: scale(0.3, 0.3);
    background: var(--main-color);
  }
}
```

Now, hovering over the text changes it to blue, and the box animation transitions its background to blue. If you ever want to change the theme color again, you only have to touch the single line inside `:root`.

### Complete Solution CSS (`end.css`)

```css
:root {
  --main-color: blue;
}

.hover-text {
  transition: all 0.5s;
}

.hover-text:hover {
  color: var(--main-color);
  font-size: 20px;
}

.box {
  position: fixed;
  width: 50px;
  height: 50px;
  background: red;
  border: 1px solid black;
  animation: size-down ease-out 0.5s infinite alternate both;
}

@keyframes size-down {
  100% {
    transform: scale(0.3, 0.3);
    background: var(--main-color);
  }
}
```

[↑ Back to Contents](#contents)

---

## References

- [Using CSS custom properties (variables) — MDN](https://www.google.com/search?q=https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [var() — MDN](https://www.google.com/search?q=https://developer.mozilla.org/en-US/docs/Web/CSS/var)
- [:root — MDN](https://www.google.com/search?q=https://developer.mozilla.org/en-US/docs/Web/CSS/:root)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
