<!-- ramani: app/learn/frontend/01-intro-to-html.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# HTML

## Contents

- [Key Terminology](#key-terminology)
- [Core Tags](#core-tags)
- [References](#references)

---

## Key Terminology

- **HTML** — HyperText Markup Language; the structure of a web page
- **Tag** — an HTML element wrapped in angle brackets, e.g. `<p>`
- **Element** — an opening tag, content, and closing tag together
- **Attribute** — extra info added inside a tag, e.g. `href`, `src`, `alt`
- **`<!DOCTYPE html>`** — tells the browser this is an HTML5 document
- **`<head>`** — contains metadata (title, links, etc.) not shown on the page
- **`<body>`** — contains everything visible on the page

[↑ Back to Contents](#contents)

---

## Core Tags

### Paragraph `<p>`

```html
<p>This is a paragraph of information.</p>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p)

---

### Headings `<h1>` – `<h6>`

```html
<h1>My Fine Website</h1>
<h2>An Article Title</h2>
<h3>A Subhead Within the Article</h3>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements)

---

### Unordered List `<ul>`

Used for lists where order doesn't matter ("bullet list"). **Always** contains `<li>` tags.

```html
<ul>
  <li>Something</li>
  <li>Another thing</li>
  <li>Also this one</li>
</ul>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul)

---

### Ordered List `<ol>`

Used when order is important (e.g. instructions). **Always** contains `<li>` tags.

```html
<ol>
  <li>First step</li>
  <li>Second step</li>
  <li>Third step</li>
</ol>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ol)

---

### List Item `<li>`

Always nested inside `<ul>` or `<ol>`.
📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/li)

---

### Line Break `<br>`

Use where line breaks are critical (poems, addresses). Self-closing tag.

```html
<p>
  Line of poem<br />
  Another line of the poem
</p>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/br)

---

### Blockquote `<blockquote>`

Used for longer quotations.

```html
<blockquote>
  <p>Video conferencing bears a terrifying promise...</p>
  <cite>Steve Steinberg, 1994</cite>
</blockquote>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote)

---

### Citation `<cite>`

Used to cite a creative work. Often used inside `<blockquote>`.
📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/cite)

---

### Links `<a>`

Can point to other pages, external sites, or files (like PDFs).

```html
<a href="http://www.google.com">Go to Google</a>
```

**Anchors** (for navigating within a page):

```html
<!-- Place this where you want to jump to -->
<a id="top"></a>

<!-- Link that jumps to the anchor -->
<a href="#top">Back to top</a>
```

---

#### The `target` Attribute

Controls **where** the linked page opens.

| Value     | Behaviour                                                             |
| --------- | --------------------------------------------------------------------- |
| `_self`   | Opens in the **same tab** (default — you don't need to write it)      |
| `_blank`  | Opens in a **new tab** (or new window, depending on browser settings) |
| `_parent` | Opens in the parent frame (only relevant inside `<iframe>`s)          |
| `_top`    | Opens in the full browser window, breaking out of all frames          |

```html
<!-- Opens Google in a new tab -->
<a href="https://www.google.com" target="_blank">Go to Google</a>

<!-- Explicit same-tab (same as default) -->
<a href="/about" target="_self">About</a>
```

---

#### Security: always use `rel` with `target="_blank"`

When you open a link in a new tab, the new page can access your page via `window.opener` — a potential security risk. Always pair `target="_blank"` with `rel="noopener noreferrer"`:

```html
<a href="https://www.google.com" target="_blank" rel="noopener noreferrer">
  Go to Google
</a>
```

| `rel` value  | What it does                                                                                             |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `noopener`   | Prevents the new page from accessing `window.opener` (security)                                          |
| `noreferrer` | Hides the referrer header — the new site won't know where the visitor came from; also implies `noopener` |

> Modern browsers have largely fixed the `window.opener` vulnerability, but `rel="noopener noreferrer"` is still considered best practice and costs nothing.

---

#### External links in a PWA

When a site is installed as a **Progressive Web App (PWA)**, it runs in a standalone window — no browser address bar, no tabs. The app's **scope** (defined in the web app manifest) determines what counts as "inside" the app.

**What happens when you click a link:**

- **Same-origin link (within scope)** — opens inside the PWA window, just like navigating normally.
- **External link (different origin, outside scope)** — the browser kicks in automatically:
  - **Android (Chrome):** opens in a Chrome Custom Tab overlaid on top of the PWA — it has a browser bar and a close button to return to the app.
  - **iOS (Safari):** opens in Safari, leaving the PWA entirely.
  - **Desktop (Chrome/Edge):** opens in the default browser as a regular window.

So the short answer: **you don't need `target="_blank"` for external links in a PWA** — the browser handles it for you. The link will never silently open inside the PWA window if it leads outside the app's scope.

If you _do_ add `target="_blank"` to an external link inside a PWA, the behaviour is the same — it still opens outside the PWA, just explicitly as a new window/tab.

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)

---

### Image `<img>`

Self-closing. `src` is required. Always add `alt` for accessibility.

<!-- TODO: Are width and height attributes important? -->

| Format        | Type                   |
| ------------- | ---------------------- |
| JPG, GIF, PNG | Raster (pixels)        |
| SVG           | Vector (math equation) |

```html
<img src="http://placepuppy.net/300/300" alt="A cute puppy." />
```

- `src` — file path to the image
- `alt` — describes the image for screen readers and search engines

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img)

---

### Strong Importance `<strong>`

Marks text as strongly important. Renders bold — but don't use it just for bold styling!

```html
<p>Touching a hot stove <strong>will get you burned</strong>.</p>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)

---

### Emphasis `<em>`

Marks text as emphasized. Renders italic — but don't use it just for italics!

```html
<p>You simply <em>must</em> try this coffee shop!</p>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)

---

### `<strong>` vs `<em>` — What's the difference?

| Tag        | Purpose                                 | Example                                    |
| ---------- | --------------------------------------- | ------------------------------------------ |
| `<em>`     | Changes meaning through spoken emphasis | "I _love_ carrots" vs "I love _carrots_"   |
| `<strong>` | Marks portions as critically important  | "**Warning!** This is **very dangerous.**" |

[↑ Back to Contents](#contents)

---

## References

- [HTML Elements Reference — MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [InternetingIsHard.com — Basic Web Pages](https://internetingishard.com/html-and-css/basic-web-pages/)
- [InternetingIsHard.com — Links and Images](https://internetingishard.com/html-and-css/links-and-images/)
- [InternetingIsHard.com — Semantic HTML](https://internetingishard.com/html-and-css/semantic-html/)
- [HTML Validator](http://validator.w3.org/)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
