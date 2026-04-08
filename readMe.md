# 🌐 React Portfolio Website

This project is a modern and responsive portfolio website developed as the final project of the **Advanced React course of Meta**. It demonstrates real-world frontend development skills including component-based architecture, form handling, global state management, and UI design.

---

## 📸 Demo

👉 See the website [here](https://delaramdoroud.github.io/responsive-portfolio-website/)

---

## 🚀 Features

- ⚛️ Built with **React (Functional Components & Hooks)**
- 🎨 UI built using **Chakra UI**
- 📝 Form handling with **Formik**
- ✅ Form validation using **Yup**
- 🔔 Global alert system using **React Context API (Provider pattern)**
- ⏳ Simulated API calls using a custom hook
- 📱 Responsive layout and clean UI
- 🔄 Smooth scrolling navigation between sections
- 🎯 Dynamic header behavior (hide/show on scroll)

---

## 🧠 Key Concepts & Implementations

### 🔹 1. Custom Hook for API Simulation

A reusable hook to simulate async API calls with loading and response state.

```js
const { isLoading, response, submit } = useSubmit();
```

- Simulates delay using `setTimeout`
- Random success/error handling
- Manages loading and response states

---

### 🔹 2. Global State Management (Context API)

Implemented a global alert system using Context:

```js
const { isOpen, type, message, onOpen, onClose } = useAlertContext();
```

- Centralized alert logic
- Accessible from any component
- Avoids prop drilling

---

### 🔹 3. Global Alert Component

A reusable alert dialog that reacts to global state:

- Displays success/error messages
- Dynamic styling based on alert type

---

### 🔹 4. Form Handling with Formik + Yup

- Controlled form using Formik
- Validation using Yup schema
- Error handling with Chakra UI components

---

### 🔹 5. Component-Based Architecture

The app is structured into reusable components:

- Header (navigation + scroll behavior)
- Landing section (intro)
- Projects section (grid layout with cards)
- Contact form section (Formik form)
- Footer
- Reusable Card component

---

### 🔹 6. Layout System with Chakra UI

- Flexbox & Stack components (`VStack`, `HStack`)
- Responsive spacing and alignment
- Reusable full-screen section wrapper

---

### 🔹 7. Smooth Scrolling Navigation

```js
element.scrollIntoView({ behavior: "smooth" });
```

- Navigation links scroll to sections
- Section IDs used for anchor targeting

---

### 🔹 8. Dynamic Header Animation

- Header hides on scroll down
- Reappears on scroll up
- Implemented using `useEffect` and `useRef`

---

## 🛠️ Tech Stack

- React
- Chakra UI
- Formik
- Yup
- JavaScript (ES6+)
- FontAwesome Icons

## 💡 What I Learned

- Advanced React patterns (hooks, context, custom hooks)
- Managing global state with Context API
- Building scalable and reusable components
- Handling forms and validation professionally
- Creating responsive and user-friendly UI
