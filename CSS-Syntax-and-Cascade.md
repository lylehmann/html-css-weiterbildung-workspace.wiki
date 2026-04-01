# CSS Syntax & The Cascade

CSS (Cascading Style Sheets) is the code that styles web content. 

## ⚖️ The Cascade & Specificity

The "C" in CSS stands for **Cascading**. Rules at the bottom of the style sheet generally override rules at the top if they have the same priority.

Specificity is how a browser decides which CSS property value is most relevant:
1.  **Inline styles** (`style="color:red"`) - *Highest*
2.  **IDs** (`#header`)
3.  **Classes** (`.btn`)
4.  **Elements** (`p`) - *Lowest*

*Rule of thumb: Always prefer classes (e.g., `.btn`) over IDs and inline styles for cleaner, more reusable code.*

---

## 🚀 Try It Yourself
*Practice basic specificity and styling.*

1.  **Find the exercise**: Open `exercises/lesson-d1/style.css`.
2.  **Add CSS**: Find the `h1` or `p` elements. Create a custom class (`.red-text`) and apply it in the HTML.
3.  **Override**: See how the class overrides the less specific element selector.
