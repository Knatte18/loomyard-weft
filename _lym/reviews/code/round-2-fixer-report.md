---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/gatecli/doc.go` went from 1010 to 999 lines, under the 1000-line cap, with no ratchet entry.
  The python red-first paragraph is cut to the reviewer's shape.
  The three unjudged-exit lines are dropped, and the exit-code bullet now ends `or one ran in no tier`.
  Two commits: `7757b4048` and `5d5382a6a`.
- `lym loom lint-comments` passes and `go vet ./internal/gatecli` is clean.
- No test was added or changed, so no red-check applies.
- F2 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Self-check

- fix-code-correctness: returned no findings.
- fix-consistency, LOW, exit bullet drops the cause of an unjudged exit: not changed; the bullet has no room within the line limit and the cap, and "cannot be run" covers it.
- fix-consistency, LOW, test-side definition and parametrized case dropped: fixed for the test-side definition (line 692 now names test files, `conftest.py` and files under a test directory); the parametrized case is stated in `redfirstpython.go`'s doc comments.
- fix-affected-set: returned no findings; `tierrun.go` is already in the ratchet.
- fix-proposal, MEDIUM, the skip bound contradicted the python paragraph: fixed; the bound is scoped to the go and dotnet scopers.
- fix-proposal, LOW, test-side term undefined: fixed, same change as above.
- fix-proposal, LOW, bullet blurs the unjudged conditions: not changed, same reason as the first consistency finding.
- fix-proposal, LOW, Bound line lost the `pythonpath` and flat-layout cases: fixed; the line names both.

## Disputed

None.

## Deferred

None.

## Rulings

None.
