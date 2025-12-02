Welcome to the **Student App**, a simple full-stack application built using the **MERN stack** — that’s **MongoDB, Express, React, and Node.js**.  

This app is designed to help you manage student information easily, and it’s a great example of how the frontend, backend, and database work together.

---

## What You Can Do

- **Add students** to the list
- **View all students** you’ve added
- **Delete students** when needed
- Everything is stored in a **MongoDB database**

This app shows a real connection between the React frontend and the Node/Express backend.

---

## How It Works

1. **Backend**:  
   - Built with **Node.js** and **Express**.  
   - Handles API requests like adding, listing, and deleting students.  
   - Stores all data in **MongoDB** (local or Atlas).

2. **Frontend**:  
   - Built with **React**.  
   - Provides a clean interface to interact with the backend.  
   - Uses components, forms, and state to display student data.

---

## Getting Started

### Running the Backend

1. Open a terminal and go to the backend folder:
```bash
cd backend
```
2. Install dependencies:
```bash
npm install
```
3. Start the server:
```bash
node index.js
```
Your server will be running at: `http://localhost:5000`

### Running the Frontend

1. Open a terminal and go to the frontend folder:
```bash
cd frontend
```
2. Install dependencies:
```bash
npm install
```
3. Start the React app:
```bash
npm start
```
Your app will open in the browser at: `http://localhost:3000`

---

## Project Structure

```
mern-student-app/
├── backend/         # Server and API
│   ├── index.js
│   └── models/      # MongoDB models
├── frontend/        # React app
│   ├── src/
│   │   ├── components/  # UI components
│   │   ├── App.js
│   │   └── index.js
├── README.md
└── package.json
```

---

## Author

Hey! I’m **Sindhu Gutha**.  
I built this app to learn and demonstrate how a full MERN application works from start to finish.  

Feel free to explore, play with the code, and even use it as a starting point for your own projects!
