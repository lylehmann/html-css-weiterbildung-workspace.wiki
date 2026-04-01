# Module 1: HTML Fundamentals

In HTML, most elements are categorized as either **block-level** or **inline-level**. Understanding this distinction is key to creating proper layouts.

## 🧱 Characteristics of Block Elements
- They always start on a new line.
- They take up the full width available (stretching out to the left and right as far as they can).
- They have top and bottom margins (unlike inline elements).

### Common Block elements
- `<div>`: A generic container for flow content.
- `<p>`: A paragraph of text.
- `<h1>` through `<h6>`: Section headings.
- `<ul>`, `<ol>`, `<li>`: Lists and list items.

## 🔗 Characteristics of Inline Elements
Inline elements are the counterpart to block-level elements. They are used for smaller pieces of content, often within a block-level element.
- They do **not** start on a new line.
- They only take up as much width as necessary for their content.

### Common Inline elements
- `<span>`: A generic container for phrasing content (like a single word or phrase).
- `<a>`: An anchor link.
- `<strong>` and `<em>`: For bold and italicized text.
- `<img>`: An image.

---
## 🚀 Try It Yourself
*Practice applying HTML concepts in a basic file.*

1. **Find the exercise**: Navigate to `exercises/lesson-d1/index.html` in your course repository.
2. **Apply block elements**: Add a new `<div>` above one of the paragraphs.
3. **Apply inline elements**: Wrap one word in a `<span>` tag.
4. **Inspect**: Use the **Browser DevTools** (F12) to see how the elements behave differently on the screen.

---

## 📝 Collecting Input with Forms
Forms are how users interact with a website.

### Common Form Attributes
- `<input type="text">`: Standard single-line input.
- `<input type="email">`: Input that validates for an email format.
- `<input type="number">`: Input that only accepts numbers.
- `<textarea>`: Multi-line text block.
- `<select>` & `<option>`: Dropdown menus.

---
## 🚀 Try It Yourself
*Practice building a real-world form.*

1. **Find the exercise**: Navigate to `exercises/task-d1/contact-form.html` in your repository.
2. **Build it**: Use `label`, `input` (text, email), and `textarea` to build a functioning contact form.
3. **Advanced practice**: Open `exercises/task-d1/sport-selection-form.html` to practice with `fieldset` and `select`.
