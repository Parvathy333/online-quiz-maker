<p align="center">
  <img src="assets/quiz-maker-banner.svg" alt="Online Quiz Maker — Create, Take &amp; Score Quizzes" width="100%" />
</p>

<p align="center">
  <strong>A full-stack web application for creating, taking, and managing quizzes.</strong><br/>
  Built with Node.js, Express 5, MongoDB (Mongoose), JWT authentication, and clean multi-page Vanilla JS.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=node.js&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/Database-MongoDB%20%2B%20Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Auth-JWT%20%2B%20bcryptjs-4A90E2?style=flat-square" alt="JWT Auth" />
  <img src="https://img.shields.io/badge/UI-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-50B498?style=flat-square" alt="Frontend" />
</p>

---

## ✨ Features

- **🔐 User Authentication** — secure registration and login powered by **`bcryptjs`** password hashing and **JWT** tokens.
- **📝 Create Quizzes** — add custom titles, multiple-choice questions, answer options, and correct answers.
- **📋 Browse Available Quizzes** — view all community-created quizzes with author attribution.
- **⏱️ Take Quizzes** — clean, distraction-free question interface with instant answer submission.
- **📊 Immediate Results** — displays score breakdown right after completing a quiz.
- **👤 Personalized Dashboard** — greets logged-in users with quick navigation to create or take quizzes.

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/welcome-page.png.png" alt="Online Quiz Maker Welcome Dashboard" width="48%" />
  <img src="screenshots/take-quiz.png.png" alt="Available Quizzes List" width="48%" />
</p>

<details>
<summary><b>More screenshots (Create Quiz &amp; Login Modal)</b></summary>
<p align="center">
  <img src="screenshots/create-quiz-page.png.png" alt="Create Quiz Page" width="48%" />
  <img src="screenshots/login-modal.png.png" alt="Login Modal" width="48%" />
</p>
</details>

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["Multi-Page Frontend<br/>public/*.html + js/"] -- "REST API + JWT" --> API["Express 5 Server<br/>server/app.js"]
    API --> R1["/routes/authRoutes.js"]
    API --> R2["/routes/quizRoutes.js"]
    R1 & R2 --> DB[("MongoDB<br/>User &amp; Quiz Models")]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Node.js, Express 5, Mongoose 8, `dotenv` |
| **Authentication** | `jsonwebtoken`, `bcryptjs` |
| **Database** | MongoDB (local or MongoDB Atlas) |
| **Frontend** | HTML5, CSS3 (`public/css/style.css`), Vanilla JavaScript (`public/js/`) |

---

## 🚀 Setup & Installation

### 1. Prerequisites
- **Node.js** (LTS recommended)
- **MongoDB** (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 2. Clone & Install

```bash
git clone https://github.com/Parvathy333/online-quiz-maker.git
cd online-quiz-maker/server
npm install
```

### 3. Configure Environment

Create `server/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
PORT=3000
```

### 4. Run Locally

```bash
node app.js
```

Open **`http://localhost:3000`** in your browser.

---

## 📁 Project Structure

```text
online-quiz-maker/
├── assets/
│   └── quiz-maker-banner.svg    # Custom vector hero banner
├── public/
│   ├── index.html               # Welcome dashboard
│   ├── create-quiz.html         # Quiz builder page
│   ├── quiz-list.html           # Browse available quizzes
│   ├── take-quiz.html           # Interactive quiz runner
│   ├── results.html             # Immediate score summary
│   ├── css/style.css            # Themed responsive styling
│   └── js/                      # Page controllers (app, creation, listing, taking, results)
├── server/
│   ├── app.js                   # Express 5 entry point
│   ├── config/db.js             # MongoDB connection
│   ├── models/                  # User.js & Quiz.js Mongoose schemas
│   └── routes/                  # authRoutes.js & quizRoutes.js
├── screenshots/                 # Live app screenshots
└── README.md
```

---

<p align="center">
  Built by <a href="https://github.com/Parvathy333">Parvathy333</a> · Powered by Express, MongoDB &amp; JWT
</p>
