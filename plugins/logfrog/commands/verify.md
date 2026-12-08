---
description: After a deploy, check whether a LogFrog error or UX finding actually stopped
argument-hint: "<error fingerprint | finding key> [release or deploy time]"
---

Verify a shipped fix with LogFrog. Arguments: "$ARGUMENTS".

1. The first argument is the problem: a Daily Watch key (starts with `recording-issue:`) is a `finding_key`, anything else is an error `fingerprint`. If it's missing, ask which problem to verify (or call `app_checkup` and offer recently fixed items).
2. The optional second argument is the fix point: an ISO timestamp or date is `since`; anything else is a `release` version. If neither was given, ask for the release or deploy time — unless the error was already marked resolved (or the finding marked done), in which case `verify_fix` can use that.
3. Call `verify_fix` with those arguments and report the verdict in one line with the numbers behind it:
   - `looks_fixed`: offer to mark it closed — `update_error_issue_status` with `status: "resolved"` for errors, `update_daily_watch_finding_status` with `status: "done"` for findings. Ask before calling either; they change data.
   - `still_happening`: call `get_fix_context` again for the newest evidence and explain what's different (release of the new occurrences, page, browser).
   - `too_early`: say there isn't enough traffic since the fix yet and suggest when to check again.
   For UX findings, mention when the result is `sampled`.
