# Cloud Routines

Each `*.md` file in this directory is the prompt body for a Claude Code cloud routine. Paste **verbatim** into the routine's prompt field — do not paraphrase. The env-var check block and the commit-and-push step are load-bearing.

## Cron schedules (America/Chicago)

| Routine | Cron | When |
|---|---|---|
| pre-market    | `0 6 * * 1-5`  | 6:00 AM weekdays |
| market-open   | `30 8 * * 1-5` | 8:30 AM weekdays (market opens 8:30 AM CT) |
| midday        | `0 12 * * 1-5` | noon weekdays |
| daily-summary | `0 15 * * 1-5` | 3:00 PM weekdays (market closes 3:00 PM CT) |
| weekly-review | `0 16 * * 5`   | 4:00 PM Fridays only |

## One-time prerequisites (before creating any routine)

1. **Install the Claude GitHub App** on this repo (least privilege).
2. **Enable "Allow unrestricted branch pushes"** on the routine's environment. Without this, `git push origin main` silently fails with a proxy error — the #1 reason first-time setups break.
3. **Set environment variables on the routine** (NOT in a `.env` file in the repo):
   - `ALPACA_API_KEY` (required)
   - `ALPACA_SECRET_KEY` (required)
   - `ALPACA_ENDPOINT` (optional)
   - `ALPACA_DATA_ENDPOINT` (optional)
   - `PERPLEXITY_API_KEY` (required for research)
   - `PERPLEXITY_MODEL` (optional; defaults to `sonar`)
   - `CLICKUP_API_KEY` (required for notifications)
   - `CLICKUP_WORKSPACE_ID` (required; numeric)
   - `CLICKUP_CHANNEL_ID` (required; format `4-XXXXXXX-X`)

## Creating a routine

1. In Claude Code cloud, go to **Routines → New Routine**.
2. Name it (e.g. "Trading bot pre-market").
3. Select this repository, branch `main`.
4. Add all environment variables from the list above.
5. Toggle on **Allow unrestricted branch pushes**.
6. Set the cron + timezone (America/Chicago).
7. Paste the prompt from the corresponding `routines/*.md` file. **Verbatim.**
8. Save, then click **Run now** to test.
