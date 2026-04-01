# Module 3: Modern Layouts

Building responsive architectures that feel right on mobile and desktop.

## 🗃️ Flexbox Masterclass

Flexbox (Flexible Box Layout) is a one-dimensional layout method for laying out items in rows or columns. It's powerful for creating flexible designs and aligning elements within a container.

### Main vs. Cross Axis

Understanding axes is the most confusing part of Flexbox, but it's essential for alignment.

1.  **Main Axis**: Usually horizontal (left to right) if `flex-direction: row`.
2.  **Cross Axis**: Usually vertical (top to bottom) if `flex-direction: row`.

### The Flex Container (`display: flex`)

| Property | Description | Common Values |
| :--- | :--- | :--- |
| `flex-direction` | Set the main axis direction | `row` (horizontal), `column` (vertical) |
| `justify-content` | Align items along the **Main Axis** | `flex-start`, `center`, `flex-end`, `space-between` |
| `align-items` | Align items along the **Cross Axis** | `stretch` (default), `center`, `flex-start` |
| `flex-wrap` | Prevent items from pushing out of the box | `nowrap` (default), `wrap` |
| `gap` | Spacing between items | Any length value (e.g., `1rem`, `20px`) |

### Perfect Centering (Flexbox Trick)
Centering something used to be hard. With Flexbox, it's just 3 lines:
```css
.container {
  display: flex;
  justify-content: center; /* Horizontally */
  align-items: center;    /* Vertically */
}
```

---
## 🚀 Try It Yourself
*Practice layout controls with flex items.*

1.  **Find the exercise**: Open `exercises/flexbox/style.css`.
2.  **Play with Axes**: Change `flex-direction` and `justify-content` values on the `.container` class.
3.  **Flex Items**: Add `flex: 1` to a `.item` child to see it grow and fill available space.

---

## 🛤️ The `gap` Property

Instead of adding `margin` to every single item and then having to remove it from the last (or first) child, `gap` only adds space **between** the items in Flexbox and Grid.

### The `gap` way (modern):
```css
.container {
  display: flex;
  gap: 1.5rem;
}
```

### `row-gap` and `column-gap`
You can also set the vertical and horizontal gaps separately:
```css
.container {
  display: flex;
  flex-wrap: wrap;
  row-gap: 1rem;
  column-gap: 2rem;
}
```

---
## 🚀 Try It Yourself
*Practice spacing with gap.*

1.  **Find the exercise**: Open `exercises/flexbox/style.css`.
2.  **Add Gaps**: Add a `gap: 20px;` property to the `.container`.
3.  **Combine**: Combine `gap` with `flex-wrap: wrap;` and see what happens to the grid!

---

## 📱 Media Queries (Responsive Design)

Media Queries allow you to apply different styles depending on the device's characteristics (e.g., screen width).

### Mobile-First Design
It is recommended to write styles for *small screens first* (outside of any media query), and then add "layers" for larger screens.

```css
/* Base styles (Mobile) */
body { font-size: 16px; }

/* Tablet / Desktop styles */
@media (min-width: 768px) {
  body { font-size: 18px; }
}
```

### Common Logic Operators
- `min-width`: Applies when the screen is *at least* this wide.
- `max-width`: Applies when the screen is *at most* this wide.
- `and`: Combine multiple conditions.

---
## 🚀 Try It Yourself
*Practice shifting layouts at breakpoints.*

1.  **Find the exercise**: Open `site/style.css`.
2.  **Locate queries**: Find the `@media (min-width: 600px)` section.
3.  **Break it**: Change the value to `900px` and see how it affects the desktop layout in your browser!
