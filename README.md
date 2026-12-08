# LogFrog Claude Code plugin marketplace

This directory is a self-contained Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) with one plugin, `plugins/logfrog`.

**Published** at the public repo [`cvn0va/logfrog-claude-plugin`](https://github.com/cvn0va/logfrog-claude-plugin) (a mirror of this directory — `cvn0va/uply` is private). Users run:

```
/plugin marketplace add cvn0va/logfrog-claude-plugin
/plugin install logfrog@logfrog
```

To ship a change: edit here, bump `version` in `plugins/logfrog/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, then run `./scripts/publish-claude-plugin.sh` from the repo root. Move it to a `logfrog`-org repo later by changing `REPO` in that script and the install commands.

**Local test** (from the repo root):

```
claude plugin validate integrations/claude-code-plugin --profile directory --strict
claude plugin marketplace add ./integrations/claude-code-plugin
claude plugin install logfrog@logfrog
```

**Keeping it in sync:** the commands and skill name hosted MCP tools (`app_checkup`, `get_fix_context`, `verify_fix`, `update_error_issue_status`, `update_daily_watch_finding_status`, `list_projects`, `create_project`, `get_install_snippet`, `verify_setup`, `get_recording_frames`). Renaming any of those in `server/src/lib/mcp/register.ts` means updating these files too. Bump `version` in both `plugin.json` and `marketplace.json` on each change.
