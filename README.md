# agent_research

Tools, templates, and MCP servers for reducing Claude Code token consumption and routing AI tasks to cheaper models.

## What's here

| Path | What it is |
|------|------------|
| `templates/` | Copy-ready `.claudeignore`, `CLAUDE.md`, and `.vscode/` files for new projects |
| `multi_llm_router/` | MCP server that exposes `delegate()`, `route_suggest()`, and `estimate_tokens()` tools |
| `scripts/` | Shell utilities — `new_project.sh` scaffolds new projects; `token_report.sh` logs session usage |
| `ROADMAP.md` | Full phase-by-phase build log with status and automation notes |
| `NEW_PROJECT.md` | How to apply this setup to a new or existing project |

## Quick start

```bash
# Scaffold a new project with all templates pre-applied
newproject my-project-name
```

See [NEW_PROJECT.md](NEW_PROJECT.md) for setup instructions on existing projects.

## What runs automatically (once set up)

| Feature | Mechanism |
|---------|-----------|
| Response style + routing rules | `~/.claude/CLAUDE.md` loaded globally |
| Auto-format after every edit | `auto_format.sh` PostToolUse hook |
| `/compact` reminder at 50 tool uses | `compact_reminder.sh` PostToolUse hook |
| Usage log on session end | `token_report.sh` Stop hook |
| Task delegation to Haiku / GPT-4o-mini | `multi_llm_router` MCP server |

## Model routing

Tasks are routed to cheaper models based on type:

| Task type | Model |
|-----------|-------|
| Docs, prose, code review pass 1, SQL, regex | GPT-4o-mini |
| Boilerplate, commit messages, simple refactors | Claude Haiku |
| Logic bugs, architecture, new features | Claude Sonnet (stays here) |

## Status

Phases 1–5 complete. Phase 6 (Claude usage dashboard in homelab-hub) in progress. See [ROADMAP.md](ROADMAP.md).

## Stack

- Python 3.13 / uv
- MCP SDK (multi_llm_router)
- Anthropic, OpenAI, xAI, Google AI SDKs
