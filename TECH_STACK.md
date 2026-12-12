# TECH_STACK — asdd-skill

## Infrastructure
- Skill = Markdown + `.agent` prompts. No runtime code.
- Memory = alucidmem >= 0.2.0 (Go binary, CLI + MCP stdio). Repo: https://github.com/JMSolorzano-13/alucidmem
- Git (branches, worktrees for parallel lanes, merge-tree rehearsal; git >= 2.38).

## Supported agent tools
Claude Code, Cursor, OpenCode, Grok Build, Antigravity, Copilot CLI. Subagent spawn mechanism per tool: references/delegation.md.

## Common commands
```bash
alucidmem version | init | status | epics | pack --role R --epic E --query Q
alucidmem save|get|search|handoff|touch|verify|gc|rebuild
alucidmem code index|outline|find|refs|callers|comments
alucidmem import sdd .sdd-skill [--apply]
alucidmem setup claude-code|cursor|grok|antigravity|opencode|instructions
```
Skill commands: see SKILL.md.

## Install
`npx skills add JMSolorzano-13/asdd-skill -g -y` or symlink repo into `~/.claude/skills/` and `~/.cursor/skills/`.

## Browser tests
Playwright CLI/API only (never the Playwright MCP). Brave via `BRAVE_PATH`, headless; fallback bundled Chromium.
