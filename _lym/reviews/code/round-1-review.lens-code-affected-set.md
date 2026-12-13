```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set review found one LOW finding. Every other member of the affected set is covered.

**Per change, the affected set and whether the diff covers it**

1. **quarry bumped from v0.6.0 to v0.7.0 (`go.mod`, `go.sum`).**
   - `go.sum` is updated.
   - The one other file that pins a quarry version is `docs/research/quarry/tsa-quarry-2026-10-24/report.md`. It is a measurement report, so it is exempt.
   - Within lym, nothing but `planglyph.openRepo` calls `quarry.Open`. The `quarrycli`, `loomshed`, `batcher`, `failuretrace` and `planparser` packages import quarry for its types only.
   - Covered.
2. **`openRepo` now passes `quarry.WithGitRunner(runQuarryGit)` (`internal/planglyph/repo.go`).**
   - The signature is unchanged, so the callers need no edit: `drift.go:224`, `deleteorder.go:193`, `resign.go:300`, `donecheck.go:139`, `planglyph.go:313`, `plangate.go:33`, `delta.go:34`, and the uses in `repo.go` at 97, 108, 164, 176 and 193.
   - Only `DeltaGit` and `EncloseAt` run git, as `quarry/repo.go` in v0.7.0 shows.
   - The external callers propagate errors unchanged. `failuretrace/trace.go:49` says it returns an error when a call through Enclose, Resolve or Delta fails, and that still holds.
   - `planglyph` already imported `gitexec` through `delta.go`, so no boundary pin changes.
   - Covered.
3. **`Delta` comment rewritten (`internal/planglyph/delta.go`).**
   - The file header, which describes the spawn as a real OS-process git spawn, still holds.
   - `runplan/postbatch.go:362-366` says the floor error stops the batch. That still holds, because `Delta` keeps its `CheckFloor` call.
   - The `Delta` interface doc at `planindex/planindex.go:117-119` is unchanged and still accurate.
   - Covered.
4. **Bound line removed and `CheckFloor` sentence reworded (`internal/gitexec/doc.go`).**
   - `pattern/PATTERN-gitrepo-client-boundary.md:3,68` states that every git child takes the overrides and the freeze. It names no quarry exception, so it now matches the code.
   - `CheckFloor`'s own doc comment at `internal/gitexec/gitexec.go:236` was not updated. This is the finding below.
5. **Package docs (`internal/planglyph/doc.go`, `docs/overview.md:981`).**
   - The quarry entry in `docs/overview.md:1301-1312` makes no claim about git.
   - Covered.
6. **New subtest in `TestRealGitDelta`.**
   - It adds a scenario and removes no existing assertion, so no check is loosened.
   - Covered.
7. **Commit message, rule documents and stencils.**
   - `cbe1830b3` carries no `Pattern-Departure:` trailer and needs none: no PATTERN entry forbids the decision record's way.
   - No PATTERN changes are declared, so none are missing.
   - No stencil changed.
   - Covered.

**Findings**

- **LOW, consistency, `internal/gitexec/gitexec.go:236`.** `CheckFloor`'s doc comment is now stale. It still reads "It is exported so a git spawn outside the exec core checks too." The diff reworded the same sentence in `internal/gitexec/doc.go:13` to "a caller whose own error path would hide the floor error". The only caller, `Delta` (`internal/planglyph/delta.go:39`), no longer spawns git outside the exec core, since every quarry git call now goes through `gitexec.Run` (`internal/planglyph/repo.go:58-61`).
  - Fix: reword the function's doc comment to match the new `doc.go` sentence. It should say `CheckFloor` serves a caller whose own error path would hide the floor error.

**Note outside this lens:** commit `cbe1830b3` carries no `Root-Cause:` trailer. It is for the handler to judge whether closing the unfrozen-git gap counts as a bug fix under the rubric's "Root cause of a bug fix" bullet.

**Tool calls**
1. Searched for pinned quarry versions and stale exec-core wording across Go and markdown files. My context lacked any repository-wide search for that wording.
2. Read the boundary-test references, the gitexec tests' mentions of quarry and the `planindex` `Delta` interface docs. My context lacked the interface doc and the boundary pins.
3. Read failuretrace's documented handling of Enclose errors and the `gitrepoboundary_test` pins for `planglyph`. Neither was in the manifest.

I created no throwaway repository.
