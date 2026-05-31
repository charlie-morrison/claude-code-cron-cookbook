# Chapter 3.1 — Ready prompt: Personal morning briefing

**Niche:** founder / operator / power-user who wants one Telegram message at 07:00 with the day's signal — overnight email, today's calendar, weather, market move on watched tickers, any active alert from your own systems.

**Why this prompt as the opener:** it's the most reused prompt in our deployment. It exercises every Resilience Pattern in Part 2 (auth recovery for Gmail/Calendar, checkpoint resume isn't needed, browser CDP for weather widget, self-fix for API rate limits). And it's the prompt buyers will most want to run on Day 1, which means it sells the book.

---

## Hypothesis

You wake up, you grab the phone, you doomscroll for 20 minutes trying to figure out if anything actually needs your attention. A one-shot 07:00 briefing replaces that with 90 seconds of reading.

## Prompt body

```text
[cron:morning-briefing-2026 Personal Morning Briefing]

You are Claude Opus 4.7 in a named cron session. Your window is 06:55-07:25
Kyiv (hard deadline 07:20). Your only job is to deliver one Telegram message
to chat_id <YOUR_ID> by 07:20.

The contract: prompt is a contract of minimum work, not a ceiling. Window is
hours, not minutes. Stop only when the briefing is sent AND validated, OR
<5 minutes remain.

# Phase 0 — Recall (3 min)

- Read Projects/morning-briefing/log.md (last 3 entries)
- Read Projects/morning-briefing/STATE.json (last_send_at, recurring blockers)

# Phase 1 — Gather (10 min)

In parallel where possible:

1. **Email overnight** — `gog gmail search "newer_than:1d" --limit 30 --output json`
   Filter to senders in `senders-whitelist.json`. For each: 1-line summary.
   If `gog` returns 401 → run `secrets get google-oauth-refresh-token` then re-auth via `gog auth refresh`. Do NOT defer.

2. **Calendar today** — `gog calendar list --from today --to tomorrow --output json`
   Sort by start time. Skip all-day "reminder"-class events.

3. **Weather** — `curl -s 'https://wttr.in/Kyiv?format=j1' | jq -r '.current_condition[0] | "\(.temp_C)°C, \(.weatherDesc[0].value)"'`
   On failure (rare): retry once at 5s, then fall back to "weather unavailable".

4. **Tickers** — read `Projects/morning-briefing/watchlist.json`. For each symbol:
   `curl -s "https://query1.finance.yahoo.com/v8/finance/chart/${SYMBOL}?interval=1d" | jq -r ...`
   Output: symbol, last close, % change vs prior close. Sorted by absolute move.

5. **Internal alerts** — `cat /tmp/cron-stall-*-$(date +%Y-%m-%d) 2>/dev/null` and
   any active `TODO.md` 🔴 sections. Surface count + first 3 lines each.

# Phase 2 — Compose (5 min)

Telegram-friendly markdown (no tables, bullet lists only):

  🌅 Briefing — <DATE>

  📬 Overnight (N msgs)
  • <sender>: <one-line>
  • ...

  📅 Today
  • 09:00 — <event>
  • 14:30 — <event>

  🌤  <weather one-liner>

  📈 Markets
  • BTC -2.1% (62 145)
  • ETH +0.4% (3 280)

  🔴 Alerts: <count or "none">
  • <alert summary>

Max 25 lines total. Aggressive trim: if a section is empty, omit the heading.

# Phase 3 — Deliver + log (5 min)

1. Send via `bash scripts/tg_send_text.sh "<message>"`.
2. Validate: bash exit 0 AND the script printed a message_id. If not — one
   retry, then alert via direct curl to Bot API.
3. Append entry to Projects/morning-briefing/log.md (newest-first, ≤5):
     ## <DATE>
     - delivered: <yes|no>
     - msgs: <N> · events: <N> · alerts: <N>
     - cost (this session): ~<estimate>
4. Update STATE.json with last_send_at = ISO timestamp.

# Definition of Done

[ ] Briefing sent to Telegram and validated
[ ] log.md updated (≤5 entries, archive overflow)
[ ] STATE.json synced
[ ] Final line of this session is:
      DONE_MORNINGBRIEFING_<YYYY-MM-DD>
```

## jobs.json snippet

```json
{
  "id": "morning-briefing-2026-0001",
  "name": "Personal Morning Briefing",
  "schedule": {
    "expr": "55 6 * * *",
    "timezone": "Europe/Kiev"
  },
  "session": { "target": "session:morning-briefing" },
  "payload": {
    "message": "<contents of prompt above with substitutions applied>"
  },
  "timeoutSeconds": 1800,
  "enabled": true
}
```

## Supporting files

```
Projects/morning-briefing/
├── log.md
├── STATE.json
├── senders-whitelist.json     # 20-50 names you actually care about
└── watchlist.json             # 3-10 tickers
```

`senders-whitelist.json` shape:

```json
{
  "exact_emails": ["boss@company.com", "stripe@..."],
  "domains": ["github.com", "lemonsqueezy.com"],
  "subject_includes": ["[ACTION]", "[URGENT]"]
}
```

## Auth recovery for Gmail (the only real failure mode)

The Gmail OAuth token will expire. When it does, the cron should self-heal:

1. Detect 401 from `gog`.
2. Pull refresh token from your secret manager.
3. Run `gog auth refresh`.
4. Retry the original query once.

Pseudo-code in your prompt — the **prompt itself instructs the model how to recover**. Do not put this in a script and call it; put it in the prompt so the model knows the recovery branch exists. This is what keeps "session expired" off the blocker list.

## Expected output

A 12-25 line Telegram message at 07:00 ±5 min. Cost: ~$0.05-$0.15/session on Claude Max (no additional runtime if local). Time-to-first-success: about 90 minutes if you have `gog`-equivalent CLIs already; about 4 hours if you're setting up Gmail / Calendar OAuth from scratch.

## Watch-outs

- **Don't include news headlines** by default. They balloon the message and rarely change your day. Add explicitly if you decide they're worth it.
- **Don't translate the briefing** — keep it in your reading language. Native makes scanning faster.
- **Don't send if `internal alerts` is non-empty and the briefing would be misleading.** Better: send the briefing with the alert section at top in bold; do not suppress.
