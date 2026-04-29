# Setting Up a Project for Claude Code Token Conservation

This guide covers what to do for each project. One-time machine setup is at the bottom — it's already complete.

---

## New Project Setup

**Step 1 — Run the scaffold script**

From any terminal:

```bash
newproject my-project-name
```

Or from within VS Code: `Cmd+Shift+P` → `Tasks: Run Task` → `New Claude Project`.

This creates `~/Projects/my-project-name/` (pass a second argument to use a different parent directory) with:

```
my-project-name/
├── CLAUDE.md           ← Fill this in (or run /init)
├── .claudeignore       ← Edit for your stack
├── .env.example        ← Copy to .env and fill in keys
├── .gitignore
└── .vscode/
    ├── tasks.json      ← Compact Session, View Token Usage, etc.
    ├── settings.json   ← formatOnSave, file/search excludes
    └── extensions.json ← Claude Code + language extensions
```

Git is initialized with an initial commit. VS Code opens automatically if `code` is on your PATH.

**Step 2 — Fill in CLAUDE.md**

Option A — generate from existing code:

```
/init
```

Option B — fill in the placeholders manually. The template has sections for: Project Overview, Stack, Dev Setup, Architecture, Testing, and optional Project-Specific Routing Rules.

**Step 3 — Trim .claudeignore for your stack**

The template has commented sections for Python, Node, Go, Rust, and common tools. Uncomment the ones that apply and delete the rest.

**Step 4 — Copy .env.example**

```bash
cp .env.example .env
```

Add real keys. The `.gitignore` already excludes `.env`.

---

## Existing Project Setup

You can't use the `newproject` script (it errors if the directory exists). Do the steps manually instead.

**Step 1 — Copy the VS Code tasks**

If `.vscode/` already exists, merge rather than overwrite. Open both files and copy the tasks you're missing (at minimum `Compact Session` and `View Token Usage`). The full source is at:

```
/Volumes/Storage/Agents/agent_research/templates/.vscode/tasks.json
```

If `.vscode/` doesn't exist yet:

```bash
mkdir -p .vscode
cp /Volumes/Storage/Agents/agent_research/templates/.vscode/tasks.json .vscode/
cp /Volumes/Storage/Agents/agent_research/templates/.vscode/settings.json .vscode/
cp /Volumes/Storage/Agents/agent_research/templates/.vscode/extensions.json .vscode/
```

**Step 2 — Add or update CLAUDE.md**

If no CLAUDE.md exists, run `/init` in Claude Code to generate one from the codebase, then add the `## Project-Specific Routing Rules` section from the template.

If CLAUDE.md already exists, add the routing rules section at the bottom — that's the only section that doesn't overlap with what `/init` generates.

**Step 3 — Add or update .claudeignore**

If no `.claudeignore` exists, copy the template:

```bash
cp /Volumes/Storage/Agents/agent_research/templates/.claudeignore .claudeignore
```

If one already exists, open the template and copy any relevant sections (Python, Node, etc.) that are missing from yours.

**Step 4 — No .env.example / .gitignore needed**

These are either already present in existing projects or not worth adding just for this. The important thing is that `.env` is in `.gitignore`.

---

## What You Get in Every Session (No Setup Required)

These apply to all projects automatically once the one-time setup is done:

| Feature | How it works |
|---------|-------------|
| Response style rules | `~/.claude/CLAUDE.md` loaded globally |
| Model routing guidance | Same global CLAUDE.md |
| Auto-format on save | `auto_format.sh` PostToolUse hook |
| Compact reminder at 50 tool uses | `compact_reminder.sh` PostToolUse hook |
| Usage log written on session end | `token_report.sh` Stop hook |
| MCP router (Haiku/GPT-4o-mini delegation) | Registered in `~/.claude/settings.json` |
| `Cmd+Shift+K` copies `/compact` | VS Code user keybinding |

---

## One-Time Machine Setup (Complete)

Already done as part of Phases 1–5. Included here as a reference if setting up a new machine.

**1. Shell alias**

```bash
echo "alias newproject='~/.claude/scripts/new_project.sh'" >> ~/.zshrc
source ~/.zshrc
```

**2. VS Code keybinding**

`Cmd+Shift+K` → copies `/compact` to clipboard. Config lives at `~/Library/Application Support/Code/User/keybindings.json` — should contain a binding for `workbench.action.tasks.runTask` → `"Compact Session"`.

**3. Hooks**

Wired in `~/.claude/settings.json`:
- PostToolUse (Edit, Write): `auto_format.sh`
- PostToolUse (all tools): `compact_reminder.sh`
- Stop: `token_report.sh`

**4. Global CLAUDE.md**

`~/.claude/CLAUDE.md` — loaded automatically in every session. Covers response style, tool habits, and model routing rules.

**5. MCP router**

Registered in `~/.claude/settings.json` under `mcpServers`. Enables `mcp__router__delegate` for routing tasks to Haiku or GPT-4o-mini.
