# 🚀 React Component's Project

## 📖 What is a Component in React?

A **component** in React is a reusable piece of UI (User Interface).  
It helps you divide your website into small, independent, and reusable part's.

👉 Example:

- Navbar → Navigation bar
- Card → Content display block
- Footer → Bottom section of website

Instead of writing all code in one file, we create component's and reuse them.

📌 Simple Understanding:

> Component = Function that return's UI (HTML + CSS)

---

## ⚛️ Type's of Component

### 1. Functional Component ✅ (Used in this project)

```jsx
function Navbar() {
  return <h1>Hello</h1>;
}
```

## 2. Class Component (Old method)

```js
class Navbar extends React.Component {
  render() {
    return <h1>Hello</h1>;
  }
}
```

## 📌 Features of Component's

🔹 Reusable
🔹 Easy to manage
🔹 Clean code structure
🔹 Independent logic

## 📌 Component's in This Project

**🔹 Navbar Component**

Used for navigation links like Home, About, Services, Contact.

**🔹 Card Component**

Displays image, title, description, and button.

**🔹 Footer Component**

Shows website info, links, and social section at bottom.
