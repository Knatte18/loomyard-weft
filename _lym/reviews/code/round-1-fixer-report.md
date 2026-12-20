---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (commit `b596794de`): `pattern/PATTERN-tent-git-writes.md`, the Held by list of The grants names `TestAgentPolicy_ATaskSessionInAHub`.
  A search for the five removed test names found no other reference.
  `lym gate test --guards` passed.
- **F2** (`_lym/landing/summary.md`): ran `lym gate test --tier tier2 --host farm ./internal/tenting` on `b596794de`; 125 tests passed on the farm.
  The package's tier 2 `latest` then read 133 processes and 131 git calls, so the After column keeps its values.
  The summary now names that call.
  The finding's unverified point, the tree behind the earlier 271 and 265, stays unestablished; the new call's figures replace them.
  The farm skipped `TestAgentPolicy_ATaskSessionInAHub`, and the same call ran that one test on this machine, where it passed.
- **F3** (`_lym/landing/summary.md`): dropped the "skipped at the same point before" clause and stated that `lym gate report` names no host for the baseline's counts.
  No lym verb showed that host.
- **F4** (`_lym/landing/summary.md`): deleted the sentence giving 138 processes and 136 git calls.

`lym loom validate-description` passed after the last edit of the summary.
No test was added or changed, so no red check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the F3 sentence states the unknown host without its consequence): fixed as proposed; the sentence now ends "so Before and After may not have run the same case."

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
