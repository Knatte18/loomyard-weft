---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## What I changed

- F1 (`6e2eed430`): `pattern/PATTERN-github-auth.md` now says the guard in `cmd/lym/ghguard_test.go` reads production files alone, so review holds a test to the import rule.
  The guard is unchanged.
  I confirmed the premise: the guard's walk takes the zero `Filter`, which is `Prod`.
- F2 (`814fea980`): the ended-review check in `TestListHubs` (`internal/viewcli/hubs_test.go`) also requires the halted run's item.
  Red-checked: with `|| !facts.AwaitsWord` removed from `readPullRequest`, the tier 1 run of `TestListHubs` failed at that check, which rendered the `pull request #7` item.
  With the filter restored, the same run passed.
- F3 (`dff6c17f3`): the `testkit/prkit` row of `docs/research/no-fake-other-modules/loom-landing.md` says `SeedRecord` and `RecordSeed` stay.
  The `prkit` row of the kit table in `docs/research/no-fake-other-modules.md` carried the same verdict, so it now says the record seed stays.
  The study's preamble and index entry are unchanged: its status is already `acted-on`, and its outcome still holds.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  The lens noted that `internal/testkit/ghrec` tests import `internal/pullrequest` while `ghrec` is not on the guard's import allowlist, which predates this fix.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
