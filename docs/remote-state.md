# Remote State

Last updated: 2026-03-09

## Host

- Host: `your-server-ip`
- User: `your-user`
- OpenClaw config dir: `~/.openclaw`
- Main config: `~/.openclaw/openclaw.json`

## OpenClaw

- Running as a user systemd service
- Dashboard: `http://127.0.0.1:18789/`
- Bind mode: `loopback`
- Tool posture:
  - `tools.profile = full`
  - `tools.exec.security = full`
  - `tools.exec.ask = off`

## Main Model

- Provider: `minimax`
- Model: `MiniMax-M2.1`
- Working host in practice: `https://api.minimaxi.com`

## Channels

### Telegram

- Connected
- DM policy: pairing
- Group policy: allowlist
- Works for paired private chat

### Discord

- Connected
- Message Content Intent enabled
- Server Members Intent enabled
- `groupPolicy = open`
- Works in the normal text channel

## Executors

### OpenCode

- Connected to MiniMax Coding Plan
- Workspace: `~/workspaces/opencode`
- Config: `~/.config/opencode/opencode.json`
- MiniMax MCP connected

### Codex

- Logged in
- Model observed: `gpt-5.3-codex`
- Workspace: `~/workspaces/codex`

## MiniMax Integration

### MCP through OpenCode

- Command: `uvx minimax-coding-plan-mcp -y`
- Tools:
  - `web_search`
  - `understand_image`

### Stable wrappers

- `~/.local/bin/run-minimax-web-search`
- `~/.local/bin/run-minimax-understand-image`

These wrappers were added to avoid unstable behavior from generic web tools or long-running indirect paths.

## Workspace Behavior Files

- `~/.openclaw/workspace/SOUL.md`
- `~/.openclaw/workspace/IDENTITY.md`
- `~/.openclaw/workspace/USER.md`
- `~/.openclaw/workspace/MEMORY.md`
- `~/.openclaw/workspace/ROUTING.md`
- `~/.openclaw/workspace/TOOLS.md`
- `~/.openclaw/workspace/CHANNEL-BEHAVIOR.md`
- `~/.openclaw/workspace/EXECUTOR-PROVENANCE.md`

Behavior goals:

- default Chinese replies
- high execution bias
- less bootstrap chatter
- stronger provenance discipline
- natural-language routing for search and image tasks

## Known Imperfections

- provenance is not always perfectly normalized
- some channel-specific behavior may still depend on channel permission overrides
- group-channel behavior may still require per-channel tuning
