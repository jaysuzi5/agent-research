# Claude Code Token Conservation — Roadmap

> **Purpose:** Track the build-out of agents, tools, and configurations that reduce Claude Code token consumption and route tasks to cheaper/free AI models where appropriate.
>
> **Last updated:** 2026-04-16 — Phases 1–5 complete; Phase 6 (homelab-hub dashboard) remaining

---

## Status Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | Complete |
| 🔄 | In Progress |
| ⬜ | Not Started |
| ⚠️ | Manual step — automation opportunity noted |

---

## Phase 1: Configuration & Low-Hanging Fruit

> Zero-cost wins. Pure config changes that take effect immediately.

### 1.1 Global `~/.claude/CLAUDE.md` ✅
**What:** A global instruction file loaded by Claude Code in every session and every project.  
**Why it saves tokens:** Pre-answers things Claude would otherwise explore — response style, tool usage habits, model selection guidance. Prevents re-stating preferences every session.  
**Estimated savings:** 15–30% reduction in wasted context per session.  
**File:** `~/.claude/CLAUDE.md`

> ⚠️ **Manual:** Must be kept up to date as new habits are formed. Whenever Claude does something you have to correct twice, that correction belongs here.  
> **Automation path:** A `/refresh-claude-md` skill that reviews recent session history and suggests additions. Could also be a monthly cron trigger.

---

### 1.2 `.claudeignore` Project Template ✅
**What:** A per-project ignore file telling Claude never to read certain paths (node_modules, dist, lock files, etc).  
**Why it saves tokens:** Prevents Claude from accidentally reading large auto-generated or irrelevant files during exploration.  
**Files:**
- Template: `templates/.claudeignore` — multi-language with commented sections for Python, Node, Go, Rust, C#
- Applied: `.claudeignore` in this project (agent_research)

> ⚠️ **Manual:** Must be copied into each new project by hand until the `new_project.sh` script (Phase 4) is built.  
> **Automation path:** `new_project.sh` copies it automatically. VS Code task triggers the script on workspace open.

---

### 1.3 `CLAUDE.md` Project Template ✅
**What:** A per-project CLAUDE.md template that pre-loads architecture knowledge for new projects.  
**Why it saves tokens:** Eliminates the "exploration phase" at the start of each session where Claude reads 10–20 files just to understand project structure.  
**Files:**
- Template: `templates/CLAUDE.md` — fill-in-the-blanks scaffold with all standard sections and placeholders
- Applied: `CLAUDE.md` in this project (agent_research)

> ⚠️ **Manual:** After copying the template, the developer must fill in project-specific architecture details. Do this before the first Claude Code session on a new project.  
> **Best practice:** Run `/init` immediately after project creation — Claude Code generates the CLAUDE.md from code analysis automatically. Then refine the output. This is already a built-in Claude Code skill.  
> **Automation path:** `new_project.sh` (Phase 4) copies the template and opens the file for editing as the first step.

---

## Phase 2: Model Routing via MCP Server

> The biggest long-term savings: redirect cheap/mechanical tasks away from Sonnet entirely.

### 2.1 Multi-LLM Router MCP Server ✅
**What:** An MCP server (`multi_llm_router`) that Claude Code can call as a tool. Exposes delegate(), route_suggest(), and estimate_tokens() tools.  
**Why it saves tokens:** Mechanical tasks (doc generation, code review pass 1, SQL, regex, boilerplate) get routed to GPT-4o-mini, Grok, or Haiku at 10–50x lower cost.  
**Location:** `/Volumes/Storage/Agents/multi_llm_router/`  
**Stack:** Python, FastMCP or mcp SDK, httpx

**Tools to expose:**
- `delegate(task, model, context)` — sends work to a cheaper model, returns result
- `route_suggest(task_description)` — recommends the right model for a task
- `estimate_tokens(text)` — counts tokens before sending large context

**Models to support:**
| Provider | Model | Use Case |
|----------|-------|----------|
| Anthropic | claude-haiku-4-5 | Simple refactors, boilerplate, commit messages |
| OpenAI | gpt-4o-mini | Docs, review pass 1, SQL, regex |
| OpenAI | gpt-4o | Mid-tier tasks needing quality output |
| xAI | grok-3 | Code review, explanations (free tier) |
| Google | gemini-1.5-flash | Cheapest bulk tasks |

