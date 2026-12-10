# Flinkk Mail plugin for Claude

Lets Claude read, triage, draft and send email from your Flinkk Mail inboxes, across every
workspace you belong to, under the permissions and human approval you set in Flinkk Mail.

## What you get

- **Flinkk Mail connector** (`https://mail.flinkk.io/api/mcp`, sign in with OAuth): `list_inboxes`,
  `list_threads`, `read_thread`, `search_emails`, `draft_reply`, `draft_email`, `send_draft`,
  `reply`, `send_email`, `list_templates`, `render_template`, `label_thread`, `mark_read`.
- **Skills**: `check-mail` (triage unread mail across workspaces), `write-email` (draft first,
  send only on a clear go-ahead), `setup` (connect and manage access).

## Install

Claude Code:

```
/plugin marketplace add increscotech/flinkk-mail-claude
/plugin install flinkk-mail@flinkk
```

Then run `/mcp`, pick `flinkk-mail` and sign in. On the consent screen, pick the workspaces Claude
may use and whether it may send or only draft. Flinkk Mail adds an agent named
"Claude (you@example.com)" to each workspace; pause or delete it on the Agents page to cut off access.

## Privacy Policy

Flinkk Mail's privacy policy: https://mail.flinkk.io/privacy. The plugin sends requests only to
mail.flinkk.io. Email content stays in Flinkk Mail and reaches Claude only when a tool reads it.
Support: https://mail.flinkk.io (contact details in the privacy policy).

## License

MIT
