# Remote State

Last updated: 2026-03-09

## Host

- Host: `192.168.9.66`
- User: `unicorn`
- OpenClaw config dir: `/home/unicorn/.openclaw`
- Main config: `/home/unicorn/.openclaw/openclaw.json`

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
- Workspace: `/home/unicorn/workspaces/opencode`
- Config: `/home/unicorn/.config/opencode/opencode.json`
- MiniMax MCP connected

### Codex

- Logged in
- Model observed: `gpt-5.3-codex`
- Workspace: `/home/unicorn/workspaces/codex`

## MiniMax Integration

### MCP through OpenCode

- Command: `uvx minimax-coding-plan-mcp -y`
- Tools:
  - `web_search`
  - `understand_image`

### Stable wrappers

- `/home/unicorn/.local/bin/run-minimax-web-search`
- `/home/unicorn/.local/bin/run-minimax-understand-image`

These wrappers were added to avoid unstable behavior from generic web tools or long-running indirect paths.

## Workspace Behavior Files

- `/home/unicorn/.openclaw/workspace/SOUL.md`
- `/home/unicorn/.openclaw/workspace/IDENTITY.md`
- `/home/unicorn/.openclaw/workspace/USER.md`
- `/home/unicorn/.openclaw/workspace/MEMORY.md`
- `/home/unicorn/.openclaw/workspace/ROUTING.md`
- `/home/unicorn/.openclaw/workspace/TOOLS.md`
- `/home/unicorn/.openclaw/workspace/CHANNEL-BEHAVIOR.md`
- `/home/unicorn/.openclaw/workspace/EXECUTOR-PROVENANCE.md`

Behavior goals:

- default Chinese replies
- high execution bias
- less bootstrap chatter
- stronger provenance discipline
- natural-language routing for search and image tasks

## Known Imperfections

- provenance is not always perfectly normalized
- some channel-specific behavior may still depend on channel permission overrides
- Telegram groups remain intentionally strict
