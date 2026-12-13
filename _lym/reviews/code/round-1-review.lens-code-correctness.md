```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed functions and error paths through the code-correctness lens.

**Cases run, per function or branch**
- `runQuarryGit` (`internal/planglyph/repo.go`): correct for these three cases.
  - Success with empty stdout: returns an empty slice and nil, and quarry parses it.
  - Non-zero exit: `*GitError` comes back beside stdout, quarry drops the output, and the stderr text is kept.
  - Exec failure: the raw error is returned.
  - The cwd-as-root change is equivalent to `git -C root` for quarry's calls, and the `GIT_DIR`/`GIT_WORK_TREE` strip is harmless.
- `runQuarryGit` when a freeze refusal (`*FreezeRefusedError`, `gitexec.go:455`) hits a per-file `show rev:path` inside `DeltaGit`: not correct. quarry turns it into a `DeltaEntry.Refusal` and skips the entry (quarry `delta.go:149-165,214-218`). `Delta` returns success with that file's symbol changes missing. Finding 1.
- `openRepo` → `quarry.Open` with the runner: correct. `quarry.Open` runs no git (quarry `repo.go` Open), so no failure path is added there.
- `Delta`, git below the floor: correct. `CheckFloor` runs after `openRepo` and before `DeltaGit`, and its error comes back unwrapped. `postbatch.go:363-366` then stops the batch.
- `Delta`, freeze refusal on quarry's `rev-parse --show-toplevel` or `VerifyRevision`: misreported.
  - The refusal reads as `ErrNotARepository` or `*UnknownRevisionError` (quarry `gitsrc.go:42-44,84-86`), wrapped in `ErrQuarryUnavailable`.
  - A refusal on `ChangedPaths` or `UntrackedPaths` is formatted with `%v` (`delta.go:45`), so `errors.As` can no longer recover it.
  - `postbatch.go:355-366` treats it as a quarry outage. The scope guard degrades to a notice, and `BindHandles` reports bind-count-mismatch for every card that declared one, so a Create reads as not-done.
  - The floor error gets its own check for exactly this reason; the freeze refusal gets none. Finding 2.
- `EncloseAt`, git below the floor or a freeze refusal: misreported. Through the runner it reads as not-a-repository or unknown-revision inside `ErrQuarryUnavailable` (`repo.go:175-183`, quarry `enclose.go:152-160`). `EncloseAt` has no `CheckFloor` of its own. Part of finding 2.
- `delta.go` doc comment: correct as far as it goes. It says quarry drops a runner failure on the repository check, but it covers only the floor case, not the refusal (finding 2).
- New subtest in `TestRealGitDelta`: the logic looks sound but I could not run it, since a raw `go test` is refused.
  - `core.fsmonitor` gets overridden to false by `fixedOverrides` (`confine.go`).
  - The local-scope `filter.planted.clean` gets neutralised to "" by `repositoryOverrides`.
  - A modified, stat-dirty tracked file makes the working-tree diff refresh the index, which runs both programs under quarry's default runner. This matches the summary's claim of seeing `["clean" "fsmonitor"]` without the runner.

**Findings**

1. Severity MEDIUM, class `design`, at `internal/planglyph/repo.go:57-60` (`runQuarryGit`).
   - Summary: a freeze refusal on one of quarry's per-file blob reads is silently swallowed. `Delta` returns success with that file's changes left out, so the scope guard, binding and drift work on an incomplete delta with no error.
   - Evidence: quarry@v0.7.0 `quarry/delta.go:149-165` and `:214-218` (readRefusal: "the core skips the entry entirely rather than failing the call"); `internal/gitexec/gitexec.go:455` (the runner returns `*FreezeRefusedError`); `internal/gitexec/doc.go` (a refusal happens while a start holds a git lock, or when its hold of up to 10 s times out). No code under `internal/planglyph` or `internal/planindex` reads `Refusal`.
   - Before the change quarry's own exec could not be refused, so this failure mode is new.
   - Possible fix: have the runner opened per `openRepo` record any error that is not a `*GitError` (refusal, floor, exec). `Delta` and `EncloseAt` then return that error as an error even when quarry answered.
2. Severity MEDIUM, class `design`, at `internal/planglyph/delta.go:39-46` and `internal/planglyph/repo.go:175-183`.
   - Summary: a freeze refusal on quarry's top-level or revision check comes back as not-a-repository or unknown-revision inside `ErrQuarryUnavailable`. postbatch then degrades the scope guard and reports bind-count-mismatch or not-done cards instead of stopping on the refusal, as it does for the floor error. `EncloseAt` likewise reports git below the floor as not-a-repository.
   - Evidence: quarry@v0.7.0 `internal/gitsrc/gitsrc.go:42-44,84-86`; `internal/runplan/postbatch.go:355-366`; `internal/planglyph/delta.go:45` (the `%v` wrap loses the typed error).

No throwaway repository created.

Tool calls:
1. grep of `gitexec.go` for `FreezeRefusedError` construction and `GitError.Error`, and quarry `delta.go:60-110`: the context lacked how a refusal is returned and the flow inside `DeltaGit`.
2. grep of quarry `delta.go` for per-entry error handling and the git-layer calls: the context lacked how `ReadBlob` failures are treated.
3. `readRefusal` in quarry and lym's use of refused entries: needed to see whether a refusal reaches lym.
4. grep for `Refusal` in quarry `delta.go` and for `Refused`/`Refusals` under `internal/`: confirmed refused entries are skipped and lym does not read them.