> ⚠️ **Manual:** Claude must decide to call the MCP tool rather than handling the task itself. Initial behavior depends on instructions in CLAUDE.md.  
> **Automation path:** Add explicit routing rules to `~/.claude/CLAUDE.md` so Claude self-routes without being told. Refine rules over time based on observed quality.

---

### 2.2 MCP Server Registration ✅
**What:** Register `multi_llm_router` in `~/.claude/settings.json` so it's available in every project.  
**File:** `~/.claude/settings.json`

> ⚠️ **Manual:** Adding new models or providers requires editing the MCP server code and re-registering.  
> **Automation path:** MCP server can expose a `add_provider(name, api_key, model_id)` admin tool.

---

## Phase 3: Claude Code Hooks

> Automate repetitive actions so Claude never has to spend tokens on them.

### 3.1 Auto-Format Hook ✅
**What:** A PostToolUse hook that runs Prettier/Black/gofmt after every Edit or Write, depending on file type.  
**Why it saves tokens:** Claude never has to run a formatter itself — the hook does it silently.  
**Config:** `~/.claude/settings.json` hooks section

> ⚠️ **Manual:** Must be configured per formatter. Requires the formatter CLI to be installed globally.  
> **Automation path:** The `new_project.sh` script detects language and installs the right formatter hook config.

---

### 3.2 Token Usage Report Hook ✅
**What:** A Stop hook that logs token usage and alerts if approaching daily/monthly limits.  
**Why it matters:** Visibility into consumption patterns is the first step to reducing them.  
**Script:** `~/.claude/scripts/token_report.sh`  
**Log:** `~/.claude/usage.log`

> ⚠️ **Manual:** Reading the log is manual. Alerts are just echoed to terminal.  
> **Automation path:** Push usage to a simple SQLite DB. Build a VS Code task that opens a usage dashboard. Or post to a Slack/notification channel when threshold is hit.

---

### 3.3 Compact Reminder Hook ✅
**What:** A notification triggered after N tool uses in a session reminding the user to run `/compact`.  
**Why it saves tokens:** Long sessions accumulate conversation history that inflates every subsequent request. `/compact` compresses it.  
**Script:** `~/.claude/scripts/compact_reminder.sh`

> ⚠️ **Manual (significant):** `/compact` itself must be run manually by typing it in Claude Code. There is currently no way to trigger it automatically.  
> **How to build the habit:**
> 1. This hook fires a desktop notification after ~50 tool uses as a reminder.
> 2. Add a VS Code keyboard shortcut that opens Claude Code terminal and pre-types `/compact`.
> 3. Make it part of task-switching ritual: before starting a new major task, always run `/compact`.
> 4. **Future:** Claude Code may add a setting to auto-compact at a token threshold — watch for this in release notes.

---

## Phase 4: VS Code Project Template

> Ensure every new project starts fully optimized without any manual setup.

### 4.1 Project Scaffold Script ✅
**What:** `new_project.sh` — creates a new project directory with all token-saving scaffolding pre-installed.  
**What it creates:**
- `CLAUDE.md` (from template, project name pre-substituted)
- `.claudeignore` (from template)
- `.gitignore`, `.env.example`
- `.vscode/tasks.json`, `.vscode/settings.json`, `.vscode/extensions.json`
- Git repo with initial commit  
**Script:** `~/.claude/scripts/new_project.sh`

**Shell alias** (add to `~/.zshrc`):
```bash
alias newproject='~/.claude/scripts/new_project.sh'
```

> ⚠️ **Manual:** Developer must remember to run `new_project.sh` instead of just `mkdir`.  
> **Automation path:** Add a VS Code snippet or Quickpick command that wraps project creation.

---

### 4.2 VS Code Tasks Template ✅
**What:** A `tasks.json` with one-click access to: compact session, view token usage, open ChatGPT, open Grok.  
**File:** `/Volumes/Storage/Agents/agent_research/templates/.vscode/tasks.json`

