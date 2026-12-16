---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, `internal/beamcli/orchview.go#beamOrchDown`, commit `c93097ac4`: the function reads the origin record with `fabricengine.ReadOriginFor(prime, slug)` first and returns `(false, nil)` when no record exists or the pair lacks the beam mark.
  Only then does it call `lymcwd.ResolveWorktree` and `orchcli.OrchLive`.
  The review's unverified fact holds: `ReadOriginFor` goes through `lymcwd.NamedWorktree`, which needs no `.lym-anchor` and falls back to anchor `.`, so a half-made pair reads as not found.
  No test row was added: the review asked for none, and the fake has no seam for this state.
- F2, `internal/beamcli/deps.go:97`, commit `e6d230867`: the doc comment opens with `resolveBeamAccount resolves afresh` again.
- F3, `_lym/landing/summary.md`: the `**Blast radius:**` value is `cli`.
  `lym loom validate-description` returns `ok: true`.
  The file lives under `_lym`, which the repository does not track, so the edit has no commit.

Gate: `lym gate test --guards ./internal/beamcli` passed (tier0 309 passed, 0 failed; guards 314 passed; tier1 guards 5 passed).
`lym loom lint-comments` reported `ok: true`.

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
