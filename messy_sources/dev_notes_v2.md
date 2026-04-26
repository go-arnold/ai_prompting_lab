# TaskFlow Dev Notes v2.0 - ARCHITECTURAL OVERVIEW

## Authentication & RBAC
- We moved to JWT. Secrets are in the `.env` which you shouldn't have access to.
- Roles: `OWNER`, `ADMIN`, `MEMBER`, `VIEWER`.
- `POST /api/auth/register` - Default role is `OWNER` of a new personal workspace.
- `POST /api/auth/invite` - Only `ADMIN` and `OWNER` can invite. Body: `{ email, role, teamId }`.

## Teams & Workspaces
- `GET /api/teams` - List all teams user belongs to.
- `POST /api/teams` - Create a team. Body: `{ name, description }`.
- `PUT /api/teams/:id/settings` - Change team visibility.

## Tasks (v2 Changes)
- `POST /api/tasks`
  - Required: `title`, `workspaceId`.
  - Optional: `tags` (Array of strings), `priority` (integer 1-5), `assigneeId`.
  - Statuses: `BACKLOG`, `TODO`, `IN_PROGRESS`, `REVIEW`, `DONE`, `ARCHIVED`.
- `PATCH /api/tasks/:id` - Partial updates allowed now.
- **Bug:** If `assigneeId` is not in the team, it currently returns a 500. We should fix that to a 403.

## Webhooks (New!)
- Developers can subscribe to task changes.
- `POST /api/webhooks` - `{ url, events: ["task.created", "task.updated"] }`.
- We use HMAC signatures for security.

## Rate Limiting
- 100 requests per minute per IP for the free tier. 
- 1000 for Pro.
- Header: `X-RateLimit-Remaining`.
