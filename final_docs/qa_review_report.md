# QA Review Report: TaskFlow Documentation Drafts

**Reviewer:** Lead QA Engineer
**Status:** Corrections Required

## Summary of Findings
The documentation is largely accurate, but several critical technical details and one "hidden" bug mentioned in the dev notes were missed or slightly misrepresented.

## Required Corrections

### 1. API - Endpoint Discrepancies (High Priority)
- **Draft:** Mentions `POST /api/auth/invite`.
- **Source Check:** The `dev_notes_v2.md` confirms this is correct, but the draft missed the detail that the default role for the *person registering* is **OWNER of a new personal workspace**. The draft correctly identifies that only ADMIN/OWNER can invite.
- **Missing Info:** The `legacy_wiki_cloud.md` mentions deprecated endpoints (`POST /api/v1/user/signup`). These should be explicitly called out in the API reference as "Deprecated" to help migrating developers.

### 2. Task Management - Statuses & Logic (Medium Priority)
- **Status Check:** The draft included `BACKLOG`, `TODO`, `IN_PROGRESS`, `REVIEW`, `DONE`, `ARCHIVED`. This perfectly matches `dev_notes_v2.md`.
- **Logic Bug:** `dev_notes_v2.md` mentions a specific bug: "If `assigneeId` is not in the team, it currently returns a 500." This should be added to the Troubleshooting section as a known issue.
- **Priority Range:** The draft correctly identifies the 1-5 range mentioned in `slack_support_channel.txt`.

### 3. Webhooks - Security Details (High Priority)
- **Header Check:** The draft mentions `X-TaskFlow-Signature`. This matches `slack_dev_channel.txt`.
- **Missing Detail:** The draft did not mention that the events available are `task.created` and `task.updated` specifically. (Correction: It did mention them in the example code, but should be listed in text for clarity).

### 4. General Formatting & Tone (Low Priority)
- **Consistency:** The tone is professional across all four documents.
- **Headings:** H2/H3 structure is maintained throughout.

## Next Steps
1. Update `draft_api_auth_teams.md` to include a "Migration" section for deprecated endpoints.
2. Update `draft_troubleshooting.md` to include the "Invalid Assignee 500 Error" as a known bug.
3. Ensure the Webhook section explicitly lists supported event types.
