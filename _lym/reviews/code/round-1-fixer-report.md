---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The beam-only rule is now asserted by deleting the prime's two tags from the code origin between the two archives and requiring exactly the beam's tag after. The proposed second hub copy with its own r and v adds would add git processes to a change that cuts them and make the measured beamcli figure stale by far more than the one `git tag -d` call this costs."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause credited the loomcli and leftover-test figures to work they did not get, as the self-check found. The clause now names each package's own change, marks loomcli as outside the study, and says the beamcli after figure predates the added `git tag -d` call."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence says the beamcli figure holds on the final commit, which the F1 fix makes false by one git call. The line says the figure was taken before 578ad1e5b and before that call."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed sentence says the pairs are built once per test binary for each copying test, which misstates the sharing. The comment now says every copying test shares the one build per test binary."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Two of the proposed comment texts failed the comment lint (line length and a wrapped break), so they are split into two sentences with the same content."
---

# Fixer report, code review round 1

## What changed

- F1, `internal/beamcli/ownerarchive_integration_test.go`: the test deletes the prime's tags from the code origin, then asserts the beam's archive leaves exactly its own tag.
  The comment states why.
  Red check: with `archiveOwnerTips` also adding the prime's `root` pair to a beam's archive, the test ran and failed at line 75,
  reporting `archive-owner/root/…` beside the `b` tag.
  The break was restored, and `ownerarchive.go` has no diff.
- F2, `docs/research/test-git-call-sources.md` and `docs/research/README.md`: the outcome records this change.
- F4, `_lym/landing/summary.md`: 17 pairs, confirmed against the base tests.
- F5, `_lym/landing/summary.md`: the timing sentence is corrected.
  The line on how the beam's archive is checked follows the F1 change.
- F6, `internal/beamcli/dobbyruns_test.go` (renamed from `dobbypairanchor_test.go`): the doc comment and file header.
  `docs/research/no-fake-other-modules/loom-landing.md` named the old file and now names the new one.
- F7, `internal/loomcli/finalize_queue_integration_test.go`: the queue hub comment lists no consumers.
- F8, `internal/loomcli`: one `newRunsFixture` with no registration parameter.
- F9, `internal/pairteardown`: the fixture comments.

Verification: `lym gate test --guards` over `internal/beamcli`, `internal/loomcli` and `internal/pairteardown` passed,
and `--tier tier1` over the same packages passed (2774 passed, 0 failed, 7 skipped).
The last study edit passed `lym gate test --guards` with the diff scope.
`lym loom validate-description` and `lym loom lint-comments` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the study clause names no loomcli change: fixed, merged with the next line's first finding.
- fix-proposal, MEDIUM, the study clause credits work to packages that did not get it: fixed.
- fix-proposal, LOW, the study's beamcli after figure is not for the tree that lands: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
