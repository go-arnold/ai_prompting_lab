# TaskFlow Official Documentation

## Getting Started

### Introduction
Welcome to TaskFlow, your streamlined solution for task management. This guide will help you set up your account and start organizing your projects efficiently.

### Creating Your Account
To begin using TaskFlow, you must first register. Navigate to the sign-up page and provide your email, a secure password, and a username. Once registered, you will be automatically redirected to your Dashboard.

### Creating Your First Task
To create a task, locate the **"+" (plus)** button in the top right corner of the Dashboard. Click this button to open the task creation window, enter your task details, and save. 

**Important:** Please use the built-in date picker when setting a due date to ensure your tasks are saved correctly and to avoid server errors.

### Navigating the Dashboard
TaskFlow offers two ways to visualize your work:
- **List View:** A clean, vertical list of all your tasks.
- **Board View:** A Kanban-style board for tracking progress across columns.

You can toggle between these views using the switch located next to the search bar.

### Managing Your Profile
To update your username or manage account settings, click on your **avatar icon** in the top right corner of the application.

---

## API Reference

### Authentication Overview
The TaskFlow API uses Bearer Token authentication. All requests to task-related endpoints must include the following header:

`Authorization: Bearer <your_token>`

### User Registration
`POST /api/auth/register`

Registers a new user account.
- **Request Body:** `{ "email": "string", "password": "string", "username": "string" }`

### User Login
`POST /api/auth/login`

Authenticates a user and returns an access token.
- **Request Body:** `{ "email": "string", "password": "string" }`
- **Success Response:** `{ "token": "JWT_TOKEN_HERE", "user": { "id": "uuid", "username": "string" } }`

### Task Management Endpoints
- **Get All Tasks:** `GET /api/tasks` (Optional query: `?status=todo|inprogress|done`)
- **Create Task:** `POST /api/tasks` (Requires `title`, `description`, `priority` (1-3), and `dueDate` (ISO string))
- **Update Task:** `PUT /api/tasks/:id`
- **Delete Task:** `DELETE /api/tasks/:id`

---

## Troubleshooting & FAQ

### 401 Unauthorized Error
This error occurs if your session token is expired or missing. 
- **Solution:** Log out and log back in to refresh your token. Developers should verify the `Authorization` header format.

### 500 Internal Server Error
This is typically caused by an invalid date format in the `dueDate` field.
- **Solution:** Use the application's date picker or ensure API requests use a valid ISO 8601 string.

### 400 Bad Request Error
This error occurs when the required `title` field is missing from a task.
- **Solution:** Ensure every task has a title before saving.

### Frequently Asked Questions
- **Why can't I see my tasks?** Check the filters at the top of the Dashboard. It may be set to "In Progress" only. Switch to "All" to see your full list.
- **Why is the app running slowly?** If you experience lag, try refreshing your browser. Performance was significantly improved in v0.2.
- **How do I change my username?** Click your avatar icon and select "Profile Settings" to update your information.