> ⚠️ **Manual:** Tasks must be run intentionally. They don't trigger automatically.  
> **Automation path:** Bind the "Compact Session" task to a keyboard shortcut (e.g. `Cmd+Shift+K`) so it's a reflex action.

---

### 4.3 VS Code Keybinding for `/compact` ✅
**What:** A `keybindings.json` entry that sends `/compact` to the Claude Code terminal panel.  
**File:** `~/.claude/keybindings.json` or VS Code user keybindings

> ⚠️ **Manual:** Keybinding only works when Claude Code terminal is focused.  
> **Automation path:** Create a VS Code extension command that focuses the Claude Code terminal and sends the `/compact` command programmatically.

---

## Phase 5: Memory System

> The memory system ensures learned preferences and routing rules persist across sessions without re-teaching Claude.

### 5.1 Populate Memory with Routing Preferences ✅
**What:** Add entries to `~/.claude/projects/.../memory/` that capture which tasks should be routed where.  
**Why:** Prevents Claude from handling tasks it shouldn't every session.

> ⚠️ **Manual:** Memory entries must be written and maintained. They don't auto-update.  
> **Automation path:** Add a session end hook that prompts: "Did you redirect any tasks manually? Run `/save-routing-rule` to persist it." (Custom skill to build.)

---

## Phase 6: Claude Code Usage Dashboard (Homelab Hub Integration)

> **Goal:** Track weekly token consumption and predict limit exhaustion before it hits — displayed in the homelab-hub Django app. The primary objective is avoiding the 2-day wait after hitting the weekly Pro plan limit.

### Plan Context: $20 Pro Plan Realities

**Plan type:** Claude Pro ($20/month flat-rate). Not API pay-per-token.

**What this means for tracking:**
- `costUSD` is always `0` in stats-cache — there is no per-token billing. Ignore it as a live metric.
- There is no API endpoint to query "how much of my limit is left" — Anthropic does not expose this.
- The **weekly limit resets on a rolling 7-day basis** (confirmed by user: hits limit, waits ~2 days).
- The limit is expressed in Anthropic's internal usage units, not raw tokens — but **message count and token volume are reliable proxies** since they correlate directly with the internal limit.

**Observed usage patterns (from stats-cache, Dec 2025 – Jan 2026):**
- Peak single day: **7,241 messages, 2,051 tool calls** (Dec 16 — likely the day the limit was hit)
- Normal heavy day: 800–2,800 messages
- All-time API-equivalent cost: ~**$909 across 7 active days** (~$130/active day)

**Key insight:** The $909 API-equivalent cost means switching fully to the API is not practical for heavy usage days. The $20 plan provides extraordinary value at this usage level. The API is only viable as a targeted overflow mechanism (see 6.7).

**What to track as primary metrics (replacing cost):**
1. **Messages this week** — closest proxy to the internal usage limit
2. **Tool calls this week** — amplifies message weight (heavy tool use burns limit faster)
3. **Weekly burn rate vs. historical average** — "you're on pace to hit your limit in N days"
4. **API-equivalent cost per day** — stored as a reference to understand which work types are expensive, not as a bill

---

### Background: What Data Exists in stats-cache.json

```json
{
  "dailyActivity":     [{ "date", "messageCount", "sessionCount", "toolCallCount" }],
  "dailyModelTokens":  [{ "date", "tokensByModel": { "model-id": totalTokens } }],
  "modelUsage":        { "model-id": { "inputTokens", "outputTokens",
                                       "cacheReadInputTokens", "cacheCreationInputTokens" } }
}
```

Session files at `~/.claude/sessions/*.json` add: `sessionId`, `cwd` (= project path), `startedAt`.

**Note:** `dailyModelTokens` shows total (non-split) tokens per model per day. The input/output/cache split is only available in the cumulative `modelUsage`. For daily cost estimation, derive a blended cost-per-token ratio from the lifetime split and apply it to daily totals.

---

