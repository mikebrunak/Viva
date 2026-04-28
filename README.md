# Trading Bot

Autonomous, cloud-scheduled trading agent on top of Claude Code. Places real trades on Alpaca, writes its own daily research, executes a disciplined swing-trading strategy with hard rules, and notifies via ClickUp chat. Stateless between runs — all memory lives in this Git repo.

## Quickstart

1. Clone this repo.
2. `cp env.template .env` and fill in credentials (Alpaca, Perplexity, ClickUp).
3. `chmod +x scripts/*.sh`
4. Open in Claude Code and run `/portfolio` to smoke-test.
5. Install the Claude GitHub App on this repo.
6. Create five cloud routines per `routines/README.md`.

## Layout

- `CLAUDE.md` — agent rulebook, auto-loaded every session
- `memory/` — agent's persistent state (committed to main)
- `scripts/` — API wrappers (Alpaca, Perplexity, ClickUp)
- `routines/` — cloud routine prompts (production path)
- `.claude/commands/` — ad-hoc slash commands (local path)

## Strategy

Swing trading stocks only. No options, ever. See `memory/TRADING-STRATEGY.md` for the full rulebook.

## The Five Routines

| Routine | Cron (America/Chicago) | Purpose |
|---|---|---|
| pre-market    | `0 6 * * 1-5`  | Research catalysts, write trade ideas |
| market-open   | `30 8 * * 1-5` | Execute planned trades, set trailing stops |
| midday        | `0 12 * * 1-5` | Cut losers, tighten stops on winners |
| daily-summary | `0 15 * * 1-5` | EOD snapshot, chat recap |
| weekly-review | `0 16 * * 5`   | Weekly stats, grade, strategy update |
