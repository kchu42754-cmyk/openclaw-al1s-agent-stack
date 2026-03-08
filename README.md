# OpenClaw AL-1S Agent Stack

A practical, self-hosted OpenClaw stack for turning a chat bot into a real working assistant.

This project documents a working deployment where `OpenClaw` acts as the single conversation entry point, while `Codex`, `OpenCode`, and `MiniMax` provide specialized execution capabilities behind the scenes.

English | [简体中文](./README.zh-CN.md)

## Why This Repo Exists

Most agent demos are easy to start but hard to trust.

This stack was tuned for a more practical goal:

- talk to one assistant through messaging apps
- route coding tasks to real coding executors
- use web search and image understanding in natural language
- reduce tool hallucination and fake provenance
- keep the system usable for day-to-day operations

It is not just a generic OpenClaw installation note. It is a documented working pattern for building a more execution-oriented OpenClaw assistant.

## What It Can Do

- Chat through Telegram
- Chat through Discord
- Route bounded coding tasks to Codex
- Route coding and repo tasks to OpenCode
- Use MiniMax for natural-language web search
- Use MiniMax for natural-language image understanding
- Keep stronger behavioral rules than the default OpenClaw workspace setup

Example requests:

- `Help me check today's gold price`
- `Search the OpenClaw official website`
- `Explain this image`
- `Use Codex and summarize how this project should be started`

## Stack Overview

- `OpenClaw`
  Main orchestration layer and chat entry point
- `Telegram`
  Private paired access
- `Discord`
  Server-based chat access
- `Codex`
  Explicit executor for bounded coding tasks
- `OpenCode`
  Default coding executor
- `MiniMax`
  Natural-language web search and image understanding

## Design Principles

- One assistant, multiple backends
- Natural language first, command syntax second
- Executors must be real, not implied
- Provenance should be visible
- Workspace behavior matters as much as model choice

## Current State

The documented stack has already been validated in real use:

- Telegram bot works
- Discord bot works
- Natural-language web search works
- Natural-language image understanding works
- Explicit Codex routing works
- Explicit OpenCode routing works

The current deployment also includes:

- OpenClaw with `full` / `exec` permissions
- per-agent workspaces
- shared memory directories
- custom routing behavior
- stricter anti-hallucination executor rules

## Repository Contents

- [`README.md`](./README.md)
  English project overview
- [`README.zh-CN.md`](./README.zh-CN.md)
  Chinese project overview
- [`docs/remote-state.md`](./docs/remote-state.md)
  Remote deployment snapshot
- [`docs/next-steps.md`](./docs/next-steps.md)
  Suggested future work

## Notes From Real Deployment

- The tested MiniMax Coding Plan key worked with `https://api.minimaxi.com`
- In this deployment, `https://api.minimax.io` returned `invalid api key`
- Provenance is already useful, but can still be normalized further

Sensitive deployment-specific values have been intentionally removed from this public repository.

## Best Next Work

1. Add Feishu / Lark
2. Normalize provenance labels
3. Extract reusable pieces into one or more ClawHub skills
4. Expand the repo with installation and configuration examples

## Repository Name

Recommended name:

- `openclaw-al1s-agent-stack`

The name reflects three things clearly:

- `openclaw`: the platform
- `al1s`: the deployed assistant identity
- `agent-stack`: this is a full integration pattern, not a single plugin
