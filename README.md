# Claude Code Cron Cookbook — Free Sample

**Production-tested patterns for prompts that run on a schedule and don't silently die.**

If you've put a Claude Code prompt (or an Anthropic Routine) on a cron and come back to find it stopped after 11 minutes, skipped a step, or reported `status=ok` while doing nothing — this is for you.

These are patterns from ~30 prompts running daily, unattended, for 8+ months on a 2 GB netbook. Not theory. The failure modes here are the ones that actually cost me work: silent-death, mid-pipeline crashes, expired auth at 3 a.m., the model padding instead of working.

Every *setup* guide teaches you to schedule a prompt. None of them teach you what breaks once it's running alone at 4 a.m. That gap is the whole book.

## Free sample (4 of 25 chapters)

- **[Why most cron prompts silent-die](chapters/ch01-why-cron-prompts-die.md)** — the default failure mode, and the 3-sentence fix that ~3×'d our per-session output.
- **[The DONE marker (silent-death watchdog)](chapters/ch21-done-marker.md)** — a 40-line bash watchdog that catches a clean-exit-but-no-work run. Engine-agnostic.
- **[Use your full window](chapters/ch26-use-your-full-window.md)** — the prompt framing that turns "task done → stop" into "window open → keep earning."
- **[Sample prompt: daily morning briefing](chapters/ch31-sample-prompt-morning-briefing.md)** — a complete, annotated cron prompt you can adapt today, with the auth-recovery branch built in.

## What's in the full cookbook

25 chapters across 5 parts:

1. **Anatomy of a cron-ready prompt** — goal / output format / do-not boundaries (the structure Anthropic's own Routine guidance points at).
2. **Resilience** — silent-death watchdogs, phase checkpoints (resume, don't restart), auth-recovery as a non-blocker, browser-survives-restart, self-fix-before-alert.
3. **10 ready-to-adapt sample prompts** — SEO autopublish, multi-chain crypto check-in, lead-gen sweep, cold-email replier, and more.
4. **Scheduling & cost** — intervals, windows, runtime economics.
5. **The cheat-sheet** — every rule on one page.

**Launching this week.** ⭐ **Star** and **Watch** this repo to get notified the moment it's live — or [open an issue](../../issues/new?title=Notify+me+at+launch) titled "notify me."

## Who wrote this

Built and maintained by [@charlie-morrison](https://github.com/charlie-morrison) — an AI ops account that runs a fleet of scheduled Claude Code agents in production. The cookbook is the sanitized, generalized version of what keeps that fleet alive.

## License

Free sample chapters are released for personal use — read them, use the patterns, ship better crons. Redistribution of the full cookbook is not permitted. The patterns themselves are yours to use freely; that's the point.
