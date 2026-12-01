```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, output or behaviour the diff changes, I checked its callers, tests, docs and rule documents, and looked for any the diff leaves wrong.

**Per change, the set found and whether it is covered**

- **`dobbyengine.Deps.Watch` signature (new `changed` result):** callers are `beamcli/dobbydeps.go:417`, `dobbyengine/loop.go:342`, `loop_test.go:263,302` and `loop_worktreegone_test.go:56`. All are updated.
  - The `Deps.Watch` doc (`loop.go:64-66`) is updated for `changed`. The new `WatchChanges.All` doc and the `dobbyengine/doc.go` paragraph list `board.json`, the pause records and the runs directory as the changes that touch every run. Neither lists the hibernate request directory, though `dobbyWatchDirs` gives it no slug and so it sets `All`. **Not covered** (finding 2).
- **`dobbyengine.Deps.RunsOf` (new seam):** its one producer, `beamcli/dobbydeps.go:454`, is wired, and its one consumer, `passes.go` `listRuns`, uses it. `passes_test.go` sets it in its harness. Covered.
- **`openDobbyWatch` / `dobbyWatchDirs` return shapes (`map[string]watchedDir`, three funcs):** callers are `dobbydeps.go:418`, `dobbywatch_test.go:21` and `dobbypairanchor_test.go:111,137`. All are updated. Covered.
- **`battenRunsWhere` (new `slugs` parameter):** callers are `dobbyParentRuns`, `HubSlots` and `DobbyRunsOf`, all in `dobbyreads.go`. All are updated. Covered.
- **`battencli.DobbyRuns` (now delegates to `DobbyRunsOf` and reads through `RunListing`):** callers are `beamcli/ownerarchive.go:33`, `dobbydeps.go:448`, `dobbyreads.go:801` (`DobbyViewReader`), `beamcli/dobbypairanchor_test.go` and `battencli/dobbyruns_integration_test.go`. The signature is unchanged, so no caller needs an edit.
  - The `battencli/cli.go:106` package doc names `DobbyRuns`, `DobbyLandings` and `DobbyTasks` as reading over `DobbyParents`. Leaving out `DobbyRunsOf` is incomplete but not false. No finding.
- **`pairteardown.RunListing` (new):** its production caller is `dobbyreads.go:326`; its test is `runread_integration_test.go`. `pairteardown/doc.go` is updated. `ReadRun`'s other callers (`overview.go:241`, `cancelcmd.go:325`, `catchup.go:253`, `arm.go:678`) are unchanged and need nothing. Covered.
- **The dobby tick's narrowed listing behaviour:** `dobbyengine/doc.go` is updated. `pattern/PATTERN-daemon-wakeups.md:18-20` describes only the wake sources and timer, which this diff does not change. `docs/overview.md:886` describes what the dobby drives, not how often it reads. Nothing is left stale.
- **The `callEnv` change in the gatecli farm tests:** it is local to the file and has no other callers. The repository rule `PATTERN-code-conventions` "Named constants" applies to the new `"LYM_"` literal. **Not covered** (finding 1).
- **Commit messages of the range:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is required: the goal asks for a speed-up, not a bug fix, and no check at the review base is loosened. The `awaitState` and output-printing edits tighten or add. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to land.
- **Stencils:** none touched.

**Findings**

1. **BLOCKING · design · `internal/gatecli/farmrun_integration_linux_test.go:235`.** The new `const lymVariablePrefix = "LYM_"` repeats a name the repository already declares as `reservedPrefix = "LYM_"` at `internal/envconfig/config.go:34`.
   - `PATTERN-code-conventions` "Named constants" requires one named constant, declared once and referenced everywhere, never a repeated literal (`pattern/PATTERN-code-conventions.md`, Named constants rule).
   - Fix: export envconfig's prefix, or add an accessor for it, and reference it from the test instead of declaring a second constant.
2. **NIT · consistency · `internal/dobbyengine/loop.go` (`WatchChanges.All` doc) and `internal/dobbyengine/doc.go:53-55`.** Both list the changes that touch every run as `board.json`, the pause records and the runs directory.
   - A write to the hibernate request's directory sets `All` too, because `dobbyWatchDirs` gives it an empty slug (`internal/beamcli/dobbywatch.go`, `dirs[filepath.Dir(hibernateRequestPath)] = watchedDir{names: ...}`, no slug).
   - Fix: name the hibernate request in both, or word them as "a directory that names no run".

Tool calls:
1. Grepped the `Deps.Watch`, `openDobbyWatch`, `dobbyWatchDirs` and `RunsOf` users, the docs naming the dobby watch, and the `battencli/cli.go` package doc. My context lacked every implementer of the changed signatures and the docs that describe them.
2. Grepped `pattern/PATTERN-daemon-wakeups.md` and `docs/overview.md` for dobby tick and watch wording, and read the `Deps.Watch` doc lines in `loop.go`. These rule documents and docs could describe the changed behaviour.
3. Read the dobby section of `pattern/PATTERN-daemon-wakeups.md` and its `PATTERN.md` index line, to confirm it does not describe the per-tick listing the diff changes.
