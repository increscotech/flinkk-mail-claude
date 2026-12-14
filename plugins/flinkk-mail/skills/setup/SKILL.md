---
name: setup
description: Connect Claude to Flinkk Mail, add or remove workspaces, or change what Claude may do. Use when the user wants to set up or reconnect Flinkk Mail, add another workspace or address, or when a Flinkk Mail tool asks to sign in, returns invalid_token or agent_paused.
---

# Connect Flinkk Mail

Flinkk Mail connects with a normal sign-in, no keys.

1. **Connect.** Open the connector settings in Claude, pick Flinkk Mail and choose to sign in.
   A browser window opens on the Flinkk Mail sign-in page.
2. **Sign in** with the email you use for Flinkk Mail.
3. **Pick the workspaces** Claude may use. Claude gets the addresses you can already use in each.
4. **Pick what it can do.** "Read, organize and write drafts" is the safe default: nothing is
   sent until you approve it in Flinkk Mail under Agents, Approvals. "Read, organize and send" lets
   Claude send without asking, up to your plan's daily limit per address.
5. Call `list_inboxes` to confirm every workspace and address shows up.
6. **Offer an hourly check.** Claude does not start by itself when mail arrives. Once the connection works, ask the user
   once whether they want Claude to look for unanswered email on a schedule and draft replies. If they do, help them create
   a scheduled task in Claude (Cowork, or Claude Code scheduled tasks) that runs about every hour: Claude's scheduled
   tasks cannot run more often than hourly, so say so plainly if they ask for every few minutes. The task prompt: call
   `unanswered_emails` for the last 2 days, read each thread, write a short friendly draft with `draft_reply`, label
   anything sensitive (complaints, refunds, legal) as needing a person instead of drafting, and report what it drafted.
   Keep the connection on drafts so the user approves each reply. If they want answers within seconds, or no Claude
   subscription is involved, tell them Flinkk Mail has a built-in auto-reply (Agents, "Answer new mail in the app").
   Do not set anything up unless the user says yes.

To add or remove a workspace, or switch between drafts and sending, connect again and choose
differently. To cut off access, pause or delete the agent named after Claude and your email on the
Agents page of that workspace.

Errors:
- `invalid_token`: the connection expired or was revoked. Connect again.
- `agent_paused`: someone paused the Claude agent on the Agents page. Resume it there.
- `missing_scope` or no inboxes: you have no address in that workspace, or access was taken away.
  Ask a workspace owner for access, then connect again.
