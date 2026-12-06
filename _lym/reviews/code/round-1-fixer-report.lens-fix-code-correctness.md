```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I ran each changed branch by hand and none gave a wrong result.

- **`releasedRunSettings` with a status:** `parentOf` calls `hubgeom.ParentOf(prime, slug)`.
  - With no origin record, `ReadOriginFor` returns "not found". `lymcwd.NamedWorktree` builds a location without needing the pair to exist and spawns no git, so a running task with no pair falls back to `boardengine.ParentBeam`.
  - With an origin record, the recorded parent worktree is compared with `beam`, and `""` means the prime, which matches `beam == ""`.
  - A `ParentOf` error returns `task "x": ...`. `roleRequests` then turns every request on, as the doc comment says.
- **`releasedRunSettings` with a nil status:** the board's `ParentBeam` decides without calling `parentOf`, so a queued task never reaches git.
- **`roleRequests` local layer:** an empty, non-nil `Local` makes `readLayer` return `ErrNotExist` for every module, so the local layer is absent for all of them, as intended. `board.default_recipe` loses its local layer too, which fits since a pair never inherits it.
- **Callers:** `releasedRunSettings` has two call sites, `releasedRunSettingsAt` and the test, and both pass the new fifth argument. Removing `statusAbandoned` leaves no dangling reference, and `boardengine.StatusAbandoned` is declared in `draft.go` for both uses.
- **Tests:** the `AbandonedTask` row failed when I removed the abandoned check from `mayStillSendMail`, as the fixer's red-check showed. No row exercises the origin-record path of F3, since the test's `parentOf` is `ParentBeam`. That is a missing test for one case and not a finding under the rubric.

I made one further tool call: a grep of `NamedWorktree` in `internal/lymcwd/lymcwd.go`, to confirm it is safe for a task with no pair yet. My context did not hold that function. I created no throwaway repositories.
