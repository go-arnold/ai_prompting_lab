# TaskFlow API Reference: Tasks & Webhooks (UPDATED)

## Task Management

### Create Task
`POST /api/tasks`

**Required Fields:** `title`, `workspaceId`.
**Optional Fields:** `tags`, `priority` (1-5), `assigneeId`.

### Task Statuses
- `BACKLOG`, `TODO`, `IN_PROGRESS`, `REVIEW`, `DONE`, `ARCHIVED`.

### Update Task (Partial)
`PATCH /api/tasks/:id`

### Delete Task
`DELETE /api/tasks/:id` (Bulk deletes not supported).

## Webhooks

### Overview
Webhooks notify your server of events in TaskFlow.

### Supported Event Types
- `task.created`: Triggered when a new task is initialized.
- `task.updated`: Triggered when any property of a task is modified.

### Security
All payloads are signed with an HMAC signature in the `X-TaskFlow-Signature` header.

## Rate Limiting
- **Free:** 100 req/min.
- **Pro:** 1000 req/min.
- **Header:** `X-RateLimit-Remaining`.
