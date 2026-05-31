# Chapter 2.6 — The "use your full window" mandate

Chapter 1.1 diagnosed the disease: the model finishes the literal task in eight minutes and stops, leaving most of a paid window idle. This chapter is the cure — the exact sentences that, in our production crons, roughly quadrupled output per session without changing anything else.

The fix is not a longer prompt or a smarter model. It's three sentences that reframe what the session *is*.

## The three sentences

```
1. Your window is hours, not minutes. The prompt is a contract of the
   MINIMUM, not a ceiling.
2. Stop only when fewer than 30 minutes remain before the hard deadline,
   OR there is genuinely nothing left to do (rare).
3. Each session ships 1–2 real artifacts — files, live posts, API calls
   that returned 2xx — never "I planned to do X."
```

That's it. Drop them into any cron prompt and the behavior changes immediately.

## Why each one is load-bearing

**"Minimum, not ceiling"** attacks the root cause. A model reads a task list as a definition of *done*. Once the list is checked, it's satisfied and stops. Relabel the list as a floor and "done with the list" stops meaning "done with the session." The model keeps looking for the next useful move.

**"Stop only when <30 min remain OR nothing to do"** gives an explicit, checkable exit condition. Without one, the model invents its own — usually "the task is complete." With one, it has to compare the clock to the deadline and justify stopping. The "OR nothing to do" escape valve matters too: you want honesty, not busywork. A session that truly has nothing left should say so and stop, not manufacture filler. (In practice, "nothing left" is rare — there's almost always a metric to check, a file to improve, or a trend to research.)

**"1–2 real artifacts, never 'I planned X'"** defines what counts as work. This is the anti-rambling clause. Left unconstrained, a model will happily spend ninety minutes "analyzing approaches" and produce nothing on disk. Forcing the output to be a *real artifact* — something with a path, a URL, or a status code — makes thinking-without-shipping fail the bar.

## The iterate loop this unlocks

Once the model accepts the window is hours, you give it a loop to fill the time productively instead of grinding one task forever:

```
After each artifact, while >30 min remain, pick the highest-value next move:
  - Analyze: are the metrics moving? If not, write a pivot note.
  - Fix: is a script throwing, a result weak? Repair it.
  - Research: web-search current trends / tools in the niche.
  - Build: ship the next artifact.
  - Optimize: faster script, better copy, SEO, metadata.
Every move should push a real metric: views, revenue, reliability.
```

The loop is what separates "ran for two hours" from "iterated for two hours." Without it, "use your full window" can degrade into the model redoing the same task five times. The loop points the extra time at *new* value each pass.

## Calibrating "1–2 artifacts"

Two is a guideline, not a quota. The real rule is anti-fragmentation (Chapter 1.2): better to drive one thing to shippable than to start six and finish none. On a slow box or a hard task, one solid artifact is a good session. On an easy one, you might ship three. What you never want is the model interpreting "use the full window" as "open ten parallel threads" — that's the opposite failure, and it produces a pile of 15%-done work that compounds into nothing.

## The honesty clause

There is a real risk in pushing "always keep working": a model that pads. It will re-summarize what it already did, re-read files it understands, or write a fourth near-duplicate draft to *look* busy. Guard against it explicitly:

```
Padding is worse than stopping. If you've shipped real artifacts and the
only remaining moves are cosmetic or repetitive, say so, do a clean
housekeeping pass, and stop. An honest short session beats a padded long one.
```

The goal was never "fill time." It's "don't leave value on the table because you stopped at the literal task." Those are different, and the honesty clause keeps the mandate from collapsing into the first one.

## The before/after

Before, in a 2-hour window: one task done in 12 minutes, session ends, 108 minutes wasted, work carried to tomorrow.

After: same task done in 12 minutes, then the iterate loop runs — a second artifact, a metrics check that catches a regression, a fix, a trend search that reshapes tomorrow's plan. Same model, same window, four times the output. The only thing that changed was three sentences telling the model what the window is for.
