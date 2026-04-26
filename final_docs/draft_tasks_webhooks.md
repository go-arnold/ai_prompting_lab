# TaskFlow API Reference: Tasks & Webhooks

## Task Management

### Create Task
`POST /api/tasks`

Creates a new task within a specified workspace.

**Request Body:**
- `title` (Required): String
- `workspaceId` (Required): String
- `tags` (Optional): Array of strings
- `priority` (Optional): Integer (1-5, where 5 is highest)
- `assigneeId` (Optional): String

### Task Statuses
TaskFlow v2 supports the following workflow states:
- `BACKLOG`
- `TODO`
- `IN_PROGRESS`
- `REVIEW` (New in v2)
- `DONE`
- `ARCHIVED`

### Update Task (Partial)
`PATCH /api/tasks/:id`

Performs a partial update on an existing task. You only need to provide the fields you wish to change.

### Delete Task
`DELETE /api/tasks/:id`

Permanently deletes a task. Note: Bulk deletes are currently not supported.

## Webhooks

### Overview
Webhooks allow developers to receive real-time notifications about events in TaskFlow.

### Subscription
`POST /api/webhooks`

**Request Body:**
```json
{
  "url": "https://your-server.com/webhook",
  "events": ["task.created", "task.updated"]
}
```

### Security & Verification
To ensure security, TaskFlow signs all webhook payloads using an HMAC signature. You must verify the signature included in the following header:

`X-TaskFlow-Signature`

## Rate Limiting & Headers

To ensure system stability, the TaskFlow API enforces rate limits based on your account tier:
- **Free Tier:** 100 requests per minute per IP.
- **Pro Tier:** 1,000 requests per minute per IP.

### Rate Limit Headers
Every response includes the following header to help you track your usage:
- `X-RateLimit-Remaining`: The number of requests remaining in the current one-minute window.
