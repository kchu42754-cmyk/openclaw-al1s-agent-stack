# OpenClaw AL-1S Agent Stack

An opinionated, self-hosted OpenClaw setup for a practical multi-channel assistant that can:

- chat through Telegram and Discord
- route coding work to Codex and OpenCode
- use MiniMax for natural-language web search and image understanding
- keep stronger execution discipline than the default out-of-the-box setup

This repository documents the working setup built on a remote Ubuntu host and preserves the prompt, routing, and operational patterns that made it usable in real conversations.

## What This Stack Includes

- OpenClaw with `full` / `exec` tool permissions
- Telegram channel with pairing-based DM access
- Discord channel with open group routing for server testing
- OpenCode connected to MiniMax Coding Plan
- Codex logged in and available for bounded execution tasks
- High-execution workspace behavior files
- Shared memory and per-agent workspaces
- Natural-language routing for:
  - coding and repo tasks
  - MiniMax web search
  - MiniMax image understanding

## Core Design

The design goal is simple:

- OpenClaw is the single chat entry point
- OpenClaw keeps the main behavioral rules and continuity
- Codex and OpenCode act as executors, not the source of truth
- MiniMax is exposed through natural-language search and image workflows

## Current Capabilities

- Telegram bot works
- Discord bot works
- Natural-language web search works
- Natural-language image understanding works
- Explicit Codex routing works
- Explicit OpenCode routing works

Examples:

- `Help me check today's gold price`
- `Search the OpenClaw official website`
- `Explain this image`
- `Use Codex and summarize this project startup flow`

## Repository Layout

- `README.md`
  English overview
- `README.zh-CN.md`
  Chinese overview
- `docs/remote-state.md`
  Working remote-state snapshot
- `docs/next-steps.md`
  Suggested future work

## Suggested Repository Name

Recommended GitHub repository name:

- `openclaw-al1s-agent-stack`

Why this name:

- `openclaw`: clearly states the platform
- `al1s`: matches the deployed assistant identity
- `agent-stack`: communicates that this is a full integration stack, not just a single plugin

## Notes

- The current MiniMax Coding Plan key works with `https://api.minimaxi.com` in this deployment.
- The officially documented `https://api.minimax.io` endpoint did not work with the tested key and returned `invalid api key`.
- Provenance formatting is already useful, but can still be polished further.

## Next Recommended Work

1. Add Feishu/Lark
2. Normalize provenance labels
3. Publish the reusable parts as one or more ClawHub skills
4. Push this repository to GitHub
