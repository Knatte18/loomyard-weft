```yaml
lens: code-scope
outcome: reported
```

I reviewed through the code-scope lens: I traced each change in the diff to the goal points of the decision record.

**Decisions.** The decision record is the only answer key. Its `## Goal` takes D2, D3, D6 and D7 whole, and the record has no `Added after Discussion` entries.
- **G1 (D3):** `lymdirs` constants name the hub friction directory, its `runs/<slug>/` subdirectories and the lock. Built by C1.
- **G2 (D2):** a `friction` function copies notes. It removes leftover temp files, writes under a temp name and renames, reports through a callback, and exports the temp-name test. Built by C2.
- **G3 (D2):** `Land.Call` runs the hand-off before `acquireLandLock`, only when `loom.friction.model` is set. The wait uses a doubling poll with a pause check and gives up after 10 minutes with a warning. A failed copy only warns. Built by C3.
- **G4 (D2):** a per-row mark, listed in `runMarkerSuffixes`. Built by C4.
- **G5 (D2):** `battencli` wires the seam on `LandDeps` with `LoomFrictionDir` and the hub path. Built by C5.
- **G6 (D6):** a `Close-Window` row in `batten-recipe.yaml` and `names.go`. Built by C6.
- **G7 (D6):** the keys `batten.close_window` and `batten.close_window_command` in `ConfigSpec` and `template.yaml`, read from the template and board default layers only. Built by C7.
- **G8 (D6):** `lym reed detach` over a `reedengine` detach, with no session end and no server lock. Built by C8.
- **G9 (D6):** `detach-client` joins `optionalSubcommands`. Built by C9.
- **G10 (D6):** a window-closed predicate beside `pastOpenWindow` in `arm.go`, read by `reopenWindow`. Built by C10, but in `window.go` (F3).
- **G11 (D7):** no `Close-IDE` row and no run place change, stated in the docs. Partly built by C11: the docs never state the run-place part (F2).
- **G12:** the `termwindow` claim is reworded to what the tmux-tier test records. Built by C12 and C13.
- **Delivers:** `battenshed/doc.go`, the `lym batten run` help and `docs/overview.md` describe `Close-Window`, the hand-off and why no `Close-IDE` row exists. Built by C11, but the `lym batten run` help leaves out the `Close-IDE` reason (F1).

**Changes and what they trace to.**
- **C1:** `lymdirs/dirs.go` constants and the `lymdirs/doc.go` line. G1; the doc line is forced.
- **C2:** `friction/copy.go`, `copy_test.go` and `friction/doc.go`. G2; the doc and tests are forced.
- **C3:** `battenshed/land.go` `Call` and the `acquirePolled` refactor of `acquireLandLock`; `landfriction.go` `handOffFriction`; `landfriction_test.go`; the `land.go` and `doc.go` comments. G3. The refactor reuses the land lock's poll, as D2 asks.
- **C4:** `frictionHandedFileSuffix` and its entry in `rownotice.go`. G4.
- **C5:** `battencli/land.go` `frictionHandOff` and `tryWriteLock`. G5; the `tryWriteLock` extraction is forced by the second lock.
- **C6:** the recipe yaml row, its comment, `NameCloseWindow`, `recipe_test.go` and `coverage_guard_test.go`. G6; the tests are forced.
- **C7:** `battenshed/config.go`, `template.yaml`, `config_test.go` and `configreg_test.go`. G7; the tests are forced.
- **C8:** `reedcli/detach.go`, the `cli.go` registration and pre-run skip, `reedcli/doc.go`, and `reedengine` `DetachClients` with its file header. G8.
- **C9:** `reedengine/probe.go`. G9.
- **C10:** `battencli/window.go`, which moves `reopenWindow` and `pastOpenWindow` out of `arm.go`; the `battenSwitch` helper; `windowClosed`; `reopen_window_test.go`; and the lowered `arm.go` entry in the `filelength_test.go` ratchet. G10; the move and the ratchet change are forced by `PATTERN-file-length` (F3).
- **C11:** the `battencli/cli.go` help, the `frictionModelName` helper in `keynames.go`, the `docs/overview.md` batten section, and the `drive.go` arbiter recipe text. The Delivers line and G11; `keynames.go` and `drive.go` are forced.
- **C12:** `termwindow.go` `OpenAttach` doc. G12.
- **C13:** `attach_integration_test.go`, which detaches its client and reorders the clients that follow. Forced by G8 and G12 (the tmux-tier acceptance criterion).
- **C14:** the `cancel.go` past-Run-Shed check, `pairteardown` `followup.go`, `runread.go` and `runread_test.go`, the overview stage number in `overview_test.go` and `docs/overview.md`, and the `wire.go` comment. Forced by the new row (G6).
- **C15:** the `envkit` `FullEnv` fill and `nilLegal` entry, the `lym:seam` markers and the `intentionallyNil` entries in `loomcli` and `battencli`, and the Close-Window step added to `lifecycle_integration_test.go`. Forced by C3, C5 and C6.
- **C16:** `pattern/PATTERN-lym-files.md` (adds the hub friction directory to the cache list) and `pattern/PATTERN-run-records.md` (names `CopyNotes` as the writer of copies). Forced, because they are rule documents the new cache and the new copy writer make stale.

No change is unrequested scope.

**Findings.**

1. **F1 — MEDIUM, `scope`, `internal/battencli/cli.go:394-403` (the `lym batten run` help).** The help describes `Close-Window` and `Land`'s hand-off but never says why no `Close-IDE` row exists. The Goal's Delivers line and the acceptance criterion both require it. The help points to the package doc instead. Evidence: the diff piece `004-internal-battencli.diff` lines 113-119, and a grep for `Close-IDE` that matches only `docs/overview.md:2064`, not `cli.go`. Fix: add one sentence saying that no `Close-IDE` row exists because VS Code's command line has no way to close a window.

2. **F2 — LOW, `scope`, `docs/overview.md:2061-2066` and `internal/battenshed/doc.go:143-150`.** The Goal reads "D7: no Close-IDE row and no run place change, stated in the docs." The docs state the first half but nowhere say that the dobby's run place count is unchanged. Evidence: a grep for `run place` and `place count` over `cli.go`, `doc.go` and `overview.md` finds nothing; diff piece `003-docs.diff`. Fix: add one sentence to the batten section of `docs/overview.md` saying that a run's place is not held until its window closes.

3. **F3 — LOW, `consistency`, `internal/battencli/window.go:1-104` (commit `2086488c`).** The Goal places the window-closed predicate "beside `pastOpenWindow` in internal/battencli/arm.go". The diff moves `reopenWindow` and `pastOpenWindow` to a new `window.go` and puts the predicate there. The move is sound: `PATTERN-file-length`'s ratchet forbids growing `arm.go` (entry 1223, now 1157). But no commit carries a `Pattern-Departure:` trailer recording it; only the body of `2086488c` explains it. Evidence: the `git log` bodies of the range and diff piece `001-cmd-lym.diff` line 9. Fix: add a `Pattern-Departure: PATTERN-file-length` trailer to a new commit in the range, naming the move.

Tool calls: none.
