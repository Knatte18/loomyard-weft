```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what reads, calls or describes it and report any member left wrong.

**Per change, the affected set:**

- **`planglyph.NewSlottedIndex` gains a `progress` parameter and its nil-pool behaviour changes.**
  - Callers: `internal/loomcli/wiring.go:447,739,884`, `internal/webstercli/wiring.go:161,291`, `glyphchain_integration_test.go:566,575`, `glyphchain_test.go:1077` and `validateprogress_test.go:52`. All are updated: covered.
  - The `NewSlottedIndex` doc comment itself is covered.
- **Slot wait bounded at `typesSlotWait`, with the scan answering past it.**
  - `internal/planglyph/doc.go:54-55` and the `typesload.go` header are updated: covered.
  - `contracts/specs/loom-plan-checks-spec.md:152-160` says references resolve by type "where a go/packages load answers" and otherwise by scan. That is still true: covered.
  - `internal/gateslot/doc.go:51-54` lists "the plan lint's Go type load" as a non-tier holder holding one slot. It says nothing about the wait, so it is still true: covered.
  - The `Pool.Acquire` doc comment (`internal/gateslot/pool.go`) says a caller wanting a bound passes a deadline context, which is what the diff does: consistent.
- **New `planindex.Progress` type.**
  - The `planindex/doc.go` declaration list is updated: covered.
  - `PATTERN-leaf-packages`: `planindex` keeps importing only stdlib and `planparser`: covered.
- **New `loomshed.PlanContext.Progress` field and stage constants.**
  - The `loomshed/doc.go` paragraph is updated: covered.
  - The `PlanContext` is built only in loomcli's `planContext`: covered.
- **validate-plan writes stage lines on stderr (`validateprogress.go`), with a repeat ticker every `progressRepeat`.**
  - The verb's `Long` help text is updated: covered.
  - No generated copy of the help text exists in docs or fixtures (search found none): covered.
  - In-process tests merge stderr into stdout through `clihelp.Execute`. The `testing.Testing()` switch at `wiring.go:445` keeps them silent: covered.
  - `cmd/lym/daemonwakeups_test.go` and `pattern/PATTERN-daemon-wakeups.md` are **not covered**; see the finding below.
- **`testing.Testing()` in production wiring.** `PATTERN-test-only-code` does not forbid it, and the same idiom sits at `beamcli/dobbydeps.go:1135`, `fronttask/hub.go:120` and others: no rule broken.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages:** the `Root-Cause:` trailer is present. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed for this lens's set.

**Findings:**

1. **BLOCKING, class `design`.** Location: `internal/loomcli/validateprogress.go:139`.
   - **Summary:** the stage reporter starts a `time.NewTicker` in a production file that is not listed in `unboundedWaitFiles`. The ticker lives as long as the validate-plan run and has no deadline of its own. So the `PATTERN-daemon-wakeups` guard fails, and the loop is not announced in that entry's background.
   - **Evidence:**
     - `cmd/lym/daemonwakeups_test.go:4` says no production file outside `unboundedWaitFiles` starts a `time.NewTicker`.
     - Lines 235-244 fail on such a call with the way forward "list the loop in unboundedWaitFiles … in the same commit". The list at line 26 onward holds `internal/loomcli/parkwait.go` but not `validateprogress.go`.
     - The guard carries `//lym:only parent-align finalize` (lines 170-172), so no task gate ran it on this tree. The break would show first at Parent-Align.
     - `pattern/PATTERN-daemon-wakeups.md`, "What counts", lists each such loop with its interval. The new 15-second repeat loop is missing from it.
   - **Fix:** in the same diff, add `internal/loomcli/validateprogress.go` to `unboundedWaitFiles` and add a bullet for the validate-plan stage reporter's repeat wake to `pattern/PATTERN-daemon-wakeups.md`'s list. As an alternative, a loop whose repeat is a fixed 15 seconds could be explained in the guard file.

**Tool calls:**
1. `cmd/lym/daemonwakeups_test.go`, grepped for the ticker rule and the declared list. My context lacked the guard's contents.
2. `internal/gateslot/doc.go` and the specs and stencils, grepped for the slot-holder and validate-plan output wording. My context lacked those doc lines.
3. `cmd/lym/daemonwakeups_test.go` markers and `internal/gateslot/doc.go:45-70`, read to learn which gate runs the guard and what the non-tier holder text says.
4. The repo, searched for generated copies of validate-plan's help text and for a spec mention of `Progress`. My context lacked any fixture search.
