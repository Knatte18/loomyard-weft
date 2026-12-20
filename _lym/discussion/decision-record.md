## Goal

```markdown
## Seen

On 2026-12-19, test-fold-hubreconcile and land-notice-missing-on-landing joined the landing queue of `main` together at 22:20.
Their batch landing gate ended `failed` for both, with no test failing in it:
the farm refused the hub build during the deploy gap after the landing of 3b0b54f7f.
Each run then dropped out of the queue, and its Finalize ran its own landing gate again from scratch:
`lym gate test --gate finalize --host local`, a full tier2 on this machine.
Each landing of another run before them had already forced a rebase and a fresh landing gate.

## Idea

- A run that reaches Finalize holds its place in the landing queue until it lands or a test of its own fails.
  A batch gate that ends without a test failure, such as a farm refusal, keeps the batch and its gate mark,
  and the leader reruns the same batch gate on the farm, with no rebase and no new gate per run.
- A landing that moves `main` while runs wait in the queue takes the waiting runs into its batch,
  never lands ahead of them and leaves them to rebase and gate again.
- Finalize never falls back to `--host local` for its landing gate.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F12 (class design, severity BLOCKING, open in rounds 2)
  - F13 (class decision, severity BLOCKING, open in rounds 2)
  - bounded-rerun-halt-drops-run-from-batch (class decision, severity BLOCKING, open in rounds 2)
  - unnamed-solo-landings-ahead-of-waiting-runs (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-377eee -->
- Ruled by arbiter on 2026-12-20, on finding F5, at round 1 at Code-Bouncer of run landing-batch-keeps-place: Accept as exceptions to Goal point 2 the three paths that still land alone while live runs wait: a landing that takes or drops a pull request (mayLead, landsAtOnce and dropsBeamRecord in internal/landingshed/finalize_batch.go), a run whose fixer change this pass's pre-verify did not judge at the task head (decideLead), and a failed landing-queue read in othersQueued (internal/landingshed/finalize_queue.go). The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three, and builds no batching for them.
  Follow-up work outside the run, filed as the board note landing-batch-ke-followup-377eee (Batch the landings that still land ahead of waiting runs).
<!-- /lym:ruling arbiter-r1-377eee -->

<!-- lym:ruling parent-c75f9c -->
- Ruled by parent on 2026-12-20, on finding F13: Option (a): drop the chainGateReruns cap for batchGateNoFailingRun and keep gating the same chain under its gate mark with a backed-off wait until a call judges code or ctx ends, for the lone locked gate in gateStop too; the operator wants the lock held so no run rebases and gates again, and farm calls now wait for a deploy's release instead of being refused.
<!-- /lym:ruling parent-c75f9c -->

<!-- lym:ruling parent-206fde -->
- Ruled by parent on 2026-12-20, on finding F12: Take the finding's fix: a lock-free pre-verify whose gate fails with no failed run halts nothing, drops the pre-verify and waits for the lock unverified, with the TestFinalize_GateAndFixer row it names.
<!-- /lym:ruling parent-206fde -->
