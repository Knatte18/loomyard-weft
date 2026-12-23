```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings.

Sets left unchecked: none for F1, F9 and F10 (searched in one call). F3, F5, F6, F7 and F8 were judged from context without a new search.

**LOW: F4 adds a way to fail that two docs leave out.**
- Changed text: `runSkippedHere` now also fails the tier when the local run passes but a moved test never ran in it.
- `internal/gatecli/farmdoc.go:401` still says "the tier fails when one of them fails or cannot run on this machine".
- `docs/gate-farm.md:810` still says "the tier fails when one of them fails or cannot run there".
- Only the docstring of `runSkippedHere` names the new case.

**LOW: "counts once" no longer holds under `-count`.**
- Changed text: `countLocalOutcomes` now counts every run of a test on the machine whose verdict is kept, so `-- -count=3` counts one test three times.
- The old claim remains at `internal/gatecli/farmdoc.go:400` ("fails the tier when it failed on either, and counts once").
- It also remains in the `withLocalRun` docstring, `internal/gatecli/farmskips.go` ("Each test counts once").
- It also remains in `_lym/landing/summary.md:18`.
- The accurate wording is that a test counts with the runs of one machine only.

F9: both lists the review named are updated, as is the keep-off list in `farmdoc.go`. The tmux-refusal sentences (`doc.go:195`, `run.go:425`) are still true.

F10: nothing reads or describes the `End` field any more.

F1: `farmdoc.go`, `gate-farm.md`, `summary.md` and the `expectedFarmSkips` docstring all state the held-test rule.

No throwaway repositories created.

Tool calls:
1. A `grep` over `docs`, `internal/gatecli`, `internal/gateslot` and the summary for the F1, F4, F5, F9 and F10 phrases, plus `docs/gate-farm.md` lines 801–815. My context held only parts of these files.
