```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff's affected set, as the code-affected-set lens.

**Per change, the affected set and whether the diff covers it**

- **`proc.CapScope`, `capScopePlatform`, `startScopeOverBus`, `startScopeArgs` take a new `delegate` parameter.** Callers: `areaengine/capmemory_linux.go:60` (covered), `capProcessMemoryPlatform` and `startScopePlatform` in `processscope_linux.go` (covered), `processscope_windows.go:16` (covered). No test calls these by name. `proc/doc.go` and `areaengine/doc.go` are updated. All covered.
- **`Delegate=yes` on pane scopes.** Asserted at `processscope_linux_test.go:68-72`. Described in the `proc`, `areaengine` and `reedengine` doc.go files. The tmuxrec kit's `Recorder.capMemory` (`testkit/tmuxrec/record.go:108`) calls `proc.CapProcessMemory` and gets the delegation without any change. Covered.
- **`capPaneMemoryLocked` now returns `(int, error)`, and the log lines move to `settleUncappedPaneLocked`.** The only caller is `spawn.go:107` (covered). Nothing else asserts the old log texts (`since its shell's pid could not be read`, `since tmux named no shell pid`). The `wantLog` values in `panememory_test.go` still match the new error texts. Covered.
- **`reedengine/doc.go` pane-cap paragraph.** The new refusal sentence is inserted between "A pane the cap cannot reach launches uncapped…" and "Such a pane runs on a host whose user manager holds no memory controller…". "Such a pane" now refers back to the refused pane. Left wrong (finding 2).
- **New `Strand.ScopeRequired` field (`scopeRequired`, omitempty), `AddSpec.ScopeRequired`, `RelaunchSpec.ScopeRequired`.**
  - Writers: `addStrandLocked` and `RelaunchStrand`.
  - Readers: `settleUncappedPaneLocked`.
  - Shuttle producers: `strandAddSpec` (reached through `run.go:748` and `relaunch.go:73`), `open.go:223` and `accountrelaunch.go:298`.
  - Callers that need no change: `orchcli/runs.go` and `loomcli/sharedbootstrap.go`, whose strands are untented, and the test at `accountrelaunch_test.go:477`, whose zero value still matches.
  - Covered.
- **`Launch.ScopeRequired`, set in `launchWithTenter`.** Reached by `prepareLaunch`, `Open` (`open.go:206`) and the gate resume (`relaunch.go:68`). The revival rewrite (`reviveLine`) returns only a line, so a revived strand keeps the mark from its latest launch. The change description states this, and it is outside this lens. Covered as far as this lens goes.
- **`tenting.Confinement.GitCheck`, and `readGrantsSections` replacing `ForAgent`'s call to `DeclaredPlaceholders`.** Rows in `TestForAgent`. `pattern/PATTERN-sole-parsers.md` updated. The `tenting.go` package doc names placeholders only; it needs no change. `DeclaredPlaceholders` is now called by nothing. Left wrong (finding 1).
- **PATTERN changes.** The directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing. The `PATTERN-sole-parsers` background edit is a forced update of its parser list.
- **Commit messages.** The three commits in the range carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, so there is nothing to judge.

**Findings**

1. **BLOCKING · design · `internal/tenting/tenting.go:526-532`.** `DeclaredPlaceholders` is now unreachable from every `main` package, which breaks `PATTERN-test-only-code`.
   - At base, its one production caller was `ForAgent` (`git grep` at c6d2abb: `tenting.go:421`). `ForAgent` now calls `readGrantsSections` (`tenting.go:426`).
   - No other Go file calls it. The only test hit is a row name (`tenting_test.go:339`).
   - The guard `cmd/lym/testonlycode_linux_test.go` holds no allowlist entry for it. That guard runs only in upkeep, so this task's gate did not catch the break.
   - `pattern/PATTERN-sole-parsers.md:31` now names this dead function as the grants file's sole parser.
   - Fix: delete `DeclaredPlaceholders` and name `ForAgent` (or `readGrantsSections`) alone in the PATTERN-sole-parsers background.

2. **LOW · consistency · `internal/reedengine/doc.go:79-83`.** The inserted sentence "A strand marked `ScopeRequired` never launches uncapped: its launch is refused and the fresh pane killed." sits before "Such a pane runs on a host whose user manager holds no memory controller, or on Windows.", so "Such a pane" now points at the refused pane rather than the uncapped one. Evidence: diff hunk for `reedengine/doc.go`, lines 206-208 of the diff dump. Fix: move the `ScopeRequired` sentence after the "On a host whose environment names no user bus…" line.

Tool calls:
1. A grep for the old log texts, test callers of the scope functions, every `DeclaredPlaceholders` site, the testonlycode allowlist, and docs naming pane scopes. The context did not hold callers outside the reading manifest.
2. A grep of the `tenting` package doc and of `ScopeRequired` in tests. This checked docs and fixtures describing the grants-file reader and the new field.
3. A lookup of the file holding the `tenting` package doc and its grants-file wording. Call 2 found no `tenting/doc.go`.

I created no throwaway repositories.
