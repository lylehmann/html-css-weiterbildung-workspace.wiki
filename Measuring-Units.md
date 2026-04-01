# 📏 Measuring Units

Choosing the right unit is critical for accessibility and responsive design.

## Absolute Units

These units are fixed and will always look the the same size relative to other fixed objects.

-   **`px` (Pixels)**: The most common absolute unit. It represents a single dot on the screen. Best for things that should not change size based on context (e.g., borders).

## Relative Units

These units are relative to something else (e.g., the parent element's size or the screen size).

| Unit | Relative to... | Use Case |
| :--- | :--- | :--- |
| `%` | **Parent element** | Great for layout (widths/heights). |
| `em` | **Own / Parent font-size** | Good for padding/margins around text. |
| `rem` | **Root font-size (<html>)** | **Best for accessibility** (font-sizes). |
| `vw` | **1% of Viewport Width** | Scale based on screen width. |
| `vh` | **1% of Viewport Height** | Scale based on screen height. |

### The `rem` vs. `em` confusion

-   **`rem`** (Root EM) is relative to the root font-size (usually 16px by default). If you change the font size on the `<html>` tag, all `rem` values scale proportionally.
-   **`em`** is relative to the font-size of the element itself (or its parent). This is useful when you want things inside a container to scale together if you change that container's font size.

---

## 🚀 Try It Yourself
*Practice accessibility via units.*

1.  **Find the exercise**: Open `site/style.css`.
2.  **Change units**: Find the `font-size` properties and change them from `rem` to `px`.
3.  **Think**: How would someone with a large-text browser preference be affected by hardcoded pixels?
