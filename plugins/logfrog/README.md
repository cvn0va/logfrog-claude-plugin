# LogFrog for Claude Code

Production errors and broken UX your agent can fix — then prove fixed.

This plugin connects Claude Code to the hosted [LogFrog](https://logfrog.io) MCP server and adds four commands:

| Command | What it does |
| --- | --- |
| `/logfrog:checkup [project]` | Ranked list of what needs attention across your apps (errors, broken UX, downtime, traffic drops, setup gaps) |
| `/logfrog:fix [fingerprint \| finding key]` | Pulls a fix packet (stack + suspect line, or a storyboard of the user's screen), fixes it in this repo with a test, and stops at the diff |
| `/logfrog:verify <id> [release \| deploy time]` | After the deploy: `looks_fixed`, `still_happening`, or `too_early` |
| `/logfrog:setup [name]` | Creates the project, installs tracking in this codebase, and checks data is arriving |

It also adds a skill so Claude reaches for LogFrog on its own when you ask "how's prod?" or "did that fix work?".

## Install

```
/plugin marketplace add cvn0va/logfrog-claude-plugin
/plugin install logfrog@logfrog
```

Then run `/mcp`, pick **logfrog**, and sign in (OAuth in the browser — no API keys). New accounts get a 30-day free trial; the consent screen creates your first project if you don't have one.

Already added the server with `claude mcp add … logfrog`? The plugin's server is namespaced separately, so the two don't conflict, but you only need one — remove the manual one with `claude mcp remove logfrog` if you install the plugin.

## Safety

- The commands never commit, push or deploy.
- Status changes (resolving an issue, marking a finding done) are proposed and need your OK.
- Replays mask inputs by default and recorded scripts never run.

## Links

Docs: https://logfrog.io/docs/agents · Security: https://logfrog.io/security · Privacy: https://logfrog.io/privacy · Support: support@logfrog.io
