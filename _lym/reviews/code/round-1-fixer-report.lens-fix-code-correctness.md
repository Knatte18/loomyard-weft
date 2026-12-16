```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I traced `beamOrchDown` with these inputs:
- **Half-made pair (directory exists, `.lym-anchor` not written):**
  - `ReadOriginFor` calls `NamedWorktree`, which falls back to anchor `.` when none is recorded and needs neither the worktree nor its records sibling to exist.
  - It finds no origin record, so it returns `found=false`.
  - `beamOrchDown` returns `(false, nil)` and the `beam start` line is no longer named. This is the finding's premise, now resolved.
- **Marked beam with a live orch:** `ReadOriginFor` finds the record and `Beam` is true. `ResolveWorktree` succeeds, `OrchLive` returns true, and the result is `(false, nil)`.
- **Marked beam with its orch down:** the same path returns `(true, nil)`.
- **Failure of each call:**
  - `ReadOriginFor` errors on a record present with its `.weft` lock directory missing. The error is wrapped as "read the origin record", which still names `lym fabric reconcile`.
  - `ResolveWorktree` now runs only for a marked beam, so a failure there is a real error.
  - `OrchLive` errors are wrapped as before.
- **Callers:**
  - The signature `beamOrchDown(prime, slug) (bool, error)` is unchanged.
  - The `OrchDown` seam in `deps.go` and the `orchNextStep` caller are unaffected.
  - The gate (`--guards ./internal/beamcli`) passed.
- **Doc fix in `deps.go` (F2):** comment text only, no code effect.
- **Tests:** the fix adds no test, and the review asked for none.

Calls made:
1. Read `internal/fabricengine/origin.go` lines 77-97. My context cut off at line 79, and I needed the rest of `ReadOriginFor`'s return paths.

I created no throwaway repositories.
