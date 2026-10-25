<!-- ramani: app/learn/frontend/12-vendor-prefixes.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Vendor Prefixes

> Notes from [Frontend Masters Bootcamp](https://frontendmasters.github.io/bootcamp/)

## Contents

- [What are Vendor Prefixes?](#what-are-vendor-prefixes)
- [The Four Prefixes](#the-four-prefixes)
- [Which Properties Needed Them?](#which-properties-needed-them)
- [The Modern Reality](#the-modern-reality)
- [Using Autoprefixer](#using-autoprefixer)
- [References](#references)

---

## What are Vendor Prefixes?

When browser vendors implemented experimental or not-yet-standardised CSS features, they used a **vendor prefix** — a short string prepended to the property name — to indicate that the feature was still in development and subject to change.

The idea was: by naming the property `-webkit-transition` instead of `transition`, the vendor could iterate on the behaviour without breaking existing pages once the standard was finalised. When the standard was adopted, the unprefixed property would take over.

```css
/* Prefixed (older, browser-specific) */
-webkit-transition: all 0.5s;

/* Unprefixed (standard — what you write today) */
transition: all 0.5s;
```

[↑ Back to Contents](#contents)

---

## The Four Prefixes

| Prefix     | Browser / Engine                                |
| ---------- | ----------------------------------------------- |
| `-webkit-` | Chrome, Safari, Edge, iOS (WebKit/Blink engine) |
| `-moz-`    | Firefox (Gecko engine)                          |
| `-ms-`     | Internet Explorer / old Edge (Trident engine)   |
| `-o-`      | Opera (Presto engine — very legacy)             |

When writing prefixed code, the convention is to write **all prefixes first, then the standard unprefixed property last**. The browser applies the last rule it understands, so the standard version wins in browsers that support it:

```css
.hover-text {
  -webkit-transition: all 0.5s;
  -moz-transition: all 0.5s;
  -ms-transition: all 0.5s;
  -o-transition: all 0.5s;
  transition: all 0.5s; /* always last — the standard wins if supported */
}
```

[↑ Back to Contents](#contents)

---

## Which Properties Needed Them?

The properties most commonly encountered with prefixes in older code are CSS features that were experimental when they were first implemented:

| Property        | What needed prefixing                         |
| --------------- | --------------------------------------------- |
| `transition`    | `-webkit-transition`, `-moz-transition`, etc. |
| `animation`     | `-webkit-animation`                           |
| `transform`     | `-webkit-transform`                           |
| `@keyframes`    | `@-webkit-keyframes`                          |
| `border-radius` | `-webkit-border-radius` (very legacy)         |
| `box-shadow`    | `-webkit-box-shadow` (very legacy)            |
| `flex`          | `-webkit-flex` (older Safari/Chrome)          |

**Example — an animation with full prefix coverage (for older browsers):**

```css
@-webkit-keyframes size-down {
  100% {
    -webkit-transform: scale(0.3, 0.3);
  }
}
@keyframes size-down {
  100% {
    transform: scale(0.3, 0.3);
  }
}

.box {
  -webkit-animation: size-down ease-out 0.5s infinite alternate both;
  animation: size-down ease-out 0.5s infinite alternate both;
}
```

[↑ Back to Contents](#contents)

---

## The Modern Reality

Modern browsers have largely converged on standards, and most CSS features that needed prefixes have since been standardised and unprefixed.

**Today:**

- `-o-` (Opera Presto) is completely dead — Opera switched to WebKit/Blink in 2013
- `-ms-` is only relevant if you need to support Internet Explorer, which reached end-of-life in 2022
- `-moz-` is only needed for a handful of obscure properties
- `-webkit-` still has some relevance for older iOS/Safari versions, but far less than before

For most projects, **you can write standard properties without any prefixes** and they will work across all modern browsers.

> ⚠️ If you work on a codebase that still targets older browsers (enterprise tools, accessibility-critical government sites, etc.), you may still encounter or need to add prefixes. Check [caniuse.com](https://caniuse.com) to see exactly which browser versions require prefixed versions of any property.

[↑ Back to Contents](#contents)

---

## Using Autoprefixer

Rather than adding prefixes manually, most modern projects use **Autoprefixer** — a PostCSS tool that automatically inserts the necessary prefixes based on a target browser list you define. You write only the standard property, and Autoprefixer handles the rest at build time.

```css
/* You write: */
.box {
  transition: all 0.5s;
}

/* Autoprefixer outputs (for older targets): */
.box {
  -webkit-transition: all 0.5s;
  -o-transition: all 0.5s;
  transition: all 0.5s;
}
```

This is the industry standard approach — it's more accurate than adding prefixes by hand and updates automatically when your target browser support changes.

📖 [Autoprefixer — GitHub](https://github.com/postcss/autoprefixer)  
🔗 [Can I Use — browser support tables](https://caniuse.com)

[↑ Back to Contents](#contents)

---

## References

- [Vendor Prefix — MDN](https://developer.mozilla.org/en-US/docs/Glossary/Vendor_Prefix)
- [Autoprefixer — GitHub](https://github.com/postcss/autoprefixer)
- [Can I Use](https://caniuse.com) — browser compatibility tables for every CSS property

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
