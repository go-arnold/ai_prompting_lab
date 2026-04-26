# TaskFlow Wiki (OLD)

## Troubleshooting
- **Login fails:** Check if caps lock is on. Also, make sure you verified your email (check spam).
- **Tasks not appearing:** Check the filter at the top. Sometimes it defaults to 'In Progress' only.
- **App is slow:** Try refreshing. We had some memory leaks in v0.1 but v0.2 is better.

## API Setup for Frontend
- Base URL: `https://api.taskflow-app.com/v1`
- Don't forget the Bearer token! If you get a 401, the token expired or you missed the header.
- For local dev, use `http://localhost:5000`.
