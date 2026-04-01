# 🏷️ Reusable Classes

Classes are the most flexible way to apply styles in CSS. Unlike IDs, **classes are reusable**.

| Syntax | Example | Use Case |
| :--- | :--- | :--- |
| **HTML** | `<p class="intro">` | Add the `class` attribute to any tag. |
| **CSS** | `.intro { color: #333; }` | Target the class with a dot (`.`) prefix. |

## Why use Classes?
- **Reusability**: Apply the same look to multiple buttons or cards.
- **Separation of Concerns**: Keep your HTML focused on structure and your CSS on styling.
- **Maintainability**: Changing a single class rule updates all elements that use it.

## Best Practices

1. **Naming**: Use descriptive names (e.g., `.card-header` instead of `.red-box`).
2. **Combine Classes**: Use a "base" class for common styles and "modifier" classes for specific variations.
   - Example: `<button class="btn btn-large">`

---

## 🚀 Try It Yourself
*Practice basic specificty and styling.*

1.  **Find the exercise**: Open `exercises/lesson-d1/index.html`.
2.  **Add a Class**: Find a paragraph element, and wrap one word in a `<span>` tag. Let's add a custom class (`class="highlight"`) to that span.
3.  **Override**: Now open `exercises/lesson-d1/style.css` and add a `.highlight` rule to make that word stand out.
