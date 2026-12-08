```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I list what reads or describes it and whether the diff covers it.

**Per change, the set found:**

1. **`hubgeom.ParentOfRecorded` added, with `ParentOf` delegating to it.**
   - `ParentOf` callers (fabriccli, beamcli, orchcli, pairteardown, loomcli and others): covered, since they get the same answer as before.
   - `DobbyParents.Of`: now calls `ParentOfRecorded`, and dobbydeps hands it to `owners.Effective` and `AdoptSubject` at `internal/beamcli/dobbydeps.go:450,505,559`.
   - `pattern/PATTERN-owner-machine.md:46` and `:96`: not covered (finding 1).
   - `internal/hubgeom/parentof_integration_test.go`: still covers `ParentOf`.
2. **`DobbyParents` gains a board-decided cache and `ForgetBoardAnswers`.**
   - The dobby's one shared cache (`dobbydeps.go:443`) is forgotten at `TickStarts` (`:485`): covered.
   - The `TickStarts` seam doc (`internal/dobbyengine/loop.go:109`) is generic: covered.
   - The short-lived readers (`HubRunSlugs`, `NewDobbyViewReader`, overview, `ownerarchive`) never forget, as before: no change forced.
3. **`sheddriver.DriveLock.RefusalExit`, which `DriveVerb` returns.**
   - `internal/sheddriver/doc.go` is updated.
   - The loom drive lock (`internal/loomcli/drivewiring.go:78`) leaves it unset and still exits 1: covered.
   - `TestDriveVerb` has a new row: covered.
   - No pattern background names `DriveLock`.
4. **Batten's refusal now exits `PassExitDriverLive` (82).**
   - `passExited` is covered.
   - `firstPassExited` (`internal/dobbyengine/starts.go:731-745`) has no 82 case. A claimed first pass goes to `passExited`. An unclaimed one becomes a refused start, as exit 1 did before. That correctness question is outside this lens.
   - The dobbyengine doc is updated, and its line 659 list (exits that owe the catch-up) rightly omits 82.
   - `TestRunCmd_HeldRunLockRefusesNamingTheLockPath` is updated.
   - `docs/overview.md:489` says exit code 1 for failures. That describes the JSON envelope in general, so it is not made stale.
   - No stencil or `contracts/` text names the batten refusal's exit code.
5. **The run watch's `driverSettles` check.**
   - The dobbyengine doc.go run-watch bullet is updated.
   - `contracts/orchrole/orch-role.md:147` is not affected, because it says nothing about when a stop is told.
   - `docs/overview.md:955` is not covered (finding 2).
6. **Commit messages.** The three behaviour commits carry `Root-Cause:` trailers, each naming the defect its diff removes. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed: the held-lock test's exit check is tightened per row, not loosened. No declared PATTERN changes are rendered in the directive, so there is nothing to check landed.

**Findings:**

1. **BLOCKING · consistency** · `internal/hubgeom/parentof.go:54`, `internal/battencli/dobbyreads.go:71`
   - The owner readers' parent no longer comes through hubgeom's one `ParentOf`.
   - `pattern/PATTERN-owner-machine.md:46` says "The parent comes through `hubgeom.ParentOf` alone, the one resolver every owner reader is handed", and `:96` says "only `ParentBeam` and hubgeom's one `ParentOf`".
   - The diff exports a second resolver, `ParentOfRecorded`. `DobbyParents.Of` now resolves through it, and `owners.Effective` and `AdoptSubject` receive it in `internal/beamcli/dobbydeps.go:450,505,559`.
   - The resolution logic is still one body, but by the rule's declared text the owner readers now take their parent from a resolver other than `ParentOf`.
   - Fix: let the one `ParentOf` carry the recorded flag, or keep `ParentOfRecorded` unexported and reached only through `ParentOf`. Otherwise the pattern text has to change, which no declared change licenses.
2. **LOW · consistency** · `docs/overview.md:955`
   - The doc says the dobby sends `[run watch]` lines "one per stop … a stop told only once the run's arbiter no longer holds it".
   - The diff adds a second hold: a batten stop is told only once batten's driver lock is free, unless a pause or cancel covers it (`internal/dobbyengine/runwatch.go:301`).
   - Fix: add the live-driver hold to that sentence.

Tool calls:
1. Grep for docs, stencils and code that name the pass exit codes, the batten refusal text and the run watch. The manifest held no doc or stencil readers.
2. Grep of orch-role.md, overview.md and the pattern backgrounds for the run watch, exit codes, the driver lock and `ParentOf`. I needed the exact lines of the docs that call 1 found.
3. Read of the `PATTERN-owner-machine.md` resolver rule, the orch-role run-watch contract and the pattern lines on `run_watch`. These hold the declared rule text, which the manifest lacked.
4. Grep of the `TickStarts` seam doc and its users, to check whether the seam's doc names what it forgets.

No throwaway repositories were created.