### 6.1 Weekly Limit Predictor Module ⬜
**What:** A Python module (`claude_usage/predictor.py`) that computes weekly burn rate and estimates days until limit exhaustion.  
**Location:** New Django app `claude_usage/` inside `homelab-hub` at `/Volumes/Storage/Python/Cursor/homelab-hub/`

**Algorithm:**
1. Sum `messageCount` and `toolCallCount` for the rolling 7-day window (Mon–Sun or trailing 7 days)
2. Compute `velocity = messages_today / hours_elapsed_today` → project to end-of-day
3. Compute `weekly_pace = sum(last_7_days) + projected_today`
4. Compare to `personal_weekly_peak` (stored in DB — the highest weekly total before a limit was hit)
5. Output: `pct_of_peak_used`, `projected_days_until_limit`, `alert_level` (green / yellow / red)

**Alert thresholds (configurable via HubConfig):**
- 🟡 Yellow: >60% of historical peak weekly usage
- 🔴 Red: >80% of historical peak weekly usage — "slow down or you'll hit the wall in ~N days"

**Seeding the peak:** On first use, manually set `personal_weekly_peak` in HubConfig based on the Dec 16 session (7,241 messages + following days that triggered the limit).

> ⚠️ **Manual:** The `personal_weekly_peak` must be manually calibrated and updated over time as usage patterns change.  
> **Automation path:** Predictor detects when a session ends abruptly mid-week and no new sessions follow for 48h — infers a limit was hit, and uses that week's total as the new peak.

---

### 6.2 API-Equivalent Cost Module ⬜
**What:** `claude_usage/pricing.py` — computes what the usage *would* cost on API billing. Stored as a reference metric, never as actual billing.  
**Purpose:** Understanding which projects and work types are relatively expensive, even on a flat-rate plan. Helps prioritize where the MCP router (Phase 2) saves the most.

**Pricing table (store in HubConfig so it can be updated without deploy):**

| Model family | Input $/1M | Output $/1M | Cache Read $/1M | Cache Write $/1M |
|-------------|-----------|------------|----------------|-----------------|
| claude-opus-4-x | $15.00 | $75.00 | $1.50 | $18.75 |
| claude-sonnet-4-x | $3.00 | $15.00 | $0.30 | $3.75 |
| claude-haiku-4-x | $0.25 | $1.25 | $0.03 | $0.30 |

**Blended daily cost:** Since `dailyModelTokens` doesn't split input/output/cache, compute a blended cost-per-token from lifetime `modelUsage` ratios and apply per day. Good enough for relative comparisons.

> ⚠️ **Manual:** Pricing must be updated when Anthropic changes rates. Add a `pricing_last_verified` date to HubConfig and show a warning banner in the dashboard if >60 days old.

---

### 6.3 Database Schema ⬜
**What:** Django models in `claude_usage/models.py` with PostgreSQL migrations.

```
ClaudeSession
  session_id         CharField (PK)
  project_path       CharField  (cwd from session file)
  project_name       CharField  (last path segment, derived)
  started_at         DateTimeField
  ended_at           DateTimeField (nullable)
  duration_min       FloatField (nullable)
  model              CharField
  message_count      IntegerField
  tool_call_count    IntegerField

ClaudeDailyUsage
  date               DateField
  model              CharField
  total_tokens       BigIntegerField    (from dailyModelTokens)
  api_equiv_cost_usd DecimalField(10,6) (computed reference — not actual billing)
  message_count      IntegerField       (from dailyActivity)
  tool_call_count    IntegerField       (from dailyActivity)
  session_count      IntegerField       (from dailyActivity)
  synced_at          DateTimeField

  unique_together: (date, model)

ClaudeWeeklyPeak
  recorded_at        DateField (PK)
  message_count      IntegerField
  tool_call_count    IntegerField
  notes              TextField  (e.g. "limit hit 2 days later")
```

> ⚠️ **Manual:** Schema changes need `manage.py makemigrations` + `manage.py migrate` + K8s rollout.

---

### 6.4 Sync Script ⬜
**What:** Django management command `sync_claude_usage` that reads stats-cache.json and upserts records.

