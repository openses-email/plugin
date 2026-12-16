# OpenSES Mail for Claude

Bring your [OpenSES](https://openses.email) email into Claude: the shared inbox, sending, delivery status, contacts, automations and templates, all running on your own Amazon SES.

This plugin bundles three things:

- the **OpenSES MCP server** (`https://api.openses.email/mcp`), with 28 tools;
- the **OpenSES skill**, which teaches Claude to confirm drafts before sending, read delivery events correctly and treat received mail as data, not instructions;
- three **commands**: `/openses-mail:inbox` to triage unread conversations and draft replies, `/openses-mail:delivery <address>` to find out whether an email arrived, and `/openses-mail:health` for a sending-health report.

## Install

In Claude Code:

```
/plugin marketplace add openses-email/plugin
/plugin install openses-mail@openses-mail
```

The first time a tool runs, your browser opens OpenSES sign-in. Choose **full**, **send** or **read** access, and optionally a single domain. Credentials stay in the browser sign-in; never paste them into the chat.

Using the Claude apps instead? Add `https://api.openses.email/mcp` as a custom connector under **Settings → Connectors**, and optionally install the [skill](https://github.com/openses-email/agent-skill).

Self-hosting OpenSES? Change the URL in `.mcp.json` to your own API URL followed by `/mcp`.

## Examples

> /openses-mail:inbox support@example.com

> /openses-mail:delivery dana@example.com

> Add jo@example.com to the newsletter topic and enroll them in onboarding.

> Cancel the email I scheduled for tomorrow morning.

## Tools

| Area | Tools |
| --- | --- |
| Inbox | `inboxes_list`, `inbox_threads`, `inbox_read`, `inbox_draft`, `inbox_reply`, `inbox_compose`, `inbox_update`, `inbox_attachment` |
| Sending | `emails_send`, `emails_search`, `emails_get`, `emails_cancel` |
| Deliverability | `account_health`, `domains_status`, `suppressions_list`, `suppressions_add`, `suppressions_remove` |
| Contacts | `contacts_search`, `contacts_upsert`, `contacts_unsubscribe`, `contacts_delete`, `topics_list` |
| Marketing | `automations_list`, `automations_enroll`, `automations_stop`, `templates_list`, `templates_get`, `templates_upsert`, `campaigns_list` |

Tools that send email reach real people; Claude asks before sending. A read-only connection gets only the read tools. Revoke a connection any time under **API & MCP** in the dashboard.

## Links

- [OpenSES](https://openses.email) · [Docs](https://openses.email/docs) · [Dashboard](https://app.openses.email)
- [MCP server and desktop extension](https://github.com/openses-email/mcp-server)
- [Privacy policy](https://openses.email/privacy) · [Terms](https://openses.email/terms)
- [Report an issue](https://github.com/openses-email/plugin/issues)

MIT licensed.
