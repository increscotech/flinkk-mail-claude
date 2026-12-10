# Flinkk Mail for Claude

The official Claude plugin for [Flinkk Mail](https://mail.flinkk.io): read, triage, draft and send email
from your Flinkk Mail inboxes, across every workspace you belong to, with the permissions and human
approval you set in Flinkk Mail.

## Install

**Claude Code**

```
/plugin marketplace add increscotech/flinkk-mail-claude
/plugin install flinkk-mail@flinkk
```

**Claude (web, desktop, mobile)**: add the connector `https://mail.flinkk.io/api/mcp` under
Settings > Connectors, or install Flinkk Mail from the directory.

The first time Claude uses a tool, you sign in to Flinkk Mail, pick the workspaces Claude may use,
and choose **Read, organize and write drafts** (nothing is sent until you approve it in Flinkk Mail)
or **Read, organize and send**.

## What's inside

- `plugins/flinkk-mail/.mcp.json`: the Flinkk Mail MCP server (remote, OAuth sign-in).
- Skills: `check-mail` (triage and summarize unread mail), `write-email` (draft replies and new emails,
  optionally from your team's templates), `setup` (connect and troubleshoot).

## Links

- Docs: https://mail.flinkk.io/docs/agents#mcp
- Privacy: https://mail.flinkk.io/privacy
- Terms: https://mail.flinkk.io/terms
- Support: https://mail.flinkk.io/contact

MIT licensed.
