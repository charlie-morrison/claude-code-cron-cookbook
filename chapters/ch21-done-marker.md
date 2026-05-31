# Chapter 2.1 — The DONE marker (silent-death watchdog)

Even with the "minimum, not ceiling" prompt (Chapter 1.1) you'll still see runs that silent-die. Models have bad days. Networks blip. A subprocess hangs. The cron engine reports `status=ok` because the session exited cleanly — but the actual work didn't happen.

You need a watchdog. The simplest one that works:

## The pattern

Last line of every cron prompt:

```
At the very end of your session, on a line by itself, emit:
DONE_<CRON_NAME>_<YYYY-MM-DD>
```

A separate process — running on a cron of its own, 10-30 minutes after the main cron's end-of-window — greps the latest session transcript for that exact marker. Absent → alert.

That's it. No fancy state machine, no JSON parsing, no semantic check on "did it actually do the work." The marker is a **liveness signal**: the model reached the end of the prompt.

## Why this works better than session status

Cron engines report whether the session exited cleanly, not whether the model completed the prompt. A model that emits a text-only "I'll handle this tomorrow" turn and stops is a clean exit in every framework I've used. The transcript is the only artifact that tells you what actually happened.

By making the marker the very last instruction, you align "prompt complete" with "marker present." Anything earlier could be emitted as a guess; the model only writes the marker after it's done everything else.

## Watchdog implementation

40 lines of bash, runs every 5 minutes:

```bash
#!/usr/bin/env bash
# done-marker-watchdog.sh
# Cron: */5 * * * *
set -euo pipefail

# Map of cron name → end-of-window hour:min (24h, local TZ)
declare -A WINDOWS=(
  ["daily-post"]="14:50"
  ["blog"]="03:55"
  ["checkin"]="00:55"
)

TODAY="$(date +%Y-%m-%d)"
NOW="$(date +%H:%M)"
GRACE=20  # minutes after end-of-window before we alert

for cron in "${!WINDOWS[@]}"; do
  end="${WINDOWS[$cron]}"
  # Skip if we're not yet past end+GRACE
  end_epoch="$(date -d "$end" +%s)"
  now_epoch="$(date -d "$NOW" +%s)"
  (( now_epoch < end_epoch + GRACE * 60 )) && continue

  marker="DONE_${cron^^}_${TODAY}"
  transcript="$(latest_transcript_path "$cron")"

  if ! grep -qF "$marker" "$transcript" 2>/dev/null; then
    notify_telegram "🔴 ${cron} missed DONE marker (window ${end})"
    touch "/tmp/cron-stall-${cron}-${TODAY}"
  fi
done
```

`latest_transcript_path` is whatever your cron engine exposes — a file in `~/.your-engine/sessions/`, a SQLite query, an API call. The marker check is engine-agnostic.

## False positives

Two cases worth knowing:

1. **The session is still running.** Some engines write transcript files only on close. Wait the GRACE window before alerting (20 min is generous; reduce if your engine flushes incrementally).
2. **The marker got rewritten by accident.** Models sometimes echo your prompt back. If you put `DONE_<CRON_NAME>_<YYYY-MM-DD>` literally in the prompt, the model may copy the literal placeholder. Use a placeholder the model is unlikely to echo: `DONE_${CRON_NAME_UPPER}_$(date +%Y-%m-%d)` substituted at prompt-build time so the live prompt contains the concrete marker.

## Two markers, not one

For multi-phase pipelines, add a second marker mid-prompt:

```
After the upload step succeeds, emit on its own line:
PUBLISHED_<CRON_NAME>_<YYYY-MM-DD>
```

Now you can distinguish three states:
- Both present → success.
- Only `PUBLISHED` → finished the critical step but stopped in housekeeping. Annoying but recoverable.
- Only `DONE` → finished housekeeping without publishing. Probably a phase skipped. Investigate.
- Neither → full silent-death. Watchdog alerts loud.

That's three levels of severity from grep alone. No state machine required.

## What to do when the watchdog fires

Don't auto-restart the cron mid-day. Same prompt, same conditions, likely same failure. Instead:

1. Alert you (Telegram, Slack, email — pick one).
2. Log the missed marker into a known file (`/tmp/cron-stall-<name>-<date>`) so the next morning's briefing surfaces it.
3. If you have a phase-checkpoint system (Chapter 2.2), the next scheduled run will resume from the last good checkpoint and self-heal.

The watchdog's job is **detection**, not recovery. Mixing the two is how you end up with restart loops that hide root causes for weeks.