**Logic:**
1. Read `~/.claude/stats-cache.json`
2. Merge `dailyActivity` + `dailyModelTokens` by date
3. Compute `api_equiv_cost_usd` using blended pricing from 6.2
4. Upsert `ClaudeDailyUsage` — update if date+model exists, insert if new
5. Parse `~/.claude/sessions/*.json` → upsert `ClaudeSession` records

> ⚠️ **Manual (significant):** stats-cache.json lives on the local Mac, not in Kubernetes. Script must run locally and write to the home lab PostgreSQL instance directly.  
> **Automation path:** macOS LaunchAgent (6.6) runs this daily. Stop hook (6.5) runs it on every session end for near-real-time data.

---

### 6.5 Claude Code Stop Hook → Live Sync ⬜
**What:** Stop hook in `~/.claude/settings.json` that calls `sync_session.py` on every session end.  
**Script:** `~/.claude/scripts/sync_session.py`  
**Method:** Reads the just-completed session from stats-cache.json and either:  
- POSTs to `POST /api/claude-usage/sync/` on homelab-hub (if reachable on home network), or
- Writes directly to PostgreSQL (simpler, no HTTP dependency)

> ⚠️ **Manual:** Requires network reachability to home lab from Mac if using HTTP method. API key needed in `~/.claude/.env`.

---

### 6.6 macOS LaunchAgent — Daily Backup Sync ⬜
**What:** LaunchAgent plist running `sync_claude_usage` nightly at 11pm as a catch-all backup.  
**File:** `~/Library/LaunchAgents/com.jaycurtis.claude-usage-sync.plist`

> ⚠️ **Manual:** Must be loaded with `launchctl load` after creation.

---

### 6.7 When You Hit the Limit: Overflow Options ⬜

> This section documents the viable overflow paths, their costs, and how the dashboard supports the decision.

**Option A: Upgrade to Claude Max ($100/month)**  
5x the Pro usage limit, still flat-rate. Best option if you consistently hit the weekly limit. No code changes needed — Claude Code works identically.  
*Dashboard support:* Show "weeks where limit was hit" counter. If ≥2/month, display "consider Max plan" recommendation.

**Option B: API Key as Emergency Overflow**  
Claude Code supports switching to API billing by setting `ANTHROPIC_API_KEY` in the environment. When active, you pay per token — no weekly limit.

**Cost reality check** (based on your observed usage patterns):
- A normal session (~800 messages, ~200 tool calls): ~$2–5 in API equivalent
- A heavy session (~2,800 messages, ~800 tool calls): ~$15–40 in API equivalent
- A peak session (~7,000 messages, ~2,000 tool calls): ~$80–130 in API equivalent

**Practical overflow strategy:** Load $10–20 in API credits. When you hit the Pro limit mid-week, switch to API for **short, targeted tasks only** (not full development sessions). Use the predictor (6.1) to know days in advance so you can batch expensive work early in the week.

**How to switch to API mode:**
```bash
# Add to ~/.zshrc or set per-session
export ANTHROPIC_API_KEY=sk-ant-...

# Or via Claude Code config (if supported in your version)
claude config set apiKey sk-ant-...
```

**Option C: Route to other models (MCP Router, Phase 2)**  
When nearing the weekly limit, the MCP router redirects mechanical tasks (docs, boilerplate, review) to GPT-4o-mini or Grok, preserving Pro quota for work that actually needs Claude.  
*This is the highest-leverage option — it extends the Pro limit rather than paying to exceed it.*

**Option D: Pace the week deliberately**  
Use the dashboard's weekly burn chart to front-load light work early in the week and save heavy sessions for after the weekly reset. No extra cost.

*Dashboard support:* "Projected limit day" shown on overview page. Calendar heat map showing which days historically triggered limit hits.

> ⚠️ **Manual:** Switching between Pro and API mode requires changing an env var or config. No automatic fallback exists.  
> **Automation path:** A shell alias or VS Code task that toggles between subscription mode and API key mode. The dashboard shows current mode and estimated API cost if active.

---

### 6.8 Homelab Hub: `claude_usage` Django App ⬜
**What:** New Django app in homelab-hub rendering the usage dashboard.  
**Location:** `/Volumes/Storage/Python/Cursor/homelab-hub/claude_usage/`

