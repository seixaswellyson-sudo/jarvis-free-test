# SDD: wiring

Browser (face, mic) <-ws 8787-> bridge/server.mjs (Claude Agent SDK, spawns `claude`) -> ANTHROPIC_BASE_URL=http://127.0.0.1:8082 (fcc proxy) -> free provider.

Run: `fcc-server` with a provider key, then
`ANTHROPIC_BASE_URL=http://127.0.0.1:8082 ANTHROPIC_API_KEY=freecc JARVIS_MODEL=<name> npm run bridge`.
Set MODEL, MODEL_OPUS, MODEL_SONNET, MODEL_HAIKU, MODEL_FABLE in fcc so every Claude name maps to the free model.

Bridge to Instinct: Jarvis has no email or webhook code of its own. It loads MCP servers from ~/.claude.json, so add a Gmail/SMTP MCP server and tell Jarvis to mail mymate@mail.instinct.com.
