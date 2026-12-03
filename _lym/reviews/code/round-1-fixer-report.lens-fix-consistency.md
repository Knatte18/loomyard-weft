```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens (change set against its surroundings) for the F1 and F3 commits in `internal/shedarbiter`.

No findings.

- **F1, the `call.go` change.** `extendDeadline`'s doc says "with writeMarker the in-flight marker too", and the new argument matches it. `marker.Deadline` is left stale on the strandless path only. The `switch` reads it only under `markerOwned`, so the stale value is never used.
- **F1, the code comment at `call.go:166`.** "A marker with no strand ... tells nothing the attempt record does not" still holds for ownership. It does not mention that the extension now rewrites such a marker's deadline, but that is not a contradiction.
- **F1, the test.** The new `TestCall_Rerun` row sits beside the owned-marker row and uses the same assertions.
- **F3, the `doc.go` change.** The new text matches `call.go`. A failed record of a strand the call stopped removes the marker (`call.go:342`), and a stop that fails leaves it standing (`call.go:340`, `call.go:409`). It agrees with `internal/loomcli/doc.go:156`, which says the hold lasts "while its in-flight marker stands before its deadline".
- **Twins.**
  - `internal/loomengine/arbiter.go:264` says the marker "exists while an arbiter of the run may be live". That is still true, and the type doc does not claim a strand is always set.
  - The tackler's `recordStartedTackler` is a separate record.
  - The notice hold gap (`arbiterInFlightFrom`) is F2, a `decision` finding the fixer correctly left alone.

Calls made:
1. `grep -rn "in-flight marker\|ArbiterMarker struct"` over the repo's Go and markdown files, excluding `_lym`, `.lym` and test files: looked for twin or stale descriptions of the marker; my context had none outside `shedarbiter`.
2. `Read` of `internal/loomengine/arbiter.go` lines 260-280: checked the `ArbiterMarker` doc against a strandless marker; my context lacked that file.

Throwaway repositories created: none.
