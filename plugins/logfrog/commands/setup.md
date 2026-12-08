---
description: Set up LogFrog for this app — create the project, install tracking, and confirm data is arriving
argument-hint: "[project name]"
---

Set up LogFrog for the app in this repository. Project name hint: "$ARGUMENTS".

1. Call `list_projects`. If a project clearly matches this app (name or domain), use it. Otherwise call `create_project` with a sensible name and the app's production domain — ask the user for the domain if you can't find it in the repo's config.
2. Call `get_install_snippet` and install it the way this codebase is built (script tag in the HTML shell, or `@logfrog/client` in the app entry). Add `logfrog.identify` where the app knows the signed-in user and `logfrog.track` for the signup event if one exists. Show the diff; don't commit.
3. Ask the user to deploy (or run the app locally against production), then call `verify_setup` until `analytics_receiving` is true. Report anything still missing from its remaining steps (errors, recordings, Stripe, Search Console) as a short checklist.
4. Finish by suggesting `/logfrog:checkup`.
