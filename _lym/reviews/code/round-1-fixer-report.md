---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (`00e8f4b41`): added `orch-usage-limit-lost-on-save` to the fixed faults in the preamble `outcome` of `docs/research/bug-hunt-sessions.md` and in the bug-hunt-sessions `Outcome:` line of `docs/research/README.md`.
  The two lines still match word for word, keep `status: open` and keep the closing clause.
  The research preamble test passed through the gate (`lym gate test ./cmd/lym -- -run Research`: 20 passed, 0 failed).
- F2 (`f4fd12f71`): replaced the comment at `internal/orchengine/watcher.go:360` with the review's text.
  `go vet ./internal/orchengine` and `lym loom lint-comments` passed.

No test was added or changed, so nothing needed a red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
