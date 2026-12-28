# VoiceLabs plugin for Claude

Turn text into speech in your VoiceLabs voices and transcribe audio to text.

## Install

```
/plugin marketplace add DevinoSolutions/claude-plugins
/plugin install voicelabs@devino
```

Other ways in: the Claude plugin directory and the `anthropics/claude-plugins-community` marketplace once approved, skills only with `npx skills add DevinoSolutions/claude-plugins --skill setup-voicelabs`, or the connector alone through the [Connectors Directory listing](https://claude.ai/directory/connectors/voicelabs). See the [repository README](../../README.md#install) for each path.

Then ask Claude to read something aloud or transcribe a clip. On the first tool call Claude opens
the VoiceLabs consent screen. Everything Claude asks for starts ticked, so untick what you do not
want. A tool whose permission you did not grant is never offered. Disconnect at any time from https://app.voicelabs.now/connections.

## What it connects

Remote MCP server `https://app.voicelabs.now/api/mcp` (OAuth 2.1 with PKCE and dynamic client
registration). The skills use these:

- `list_voice_profiles`, `list_captures`, `get_generation` (read-only)
- `speak`, `transcribe`, `ensure_voice_profile` ("Create and edit" on the consent screen)
- `clone_voice_profile` (also part of "Create and edit")
- `search_tools` and `execute_typescript` (no scope): run several of the operations above in one
  round trip. Each call enforces the same scopes and argument rules as calling the tool directly.

The server lists the direct tools and the Code Mode pair side by side. It offers more than the
skills use: with the permissions for them, Claude can also delete voices and recordings, change the
plan, and manage API keys and the account. A delete asks for a confirmation first.

`speak` is asynchronous: it returns a generation id, and `get_generation` returns the audio link
once the generation completes. Audio links are signed for your account and expire after about
15 minutes; polling again gives a fresh one. `ensure_voice_profile` adds only VoiceLabs' built-in
preset voices. Generation is metered by your plan.

## Skills

| Skill | Use it when |
|---|---|
| `reading-text-aloud` | "Read this paragraph in my Narrator voice", "Narrate these five sections" |
| `transcribing-audio` | "Transcribe this clip", "What did I record yesterday?" |
| `managing-voice-library` | "What voices do I have?", "Add a built-in narrator voice" |
| `setup-voicelabs` | "Connect VoiceLabs to Claude", "VoiceLabs tools are missing", "Tool not found" |

## Links

- Docs: https://voicelabs.now/docs/connecting-ai-assistants
- Privacy: https://voicelabs.now/privacy
- Support: support@devino.ca
