# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> The global `~/.claude/CLAUDE.md` is also loaded and covers response style, tool usage habits, and model routing. This file adds project-specific context only.

---

## Project Overview

**agent_research** — A collection of tools, templates, and MCP servers for conserving Claude Code token usage and routing AI tasks to cheaper models.

**Status:** Active development  
**Roadmap:** See [ROADMAP.md](ROADMAP.md) for current build status and what's next.

**Stack:**
- Python 3.13 / uv
- MCP SDK (for multi_llm_router server — in progress)
- Anthropic, OpenAI, xAI, Google AI SDKs (multi_llm_router dependencies)

---

## Repository Structure

```
agent_research/
├── ROADMAP.md                  ← Build progress tracker — check this first
├── CLAUDE.md                   ← This file
├── .claudeignore
│
├── templates/                  ← Copy these into new projects
│   ├── .claudeignore           ← Multi-language ignore template (commented sections)
│   └── CLAUDE.md               ← Project CLAUDE.md scaffold with placeholders
│
├── multi_llm_router/           ← MCP server (Phase 2, not yet built)
│   └── ...
│
└── scripts/                    ← Shell utilities (Phase 3-4, not yet built)
    ├── new_project.sh
    └── token_report.sh
```

---

## Development Setup

No build step currently. When `multi_llm_router` is added:

```bash
# Install dependencies
uv sync

# Run the MCP server (dev mode)
uv run python multi_llm_router/server.py

# Run tests
uv run pytest

# Run a single test
uv run pytest tests/test_router.py::test_delegate
```

**Environment variables** (needed for multi_llm_router):
```
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
XAI_API_KEY=
GOOGLE_AI_API_KEY=
```

---

## Architecture

This project produces two kinds of artifacts:

1. **Templates** (`templates/`) — static files to copy into new projects. No logic; just well-structured starting points for `.claudeignore` and `CLAUDE.md`.

2. **MCP Server** (`multi_llm_router/`) — a Python MCP server that Claude Code registers as a tool provider. When registered, Claude can call `delegate()`, `route_suggest()`, and `estimate_tokens()` to offload work to cheaper models. The server proxies requests to multiple AI providers and returns results back to Claude.

3. **Scripts** (`scripts/`) — shell utilities that run outside Claude Code. `new_project.sh` creates new VS Code projects with all templates pre-applied. `token_report.sh` is invoked by a Claude Code Stop hook to log usage.

### Key design principle
The MCP server is the only component with logic. Templates and scripts are intentionally simple — they should be readable and editable without tooling.

### Non-obvious conventions
- The templates directory is the source of truth for new-project scaffolding. When the `new_project.sh` script is built, it reads from here.
- The global `~/.claude/CLAUDE.md` references this project's ROADMAP.md — keep the status section in sync when phases complete.

---

## Routing Rules for This Project

- Schema/API design for multi_llm_router: **Sonnet** (architectural decisions)
- Writing shell scripts: **Haiku** (pattern-based, low reasoning needed)
- Updating template files: **GPT-4o-mini via router** (prose/docs, once router is built)
- Debugging MCP server tool calls: **Sonnet** (tricky async + protocol issues)
