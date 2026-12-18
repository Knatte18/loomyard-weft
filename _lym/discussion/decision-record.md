## Goal

```markdown
## Seen

`TestTypingLag` (`docs/research/reed/typing-lag`) failed at every `-p` setting of the Neve tier2 bench
(`docs/research/neve-gate-parallelism-bench.md`):
the reed server's status-format lines hold no `#()` job, which the test expects.
The finalize gate key skips the test, so the failure shows on no landing.

## Idea

Decide from the code whether the status bar dropping its `#()` job is intended.
If it is, rewrite the test to measure typing lag against the status bar as it is now.
If it is not, restore the job.
Then remove the test from the finalize key's skip list, so it guards again.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: TestTypingLag is rewritten to the bar reed has had since 59ce71b62

Decision: The fix changes only TestTypingLag: it drops the #() job assertion and the reed_no_jobs case and adds finalize to its //lym:only marker. No production code changes, so the red-first check is not required.

Rationale: The entry's Idea says to rewrite the test when dropping the #() job is intended; 59ce71b62 dropped it by design and TestStatusFormats_RunNoJob pins that, so the rewritten test passes on the merge base too and no seam can show it fail.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - finalize-echo-bound-real-time (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-e4a4cd -->
- Ruled by parent on 2026-12-18, on finding F1: Option (b), with keysPerCase lowered to 60 rather than 80 so the package stays well under the 60 s budget: the fixer lowers keysPerCase in docs/research/reed/typing-lag/typinglag_linux_test.go and proves it with a tier 2 gate run of that one package. Why: gate speed comes first on this hub and the operator wants no test that allows long waits; a 100 s package is not exempted. New runs need not match the report's 200-key figures.
<!-- /lym:ruling parent-e4a4cd -->

<!-- lym:ruling parent-8cd38b -->
- Ruled by parent on 2026-12-18, on finding F2: Accept the 2 s per-key echo bound with its one-tenth miss allowance as it stands. Why: the study's p99 echo times were 90 to 900 ms at load 11 to 56, well under 2 s, and no measurement on the branch supports loosening it.
<!-- /lym:ruling parent-8cd38b -->

<!-- lym:ruling arbiter-r2-bfea16 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 2 at Code-Bouncer of run typing-lag-no-status-job: Accept the 2 s per-key echo bound with its one-tenth miss allowance at typinglag_linux_test.go:479 as it stands, as the parent's ruling parent-8cd38b already decided; no change and no Loosened-Check trailer.
<!-- /lym:ruling arbiter-r2-bfea16 -->
