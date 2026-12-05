Task: fix-consistency check of the F1 change set. One LOW finding.

**LOW, `internal/battencli/cli.go:109` (sibling of the new `battencli.MachineLandings` in `internal/battencli/dobbyreads.go:617`)**
- The comment reads "`DobbyRuns`, `DobbyLandings` and `DobbyTasks` read over a `DobbyParents` cache."
- `MachineLandings` is a new exported read over the same `DobbyParents` cache and the comment omits it.
- Evidence: `MachineLandings(prime, parents *DobbyParents, machines)` at `dobbyreads.go:617`.
- The comment is an enumerated consumer list, so the fixer may instead reword it to name the group.

Siblings checked and consistent: the `doc.go` build cache trim bullets, the `docs/overview.md` prime-dobby paragraph, the `Deps.MachineLandings` comment in `loop.go`, `State.CacheTrim`'s description, the `LandedSince` field comment, the `countLandings` doc and `markMachineLandings` doc, the trim-start reset keeping `SeenLandings`, and no other `CacheTrimState` literal or comparison.

Tool calls (1):
1. `grep` over `internal` and `docs` for landing-mark and `MachineLandings` references, to find twins outside the files already in context.

No throwaway repositories created.
