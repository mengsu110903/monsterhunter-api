
# 🐉 Hunter’s Field Guide

**Monster Hunter: World API Explorer**

Hunter’s Field Guide is a **single-page web application** that allows users to explore monsters, weapons, skills, armor, and combat data from **Monster Hunter: World** using the public **MHW Database API**.
It is styled with a lore-friendly, immersive UI inspired by the Hunter’s Journal and Research Commission.

---

## 📌 Project Overview

This project demonstrates:

* API integration using `fetch`
* Dynamic DOM manipulation
* Data visualization using tables, cards, and grids
* A polished, game-themed UI using pure **HTML, CSS, and JavaScript**
* No backend required (client-side only)

It is ideal for:

* API demonstration projects
* Web development coursework
* Game data exploration tools
* Frontend portfolio projects

---

## 🎯 Features

### 🔍 API Exploration

Users can fetch and explore data from the following **Monster Hunter World API endpoints**:

| Category      | Endpoint                           |
| ------------- | ---------------------------------- |
| Monsters      | `https://mhw-db.com/monsters`      |
| Motion Values | `https://mhw-db.com/motion-values` |
| Skills        | `https://mhw-db.com/skills`        |
| Ailments      | `https://mhw-db.com/ailments`      |
| Armor         | `https://mhw-db.com/armor`         |
| Charms        | `https://mhw-db.com/charms`        |
| Decorations   | `https://mhw-db.com/decorations`   |

---

### 🗂 Research Log Panel

* Displays fetched results (limited for performance)
* Clickable items load **detailed analysis**
* Contextual icons and badges based on data type

---

### 🔬 Detailed Analysis Panel

* Shows in-depth information for a selected item
* Includes:

  * Monster weaknesses
  * Skill levels and descriptions
  * Armor defense stats
  * Motion value breakdowns
* Automatically updates based on user selection

---

### ⚔ Weapon Motion Value Analyzer

* Select weapon type (Great Sword, Bow, Dual Blades, etc.)
* Displays attack motion values in a sortable table
* Includes:

  * Damage
  * Stun
  * Exhaust values
* Click any attack to view its full details

---

### 🎨 UI & UX Highlights

* Fully responsive layout
* Lore-inspired design
* Smooth hover animations and transitions
* Loading spinner and notifications
* Empty-state messaging
* Font Awesome icons and Google Fonts

---

## 🧱 Tech Stack

| Technology       | Usage                |
| ---------------- | -------------------- |
| HTML5            | Structure            |
| CSS3             | Styling & animations |
| JavaScript (ES6) | Logic & API calls    |
| Fetch API        | Data retrieval       |
| Font Awesome     | Icons                |
| Google Fonts     | Typography           |
| MHW DB API       | Data source          |

---

## 📂 Project Structure

```
/
├── index.html   # Main application file (HTML, CSS, JS in one)
└── README.md    # Project documentation
```

> ⚠️ All styles and scripts are embedded directly in `index.html`
> No build tools or frameworks are required.

---

## 🚀 How to Run the Project

### Option 1: Open Locally

1. Download or clone the repository
2. Open `index.html` in any modern browser
3. Start exploring Monster Hunter data

### Option 2: Live Server (Recommended)

1. Open the folder in VS Code
2. Install **Live Server** extension
3. Right-click `index.html` → **Open with Live Server**

---

## 🧪 Example Interactions

* Click **Monsters → Research All** to load monster data
* Click a monster to see:

  * Type (Small / Large / Elder)
  * Species
  * Habitats
  * Elemental weaknesses
* Select **Motion Values → Select Weapon**
* Choose a weapon type to analyze attack damage
* Click any result to load its detailed view

---

## ⚠️ Limitations

* Client-side only (no backend)
* API rate limits depend on the public MHW DB service
* Results are limited (20–30 items) for performance reasons
* No search or pagination (by design for demo clarity)

---

## 📜 Disclaimer

> Monster Hunter: World is a trademark of **Capcom**.
> This project is **not affiliated with or endorsed by Capcom**.
> Data is provided by the public **Monster Hunter World Database API** for educational and research purposes only.

---

## 📚 API Reference

* Official API Website:
  **[https://mhw-db.com](https://mhw-db.com)**

---

## 👤 Author

**Jeremy B. Eclarino**
Frontend / API Demo Project
Philippines 🇵🇭

---

## ⭐ Future Improvements (Optional)

* Search and filter functionality
* Pagination for large datasets
* Offline caching
* Dark/light theme toggle
* Modular JS refactor
