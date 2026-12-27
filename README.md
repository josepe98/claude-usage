# Claude Code Usage Dashboard

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![claude-code](https://img.shields.io/badge/claude--code-black?style=flat-square)](https://claude.ai/code)

**See exactly how you're using Claude Code — tokens, costs, models, and projects, all from your local data.**

Claude Code writes detailed usage logs locally — token counts, models, sessions, projects — regardless of your plan. This dashboard reads those logs and turns them into charts and cost estimates. Works on API, Pro, and Max plans.

![Claude Usage Dashboard](docs/screenshot.png)

**Originally created by:** [The Product Compass Newsletter](https://www.productcompass.pm)  
**This fork** ([josepe98/claude-usage](https://github.com/josepe98/claude-usage)) is actively maintained and includes bug fixes and features not yet merged upstream. PRs welcome.

> **What's different here vs [phuryn/claude-usage](https://github.com/phuryn/claude-usage)**
>
> This fork has diverged substantially. A partial list of what's been added beyond upstream:
>
> **Bug fixes**
> - Hourly chart crash — dashboard went blank when touching any filter ([#74](https://github.com/phuryn/claude-usage/issues/74))
> - Blank dashboard for users with non-standard model names ([#76](https://github.com/phuryn/claude-usage/issues/76), [#106](https://github.com/phuryn/claude-usage/issues/106))
> - Bookmarkable URLs (`?range=30d`) returning 404 ([#80](https://github.com/phuryn/claude-usage/issues/80))
> - Concurrent requests blocked — slow data loads no longer freeze the dashboard ([#78](https://github.com/phuryn/claude-usage/issues/78))
>
> **Dashboard features**
> - **5 bundled themes** (Apple, Linear, Vercel, Notion, Stripe) with a gallery at `/themes` and a quick-switch dropdown in the header
> - **Custom date-range picker** — select any date range in the filter bar, including preset shortcuts
> - **Session detail view** — click any session row to see its full turn history, tool usage, and working directories
> - **Period delta badges** — each stat card shows +N%/−N% vs the prior equivalent window
> - **Pareto cost card** — shows what share of total spend your top 5 sessions account for
> - **Search** — filter the sessions table by project, branch, or model as you type
> - **Scheduled runs hidden by default** — sessions started by scheduled tasks (e.g. the plan-usage sampler) are kept out of the sessions table; a "Scheduled runs" toggle shows them. They always count in the totals
> - **In-dashboard rescan** — refresh data without restarting the server
> - **Session tags** — label sessions; tags are stored in `~/.claude/tags.json`, separate from `usage.db`
> - **Installable (PWA)** — add the dashboard to your dock or home screen as an app
> - **Filter state persistence** — selected date range and model filters survive page reloads
> - **Non-billable model callout** — the Est. Cost card names any models excluded from calculations
> - **Mobile-responsive layout** — CSS grid adapts cleanly to narrow viewports
>
> **Data and tracking**
> - **Claude Desktop Cowork sessions** — audit logs from the desktop app are scanned and displayed alongside CLI sessions
> - **Two cache tiers** — 5-minute (1.25×) and 1-hour (2.0×) prompt-cache pricing tracked separately
> - **Streaming deduplication** — resumed or interrupted sessions don't produce duplicate turn records
>
> **Ops**
> - `GET /api/health` — lightweight endpoint for Docker health checks and monitoring probes

---

## What this tracks

Works on **API, Pro, and Max plans** — Claude Code writes local usage logs regardless of subscription type. This tool reads those logs and gives you visibility that Anthropic's UI doesn't provide.

Captures usage from:
- **Claude Code CLI** (`claude` command in terminal)
- **VS Code extension** (Claude Code sidebar)
- **Dispatched Code sessions** (sessions routed through Claude Code)

**Also captured:**
- **Claude Desktop Cowork sessions** — via local audit logs (see [Cowork sessions](#cowork-sessions) below)

---

## Requirements

- Python 3.11+
- No third-party packages — uses only the standard library (`sqlite3`, `http.server`, `json`, `pathlib`)

> Anyone running Claude Code already has Python installed.

## Quick Start

No `pip install`, no virtual environment, no build step.

### Windows
```
git clone https://github.com/josepe98/claude-usage
cd claude-usage
python cli.py dashboard
```

### macOS / Linux
```
git clone https://github.com/josepe98/claude-usage
cd claude-usage
python3 cli.py dashboard
```

### Docker

```bash
# Start the dashboard container
docker compose up -d
# Open http://localhost:8080
```

The `compose.yaml` file mounts `~/.claude` into the container, so the SQLite DB at `~/.claude/usage.db`
persists on the host and CLI commands (`python3 cli.py today`) keep working
alongside the container.

To run single-shot CLI commands without starting the server:

```bash
docker compose run --rm claude-usage python3 cli.py today
docker compose run --rm claude-usage python3 cli.py stats
```

---

## Usage

> **macOS/Linux:** use `python3`. **Windows:** use `python`. If neither works, see [Requirements](#requirements).

```
# Scan JSONL files and populate the database (~/.claude/usage.db)
python cli.py scan

# Show today's usage summary by model (in terminal)
python cli.py today

# Show weekly plan-allowance history (5-hour and weekly caps)
python cli.py weekly

# Show the last 7 days (per-day breakdown + by-model totals)
python cli.py week

# Show all-time statistics (in terminal)
python cli.py stats

# Scan + open browser dashboard at http://localhost:8080
python cli.py dashboard

# Custom host and port via environment variables
HOST=0.0.0.0 PORT=9000 python cli.py dashboard

# Scan a custom projects directory
python cli.py scan --projects-dir /path/to/transcripts

# Generate markdown timeline for a single session
python cli.py timeline <session_id_or_prefix>

# Record desktop-app plan usage (from scheduled task or manual JSON)
python cli.py record-usage < plan.json

# List available themes
python cli.py theme list

# Apply a theme (apple, linear, vercel, notion, stripe)
python cli.py theme set linear
```

The scanner is incremental — it tracks each file's path and modification time, so re-running `scan` is fast and only processes new or changed files.

By default, the scanner checks both `~/.claude/projects/` and the Xcode Claude integration directory (`~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/projects/`), skipping any that don't exist. Use `--projects-dir` to scan a custom location instead.

---

## How it works

Claude Code writes one JSONL file per session to `~/.claude/projects/`. Each line is a JSON record; `assistant`-type records contain:
- `message.usage.input_tokens` — raw prompt tokens
- `message.usage.output_tokens` — generated tokens
- `message.usage.cache_creation_input_tokens` — tokens written to prompt cache
- `message.usage.cache_read_input_tokens` — tokens served from prompt cache
- `message.model` — the model used (e.g. `claude-sonnet-4-6`)

`scanner.py` parses those files and stores the data in a SQLite database at `~/.claude/usage.db`.

`dashboard.py` serves a single-page dashboard on `localhost:8080` with Chart.js charts (loaded from CDN). It auto-refreshes every 30 seconds and supports model filtering with bookmarkable URLs. The bind address and port can be overridden with `HOST` and `PORT` environment variables (defaults: `localhost`, `8080`).

---

## Cost estimates

Costs are calculated using **Anthropic API pricing as of November 2026** ([platform.claude.com pricing](https://platform.claude.com/docs/en/about-claude/pricing)).

**Only models with a price in `pricing.py` are included in cost calculations** — the Fable, Mythos, Opus, Sonnet and Haiku families. A model name that matches no entry but contains one of those family names is priced as the newest model of that family. Local models, unknown models, and any other model names are excluded (shown as `n/a`). The table below shows current models; `pricing.py` also lists older ones.

| Model | Input | Output | 5m Cache Write | 1h Cache Write | Cache Read |
|-------|-------|--------|----------------|----------------|-----------|
| claude-fable-5-2 | $8.00/MTok | $40.00/MTok | $10.00/MTok | $16.00/MTok | $0.20/MTok |
| claude-fable-5-1 | $10.00/MTok | $50.00/MTok | $12.50/MTok | $20.00/MTok | $0.25/MTok |
| claude-fable-5 | $10.00/MTok | $50.00/MTok | $12.50/MTok | $20.00/MTok | $1.00/MTok |
| claude-opus-5-5 | $4.00/MTok | $20.00/MTok | $5.00/MTok | $8.00/MTok | $0.20/MTok |
| claude-sonnet-5-5 | $2.00/MTok | $10.00/MTok | $2.50/MTok | $4.00/MTok | $0.10/MTok |
| claude-haiku-5-5 | $0.10/MTok | $0.50/MTok | $0.125/MTok | $0.20/MTok | $0.01/MTok |

Mythos models are priced the same as the matching Fable model. Haiku 5.5 is costed at its rates for prompts up to 100K tokens; longer prompts are billed at 5x and will be understated.

> **Note:** These are API prices. If you use Claude Code via a Max or Pro subscription, your actual cost structure is different (subscription-based, not per-token).

---

## Cowork sessions

Claude Desktop (the agent / Cowork mode in the desktop app) writes a per-session
audit log to its userData directory:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Claude/local-agent-mode-sessions/` |
| Windows | `%APPDATA%/Claude/local-agent-mode-sessions/` |
| Linux | `$XDG_CONFIG_HOME/Claude/local-agent-mode-sessions/` (default `~/.config/...`) |

`scan` automatically picks these up alongside `~/.claude/projects/`. Sessions
appear in the dashboard under project names like `Cowork/<8-char-id>`.

Token totals come from the authoritative `result.modelUsage` blocks (the same
numbers Anthropic uses for billing), so cost estimates line up with what
the API reports rather than aggregating per-event streaming chunks.

## Plan allowance (Pro / Max)

Subscription plans are limited by a rolling **5-hour session** window and a
**weekly** cap, not by dollars. The JSONL transcripts don't record either, but
Claude Code passes the server-reported utilization to its status-line command.
`ratelimits.py` is a status line that shows `5h 42% · wk 18%` and appends a
snapshot to `~/.claude/claude-usage/rate_limits.jsonl` whenever the numbers
change (plus a heartbeat every 10 minutes).

Add this to `~/.claude/settings.json` (use the absolute path to your checkout):

```json
"statusLine": {
  "type": "command",
  "command": "python3 /path/to/claude-usage/ratelimits.py"
}
```

The dashboard's **Plan Allowance** card and `cli.py today` then show current
usage of each window, when it resets, and — at the window's average pace so
far — when it would run out if that's before the reset. A 7-day history chart
plots both windows.

### Desktop app

The Claude desktop app doesn't run status lines, so it needs a different
feed. The app can report the same plan figures (plus per-model weekly limits
and extra-usage spend) to Claude itself, so a desktop **scheduled task** can
ask for them and pipe the JSON into:

```bash
python3 cli.py record-usage < plan.json
```

It prints `RECORDED …` and exits 0, or exits 1 with the reason (also logged to
`statusline-errors.log`). A schedule such as `45 2,6,10,14,18,22 * * *` keeps
the last reading of each week within a few hours of the reset. Scheduled tasks
only run while the desktop app is open; the dashboard's "last reading" turns
red when nothing has arrived for 8 hours.

### Weekly history

`python3 cli.py weekly` and the dashboard's **Weekly history** table list
each weekly window with its total (the highest reading before reset), any
per-model weekly limits, and a note when the last reading was taken more than
6 hours before the reset — the final figure may then be a little higher.
History starts from your first reading; earlier weeks can't be recovered.

Caveats: status-line readings are only taken while a Claude Code session is open and
redrawing its status line. Usage from claude.ai or the desktop app counts
against the same limits and appears in the next reading, but not in between.
API-key sessions have no plan limits, so nothing is recorded for them. If the
recorder itself fails, the status line shows `⚠ usage recorder: <error>` and
the traceback goes to `~/.claude/claude-usage/statusline-errors.log`.

## Running tests

```bash
python3 -m unittest discover -s tests -v
```

The browser smoke tests (`tests/test_browser.py`) are skipped unless Playwright is installed:

```bash
pip install -r requirements-dev.txt
playwright install chromium
```

## Files

| File | Purpose |
|------|---------|
| `scanner.py` | Parses JSONL transcripts, writes to `~/.claude/usage.db` |
| `dashboard.py` | HTTP server + single-page HTML/JS dashboard |
| `cli.py` | `scan`, `today`, `week`, `weekly`, `stats`, `dashboard`, `theme`, `timeline`, `record-usage` commands |
| `pricing.py` | Single source of truth for model pricing (Python + JS) and cost calculation |
| `cowork.py` | Scans Claude Desktop Cowork audit logs, merges into SQLite DB |
| `ratelimits.py` | Status-line recorder for 5-hour / weekly plan allowance, plus the summary the CLI and dashboard show |
