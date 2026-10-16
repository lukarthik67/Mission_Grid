# MissionGrid

**Plan with intent. Execute with consistency. Measure your progress.**

MissionGrid is a personal planning and productivity web application for organizing tasks by date and category, tracking completion, and reviewing progress over time. It brings monthly planning, task management, notes, resources, and reporting into one workspace.

> **Note:** This README describes the intended user-facing workflow. Confirm deployment details, authentication providers, and setup instructions against the exact version published in your repository.

## Table of Contents
- [Overview](#overview)
- [Core Features](#core-features)
- [Pages and Navigation](#pages-and-navigation)
- [Typical Workflow](#typical-workflow)
- [Data and Account Model](#data-and-account-model)
- [Privacy and Security](#privacy-and-security)
- [Backups and Exports](#backups-and-exports)
- [Technology](#technology)
- [Getting Started](#getting-started)
- [Configuration and Deployment](#configuration-and-deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

Planning becomes difficult when tasks, notes, deadlines, and progress are scattered across different tools. MissionGrid provides a single place to plan work, organize it into categories, track completion, and review how a plan is progressing.

The core workflow is:
1. **Plan** — decide what needs to be done and when.
2. **Organize** — group tasks into categories that match your priorities.
3. **Execute** — update tasks as work progresses.
4. **Review** — use progress summaries and analytics to reflect on completion.
5. **Adjust** — refine the next planning period based on what you learned.

## Core Features
- **Monthly planning:** Navigate between planning months and manage monthly task data.
- **Date-based tasks:** Place tasks on the dates when you intend to work on them.
- **Custom categories:** Create and manage categories to organize different areas of work.
- **Task tracking:** Record tasks and mark them complete when finished.
- **Progress review:** Review task completion and available study-goal progress.
- **Calendar view:** Navigate a month and inspect tasks associated with particular dates.
- **Notes:** Keep supporting information separate from task titles.
- **Resources:** Collect useful learning or work references in one place.
- **Analytics:** Review available summaries of task activity and completion.
- **Notifications and reminders:** Use available in-app notification features and configure related preferences where supported.
- **Export options:** Generate a readable report and export data in JSON format for backup or later import, where available.
- **Account-based workspace:** When cloud authentication and storage are configured, users can sign in and access data associated with their account.

> Feature availability can depend on the deployed version and configuration. Browser notifications may not appear while the application is closed; this depends on implementation, browser permissions, and deployment setup.

## Pages and Navigation

| Page | Purpose |
|---|---|
| **Dashboard** | Starting point for the workspace and common actions. |
| **Tasks** | Create, edit, organize, and complete tasks. |
| **Progress** | Review task completion and available goals. |
| **Calendar** | Navigate dates and view the monthly plan. |
| **Notes** | Store supporting notes. |
| **Analytics** | Review available task and completion summaries. |
| **Resources** | Keep useful references together. |
| **Settings** | Manage available preferences, categories, notifications, and data tools. |

The month selector and quick-add action may be available from the application’s top bar.

## Typical Workflow
1. Sign in or create an account if authentication is enabled.
2. Open **Dashboard** to get oriented.
3. Choose the month you want to plan.
4. Create categories that reflect your areas of work.
5. Add tasks to the appropriate dates and categories.
6. Update task status as you work.
7. Review **Progress** and **Analytics** to assess completion.
8. Keep useful context in **Notes** and **Resources**.
9. Export a backup periodically if data export is available.

For a visual walkthrough, see [`MissionGrid_Visual_User_Guide.html`](MissionGrid_Visual_User_Guide.html) if that guide is included in the repository.

## Data and Account Model
When the application is configured to use Supabase:
- **Supabase Auth** manages account identity and sign-in sessions.
- The authenticated account has a stable user UUID while that account exists. Logging out and back in does not normally create a new user ID.
- An application profile table, if configured, can store display information associated with the Auth user.
- Application documents can be associated with a user ID so each user’s workspace can be separated from other users’ data.

A user ID is not the same as a login session. Deleting an account and registering again generally creates a new user ID. Data belonging to the old ID does not automatically transfer to the new account.

The exact tables and relationships depend on the SQL schema and application version deployed. Review the current schema and access policies before making database changes.

## Privacy and Security
Security depends on both the client application and backend configuration. For a production deployment:
- Enable and verify **Row Level Security (RLS)** on tables containing user-specific data.
- Write policies that restrict reads, inserts, updates, and deletes to records the authenticated user is authorized to access.
- Do not rely only on client-side filters to enforce data isolation.
- Never expose a Supabase `service_role` key, database password, or other privileged secret in browser code or a public repository.
- Use only the public/anon key intended for client-side use, together with correctly configured RLS policies.
- Keep credentials in environment variables or the hosting provider’s secret manager where appropriate.
- Do not store plaintext passwords in application profile tables. Let the authentication provider manage passwords.
- Collect only the personal data needed for the application’s functionality.
- Back up important data before schema migrations, bulk deletions, or restoration operations.

These are deployment recommendations, not a guarantee that every item is already configured in every MissionGrid version. Review and test the actual deployment before inviting users.

## Backups and Exports
If export tools are enabled:
- **JSON export** is intended for structured backup and possible import into MissionGrid.
- **PDF/report export** is intended for a readable snapshot of selected planning data.

Recommended practices:
1. Export a JSON backup before major changes.
2. Store backups in a private location.
3. Do not commit real user data or backup files to GitHub.
4. Test the import process with a non-critical copy before relying on it for recovery.
5. Remember that deleting database records and deleting browser-local data are separate operations.

## Technology
The deployed version may use:
- **HTML, CSS, and JavaScript** for the browser interface.
- **Supabase Auth** for authentication, when configured.
- **Supabase PostgreSQL** for cloud-backed application data, when configured.
- **Git and GitHub** for source control.
- A static or application hosting provider for deployment.

Verify the current repository and deployment configuration before treating this as an exact dependency inventory. MissionGrid may be distributed as a single HTML file rather than a conventional package-based application.

## Getting Started
### For users
1. Open the deployed MissionGrid website.
2. Create an account or sign in if prompted.
3. Choose a month.
4. Add categories and tasks.
5. Use Progress and Analytics to review your work.

### For developers
The exact local setup depends on the repository version. If MissionGrid is distributed as a standalone HTML file:
1. Clone or download the repository.
2. Open the HTML entry file in a modern browser, or serve it through a local static web server.
3. Review the source for the expected Supabase project URL and public client key configuration.
4. Configure the correct backend and database policies before testing cloud authentication or persistence.

Never publish credentials or use a privileged service key in browser code. If the repository includes environment-specific setup instructions, follow those rather than hard-coding production secrets.

## Configuration and Deployment
Before deploying a new version:
- Confirm the correct Supabase project is configured.
- Verify authentication redirects and allowed site URLs in Supabase.
- Confirm database tables, triggers, and RLS policies match the application’s current queries.
- Test signup, login, logout, and session restoration.
- Test that one user cannot read or modify another user’s data.
- Test creating, editing, completing, and reloading tasks.
- Verify export and import behavior.
- Confirm the deployed version does not expose secrets.
- Keep a known-good copy of the application and migration SQL.

If signup fails, inspect Supabase Auth and PostgreSQL logs before changing tables or triggers. Avoid dropping tables or deleting users as a first troubleshooting step.

## Troubleshooting
### I signed in, but my tasks are missing
- Confirm you signed in with the expected account.
- Confirm the application is connected to the intended Supabase project.
- Check the selected month and any active filters.
- Check whether data is stored in the cloud database or browser storage.
- Inspect database records and logs before changing the schema.

### Signup fails with a database error
- Inspect Supabase Auth and PostgreSQL logs for the underlying error.
- Check any trigger that creates a profile after an Auth user is created.
- Confirm function column names match the actual table schema.
- Check constraints and RLS policies.
- Do not disable triggers or delete tables without identifying the cause.

### Data does not remain after refreshing
- Check the application’s save/sync status.
- Confirm the correct user ID is used when saving and retrieving documents.
- Check browser console errors and backend logs.
- Confirm network requests succeed and RLS policies permit the intended operation.

### A task appears on an unexpected date or month
- Check the selected month and task date.
- A calendar may initialize an empty row for every date in a month; an empty row does not necessarily represent a task.
- Inspect the stored task object if the displayed result differs from the saved data.

## Roadmap Ideas
Potential areas for future improvement—not promises of existing functionality:
- A first-run interactive onboarding tour.
- Contextual help tips on each page.
- Improved accessibility and keyboard navigation.
- More flexible reporting and filtering.
- Additional data validation and automated tests.
- Documented database migrations and recovery procedures.

## Contributing
Bug reports, suggestions, and contributions are welcome.

When reporting a bug, include:
- A concise description of the problem.
- Steps to reproduce it.
- Expected behavior and actual behavior.
- Browser and operating system, where relevant.
- Relevant console or backend error messages, with credentials and personal data removed.

For code changes:
1. Keep changes focused and easy to review.
2. Avoid committing secrets, real user data, or private backups.
3. Test authentication, data isolation, and persistence when changing database-related code.
4. Update this README when user-visible behavior or setup steps change.

## License
No license is specified in this README. Add a `LICENSE` file and replace this section with the applicable license before presenting the repository as open source. Without an explicit license, others generally do not receive permission to reuse, modify, or redistribute the project beyond applicable legal exceptions.

## Contact
For questions or feedback, open an issue in the project repository if issues are enabled. Add the project maintainer’s preferred contact details here if appropriate.

---

<p align="center"><strong>MissionGrid</strong><br>Plan deliberately. Work consistently. Review honestly.</p>