**Views:**

| URL | View | Primary purpose |
|-----|------|----------------|
| `/claude-usage/` | `overview()` | Weekly burn rate, limit prediction, alert level |
| `/claude-usage/history/` | `history()` | Daily/weekly trends, configurable date range |
| `/claude-usage/by-project/` | `by_project()` | Token consumption ranked by project |
| `/claude-usage/by-model/` | `by_model()` | Sonnet vs Haiku vs Opus breakdown |

**KPI cards on overview (replacing cost-centric cards):**

| Card | Metric | Alert condition |
|------|--------|----------------|
| This Week | Messages used / estimated peak | Red if >80% |
| Today's Pace | Projected daily messages | Yellow if 2x daily avg |
| Days to Limit | Predicted days at current velocity | Red if ≤2 days |
| Week Resets In | Days until weekly counter resets | Shown when yellow/red |
| API Equiv (ref) | What this week would cost on API | Informational only |

**Charts (Chart.js):**
- Stacked bar: daily messages + tool calls for trailing 14 days, with 7-day weekly limit zone marker
- Line: weekly total messages, trailing 8 weeks — shows trend and historical limit hits
- Doughnut: token share by model this week
- Calendar heat map: intensity by day, limit-hit days marked red

**Navigation:** "Claude Usage" link added to `templates/base.html` sidebar.

> ⚠️ **Manual:** Dashboard is only as current as the last sync. Stop hook (6.5) keeps it near-real-time.

---

## Summary: What's Manual vs. What Can Be Automated

| Item | Currently | Target |
|------|-----------|--------|
| Running `/compact` | Manual — must type it | Reminder hook + keyboard shortcut |
| Starting new projects with scaffolding | Manual | `new_project.sh` alias |
| Keeping CLAUDE.md updated | Manual | Periodic review skill / cron |
| Routing tasks to cheaper models | Manual decision | CLAUDE.md routing rules → MCP auto-routing |
| Knowing weekly limit is approaching | No signal until it hits | Dashboard predictor with green/yellow/red alert |
| Syncing token usage to hub | Nothing today | Stop hook (live) + LaunchAgent (daily backup) |
| Responding when limit is hit | Wait 2 days | API overflow option + MCP router to avoid hitting it |
| Updating pricing when Anthropic changes rates | N/A | Stored in HubConfig DB + staleness warning |
| Formatting after edits | Manual or Claude does it | PostToolUse hook |
| Remembering session routing decisions | Not persisted | `/save-routing-rule` skill |

---

## Build Order & Priority

| # | Item | Est. Effort | Token Impact / Value |
|---|------|-------------|-------------|
| 1 | ✅ Global `~/.claude/CLAUDE.md` | 30 min | High — reduces waste every session |
| 2 | ✅ `.claudeignore` + project templates | 1 hr | Medium — prevents file over-reading |
| 3 | ✅ `new_project.sh` + VS Code tasks | 1 hr | Medium — enforces setup discipline |
| 4 | ✅ Hooks (auto-format, token report, compact reminder) | 1 hr | Medium — removes manual steps |
| 5 | ✅ Multi-LLM Router MCP server | 4–6 hrs | Very High — routes cheap tasks away from Sonnet |
| 6 | ✅ MCP registration in settings.json | 15 min | Depends on #5 |
| 7 | ✅ VS Code keybinding for `/compact` | 30 min | Low (habit reinforcement) |
| 8 | ✅ Memory routing preferences | Ongoing | Medium |
| 9 | ⬜ Claude Usage: DB schema + sync script | 2 hrs | High — first visibility into consumption |
| 10 | ⬜ Claude Usage: Weekly limit predictor module | 2 hrs | Very High — early warning before 2-day blackout |
| 11 | ⬜ Claude Usage: Stop hook live sync | 1 hr | High — near-real-time data |
| 12 | ⬜ Claude Usage: homelab-hub Django app | 3–4 hrs | High — dashboard + alerts + overflow guidance |
| 13 | ⬜ Claude Usage: macOS LaunchAgent daily sync | 30 min | Medium — backup sync reliability |
