# Connecting an assistant to Just Replay

The MCP server runs inside the game (Just Replay 1.2.0 or newer, the MCP tools of this skill match the release that
ships it). It speaks Streamable HTTP on one endpoint and needs a token.

## 1. Switch it on in the game

The person does this, the assistant cannot:

1. Open the Just Replay settings: the gear of the replay editor, or the **Config** button of Just Replay in the
   Mods list (NeoForge and Forge).
2. Section **MCP server (AI assistants)**: switch on **Start the MCP server**, press **Done**. A toast gives the
   address, by default `http://127.0.0.1:24464/mcp`. An **MCP** badge stays in the top left corner while it listens
   (never in videos); its dot turns green on each call.
3. The token is written the first time the server starts, in `.minecraft/config/justreplay-client.json`, section
   `mcp`, key `token`. Emptying it makes a new one at the next start.

Other keys of the `mcp` section: `port` (24464), `timeoutSeconds` (10), `allowedOrigins` (only for browser
tools such as the MCP Inspector), `readOnly` (false), `allowDestructive` (false, needed to delete files).

Keep the token private: never paste it into a chat, a commit or a shared file. Pass it through an environment
variable or a file only the person reads.

## 2. Add the server to the client

### Claude Code

```bash
claude mcp add --transport http just-replay http://127.0.0.1:24464/mcp \
  --header "Authorization: Bearer $JUST_REPLAY_MCP_TOKEN"
```

Or a project `.mcp.json` (the variable is read from the environment when Claude Code starts):

```json
{
  "mcpServers": {
    "just-replay": {
      "type": "http",
      "url": "http://127.0.0.1:24464/mcp",
      "headers": { "Authorization": "Bearer ${JUST_REPLAY_MCP_TOKEN}" }
    }
  }
}
```

Headless runs take the same file: `claude -p "..." --mcp-config just-replay.json`. `/mcp` in an interactive
session shows whether the server is connected.

Frames and multi-frame renders can take longer than the client's default wait on a slow graphics card: start
Claude Code with a longer tool timeout, in milliseconds, for example `MCP_TOOL_TIMEOUT=300000 claude`.

### Claude Desktop

Claude Desktop starts local programs only, so it goes through the `mcp-remote` bridge (needs Node.js), in
`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "just-replay": {
      "command": "npx",
      "args": ["mcp-remote", "http://127.0.0.1:24464/mcp", "--header", "Authorization:${JUST_REPLAY_AUTH_HEADER}"],
      "env": { "JUST_REPLAY_AUTH_HEADER": "Bearer <token>" }
    }
  }
}
```

### Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.just-replay]
url = "http://127.0.0.1:24464/mcp"
bearer_token_env_var = "JUST_REPLAY_MCP_TOKEN"
```

or `codex mcp add just-replay --url http://127.0.0.1:24464/mcp --bearer-token-env-var JUST_REPLAY_MCP_TOKEN`.

### Any other MCP client

- Transport: Streamable HTTP, `POST http://127.0.0.1:<port>/mcp`, one JSON-RPC message per request, JSON answers
  (no event stream, GET and DELETE answer 405), no session.
- Header `Authorization: Bearer <token>` on every request (401 without it). Browser pages also need their
  `Origin` in `allowedOrigins`.
- Protocol versions: `2026-07-28` (no handshake, version in `_meta` and in the `MCP-Protocol-Version` header) and
  `2025-11-25`, `2025-06-18`, `2025-03-26` (with `initialize`).

Quick check from a terminal:

```bash
curl -s http://127.0.0.1:24464/mcp -H "Authorization: Bearer $JUST_REPLAY_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_state"}}'
```

## 3. Keeping a replay open without anyone at the keyboard

A development or scripted client can run a scene job that switches the server on, opens a replay and waits for the
assistant:

```json
{ "steps": [ { "type": "mcp", "replay": "Boss fight", "until": "closed", "seconds": 3600 }, { "type": "quit" } ] }
```

Started with `./gradlew runClient -Pjob=/absolute/path/job.json` from a target folder of the mod's sources. The job
ends when the assistant calls `close_replay` (or after `seconds`), then the game quits. Port and token come from the
settings file. In a brand new game directory Minecraft first shows its accessibility welcome screen, and the job
waits behind it until someone clicks Continue: start that directory once by hand, or put
`onboardAccessibility:false` in its `options.txt`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Connection refused | The game is not running, the server is off, or another port is set. The toast and the badge tell. |
| HTTP 401 | Missing or wrong token. Read it again from the settings; a new token after emptying it. |
| HTTP 403 | A browser `Origin` not allowed, or a `Host` other than 127.0.0.1 / localhost. |
| A tool answers "read only" | `readOnly` is on: changes are refused, reads work. Ask the person. |
| A tool times out | The game was busy (a world loading) or the client gave up first. Retry; frames may take up to 60 s, `render_frames` up to 240 s, seeks 30 s: raise the client's tool timeout (Claude Code: `MCP_TOOL_TIMEOUT`, in ms). |
| Port in use toast | Another program has the port: pick another `port`, and the same in the client. |
