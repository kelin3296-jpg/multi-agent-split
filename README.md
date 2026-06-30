# multi-agent-split

A small Claude Code / Codex Skill for deciding when to split work across subagents.

It keeps the default simple: do not split. Use it only when the user explicitly asks for multi-agent work, subagents, or parallel review, or when a host agent has a clear need for 2-3 independent read-only checks.

## What It Covers

- When to split and when not to split
- How to delegate narrow subagent tasks
- How to merge subagent findings without pasting outputs together
- How to propose self-improvement rules without auto-editing the Skill

## Install

Copy or symlink the skill folder into your local skills directory:

```bash
ln -s "$PWD/multi-agent-split" "$HOME/.claude/skills/multi-agent-split"
ln -s "$PWD/multi-agent-split" "$HOME/.codex/skills/multi-agent-split"
```

If a target already exists, remove or rename it first.

## Try It

Ask Claude Code or Codex:

```text
Use multi-agent-split to decide whether this task should be split: review this PRD with product value, execution risk, and MVP scope in parallel.
```

The expected behavior is not automatic splitting for every review. The Skill should first decide whether splitting is needed.

## Privacy

This repository contains no private task records, account data, API keys, or local absolute paths.

## License

MIT
