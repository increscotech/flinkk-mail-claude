# Flinkk Mail plugin for Claude

Lets Claude read, triage, draft and send email from your Flinkk Mail inboxes, across every
workspace you belong to, under the permissions and human approval you set in Flinkk Mail.

## What you get

- **Flinkk Mail connector** (sign in with your Flinkk Mail account): `list_inboxes`,
  `list_threads`, `read_thread`, `search_emails`, `draft_reply`, `draft_email`, `send_draft`,
  `reply`, `send_email`, `list_templates`, `render_template`, `label_thread`, `mark_read`.
- **Skills**: `check-mail` (triage unread mail across workspaces), `write-email` (draft first,
  send only on a clear go-ahead), `setup` (connect and manage access).

## Getting started

After installing, connect Flinkk Mail from the connector settings in Claude and sign in. On the
consent screen, pick the workspaces Claude may use and whether it may send or only draft. Flinkk
Mail adds an agent named after Claude and your email to each workspace; pause or delete it on the
Agents page to cut off access.

## Privacy Policy

The plugin talks only to Flinkk Mail. Email content stays in Flinkk Mail and reaches Claude only
when a tool reads it. The privacy policy is linked from this plugin's listing.

## License

MIT
