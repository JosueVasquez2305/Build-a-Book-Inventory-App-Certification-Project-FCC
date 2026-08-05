# Build a Book Inventory App Certification Project FCC

A sleek, dark-themed **Book Inventory Web Application** built as a certification requirement for the **freeCodeCamp Responsive Web Design** curriculum. 

This project demonstrates semantic HTML table structuring and advanced CSS attribute selectors, pseudoclasses, and linear gradients to manage a reading backlog with custom status badges and rating indicators.

---

## 📸 Preview

![Book Inventory App Preview](assets/preview.png)

A dark-mode ("Dark Library") user interface designed for readability, high contrast, and a modern aesthetic:
* **Read (Completed):** Emerald green status badges and active rating stars.
* **In Progress (Currently Reading):** Amber gold status badges.
* **To Read (Backlog):** Crimson red status badges.

---

## 🚀 Features

* **Semantic HTML Structure:** Structured using `<table>`, `<thead>`, `<tbody>`, and accessible text spans.
* **Advanced CSS Attribute Selectors:**
  * Exact attribute matching (`[class="read"]`) for table rows and status badges.
  * Prefix attribute matching (`[class^="rate"]`) for rate container elements.
  * List item attribute matching (`[class~="one"]`, `[class~="two"]`, `[class~="three"]`) for star ratings.
* **Pure CSS Star Ratings:** Star indicators styled with linear gradients and `:first-child` / `:nth-child` pseudo-selectors.
* **Custom Dark Theme:** Modern dark palette with accessible contrast ratios.

---

## 🛠️ Tech Stack

* **HTML5:** Table layout, semantic elements, accessibility.
* **CSS3:** Attribute selectors, pseudo-classes, linear gradients, flexbox/inline-block positioning.

---

## 📂 Project Structure

```text
├── assets/
│   └── preview.png    # Preview screenshot
├── index.html         # Semantic table markup meeting all FCC tests
└── styles.css         # Custom dark theme and attribute selector rules
```



🏆 FreeCodeCamp Certification

This project satisfies 100% of the user stories and automated testing suite for the "Build a Book Inventory App" Required Certification Project on freeCodeCamp.

👤 Author
Josué Vásquez

GitHub: @JosueVasquez2305

Created as part of the freeCodeCamp Responsive Web Design Certification.