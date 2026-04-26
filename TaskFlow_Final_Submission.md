# TaskFlow Lab Submission: AI Prompting Engineering

---

## 1. Technical Documentation

# TaskFlow v2.0 Official Documentation

## Getting Started

### Welcome to TaskFlow
TaskFlow is a powerful, cloud-based task management application designed for individuals and teams. This guide will walk you through the essential steps to get your account set up and start organizing your work.

### Setting Up Your Account
To begin, navigate to the registration page. When creating your account, please ensure your password meets the following security standards:
- **Minimum Length:** 12 characters.
- **Complexity:** Must include at least one special character (e.g., !, @, #).

**Note on Email Verification:** Check your email for a verification link. If you do not see it, please check your **Spam** folder.

### Your First Workspace
Upon your first login, TaskFlow automatically creates a **Personal Workspace** for you. You can find this workspace located in the sidebar on the left side of your screen. This is your private area for individual tasks.

### Basic Task Management
- **Creating Tasks:** Click the "+" button to create a task. You can assign priorities ranging from 1 (lowest) to 5 (highest).
- **Archive vs. Delete:** **Delete** is permanent and cannot be undone. **Archive** hides the task from your default Board and List views but preserves the data for historical reference.

### Team Collaboration
If you have administrative privileges (Admin or Owner), you can invite others to your team. Navigate to the **Team Settings** tab, select the **Members** sub-menu, and click the **Invite** button.

---

## API Reference

### Authentication
TaskFlow uses JSON Web Tokens (JWT) for secure API authentication.
- **Header:** `Authorization: Bearer <JWT_TOKEN>`
- **Registration:** `POST /api/auth/register` (New users become **OWNER** of a personal workspace).
- **Invitations:** `POST /api/auth/invite` (Required Body: `{ "email", "role", "teamId" }`).

### Role-Based Access Control (RBAC)
- **OWNER:** Full administrative control.
- **ADMIN:** Manage members and team settings.
- **MEMBER:** Create, edit, and delete tasks.
- **VIEWER:** Read-only access.

### Migration from Legacy API
The following endpoints are **deprecated**:
- `POST /api/v1/user/signup` -> Use `POST /api/auth/register`
- `GET /api/v1/all-tasks` -> Use `GET /api/tasks`

### Task Management
- **Create Task:** `POST /api/tasks` (Required: `title`, `workspaceId`).
- **Update Task:** `PATCH /api/tasks/:id` (Supports partial updates).
- **Statuses:** `BACKLOG`, `TODO`, `IN_PROGRESS`, `REVIEW`, `DONE`, `ARCHIVED`.

### Webhooks
Subscribe to events via `POST /api/webhooks`.
- **Supported Events:** `task.created`, `task.updated`.
- **Security:** Payloads are signed with HMAC in the `X-TaskFlow-Signature` header.

### Rate Limiting
- **Free Tier:** 100 req/min.
- **Pro Tier:** 1000 req/min.
- **Header:** `X-RateLimit-Remaining`.

---

## Troubleshooting & FAQ

### 500 Internal Server Error (Known Issues)
1. **Date Formatting:** The Cloud database requires strict **ISO 8601** formats (`YYYY-MM-DDTHH:MM:SSZ`). Non-conforming strings will cause a 500 error.
2. **Invalid Assignee (Bug):** Assigning a user who is not part of the target team currently returns a 500 error. This will be updated to a 403 error in a future patch.

### 403 Forbidden Error
This occurs when a user without **OWNER** or **ADMIN** privileges attempts to send a team invitation.

### 400 Bad Request
Occurs when the task priority is set outside the allowed **1 to 5** range.

### Frequently Asked Questions
- **File Uploads?** Not currently supported; please use external links in the description.
- **Where is the Invite button?** It is located under **Team Settings > Members**.

---

## 2. Prompt History

1. **Context Generation:** "Generate four deep 'messy' source files for 'TaskFlow' v2: dev notes with JWT/RBAC/Webhooks, two Slack channels (#dev, #support), and a legacy migration wiki. These must include conflicting info and hidden bugs."
2. **Getting Started Draft:** "Act as a technical writer. Draft a 'Getting Started' guide for TaskFlow. Use context from slack_support and legacy_wiki. Focus on account setup, personal workspaces, and Archive vs Delete. Use H2/H3 headers."
3. **API Auth & Teams Draft:** "Act as a technical writer. Draft the Auth and Teams sections of the API Reference using dev_notes_v2. Detail JWT, RBAC roles, and invitation endpoints. Use precise language."
4. **Tasks & Webhooks Draft:** "Act as a technical writer. Draft the Task and Webhook API sections. Include the new REVIEW status, PATCH for partial updates, and HMAC signature security for webhooks. Mention rate limits."
5. **Troubleshooting Draft:** "Act as a technical writer. Draft a Troubleshooting & FAQ section. Address 500 errors from dates, 403s on invites, and lack of file support. Explain the Invite button location."
6. **QA Critique:** "Act as a Lead QA Engineer. Review the four drafts against the four source files. Identify technical inaccuracies, missing endpoints, or hallucinations. Provide a list of corrections."
7. **Correction Implementation:** "Act as a technical writer. Update the drafts based on the QA report. Add a Migration section for deprecated endpoints, list webhook event types, and add the 'Invalid Assignee' bug to Troubleshooting."
8. **Consistency Pass:** "Rewrite all sections to ensure a unified, professional tone. Ensure H2/H3 hierarchy is perfect and that terms (like 'Personal Workspace') are used consistently across all docs."
9. **Final Fact-Check:** "Review the consolidated documentation one last time against the original v2 dev notes to ensure 100% technical accuracy regarding endpoints and statuses."

---

## 3. Reflection

**What was the hardest part of this task?**
The most difficult part was getting the AI to avoid repetition and preventing it from hallucinating information not found in the source files. Managing the "messy" data meant carefully filtering out the noise in Slack logs while ensuring the AI didn't invent features to fill perceived gaps in the documentation.

**How did iterative prompting change the quality of the documentation?**
The iterative process (drafting -> QA -> updating) significantly reduced the level of hallucination. It allowed for a dedicated phase to catch errors and helped guide the tone to remain constant throughout the documentation. Each pass refined the technical precision, especially for complex features like HMAC signatures and RBAC.

**What is one key lesson you learned about prompting for technical documentation?**
I learned that while AI can significantly reduce effort and add productivity, it requires extremely detailed prompts and iterative work to be effective. You cannot simply ask for "documentation"; you must review every response carefully, as AI can sometimes produce very wrong results if not strictly guided and fact-checked.
