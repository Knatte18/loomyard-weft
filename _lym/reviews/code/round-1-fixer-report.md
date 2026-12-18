---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The proposed check required a zero Released stamp as well as draft status; the change tests draft status alone, since a task re-drafted after a release (internal/loomcli/wiring.go:295) keeps its Released stamp yet is held again and must still be named.
---

## Changes

- F1: added `"RaddleFile.Parked"` to `intentionallyNil` in `internal/battencli/wire_seams_test.go` (commit a83bdb68a).
- F2: the `Parked` closure in `internal/loomcli/raddlewiring.go` now names a slug only when `parks.Of` reports a park and the task's status is `boardengine.StatusDraft` (commit 8285987f0).
  `isDraft` is unexported, so the closure compares against the exported `StatusDraft`.
  Draft-only was chosen over draft plus zero `Released` as the disposition says.
- F2 follow-up: the `Parked` seam doc in `internal/loomshed/raddlefile.go` now says "the draft tasks among slugs" (own commit).
- No test added or changed; the review asked for none.
- Gate: `lym gate test --guards` over `internal/battencli` and `internal/loomcli` passed (tier0, vet, guards, tier1).
  `lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: the seam doc at `internal/loomshed/raddlefile.go:93` no longer matched the closure; fixed as proposed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
