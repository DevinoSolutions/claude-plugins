# GetItDone plugin for Claude

Review, create, and update tasks in your GetItDone workspaces.

## Install

```
/plugin marketplace add DevinoSolutions/claude-plugins
/plugin install getitdone@devino
```

Other ways in: the Claude plugin directory and the `anthropics/claude-plugins-community` marketplace once approved, skills only with `npx skills add DevinoSolutions/claude-plugins --skill setup-getitdone`, or the connector alone through the [Connectors Directory listing](https://claude.ai/directory/connectors/getitdone). See the [repository README](../../README.md#install) for each path.

Then ask Claude about your tasks. On the first tool call Claude opens the GetItDone sign-in
page. Everything Claude asks for starts ticked on the consent screen, so untick what you do not
want. An operation whose permission you did not grant stays off until you allow it: Claude can send
you a link for that, and after your yes it works in the same connection.

## What it connects

Remote MCP server `https://app.nowgetitdone.com/api/mcp` (OAuth 2.1 with PKCE). Each tool is
offered only when you granted its permission. The skills use these eleven:

- Workspaces and docs (`workspaces:read`): `list_workspaces`, `search_docs`
- Projects (`projects:read`): `list_projects`
- Tasks (`tasks:read`): `list_tasks`, `get_task_details`, `get_task_video_context`
- New tasks (`tasks:write`): `create_task`
- Task changes (`tasks:write` and the delete permission): `update_task`,
  `complete_task_occurrence`, `link_task_dependency`, `archive_task`

The first six only read. The other five create and update tasks, mark one day of a repeating task
done, add or remove a "blocked by" link, and archive tasks. The skills remove a task
only by archiving it, which asks for a confirmation. It can be unarchived. When a skill archives a
repeating task, or sets it to completed, its schedule ends and its open future days are removed;
unarchiving does not bring those back, only a new schedule does. With the same delete permission,
the connector can also delete tasks for good, after a confirmation. Attachment URLs are links to the
files on tasks you can open; anyone who has the link can use it until it expires. Video frames come
back as images on the per-tool surface.

By default the server runs in Code Mode: `tools/list` shows two tools, `search_tools` and
`execute_typescript`, and the tools above are called inside `execute_typescript` as
`external_<name>` functions (for example `external_list_tasks`) with the same scopes and gates. A
server set to the per-tool surface lists them by name instead. The skills handle both. In Code Mode,
`get_task_video_context` returns its text summary but not the frame images.

## Skills

| Skill | Use it when |
|---|---|
| `reviewing-workload` | "What's on my plate this week?", "What's blocked right now?" |
| `investigating-tasks` | "Open T-123, why can't it start?", "What does the screen recording on this task show?" |
| `capturing-tasks` | "Turn these meeting notes into tasks", "T-123 is waiting on T-120", "I did my workout yesterday" |
| `searching-getitdone-api-docs` | "What does the 429 problem code mean in the GetItDone API?" |
| `setup-getitdone` | "Connect GetItDone to Claude", "GetItDone tools are missing", "Tool not found" |

## Links

- Docs: https://nowgetitdone.com/docs/connecting-ai-assistants
- Privacy: https://nowgetitdone.com/privacy
- Support: support@devino.ca
