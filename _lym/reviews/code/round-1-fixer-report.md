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

- F1, F2 — commit `c7cbcbf2b`: `refRemovesDir` in `internal/planparser/targetdirs.go` now returns `path.Dir(scope) == dir || scope == dir || strings.HasPrefix(dir, scope+"/")`, so a removed ref of any shape also accounts for its parent directory.
  Its doc lines are rewritten as the review proposed.
  The commit carries the `Root-Cause:` trailer F2 asks for, as a new commit.
  No test row added, as the review directs; no test was added or changed, so no red-check applies.
- F3 — commit `8bad8e404`: `internal/gatecli/doc.go:230` now says a named card numbered after it removes the path.
- Gate: `lym gate test --guards ./internal/planparser ./internal/gatecli` passed (tier0, vet, guard, tier1 guard), and `lym loom lint-comments --base HEAD` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
