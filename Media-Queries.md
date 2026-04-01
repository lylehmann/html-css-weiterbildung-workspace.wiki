# 📱 Media Queries (Responsive Design)

Media Queries allow you to apply different styles depending on the device's characteristics (e.g., screen width).

## Mobile-First Design
It is recommended to write styles for *small screens first* (outside of any media query), and then add "layers" for larger screens.

```css
/* Base styles (Mobile) */
body { font-size: 16px; }

/* Tablet / Desktop styles */
@media (min-width: 768px) {
  body { font-size: 18px; }
}
```

## Common Breakpoints

Breakpoints are the "points" where the layout changes. While there are no fixed standards, common ones include:
- `480px`: Mobile (Large)
- `768px`: Tablets
- `1024px`: Desktops / Laptops
- `1200px`: Large Desktops

## Common Logic Operators
- `min-width`: Applies when the screen is *at least* this wide.
- `max-width`: Applies when the screen is *at most* this wide.
- `and`: Combine multiple conditions.

---

## 🚀 Try It Yourself
*Practice shifting layouts at breakpoints.*

1.  **Find the exercise**: Open `site/style.css`.
2.  **Locate queries**: Find the `@media (min-width: 600px)` section.
3.  **Break it**: Change the value to `900px` and see how it affects the desktop layout in your browser!
