# TaskFlow API Reference: Authentication & Teams (UPDATED)

## Authentication

### JWT Authentication
TaskFlow uses JSON Web Tokens (JWT) for secure API authentication. All requests to protected endpoints must include the `Authorization` header with a valid Bearer token.

**Header Format:**
`Authorization: Bearer <JWT_TOKEN>`

### User Registration
`POST /api/auth/register`

Creates a new user account. By default, the registered user is assigned the **OWNER** role of their automatically generated **Personal Workspace**.

### Team Invitations
`POST /api/auth/invite`

Allows privileged users to invite new members to a team.
- **Permissions:** Only users with **OWNER** or **ADMIN** roles can execute this request.
- **Request Body:** `{ "email": "string", "role": "string", "teamId": "string" }`

## Migration from Legacy API
The following endpoints are **deprecated** and will be removed in v3.0. Please migrate to the new authentication service immediately.

| Legacy Endpoint | New Endpoint |
| :--- | :--- |
| `POST /api/v1/user/signup` | `POST /api/auth/register` |
| `GET /api/v1/all-tasks` | `GET /api/tasks` |

## Role-Based Access Control (RBAC)
- **OWNER:** Full control.
- **ADMIN:** Manage members/settings.
- **MEMBER:** Create/Edit tasks.
- **VIEWER:** Read-only.

## Team Management
- **List User Teams:** `GET /api/teams`
- **Create a Team:** `POST /api/teams`
- **Team Settings:** `PUT /api/teams/:id/settings`
