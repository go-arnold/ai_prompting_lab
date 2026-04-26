# TaskFlow Troubleshooting & FAQ

## Common Errors

### 401 Unauthorized
If you receive a 401 error, your session token has likely expired or was not included in the request.
- **Solution:** Log out and log back in to refresh your token. If you are a developer, ensure the `Authorization` header is correctly formatted as `Bearer <token>`.

### 500 Internal Server Error
This error often occurs when creating a task with an invalid date format.
- **Solution:** Ensure you are using the date picker provided in the application. Do not type dates manually. For API users, ensure the `dueDate` is a valid ISO 8601 string.

### 400 Bad Request
The server cannot process the request because it is missing required information.
- **Solution:** Check that your task has a `title`. Tasks cannot be created or updated without one.

## Frequently Asked Questions

### Why can't I see my tasks?
If your task list appears empty, it is likely due to an active filter.
- **Check the Filter:** Look at the top of the Dashboard. The view might be set to "In Progress" only. Switch the filter to "All" to see all your tasks, including those that are "Done" or "To Do".

### Why is the app running slowly?
We are constantly improving TaskFlow's performance. If the app feels sluggish:
- **Refresh:** Try refreshing your browser.
- **Version:** Ensure you are using the latest version of the application. We resolved major performance issues in v0.2.

### How do I change my username?
You can update your profile information by clicking on your **avatar icon** in the top right corner and selecting "Profile Settings."
