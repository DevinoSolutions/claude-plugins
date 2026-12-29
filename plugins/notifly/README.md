# Notifly plugin for Claude

Read your Notifly workflows, subscribers, topics, and delivery history, and send a workflow with
two-step confirmation.

## Install

```
/plugin marketplace add DevinoSolutions/claude-plugins
/plugin install notifly@devino
```

Other ways in: the Claude plugin directory and the `anthropics/claude-plugins-community` marketplace once approved, skills only with `npx skills add DevinoSolutions/claude-plugins --skill setup-notifly`, or the connector alone through the [Connectors Directory listing](https://claude.ai/directory/connectors/notifly). See the [repository README](../../README.md#install) for each path.

Then ask Claude about your notification setup. On the first tool call Claude opens the Notifly
sign-in page. The consent screen lists the permissions and an environment picker (Development or
Production); the connection acts on the environment you pick. Everything Claude asks for starts
ticked, so untick what you do not want. A tool whose permission you did not grant stays off until you allow it: Claude can send
you a link for that, and after your yes it works in the same connection.

## What it connects

Remote MCP server `https://api.notifly.io/mcp` (OAuth 2.1 with PKCE). The host is the API host,
not the `app.notifly.io` dashboard. Each tool is offered only when you granted its
permission. The skills use these seven:

- Workflows (read): `list_workflows`, `get_workflow`
- Subscribers (read): `list_subscribers`, `get_subscriber`
- Topics (read): `list_topics`
- Activity feed (read): `list_notifications`
- Send (`org:event:write` plus the gates below): `trigger_workflow`

The first six only read. `trigger_workflow` sends a real notification
through your organization's configured email, SMS, push, chat, or in-app providers. It needs the
sending permission you grant at sign-in, which is checked again on every call, and a two-step
confirmation. The first call returns
`CONFIRMATION_REQUIRED` with a short-lived token bound to the exact arguments and sends nothing;
only a second call carrying that token sends. In Code Mode that first result arrives as a thrown
error whose message carries the token.

The connector offers more than the skills use, including tools that delete, change the plan or
manage the account. Each needs its own permission from the sign-in.

By default the server runs in Code Mode: `tools/list` shows two tools, `search_tools` and
`execute_typescript`, and the tools above are called inside `execute_typescript` as
`external_<name>` functions (for example `external_list_workflows`) with the same scopes and gates. A
server set to the per-tool surface lists them by name instead. The skills handle both.

Review and revoke connected assistants under Connected AI apps in your Notifly settings.

## Skills

| Skill | Use it when |
|---|---|
| `checking-notification-delivery` | "Did the welcome email go out to dana@example.com?", "Why didn't this subscriber get the reset email?" |
| `sending-notifications` | "Send the order-confirmation workflow to subscriber wc-1020" |
| `reviewing-notification-workflows` | "Which workflows do we have and on which channels?", "What topics exist?" |
| `setup-notifly` | "Connect Notifly to Claude", "Notifly tools are missing", "Tool not found" |

## Links

- Docs: https://notifly.io/docs/connecting-ai-assistants
- Privacy: https://notifly.io/privacy
- Support: support@devino.ca
