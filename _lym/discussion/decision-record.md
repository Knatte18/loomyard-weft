## Goal

```markdown
Two gaps left by landing-batch-keeps-place make a waiting run merge the moved parent and run its landing gate again.
A third gap, left by merge-in-landing-old-commit, makes a landed run report the wrong commit.

## 1. Paths that still land alone

A landing that takes or drops a pull request, and a run whose fixer change its pre-verify did not judge at the task head,
still land alone while other live runs wait in the landing queue.
The arbiter of landing-batch-keeps-place ruled F5 of round 1 at Code-Bouncer: accept as exceptions the three paths that land alone:
a landing that takes or drops a pull request (`mayLead`, `landsAtOnce` and `dropsBeamRecord` in `internal/landingshed/finalize_batch.go`),
a run whose fixer change pre-verify did not judge at the task head (`decideLead`),
and a failed landing-queue read in `othersQueued` (`internal/landingshed/finalize_queue.go`).
The fixer listed them under 'Remaining solo landings' in `_lym/landing/summary.md`.

Take such landings into a batch, or have them wait behind the queued runs; the plan picks which, per path.

## 2. Hold the lock through a farm outage

landing-batch-keeps-place bounds its reruns of a batch gate that fails with no failed run (`chainGateReruns`).
After the bound the leader halts, its loop ends, and the next lock holder's `takeBatch` skips the held entry because its owner is not live.
That holder gates a new chain without the halted run and lands ahead of it, so the halted run must merge and gate again.
Code-Bouncer round 2 finding F13 was ruled option (a), but the round passed at its hard cap without building it.

- In the batch rerun loop, drop the `chainGateReruns` cap for a gate that fails with no failed run:
  keep gating the same chain under the batch's gate mark, with a backed-off wait before each call, until a call judges code or the context ends.
- Do the same for a lone gate under the lock in `gateStop`.
- Hold the parent lock through a farm outage, so no queued run rebases or gates again (operator: hold the lock so the gate need not run again).
- Reword the place claims in `internal/landingshed/doc.go`, `internal/landingqueue/doc.go` and the batch gate header to match.

## 3. A run's own landing taken for an earlier run's

`ownLandingCommit` in `internal/landingshed/finalize_queue.go` rejects a landing commit
that the task's tip from before its merge-ins already holds.
When the task commits after a merge-in, the next merge-in keeps a tip that may hold the run's own landing.
The run's landing is then rejected, and the parent's head, possibly another run's commit, is reported in its place.

Report the run's own landing commit in that case too, with the smallest change that does it.
Provenance: merge-in-landing-old-commit, carried review finding `own-landing-rejected-as-earlier-run`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-23): Merge a moved parent and gate again before a landing fixer starts

Decision: When a landing gate fails and the parent branch has moved since the merge that was gated, Finalize merges the parent again and runs the gate again before it spawns or re-prompts a fixer. The fixer starts only when the gate still fails on a tree that holds the current parent. When the parent has not moved, the fixer starts as today. Bound the repeats so that a parent that keeps moving cannot keep a real failure from its fixer, and count them apart from the fixer's own attempts.

Rationale: Operator decision (2026-12-23), a yes to proposal 4 of docs/research/retro/retro-20261223-153109/report.md as part of this task, since it changes the same landing code. In scribe-skill-switch a landing fixer spent about 12 minutes on a fault that the parent branch had already fixed.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F5 (class decision, severity LOW, open in rounds 1)
  - fix-review-and-fixer-before-moved-parent-merge (class design, severity MEDIUM, open in rounds 1)
  - moved-parent-failing-fixer-change-leaves-fix-caps (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-11d43a -->
- Ruled by arbiter on 2026-12-23, on finding F5, at round 1 at Code-Bouncer of run landing-solo-paths-and-outage: Keep the code as it is: a landing queue that cannot be read ends the call in an error, since neither a batch nor a wait can be formed from it and the queue upkeep just before already ends the call on the same read.
<!-- /lym:ruling arbiter-r1-11d43a -->
