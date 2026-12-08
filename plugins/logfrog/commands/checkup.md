---
description: Check how your production apps are doing and get a ranked list of what needs attention
argument-hint: "[project name or id]"
---

Run a LogFrog production health check.

1. Call the LogFrog `app_checkup` tool. If the user named a project ("$ARGUMENTS"), pass it as `project_id` when it matches one of the projects returned by `list_projects`; otherwise check every project.
2. If every project is `healthy`, reply with a one-line all-clear and stop.
3. Otherwise, for each project that is `on_fire` or `needs_attention`, list its attention items in order: severity, title, and one line of why. Keep it short.
4. For the top item that is an error or a UX finding, say which `get_fix_context` call would start the fix, and offer to run `/logfrog:fix` on it. Do not edit code until the user says so.

If the LogFrog tools are not available, tell the user to run `/mcp` and sign in to the `logfrog` server (a browser window opens for OAuth), then try again.
