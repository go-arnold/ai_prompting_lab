# TaskFlow Troubleshooting & FAQ (UPDATED)

## Common Technical Issues

### 500 Internal Server Error (Date Formatting)
- **Cause:** Non-ISO 8601 date strings.
- **Solution:** Use `YYYY-MM-DDTHH:MM:SSZ` format.

### 500 Internal Server Error (Invalid Assignee) - **KNOWN BUG**
- **Issue:** If you attempt to create or update a task with an `assigneeId` that does not belong to the target team, the server currently returns a 500 error.
- **Workaround:** Verify that the user is a member of the team/workspace before assigning them to a task. We are working to update this to a 403 Forbidden error in the next patch.

### 403 Forbidden Error (Invitations)
- **Cause:** Only **OWNER** or **ADMIN** roles can invite members.

### 400 Bad Request (Priority Range)
- **Cause:** Priority must be between 1 and 5.

## Frequently Asked Questions
- **Where is the "Invite" button?** Under **Team Settings > Members**.
- **File Uploads?** Not supported in Cloud yet; use external links.
- **Archive vs. Delete?** Delete is permanent; Archive is hidden but saved.
