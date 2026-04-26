# TaskFlow Dev Notes - INTERNAL ONLY

## Auth
- Register: `POST /api/auth/register`
  - Body: `{ email, password, username }`
- Login: `POST /api/auth/login`
  - Body: `{ email, password }`
  - Returns: `{ token, user: { id, username } }`
- Note: All task routes need `Authorization: Bearer <token>`

## Tasks
- Get all: `GET /api/tasks`
  - Optional query: `?status=todo|inprogress|done`
- Create: `POST /api/tasks`
  - Body: `{ title, description, priority, dueDate }`
  - Priority is 1 (low) to 3 (high).
- Update: `PUT /api/tasks/:id`
  - Can change status, title, etc.
- Delete: `DELETE /api/tasks/:id`

## Random Thoughts
- We should probably add tags later.
- The `dueDate` must be ISO string or it breaks the DB.
- If `title` is missing, it returns 400.
