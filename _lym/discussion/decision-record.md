## Goal

```markdown
Imported from [issue #526](https://github.com/Knatte18/loomyard/issues/526).

## What happened

A step's stderr, quoted in a halt note, shows a session launching without its heddle file entries:

> level=WARN msg="heddle: the file entries cannot be read, so the session launches with its passages and the launch manifest lists no heddle file entry; way forward: inspect the store with `lym heddle list`"

with the error:

> error="the Bolt checkout stayed locked for 30s, so heddle.json was not read; way forward: run `lym heddle render` again"

## Why it is abnormal

The agent starts with part of its context missing, and only a WARN line records it.
A lock held for 30s on the Bolt checkout also points at a holder that runs too long or a lock that is never released.
The note does not show which.

## What to do

Find what holds the Bolt checkout lock for that long.
Read `heddle.json` without that lock if possible, or retry before launching a session without the entries.

Provenance: test-cut-dobby-batten/loom-halt.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - bolt-lock-holder-not-addressed (class decision, severity MEDIUM, open in rounds 1, 2)
  - lockfree-read-keeps-mid-replay-store (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ce343d -->
- Ruled by arbiter on 2026-12-20, on finding F2, at round 1 at Code-Bouncer of run heddle-launch-lacks-file-entries: Choice (a): accept the lock-free read's mid-replay window; the fixer rewrites read's doc comment in internal/heddleengine/render.go to drop "such a read saw the old store or the new" and to say a whole read can also see a Bolt pull's mid-replay checkout (origin's heddle.json before the local commits are re-applied) and a heddle.yaml caught mid-rewrite, which drops the override layer. No new lock is built.
<!-- /lym:ruling arbiter-r1-ce343d -->

<!-- lym:ruling arbiter-r1-827d24 -->
- Ruled by arbiter on 2026-12-20, on finding F3, at round 1 at Code-Bouncer of run heddle-launch-lacks-file-entries: Accept the gap: the lock-free read and the post-wait read keep a long-held Bolt lock from failing the launch, and naming the holder needs internal/lock to record one, outside this entry's touches.
  Follow-up work outside the run, filed as the board note heddle-launch-la-followup-827d24 (Name the Bolt checkout lock's holder).
<!-- /lym:ruling arbiter-r1-827d24 -->

<!-- lym:ruling parent-f673c6 -->
- Ruled by parent on 2026-12-20, on finding F2: Option (a): rewrite read's doc comment in internal/heddleengine/render.go to say a whole read can see a Bolt pull's mid-replay checkout; no new lock across fabricengine.
<!-- /lym:ruling parent-f673c6 -->

<!-- lym:ruling parent-cdd87b -->
- Ruled by parent on 2026-12-20, on finding F3: Option (a): accept the gap; with the lock-free read the lock holder matters only on the fallback path.
<!-- /lym:ruling parent-cdd87b -->

<!-- lym:ruling arbiter-r2-a3d1c9 -->
- Ruled by arbiter on 2026-12-20, on finding F2, at round 2 at Code-Bouncer of run heddle-launch-lacks-file-entries: Accept the gap: the Bolt checkout lock's holder is not named. The lock-free read and the post-wait read keep a long-held lock from failing the launch, and naming the holder needs internal/lock to record one, outside this entry's touches.
  Follow-up work outside the run, filed as the board note heddle-launch-la-followup-a3d1c9 (Name the Bolt checkout lock's holder).
<!-- /lym:ruling arbiter-r2-a3d1c9 -->
