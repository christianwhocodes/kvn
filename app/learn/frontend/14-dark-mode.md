<!-- ramani: app/learn/frontend/14-dark-mode.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Dark Mode Toggle

## Contents

- [Building a Theme with Variables](#building-a-theme-with-variables)
- [Switching Themes with a CSS Class](#switching-themes-with-a-css-class)
- [Toggling the Class with JavaScript](#toggling-the-class-with-javascript)
- [Remembering the Preference with localStorage](#remembering-the-preference-with-localstorage)
- [Respecting the OS Setting](#respecting-the-os-setting)
- [Smooth Transitions Between Themes](#smooth-transitions-between-themes)
- [Full Working Example](#full-working-example)
- [References](#references)

---

## Building a Theme with Variables

> This section assumes knowledge of CSS variables — see [`13-css-variables.md`](13-css-variables.md) if you need a refresher.

Define all your colours and other design tokens as variables. This makes switching themes as easy as swapping the variable values.

```css
/* Light theme (default) */
:root {
  --bg: #ffffff;
  --text: #1a1a1a;
  --surface: #f5f5f5;
  --border: #e0e0e0;
  --accent: #c02d28;
}

/* Then use only variables in your styles — never raw colour values */
body {
  background-color: var(--bg);
  color: var(--text);
}

.card {
  background-color: var(--surface);
  border: 1px solid var(--border);
}

a {
  color: var(--accent);
}
```

[↑ Back to Contents](#contents)

---

## Switching Themes with a CSS Class

Add a `dark` class to the `<body>` to override all the variables at once.

```css
/* Light theme (default — already defined on :root above) */

/* Dark theme — activated when <body> has class "dark" */
body.dark {
  --bg: #1a1a1a;
  --text: #e8e8e8;
  --surface: #2d2d2d;
  --border: #444444;
  --accent: #ff6b6b;
}
```

Because the styles all reference variables, **nothing else in the CSS needs to change**. Every element that uses `var(--bg)` will automatically pick up the new colour.

[↑ Back to Contents](#contents)

---

## Toggling the Class with JavaScript

```html
<!-- Add a toggle button to your HTML -->
<button id="theme-toggle">Toggle Dark Mode</button>
```

```js
const btn = document.getElementById("theme-toggle");

btn.addEventListener("click", () => {
  document.body.classList.toggle("dark");
});
```

`classList.toggle('dark')` adds the class if it's missing, removes it if it's there.

[↑ Back to Contents](#contents)

---

## Remembering the Preference with localStorage

Without persistence, the theme resets on every page load. Use `localStorage` to save the user's choice.

```js
const btn = document.getElementById("theme-toggle");

// On page load: check saved preference and apply it
if (localStorage.getItem("theme") === "dark") {
  document.body.classList.add("dark");
}

btn.addEventListener("click", () => {
  document.body.classList.toggle("dark");

  // Save the new preference
  const isDark = document.body.classList.contains("dark");
  localStorage.setItem("theme", isDark ? "dark" : "light");
});
```

[↑ Back to Contents](#contents)

---

## Respecting the OS Setting

Users can set their entire OS to dark mode. CSS lets you detect this with `prefers-color-scheme`.

```css
/* Automatically apply dark colours if the OS is in dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a1a;
    --text: #e8e8e8;
    --surface: #2d2d2d;
    --border: #444444;
    --accent: #ff6b6b;
  }
}
```

> This is the simplest dark mode approach — no JavaScript needed. The downside is users can't override it on your site alone; they'd have to change their OS setting.

[↑ Back to Contents](#contents)

---

## Smooth Transitions Between Themes

Add a short transition so the colour switch doesn't feel jarring:

```css
body {
  transition:
    background-color 0.3s ease,
    color 0.3s ease;
}
```

> Only transition `background-color` and `color` — transitioning `all` can cause unintended slow animations on other properties (like layout changes).

[↑ Back to Contents](#contents)

---

## Full Working Example

**HTML:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Dark Mode Demo</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header>
      <h1>My Website</h1>
      <button id="theme-toggle">🌙 Dark Mode</button>
    </header>
    <main>
      <p>This page supports dark mode.</p>
    </main>
    <script src="theme.js"></script>
  </body>
</html>
```

**styles.css:**

```css
/* Default tokens */
:root {
  --bg: #ffffff;
  --text: #1a1a1a;
  --surface: #f5f5f5;
  --accent: #c02d28;
}

/* Dark theme */
body.dark {
  --bg: #1a1a1a;
  --text: #e8e8e8;
  --surface: #2d2d2d;
  --accent: #ff6b6b;
}

/* Styles use only variables */
body {
  background-color: var(--bg);
  color: var(--text);
  font-family: system-ui, sans-serif;
  transition:
    background-color 0.3s ease,
    color 0.3s ease;
}

header {
  background-color: var(--surface);
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

a {
  color: var(--accent);
}
```

**theme.js:**

```js
const btn = document.getElementById("theme-toggle");

// Apply saved preference on load
if (localStorage.getItem("theme") === "dark") {
  document.body.classList.add("dark");
  btn.textContent = "☀️ Light Mode";
}

btn.addEventListener("click", () => {
  document.body.classList.toggle("dark");
  const isDark = document.body.classList.contains("dark");
  btn.textContent = isDark ? "☀️ Light Mode" : "🌙 Dark Mode";
  localStorage.setItem("theme", isDark ? "dark" : "light");
});
```

[↑ Back to Contents](#contents)

---

## References

- [CSS Custom Properties — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [prefers-color-scheme — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)
- [localStorage — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [classList — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
