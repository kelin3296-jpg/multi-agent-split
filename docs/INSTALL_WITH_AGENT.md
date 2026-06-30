# Install With an Agent

Use this prompt with Claude Code, Codex, or another coding agent:

```text
Please install this public Skill project.

Repository:
https://github.com/kelin3296-jpg/multi-agent-split

Requirements:
1. Clone the repository to a local projects or temporary folder.
2. Read the README before installing.
3. Install the `multi-agent-split` folder into the target Agent skills directory.
4. If installing for Claude Code, use `$HOME/.claude/skills/multi-agent-split`.
5. If installing for Codex, use `$HOME/.codex/skills/multi-agent-split`.
6. Run the smallest verification available: confirm `SKILL.md` exists and contains only `name` and `description` in frontmatter.
7. Tell me the install result, install location, verification result, and how to call the Skill.

Rules:
- Do not modify the Skill source unless installation requires a small path fix.
- Do not upload local files or private information.
- If a permission or dependency fails, explain the failure and the next step.
```
