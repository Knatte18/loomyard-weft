---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1: `docs/research/area-trial-lyt-steps-4-7.md` preamble outcome and its `docs/research/README.md` index entry each gained the clause that a hub-wide config write commits and leaves the push to the board's background pusher, before the closing "nothing has yet acted on the other findings."; `status: open` kept.
  Commits `a73bd79e4` and a follow-up that splits the clause over two lines per the line-break rule.
- F2: `assertBoardCommitUnpushed` in `internal/configcli/configcli_integration_test.go` now calls `t.Fatalf` naming the Bolt checkout when `@{u}` does not resolve, and its doc comment's last sentence is dropped.
  The unverified premise holds: `internal/hubforge/template_test.go:151` asserts `@{upstream}` resolves on the copied board.
  Commit `495290a84`.
- Gate: `lym gate test --guards ./internal/configcli` passed (tier0, vet, guards of tier0 and tier1); `lym loom lint-comments` was clean.
- Red-check of F2: not done.
  The changed assertion fires only when the fixture loses its upstream, and breaking the fixture to show it was not attempted.
  The gate's report did not name the integration test as run.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the new clause exceeded 120 characters on one line in both docs; fixed by splitting it after "pusher,".
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
