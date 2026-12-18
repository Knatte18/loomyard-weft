## Goal

```markdown
## Seen

`docs/research/finalize-webster-gate-time.md` section 1:
a finalize call on Septim skips 32 tests that Neve runs, the Landlock, subordinate id mapping and toolchain tests,
about 195 s of Neve's package time.
Nothing runs them before a landing unless the call falls back to Neve.
Septim is not always reachable, so the gate cannot rely on either machine alone.

## What to build

When a finalize call ran on a farm peer, the landing also runs on the local machine the tests that call skipped for the peer's missing capabilities,
and the landing waits on both results.
The tests are chosen by the skip reason each test gives, never by a list kept by hand.
A call that already ran on the local machine runs nothing more.

## Measure

State the added cost per landing in processes and tests run, read from `lym gate report`, never in wall seconds.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - cost-measure-projected-not-read-from-report (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-03762e -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run farm-skipped-tests-run-local: Accept the log-derived figure as the Measure. The fixer rewrites the Cost section of the landing summary to state it as a projection from call 1797452787313008557-815929. It names what that projection says: 19 more top-level tests in four packages, and two more test binaries (internal/proc and internal/reedengine), each built, vetted and run. It quotes the \`lym gate report\` counts the section already cites (45,030 passed, 163 skipped). It says the report folds the local rerun into the farm record, so no post-change reading can show the rerun separately.
  Follow-up work outside the run, filed as the board note farm-skipped-tes-followup-03762e (Report the local rerun of farm-skipped tests apart from the farm record).
<!-- /lym:ruling arbiter-r1-03762e -->
