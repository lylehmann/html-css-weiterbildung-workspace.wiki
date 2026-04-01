# 📦 The CSS Box Model

Every element on a web page is represented as a rectangular box.

## Components of the Box Model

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
