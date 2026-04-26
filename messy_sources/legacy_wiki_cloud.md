# TaskFlow Legacy Wiki - Migrating to Cloud

## DEPRECATED ENDPOINTS
- `POST /api/v1/user/signup` -> Use `POST /api/auth/register`
- `GET /api/v1/all-tasks` -> Use `GET /api/tasks`

## Important Differences
- Local version used SQLite. Cloud uses PostgreSQL.
- **ISO Dates:** The cloud DB is very strict about ISO 8601. If the frontend sends a weird string, the backend throws a 500 (we're working on making this a 400).
- **File Uploads:** Still not supported in the cloud version. Use external links for now.

## Common Onboarding Issues
1. **Email verification:** Check the spam folder.
2. **First Workspace:** New users get a "Personal Workspace" automatically created. They should see it in the sidebar.
3. **Password Requirements:** Minimum 12 characters, must include a special character.
