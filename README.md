# 📝 Online Quiz Maker

## 📌 Project Overview
Online Quiz Maker is a **full-stack web application** that allows users to create, take, and manage quizzes.  
The platform offers a smooth experience for both quiz creators and participants, with secure authentication and instant result evaluation.

---

## ✨ Features
- **User Authentication** – Secure user registration and login  
- **Quiz Creation** – Create quizzes with multiple questions and correct answers  
- **Quiz Listing** – Browse all available quizzes  
- **Take Quiz** – Attempt quizzes and submit responses  
- **Results Display** – View instant quiz results after submission  
- **User Dashboard** – Personalized welcome page after login  

---

## 🛠️ Technologies Used

### Backend
- Node.js  
- Express.js (REST API)  
- MongoDB (Database)  
- Mongoose (ODM)  
- JSON Web Tokens (`jsonwebtoken`) for authentication  
- `bcryptjs` for password hashing  
- `dotenv` for environment variables  
- `cors` for cross-origin requests  

### Frontend
- HTML5  
- CSS3  
- JavaScript (client-side logic)  

---

## ⚙️ Setup and Installation (Local Development)

Follow these steps to run the project locally.
```bash
### 1️⃣ Prerequisites
- Node.js (LTS version recommended)  
- MongoDB Atlas account (or local MongoDB setup)  

### 2️⃣ Clone the Repository
git clone https://github.com/Parvathy333/online-quiz-maker.git
cd online-quiz-maker

### 3️⃣ Install Dependencies
npm install

### 4️⃣ Configure Environment Variables
Create a .env file in the root directory and add:
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000

### 5️⃣ Start the Server
npm start

The application will run at:
http://localhost:5000
