# Module 2: CSS Core Styling

CSS (Cascading Style Sheets) is the code that styles web content. 

## ⚖️ The Cascade & Specificity

The "C" in CSS stands for **Cascading**. Rules at the bottom of the style sheet generally override rules at the top if they have the same priority.

Specificity is how a browser decides which CSS property value is most relevant:
1.  **Inline styles** (`style="color:red"`) - *Highest*
2.  **IDs** (`#header`)
3.  **Classes** (`.btn`)
4.  **Elements** (`p`) - *Lowest*

*Rule of thumb: Always prefer classes (e.g., `.btn`) over IDs and inline styles for cleaner, more reusable code.*

## 🏷️ Reusable Classes

Classes are the most flexible way to apply styles in CSS. Unlike IDs, **classes are reusable**.

| Syntax | Example | Use Case |
| :--- | :--- | :--- |
| **HTML** | `<p class="intro">` | Add the `class` attribute to any tag. |
| **CSS** | `.intro { color: #333; }` | Target the class with a dot (`.`) prefix. |

Why use Classes?
- **Reusability**: Apply the same look to multiple buttons or cards.
- **Maintainability**: Changing a single class rule updates all elements that use it.

---

## 🚀 Try It Yourself
*Practice basic specificty and styling.*

1.  **Find the exercise**: Open `exercises/lesson-d1/style.css`.
2.  **Add a Class**: Find the `h1` or `p` elements. Create a custom class (`.red-text`) and apply it in the HTML.
3.  **Override**: See how the class overrides the less specific element selector.

---

## 📦 The CSS Box Model

Every element on a web page is represented as a rectangular box.

1. **Content**: The inner part where text and images appear (e.g., `width` and `height`).
2. **Padding**: Transparent space around the content, inside the border.
3. **Border**: A line that goes around the padding and content.
4. **Margin**: Transparent space outside the border, separating the element from others.

```text
+---------------------------+
|          Margin           |
|  +---------------------+  |
|  |       Border        |  |
|  |  +---------------+  |  |
|  |  |    Padding    |  |  |
|  |  |  +---------+  |  |  |
|  |  |  | Content |  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```

### The Modern Standard: `border-box`
By default, adding padding or a border increases the total size of an element. To keep the width and height predictable, we use:
```css
* {
  box-sizing: border-box;
}
```

---

## 🚀 Try It Yourself
*Practice controlling element spacing.*

1.  **Find the exercise**: Open `exercises/lesson-d1/style.css`.
2.  **Experiment**: Find an `input` or `button` element and add `padding` and `border`.
3.  **Inspect**: Use the **Browser DevTools** (F12) to see how the dimensions change on-the-fly.

---

## 📏 Measuring Units

Choosing the right unit is critical for accessibility.

-   **`px` (Pixels)**: Fixed, absolute. Best for borders.
-   **`rem` (Root EM)**: Relative to the root `<html>` font-size. Best for text and spacing accessibility.
-   **`%` (Percentage)**: Relative to the parent.
-   **`vw` (Viewport Width)**: 1% of the screen width.

### `rem` vs `em`
- **`rem`** is relative to the *root* font-size (usually 16px).
- **`em`** is relative to the *parent* font-size.

---
## 🚀 Try It Yourself
*Practice accessibility via units.*

1.  **Find the exercise**: Open `site/style.css`.
2.  **Change units**: Find the `font-size` properties and change them from `rem` to `px`.
3.  **Think**: How would someone with a large-text browser preference be affected by hardcoded pixels?
