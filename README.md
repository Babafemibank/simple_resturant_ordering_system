# 🍽️ Zara's Restaurant App

A simple and interactive **React-based restaurant ordering system** that allows users to browse a menu, add meals to a cart, adjust quantities, and remove items — all in a sleek, user-friendly interface.

---

## 🚀 screenshot

<img width="923" height="854" alt="Image" src="https://github.com/user-attachments/assets/8cdb4c60-3de8-463e-b42e-a24e5e5b7d89" />

## 👩‍🍳 Author

**Bankole Babafemi Usman**

📫 **Connect with me:**

- [LinkedIn](https://www.linkedin.com/in/babafemi-bankole-01857433b?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)
- [Twitter](https://x.com/UsMannWhitney?s=09)
- [Instagram](https://www.instagram.com/babafemi_usman?igsh=aDZ0eWcwOXl1Mmhi)

Built with ❤️ using React.

## 🚀 Features

- 🧾 **Dynamic Menu Display** — View available dishes with names and prices.  
- 🛒 **Add to Cart** — Add any meal to your cart with a single click.  
- 🔢 **Update Quantity** — Increase or decrease item quantities directly in the cart.  
- ❌ **Remove Items** — Remove an item entirely from the cart.  
- 💰 **Live Price Calculation** — Automatically updates totals when quantities change.  
- 🎨 **Responsive UI** — Styled with custom CSS for a smooth user experience.

---

## 🧠 Tech Stack

- **React.js** — Frontend library for building the UI  
- **JavaScript (ES6)** — Core logic for state management and interactivity  
- **CSS** — For custom styling and layout  

---

## 📂 Project Structure

src/
│
├── components/
│   ├── Cart.jsx
│   ├── MenuList.jsx
│   ├── RestaurantApp.css
│
├── App.js
└── index.js


---

## ⚙️ How It Works

The app uses React’s `useState` hook to manage cart state dynamically.

- When a user **adds an item**, it checks if it’s already in the cart.  
  - If yes, the **quantity increases**.  
  - If not, it **adds a new entry**.  
- When a user **updates quantity**, it adjusts or removes the item if quantity hits zero.  
- The **Cart** and **MenuList** components interact via props for clean state management.

---

## 🧩 Example Menu Items

| Meal | Price (₦) |
|------|------------|
| Jollof Rice | 1500 |
| Fried Rice | 1200 |
| Pounded Yam & Egusi | 2000 |
| Suya | 1000 |
| Plantain | 500 |

---


