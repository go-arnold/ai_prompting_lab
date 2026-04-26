# TaskFlow Troubleshooting & FAQ

## Common Technical Issues

### 500 Internal Server Error (Date Formatting)
This is a frequent issue when tasks are created or updated via the API or manual input. 
- **The Cause:** The Cloud database is strictly limited to ISO 8601 date formats. If a non-conforming date string is sent, the server will encounter a critical error.
- **The Solution:** Ensure all dates follow the `YYYY-MM-DDTHH:MM:SSZ` format. If you are using the TaskFlow web interface, please use the provided date picker rather than typing dates manually.

### 403 Forbidden Error (Invitations)
If you receive a 403 error when trying to invite a new team member, it is an intended security feature.
- **The Cause:** Only users with the **OWNER** or **ADMIN** role have the permissions required to send invitations.
- **The Solution:** Contact your workspace Owner to request an upgrade to your role if you need to manage team memberships.

### 400 Bad Request (Priority Range)
Requests that fail with a 400 error when setting task priority are usually due to value range errors.
- **The Cause:** TaskFlow only supports priority levels from 1 to 5. Values like "10" will be rejected by the server's validation logic.

## Frequently Asked Questions

### Why can't I find the "Invite" button?
To keep the interface clean, the invitation controls are nested. You must navigate to the **Team Settings** tab, and then select the **Members** sub-menu to find the "Invite" button.

### Does TaskFlow support file uploads?
Currently, the Cloud version of TaskFlow does not support direct file uploads. We recommend using external links (e.g., Google Drive, Dropbox) in the task description field to share relevant documents.

### What is the difference between Archive and Delete?
- **Delete:** This is a permanent removal of a task. It cannot be undone.
- **Archive:** This removes the task from active views (Board/List) to reduce clutter, but the data remains searchable and accessible in your history.

### Why did the local version work differently?
The transition from our legacy local version (SQLite) to the Cloud version (PostgreSQL) introduced stricter data validation, particularly for dates and password security, to ensure better reliability and scalability for all users.
