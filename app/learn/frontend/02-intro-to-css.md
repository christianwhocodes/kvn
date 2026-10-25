<!-- ramani: app/learn/frontend/02-intro-to-css.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# CSS

## Contents

- [Terminology](#terminology)
- [Ways to Include CSS](#ways-to-include-css)
- [CSS Selectors](#css-selectors)
- [Grouping Selectors](#grouping-selectors)
- [Common CSS Properties](#common-css-properties)
- [Link Pseudo-classes](#link-pseudo-classes)
- [References](#references)

---

## Terminology

| Term                  | Description                     | Example                                      |
| --------------------- | ------------------------------- | -------------------------------------------- |
| **Property**          | What you're styling             | `font-weight`                                |
| **Value**             | How you're styling it           | `bold`                                       |
| **Declaration**       | A property-value pair           | `font-weight: bold;`                         |
| **Declaration block** | All declarations for a selector | `{ font-weight: bold; font-family: Arial; }` |
| **Selector**          | The target element              | `p`                                          |
| **Rule**              | Selector + declaration block    | `p { font-weight: bold; }`                   |

[↑ Back to Contents](#contents)

---

## Ways to Include CSS

### 1. External Stylesheet ✅ (preferred — 99.999% of the time)

```html
<link href="css/styles.css" rel="stylesheet" />
```

### 2. Internal / Embedded Stylesheet

```html
<style>
  body {
    font-family: Arial, Helvetica, sans-serif;
  }
</style>
```

### 3. Inline Styles

```html
<p style="color: purple;">I am a purple paragraph!</p>
```

[↑ Back to Contents](#contents)

---

## CSS Selectors

### Element Selectors

Target any HTML tag directly.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

### Class Selectors `.classname`

- Can be used **multiple times** on a page
- One tag can have **multiple classes**
- More specific than element selectors

```html
<style>
  .warning {
    color: orange;
    font-weight: bold;
  }
</style>

<p class="warning">This paragraph displays a warning!</p>
```

### ID Selectors `#idname`

- Use only **once per page**
- Each element may have only **one ID**
- Most specific — overrides elements and classes

```html
<style>
  #danger {
    color: red;
    font-weight: bold;
    text-transform: uppercase;
  }
</style>

<p id="danger">You're in danger!</p>
```

### Descendant Selectors `.classname element`

Targets elements that are children of another element/class.

```html
<style>
  .warning p {
    color: violet;
  }
</style>

<article class="warning">
  <p>All paragraphs here will be violet.</p>
  <p>This one too!</p>
</article>
```

[↑ Back to Contents](#contents)

---

## Grouping Selectors

Apply the same styles to multiple selectors using commas:

```css
/* Both h4 and h5 are green */
h4,
h5 {
  color: green;
}

/* Only h6s inside a section are blue */
section h6 {
  color: blue;
}

/* h4 and h5 inside section are pink */
section h4,
section h5 {
  color: pink;
}
```

> ⚠️ Watch out! `section h4, h5 { }` is NOT the same as `section h4, section h5 { }`. The second rule applies to ALL `h5` elements, not just those in sections.

[↑ Back to Contents](#contents)

---

## Common CSS Properties

### `font-family`

```css
p {
  font-family: Courier;
}
```

- Sans-serif: `Arial, Helvetica, Trebuchet MS, Verdana`
- Serif: `Times, Times New Roman, Georgia`
- Monospace: `Courier`

### `font-size`

Default browser size: **`16px = 1em = 1rem`**

```css
p {
  font-size: 1rem;
}
```

### `font-style`

```css
p {
  font-style: italic;
} /* or normal */
```

### `font-weight`

```css
p {
  font-weight: bold;
} /* or normal */
```

### `font` (shorthand)

```css
p {
  font:
    italic bold 1rem/1.3rem Arial,
    Helvetica,
    sans-serif;
}
/* format: style weight size/line-height font-family */
```

### `line-height`

```css
p {
  line-height: 1.3rem;
}
```

### `color`

Text color.

```css
p {
  color: #d74f25;
}
```

### `background`

Shorthand for `background-color`, `background-image`, `background-position`, `background-repeat`.

```css
/* Color only */
p {
  background-color: lightblue;
}

/* Full shorthand: color image repeat position */
p {
  background: lightblue url(image.jpg) no-repeat left top;
}
```

> Background images repeat by default. The color shows if the image doesn't load.

### `text-decoration`

Commonly used to remove link underlines.

```css
a {
  text-decoration: none;
} /* or underline */
```

[↑ Back to Contents](#contents)

---

## Link Pseudo-classes

Style links in different states. **Must be in this exact order** (mnemonic: **L**ord **V**ader **F**ormer **H**andle **A**nakin):

```css
a:link {
  color: #c02d28;
} /* unvisited */
a:visited {
  color: blue;
} /* visited */
a:focus {
  border: 3px dotted black;
} /* focused (keyboard nav) */
a:hover {
  color: purple;
  font-weight: bold;
} /* hovered */
a:active {
  color: #7c8e88;
} /* being clicked */
```

- `:link`, `:visited`, `:active` — almost exclusively for `<a>` tags
- `:focus` and `:hover` — usable on any element; `:focus` especially useful for forms and accessibility

[↑ Back to Contents](#contents)

---

## References

- [MDN HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [Interneting Is Hard — Hello CSS](https://internetingishard.netlify.app/html-and-css/hello-css/)
- [Interneting Is Hard — CSS Selectors](https://internetingishard.netlify.app/html-and-css/css-selectors/)
- [CSS Validator](http://jigsaw.w3.org/css-validator/)
- [px to em converter](https://pxtoem.com.au/)
- [Adobe Color Palette Tool](http://color.adobe.com/)
- [ColorZilla — pick colors from your site](http://www.colorzilla.com/)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
