---
name: logfrog-production
description: Use when the user asks how their production app or site is doing, about production errors, crashes, regressions, broken pages, rage or dead clicks, what real users experienced, traffic, signups or revenue, or whether a deployed fix worked — and the LogFrog MCP tools are available.
---

# Working with LogFrog production data

LogFrog watches the user's production apps: errors, session replays, analytics, revenue and uptime. Its MCP tools give you the evidence; you do the fixing in this repository.

## Start with one call
For any "how is my app doing?" style question, call `app_checkup` first instead of fanning out across tools. It returns a status per project and a ranked attention list, and every item names the exact next tool call in `next`. Follow those.

## Fix → verify loop
1. `get_fix_context` with an error `fingerprint` or a Daily Watch `finding_key` returns one packet: impact, releases, `stack_frames` and `suspect_frame` (errors), `evidence_timeline` and storyboard (UX), a replay with the `get_recording_frames` call to see the user's screen, a ready `agent_prompt`, and `after_fix` steps.
2. Fix in code with a test. Never commit, push or deploy unless asked.
3. After the deploy: `verify_fix` with the same id plus `release` (preferred) or `since` → `looks_fixed`, `still_happening`, or `too_early`.
4. Only on `looks_fixed`, and with the user's OK: `update_error_issue_status` → `resolved`, or `update_daily_watch_finding_status` → `done`.

## Ground rules
- Tools that create, change or reply (`create_project`, `update_project_settings`, report/schedule changes, status updates, support replies) change real data: confirm with the user first unless they asked you to act on your own.
- Replays are reconstructed and masked: inputs are hidden and scripts don't run. Say so when a frame looks incomplete rather than guessing.
- Counts in UX findings come from a sample of the worst sessions; quote them as such.
- If the tools fail with an auth error, ask the user to run `/mcp` and sign in to `logfrog`.
