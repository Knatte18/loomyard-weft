```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code through the fix-code-correctness lens.

**Findings**

1. **LOW** — `internal/hubboard/runpaths.go`, `warnRunPathsUnread`, and `expectedPathsReader` in `internal/beamcli/dobbytriage.go`.
   - The triage read now runs on every dobby tick and logs a warning on each failed read, with no per-episode dedupe.
   - The same file's `reads *logger.EpisodeSet` exists to dedupe exactly this kind of repeated failure.
   - Example: a started run whose pair has lost its origin record gets one `logger.Warn` per tick, for as long as it stays broken.
   - Evidence: the call chain is `readTriageNotes`, then `triageNotes`, then `expectedPathsReader`, then `RunPathsReader`.
   - The review asked only for a `logger.Warn`, so this is a note on noise, not a wrong result.

2. **LOW** — `expectedPathsReader` in `internal/beamcli/dobbytriage.go`.
   - The cache lives for one `triageNotes` call.
   - Each tick therefore repeats a git merge-base and changed-paths read, and a plan parse, for every started run.
   - It matches how `Board.expectedPaths` caches per call, so this is cost, not a defect.

**Traced with concrete inputs; no defect found**

- **`CardTargetPaths`:**
  - The input was `Edit [internal/a/a.go, internal/b, internal/a/a.go]` plus `Rename Old=internal/c/old.go, New=internal/c/new.go`, plus a `Uses` entry.
  - `refUnit` returns each path as written, and `path.Clean` plus `slices.Contains` removes the duplicate. Rename adds only the New side, and `Uses` is never read.
  - The result is `[internal/a/a.go internal/b internal/c/new.go]`, which the test pins.
  - A Go package glyph maps to its directory through `GoPackageDir`, and a file unit stays the file.
  - An empty or unmappable ref is skipped.
  - `planTargetPaths` drops `.`, so a root target cannot make every pair overlap.
- **Red-check:**
  - `TestCardTargetPaths` fails when `add(p.New)` is changed to `add(p.Old)`.
  - A dropped dedupe or a `Uses` leak would also fail its equality check.
  - The `release_test.go` assertions fail when `offerLine` is changed to `shares`.
  - The negative `blocked overlaps` check now matches the new wording, so it can fail.
- **`RunPathsReader` failure paths:**
  - A missing worktree is silent and returns nil.
  - Any other `os.Stat` error, and `ResolveWorktree` failing, each warn once and return nil.
  - `ReadOriginFor` failing warns, and not found is silent.
  - `Open`, `MergeBase`, `HeadSHA` and `ChangedPaths` failing each warn and return nil.
  - Every path returns nil, so the callers' fallback to touches holds.
  - A nil `location` returns a nil reader, and both `expectedPathsReader` and `cfg.RunPaths` guard for nil.
- **`triageNotes`:**
  - Notes still use `task.Touches`.
  - A started `other` uses its run paths when any were read, and its touches otherwise. This matches `Board.expectedPaths`.
- **Compile and callers:**
  - `triageguard` uses `field`, which is in scope in the `for _, field := range changedFields` loop.
  - `boardcli/cli.go` calls `hubboard.RunPathsReader`, and no other caller of the removed functions remains.
  - The vet and gate runs passed.

**Tool calls:** I made none. My context already held every changed file and the gate and red-check results. I created no throwaway repositories.
