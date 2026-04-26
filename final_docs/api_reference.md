# TaskFlow API Reference

## Authentication

### Overview
The TaskFlow API uses Bearer Token authentication. All requests to task-related endpoints must include the `Authorization` header.

**Header Format:**
`Authorization: Bearer <your_token>`

### Register User
`POST /api/auth/register`

Registers a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword123",
  "username": "jdoe"
}
```

### Login
`POST /api/auth/login`

Authenticates a user and returns an access token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "123",
    "username": "jdoe"
  }
}
```

## Task Management

### Get All Tasks
`GET /api/tasks`

Retrieves a list of tasks for the authenticated user.

**Query Parameters:**
- `status` (optional): Filter tasks by status. Options: `todo`, `inprogress`, `done`.

### Create Task
`POST /api/tasks`

Creates a new task.

**Request Body:**
```json
{
  "title": "Finish Documentation",
  "description": "Complete the lab assignment",
  "priority": 3,
  "dueDate": "2026-04-26T12:00:00Z"
}
```
*Note: `title` is required. `dueDate` must be a valid ISO string.*

### Update Task
`PUT /api/tasks/:id`

Updates an existing task by ID.

### Delete Task
`DELETE /api/tasks/:id`

Permanently removes a task.
