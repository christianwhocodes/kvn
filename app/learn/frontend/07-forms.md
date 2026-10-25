<!-- ramani: app/learn/frontend/07-forms.md -->
⬅️ [Back to HTML/CSS Notes](README.md)

---

# Forms

> Notes from [Frontend Masters Bootcamp](https://frontendmasters.github.io/bootcamp/forms)

## Contents

- [Form Structure](#form-structure)
- [Input Types](#input-types)
- [Grouping with Fieldset and Legend](#grouping-with-fieldset-and-legend)
- [The Submit Button](#the-submit-button)
- [Quick Reference](#quick-reference)
- [References](#references)

---

## Form Structure

### The `<form>` Element

Wraps the entire form. Always required.

```html
<form action="index.php" method="post">
  <!-- form fields go here -->
</form>
```

| Attribute | Values           | Description                    |
| --------- | ---------------- | ------------------------------ |
| `method`  | `get`, `post`    | How data is sent to the server |
| `action`  | URL or file path | Where the data is sent         |

> Your backend developer will tell you which `method` and `action` to use.

**Mnemonic — FMA / LFI:**

- **FMA**: `form` needs `method` and `action`
- **LFI**: `label` has `for`, which targets the `input`'s `id`
- Inputs have `id`, `name`, `type`, and `value`

**Basic form skeleton:**

```html
<form id="contact-form" method="post" action="/submit">
  <div>
    <label for="name_input">Name:</label>
    <input id="name_input" name="name" type="text" />
  </div>
  <div>
    <label for="email_input">Email:</label>
    <input id="email_input" name="email" type="email" />
  </div>
  <div>
    <input type="submit" value="Submit" />
  </div>
</form>
```

[↑ Back to Contents](#contents)

---

## Input Types

### `<input type="text">`

Simple single-line text entry. Good for names, addresses, short answers.

```html
<label for="mytext">Enter something here:</label>
<input type="text" id="mytext" name="mytext" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text)

---

### `<input type="email">`

Email field. On mobile, shows a keyboard with easy access to `@`. Basic format validation built-in.

```html
<label for="myemail">Email address:</label>
<input type="email" id="myemail" name="myemail" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/email)

---

### `<input type="tel">`

Phone number field. On mobile, shows a number keyboard.

```html
<label for="mytel">Phone number:</label>
<input type="tel" id="mytel" name="mytel" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/tel)

---

### `<input type="number">`

Number entry. On mobile, may show a number keyboard.

```html
<label for="myqty">How many do you want:</label>
<input type="number" id="myqty" name="myqty" min="1" max="10" />
```

| Attribute | Description   |
| --------- | ------------- |
| `min`     | Minimum value |
| `max`     | Maximum value |

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number)

---

### `<input type="date">`

Date entry field.

> ⚠️ Warning: Date picker appearance varies a lot by browser and device. Many sites still use JavaScript solutions for consistent date pickers.

```html
<label for="mydate">Pick a date:</label>
<input type="date" id="mydate" name="mydate" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/date)

---

### `<input type="time">`

Time entry field (hours and minutes). On mobile, shows a time picker.

> ⚠️ Warning: Like `type="date"`, appearance varies by browser.

```html
<label for="mytime">Pick a time:</label>
<input type="time" id="mytime" name="mytime" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/time)

---

### `<input type="datetime-local">`

Combines date and time in a single field. Lets the user pick both at once — no timezone is included.

```html
<label for="mydatetime">Pick a date and time:</label>
<input type="datetime-local" id="mydatetime" name="mydatetime" />
```

> ⚠️ Warning: Same cross-browser caveats as `type="date"`. Often replaced with a JavaScript date-picker library in production.

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/datetime-local)

---

### `<input type="url">`

URL entry field. Validates that the value looks like a URL (starts with `https://` etc.) before the form can be submitted.

```html
<label for="myurl">Your website:</label>
<input type="url" id="myurl" name="myurl" placeholder="https://example.com" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/url)

---

### `<input type="radio">`

Radio buttons — for **single choice** among a few options (at least 2). Group them with the same `name`.

```html
<fieldset>
  <legend>What's your favorite color?</legend>
  <ul>
    <li>
      <label for="blue">Blue</label>
      <input id="blue" name="fave-color" type="radio" value="blue" checked />
    </li>
    <li>
      <label for="red">Red</label>
      <input id="red" name="fave-color" type="radio" value="red" />
    </li>
    <li>
      <label for="green">Green</label>
      <input id="green" name="fave-color" type="radio" value="green" />
    </li>
  </ul>
</fieldset>
```

| Attribute | Description                                                      |
| --------- | ---------------------------------------------------------------- |
| `name`    | **Same for all buttons in the group** — this is what groups them |
| `value`   | Unique per button — what this choice sends to the server         |
| `checked` | Pre-selects this option when the form loads                      |

> ⚠️ The `value` attribute is required — radio buttons and checkboxes don't let the user type anything, so the element itself must hold the value.

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio)

---

### `<input type="checkbox">`

Checkboxes — for **multiple selections**, or a single standalone toggle.

```html
<fieldset>
  <legend>Choose your toppings:</legend>
  <ul>
    <li>
      <label for="cheese">Cheese</label>
      <input id="cheese" name="toppings" type="checkbox" value="cheese" />
    </li>
    <li>
      <label for="peppers">Peppers</label>
      <input id="peppers" name="toppings" type="checkbox" value="peppers" />
    </li>
  </ul>
</fieldset>

<!-- Standalone checkbox -->
<label>
  <input type="checkbox" id="subscribe" name="subscribe" value="yes" />
  Add me to your email list
</label>
```

| Attribute | Description                  |
| --------- | ---------------------------- |
| `name`    | Describes the checkbox group |
| `value`   | Unique value for this choice |
| `checked` | Pre-selects this checkbox    |

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox)

---

### `<textarea>`

Large text box for longer messages or comments. Content goes between the tags (not in a `value` attribute).

```html
<label for="comments">Special requests:</label>
<textarea id="comments" name="comments" rows="5" cols="40"></textarea>
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea)

---

### `<select>` (Dropdown)

Best for choosing one item from a long list (states, countries, sizes). Use when the visitor knows what to expect.

```html
<label for="pietype">What kind of pie would you like?</label>
<select id="pietype" name="pietype">
  <option value="">-- Please choose --</option>
  <option value="apple">Apple</option>
  <option value="cherry" selected>Cherry</option>
  <option value="pecan">Pecan</option>
</select>
```

**Grouped options with `<optgroup>`:**

```html
<select id="car" name="car">
  <optgroup label="Swedish Cars">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
  </optgroup>
  <optgroup label="German Cars">
    <option value="mercedes">Mercedes</option>
    <option value="audi">Audi</option>
  </optgroup>
</select>
```

| Attribute  | Element      | Description                       |
| ---------- | ------------ | --------------------------------- |
| `selected` | `<option>`   | Pre-selects this option           |
| `multiple` | `<select>`   | Allows selecting multiple options |
| `label`    | `<optgroup>` | Label for the group               |

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select)

---

### `<label>`

Associates a text label with a form field. The `for` attribute **must match** the field's `id`.

```html
<label for="mytext">Your name:</label>
<input type="text" id="mytext" name="mytext" />
```

Clicking the label focuses/activates the input — this matters for accessibility and usability.

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label)

---

### `<input type="hidden">`

Hidden fields pass data to the server without showing anything to the user. Your backend developer will provide the `id`, `name`, and `value`.

```html
<input type="hidden" id="myhidden" name="myhidden" value="myvalue" />
```

📖 [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/hidden)

[↑ Back to Contents](#contents)

---

## Grouping with Fieldset and Legend

Use `<fieldset>` to visually and semantically group related inputs. Use `<legend>` as the group's label.

```html
<form>
  <fieldset>
    <legend>Contact Information</legend>
    <div>
      <label for="fname">First name:</label>
      <input id="fname" name="fname" type="text" />
    </div>
    <div>
      <label for="email">Email:</label>
      <input id="email" name="email" type="email" />
    </div>
  </fieldset>

  <fieldset>
    <legend>Preferences</legend>
    <label>
      <input type="radio" name="contact" value="email" checked /> Email me
    </label>
    <label> <input type="radio" name="contact" value="phone" /> Call me </label>
  </fieldset>
</form>
```

> `<fieldset>` is especially useful for grouping radio buttons and checkboxes — it makes the relationship between options clear to screen readers.

📖 [MDN Reference — fieldset](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset)

[↑ Back to Contents](#contents)

---

## The Submit Button

Two ways to create a submit button:

```html
<!-- As an input element -->
<input type="submit" value="Send Message" />

<!-- As a button element (more flexible — can contain HTML) -->
<button type="submit">Send Message</button>
```

[↑ Back to Contents](#contents)

---

## Quick Reference

| Element                         | Purpose                                           |
| ------------------------------- | ------------------------------------------------- |
| `<form>`                        | Wraps the whole form; needs `method` and `action` |
| `<label>`                       | Text label; `for` must match the input's `id`     |
| `<input type="text">`           | Single-line text                                  |
| `<input type="email">`          | Email with basic validation                       |
| `<input type="tel">`            | Phone number                                      |
| `<input type="number">`         | Number with optional min/max                      |
| `<input type="date">`           | Date picker                                       |
| `<input type="time">`           | Time picker                                       |
| `<input type="datetime-local">` | Combined date and time picker (no timezone)       |
| `<input type="url">`            | URL with basic format validation                  |
| `<input type="radio">`          | Single choice from a group; group by `name`       |
| `<input type="checkbox">`       | Multiple choices; `value` is required             |
| `<input type="hidden">`         | Invisible field that passes data to server        |
| `<input type="submit">`         | Submit button                                     |
| `<textarea>`                    | Multi-line text area                              |
| `<select>`                      | Dropdown list                                     |
| `<option>`                      | Each item in a `<select>`                         |
| `<optgroup>`                    | Groups options within a `<select>`                |
| `<fieldset>`                    | Groups related inputs together                    |
| `<legend>`                      | Label for a `<fieldset>`                          |

[↑ Back to Contents](#contents)

---

## References

- [Dive into HTML5 Forms](http://diveinto.html5doctor.com/forms.html)
- [Form reference — htmlreference.io](https://htmlreference.io/forms/)
- [MDN HTML Forms Tutorial](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms)
- [Your First HTML Form — MDN](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form)
- [InternetingIsHard.com — Forms](https://internetingishard.com/html-and-css/forms)

[↑ Back to Contents](#contents)

---

⬅️ [Back to HTML/CSS Notes](README.md)
