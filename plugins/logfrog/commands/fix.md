---
description: Fix a production error or broken-UX finding from LogFrog, with a test, and set up verification
argument-hint: "[error fingerprint | finding key | blank for the top issue]"
---

Fix one production problem reported by LogFrog in this repository. Target: "$ARGUMENTS" (blank means: pick the top one).

1. **Pick the problem.** If the target looks like a Daily Watch key (starts with `recording-issue:`), it is a `finding_key`; otherwise treat a non-empty target as an error `fingerprint`. If it's blank, call `app_checkup` and take the first error (`regressed_error` / `new_error`) or `ux_issue` item; its `next` field already holds the right `get_fix_context` call.
2. **Get the evidence.** Call `get_fix_context` with that `fingerprint` or `finding_key`. Read `agent_prompt` first — it summarises the problem, impact, page and stack. For errors start from `suspect_frame` and `stack_frames`; for UX findings use `evidence_timeline`, `details` and `recommendation`. If `replay.next` is present, call it (`get_recording_frames`) to see what the user saw.
3. **Check it belongs here.** If the stack or page doesn't map to code in this repository, stop and say which project it seems to belong to. If the frames point at minified bundles, say that source maps for that release weren't uploaded and work from the message and page instead.
4. **Fix it.** Explain the root cause in 2–3 sentences, make the smallest correct change, and add or update a test that would have caught it. Run the tests.
5. **Hand back.** Show the diff and stop. Never commit, push or deploy unless the user asks.
6. **Set up verification.** Tell the user the exact `after_fix` steps from the packet: register the release (or note the deploy time), then run `/logfrog:verify <same fingerprint or finding key>` after the deploy.
