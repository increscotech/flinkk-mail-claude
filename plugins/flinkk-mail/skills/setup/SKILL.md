---
name: setup
description: Connect Claude to Flinkk Mail, add or remove workspaces, or change what Claude may do. Use when the user wants to set up or reconnect Flinkk Mail, add another workspace or address, or when a Flinkk Mail tool asks to sign in, returns invalid_token or agent_paused.
---

# Connect Flinkk Mail

Flinkk Mail connects with a normal sign-in, no keys.

1. **Connect.** In Claude Code run `/mcp`, pick `flinkk-mail` and choose to authenticate. In
   claude.ai, Claude Desktop or Cowork, open Settings, Connectors, and connect Flinkk Mail. A browser
   window opens on mail.flinkk.io.
2. **Sign in** with the email you use for Flinkk Mail.
3. **Pick the workspaces** Claude may use. Claude gets the addresses you can already use in each.
4. **Pick what it can do.** "Read, organize and write drafts" is the safe default: nothing is
   sent until you approve it in Flinkk Mail under Agents, Approvals. "Read, organize and send" lets
   Claude send without asking, up to 50 emails a day per address.
5. Call `list_inboxes` to confirm every workspace and address shows up.

To add or remove a workspace, or switch between drafts and sending, connect again and choose
differently. To cut off access, pause or delete the agent named after Claude and your email (for example "Claude (you@example.com)") on the
Agents page of that workspace.

Errors:
- `invalid_token`: the connection expired or was revoked. Connect again.
- `agent_paused`: someone paused the Claude agent on the Agents page. Resume it there.
- `missing_scope` or no inboxes: you have no address in that workspace, or access was taken away.
  Ask a workspace owner for access, then connect again.

Teams that prefer API keys can still create an agent key on the Agents page and add the server
with a header: `claude mcp add --transport http flinkk-mail https://mail.flinkk.io/api/mcp --header "Authorization: Bearer ag_live_..."`.
