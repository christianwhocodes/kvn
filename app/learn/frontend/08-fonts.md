<!-- ramani: app/learn/frontend/08-fonts.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Fonts & Typography

## Contents

- [Web Fonts](#web-fonts)
- [Using Google Fonts](#using-google-fonts)
- [Font Awesome Icons](#font-awesome-icons)
- [Typography Tips](#typography-tips)
- [Text Shadow](#text-shadow)
- [References](#references)

---

## Web Fonts

Fonts that load from the web, rather than relying on fonts already installed on the user's computer. Free sources include **Google Fonts** and **Font Awesome**.

The advantage: consistent, beautiful typography on every device, regardless of what fonts are installed.

The trade-off: each web font is an extra HTTP request — **don't pick too many** or your page will load slowly, especially on mobile.

[↑ Back to Contents](#contents)

---

## Using Google Fonts

Two steps: link the font in HTML, then call it in CSS.

**Step 1 — Add the `<link>` to your HTML `<head>`:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Page</title>
    <!-- Font link goes before your stylesheet -->
    <link
      href="https://fonts.googleapis.com/css2?family=Mali&display=swap"
      rel="stylesheet"
    />
    <link href="css/styles.css" rel="stylesheet" />
  </head>
</html>
```

**Step 2 — Call the font in your CSS:**

```css
h3 {
  font-family: "Mali", cursive;
}

body {
  font-family: "Open Sans", sans-serif;
}
```

> Always provide a **fallback** font family after your web font (e.g. `sans-serif`, `serif`, `cursive`, `monospace`). If the web font fails to load, the browser uses the fallback.

**Combining multiple weights from one family:**

```html
<!-- Load both regular (400) and bold (700) in one request -->
<link
  href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;700&display=swap"
  rel="stylesheet"
/>
```

```css
body {
  font-family: "Open Sans", sans-serif;
  font-weight: 400;
}
h1 {
  font-family: "Open Sans", sans-serif;
  font-weight: 700;
}
```

[↑ Back to Contents](#contents)

---

## Font Awesome Icons

Font Awesome provides 1,000+ scalable icons (social media, arrows, credit cards, UI icons, etc.) as an icon font or SVG library.

**Step 1 — Link Font Awesome in your `<head>`:**

```html
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"
/>
```

**Step 2 — Use an icon with an `<i>` tag:**

```html
<!-- Solid heart icon -->
<i class="fa-solid fa-heart"></i>

<!-- Brands: GitHub logo -->
<i class="fa-brands fa-github"></i>

<!-- Regular (outlined) style -->
<i class="fa-regular fa-star"></i>
```

**Sizing icons:**

```html
<i class="fa-solid fa-house fa-xs"></i>
<!-- extra small -->
<i class="fa-solid fa-house fa-sm"></i>
<!-- small -->
<i class="fa-solid fa-house"></i>
<!-- default (1em) -->
<i class="fa-solid fa-house fa-lg"></i>
<!-- large -->
<i class="fa-solid fa-house fa-2x"></i>
<!-- 2× -->
<i class="fa-solid fa-house fa-3x"></i>
<!-- 3× -->
```

**Styling icons with CSS:**

```css
/* Icons inherit color from their parent by default */
.icon-red {
  color: red;
}
.icon-large {
  font-size: 2rem;
}
```

> Icons are text, so `color`, `font-size`, and `line-height` all work on them.

[↑ Back to Contents](#contents)

---

## Typography Tips

**1. Limit web fonts.** Two is usually enough — one for headings, one for body text.

**2. Use `rem` for font sizes.** It scales with the user's browser preferences.

```css
body {
  font-size: 1rem;
} /* 16px default */
h1 {
  font-size: 2.5rem;
}
h2 {
  font-size: 1.75rem;
}
```

**3. Set a comfortable line height.** Aim for 1.5–1.7 for body text.

```css
body {
  line-height: 1.6;
}
```

**4. Limit line length.** Long lines are hard to read. Aim for 60–80 characters.

```css
p {
  max-width: 70ch;
} /* ch = width of the "0" character */
```

**5. Font weight values.**

```css
font-weight: 100; /* thin */
font-weight: 300; /* light */
font-weight: 400; /* regular (default) */
font-weight: 600; /* semibold */
font-weight: 700; /* bold */
font-weight: 900; /* black/heavy */
```

[↑ Back to Contents](#contents)

---

## Text Shadow

### `text-shadow`

Adds a shadow behind text. Syntax is the same as `box-shadow` but without a spread value.

```css
/* text-shadow: offset-x  offset-y  blur  color */
h1 {
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}
```

```css
.subtle {
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);
} /* lift        */
.neon {
  text-shadow: 0 0 10px rgba(0, 200, 255, 0.8);
} /* glow        */
.retro {
  text-shadow: 3px 3px 0px #333;
} /* hard shadow */

/* Multiple shadows via comma */
.layered {
  text-shadow:
    1px 1px 0 #c02d28,
    2px 2px 0 #8b1f1c;
}
```

> Use sparingly — strong shadows can hurt readability. Low-opacity subtle shadows work best on body text. Save bold effects for display headings.

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/text-shadow)

[↑ Back to Contents](#contents)

---

## References

- [Google Fonts](https://fonts.google.com/)
- [Font Awesome Free Icons](https://fontawesome.com/icons)
- [InternetingIsHard.com — Web Typography](https://internetingishard.com/html-and-css/web-typography/)
- [type-scale.com](https://type-scale.com/) — Visual type scale calculator

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
