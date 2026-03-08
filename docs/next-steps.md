# Next Steps

## Best Next Work

1. Add Feishu / Lark
2. Standardize provenance labels
3. Split reusable behavior into ClawHub skills
4. Publish the repository

## Suggested Publication Order

### First: GitHub

This setup is best documented as:

- deployment notes
- config templates
- routing strategy
- multi-channel integration notes

### Then: ClawHub

The reusable parts should be split into smaller skills, for example:

- `openclaw-high-execution-workspace`
- `openclaw-minimax-natural-routing`
- `openclaw-codex-opencode-router`

## Maintenance Checklist

Start with:

1. `openclaw status --deep`
2. `openclaw channels status --probe`
3. `journalctl --user -u openclaw-gateway.service -n 120 --no-pager`
4. `opencode mcp list`

## Important Notes

- The tested MiniMax Coding Plan key worked with `api.minimaxi.com`
- Discord issues are often one of:
  - intents
  - channel permission overrides
  - channel group policy
- Explicit executor requests should always be protected against main-model fallback answers
