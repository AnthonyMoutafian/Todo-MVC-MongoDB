# ✅ Todo App

A full-stack task manager where you can create an account, organize your daily tasks, and track what you’ve finished. Your tasks are saved to MongoDB, so they’re available when you sign back in.

## ✨ What you can do

| Feature | What it does |
| --- | --- |
| 📝 Create tasks | Add anything you need to get done. |
| ✏️ Edit tasks | Update a task when your plans change. |
| ✅ Track progress | Mark tasks as complete or reopen them when there’s more to do. |
| 🗑️ Delete tasks | Remove tasks you no longer need. |
| 👤 View your profile | Open your profile to see your account details. |
| 🔐 Register and log in | Create an account and sign in to access your personal task list. |

## 🛠️ Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, CSS |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JWT access and refresh tokens |

## 🧩 Behind the scenes

The React frontend communicates with an Express REST API for account and task operations. The backend uses an MVC structure to organize the application, and MongoDB stores user accounts and tasks. Authenticated requests are scoped to the signed-in user, so each account has its own task list.

## 💡 About the project

I built this project to connect a React interface to a real backend and database. It brings together the core pieces of a full-stack app, from registration and session management to saving, updating, and retrieving user-specific data.

**Developed by Anthony Moutafian**
