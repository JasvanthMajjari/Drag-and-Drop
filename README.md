# 🔄 Drag and Drop Interface

This is a simple **drag and drop** user interface built using **HTML, CSS, and JavaScript**. It allows users to drag items from a left container and drop them into a right container — and vice versa.

---

## 📸 Demo

![drag-and-drop-demo](./public/images/demo.gif) <!-- optional if you add a demo gif -->

---

## 🚀 Features

- Click and drag items between containers
- Real-time DOM manipulation with JavaScript
- Custom styling with CSS
- Fully responsive layout

---

## 📁 Project Structure

      drag-and-drop/
      ├── public/
      │ └── images/
      │ └── icon.png
      ├── src/
      │ ├── style.css (optional if split)
      │ └── script.js (optional if split)
      ├── index.html
      ├── package.json
      ├── .gitignore
      └── README.md


---

## ⚙️ How It Works

      - Each `.list` item is draggable using the `draggable="true"` attribute.
      - JavaScript listens for `dragstart`, `dragover`, and `drop` events.
      - Items can be moved between `#left` and `#right` containers by dragging and dropping.

---

## 📦 Installation

      ```bash
      git clone https://github.com/your-username/drag-and-drop.git
      cd drag-and-drop

🧠 To Improve

      Add animations or transitions when dropping
      Support touch events (for mobile)
      Save state in localStorage or backend

📄 License

      Licensed under the ISC License
