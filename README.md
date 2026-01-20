
# 🥗 Diet Recommendation System

This project is a **full-stack Diet Recommendation System** that provides personalized diet suggestions based on user inputs.  
The application includes both **backend** and **frontend**, with user authentication and data storage handled through **MySQL**.

---

## 📌 Project Overview

The Diet Recommendation System allows users to:
- Sign up and log in securely
- Fill out a diet-related form
- Receive personalized diet recommendations
- Store and manage user data in a MySQL database

The project is structured with:
- **Backend**: Handles server logic, API connections, and database interactions
- **Frontend**: User interface built using Streamlit

---

## 🛠️ Tech Stack

### Backend
- Node.js


### Frontend
- Python
- Streamlit

### Database
- MySQL

### Tools
- Visual Studio Code
- Command Prompt (CMD)
- MySQL Workbench

---

## 📂 Project Structure

```
Diet-Recommendation-Project/
│
├── Backend/
│   ├── node_modules/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   ├── package.json
│   └── tsconfig.json
│ 
│
├── Frontend/
│   ├── images/
│   └── app.py
│ 
│
├── Database/
│   └── database
│ 
│
├── Dashboard/
│   └── Diet Recommendation System
│
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites
Make sure you have the following installed:
- Node.js
- npm
- Python (3.8+ recommended)
- MySQL Server
- MySQL Workbench
- Streamlit (`pip install streamlit`)

---

## ▶️ How to Run the Project

### Step 1: Start the Backend Server

1. Open **Command Prompt (CMD)**
2. Navigate to the backend folder:
   ```
   cd backend
   ```
3. Install dependencies (if not already installed):
   ```
   npm install
   ```
4. Start the backend server:
   ```
   npm run dev
   ```
5. The backend server will start and connect to the MySQL database.

---

### Step 2: Connect to MySQL Database

- Open **MySQL Workbench**
- Ensure the database connection is active
- Tables for user signup and related data will be created and updated automatically when users sign up

---

### Step 3: Run the Frontend (Streamlit App)

1. Open a **new CMD window**
2. Navigate to the frontend folder:
   ```
   cd frontend
   ```
3. Open the project in Visual Studio Code (optional but recommended):
   ```
   code .
   ```
4. Run the Streamlit application:
   ```
   streamlit run app.py
   ```
5. The application will open automatically in your browser on **localhost**.

---

## 👤 User Flow

1. User opens the application in the browser
2. User signs up or logs in
3. Signup data is stored in **MySQL Workbench**
4. User is redirected to the diet form
5. User submits diet-related details
6. System generates and displays personalized diet recommendations

---

## 🗄️ Database Details

- Database: MySQL
- Tool: MySQL Workbench
- Tables:
  - User authentication (Signup/Login)
  - User diet form details
- Data is inserted and updated dynamically during user interactions

---

## ✅ Features

- Secure user authentication (Login & Signup)
- Form-based user input
- Personalized diet recommendations
- Backend–Frontend integration
- Persistent data storage using MySQL

---

## 🚀 Future Enhancements

- Add nutrition charts and calorie tracking
- Improve UI/UX
- Add admin dashboard
- Deploy application to cloud

---

## 🙌 Authors

Developers of the project:
- Maharsh Shah
- Gayathri Narayanan
- Hency Babariya
- Kamalika Bharathi
- Dimple Vincia Selet


