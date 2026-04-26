# TaskFlow API Reference: Authentication & Teams

## Authentication

### JWT Authentication
TaskFlow uses JSON Web Tokens (JWT) for secure API authentication. All requests to protected endpoints must include the `Authorization` header with a valid Bearer token.

**Header Format:**
`Authorization: Bearer <JWT_TOKEN>`

### User Registration
`POST /api/auth/register`

Creates a new user account. By default, the registered user is assigned the **OWNER** role of their automatically generated personal workspace.

### Team Invitations
`POST /api/auth/invite`

Allows privileged users to invite new members to a team.
- **Permissions:** Only users with **OWNER** or **ADMIN** roles can execute this request.
- **Request Body:**
```json
{
  "email": "collaborator@example.com",
  "role": "MEMBER",
  "teamId": "uuid-v4-string"
}
```

## Role-Based Access Control (RBAC)

TaskFlow implements a granular RBAC system to manage permissions within workspaces and teams:

### Roles Overview
- **OWNER:** Full administrative control, including billing and workspace deletion.
- **ADMIN:** Can manage members, invite new users, and update all team settings.
- **MEMBER:** Can create, edit, and delete tasks within assigned workspaces.
- **VIEWER:** Read-only access to tasks and boards. Cannot modify data.

## Team Management

### List User Teams
`GET /api/teams`

Returns a collection of all teams the authenticated user is currently a member of.

### Create a Team
`POST /api/teams`

Initializes a new team structure.
- **Request Body:** `{ "name": "Engineering", "description": "Core dev team" }`

### Team Settings
`PUT /api/teams/:id/settings`

Updates the configuration for a specific team, such as visibility or team-wide preferences.
