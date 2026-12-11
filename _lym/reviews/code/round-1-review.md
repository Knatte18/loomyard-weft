---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/window.go:35
    summary: reopenWindow reads batten.close_window before the client check, so a resume at Worktree-Teardown whose task worktree is gone now fails battenPreRun instead of finishing the teardown
    fix: "In internal/battencli/window.go, in reopenWindow, move the `closed, err := c.windowClosed(status); if err != nil || closed { return err }` block below the clientAttached check and its `if attached { return nil }`. With a gone task worktree, clientAttached fails, warns and returns nil before Env.Setting runs. Then update reopenWindow's doc comment to give that order. In internal/battencli/reopen_window_test.go, add a row to TestBattenPreRun_ReopensTheWindowWithNoClientAttached. The row's status is at battenrecipe.NameWorktreeTeardown with Open-Window, Run-Shed and Close-Window in its history, and its clientAttached is attached(false, errors.New(\"task worktree gone\")). Its Setting must return an error for close_window, so add a settingErr field to the table, or a closure, that the fake Setting returns for that key. The row wants 0 commands, 1 reconcile and battenPreRun returning nil. Unverified: that the fake receiver's resume reconcile still runs, and so counts 1, when the run is at Worktree-Teardown."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battencli/cli.go:397
    summary: the lym batten run help does not say why no Close-IDE row exists, which the Goal's Delivers line and the fourth acceptance criterion require
    fix: "In internal/battencli/cli.go, in battenVerbTexts.Run.Long, after the sentence that ends `` + frictionModelName() + ` is set.`, add: `No Close-IDE row exists, since VS Code's command line offers no way to close a window.` Commit 7acfee34 caps the batten run page, so if the page-length test then fails, shorten the closing sentence that points at the battenshed package doc rather than drop the new one."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2194
    summary: the batten section still says any run resumed past Open-Window reopens its window when no client is attached, without the Close-Window exception
    fix: "In docs/overview.md, after the line `The re-run needs batten.open_window on, and a resume with a client attached opens none.` (line 2195), add the line: `A run at Close-Window or a later row opens none while batten.close_window is on.`"
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/overview.md:2064
    summary: the Goal's D7 asks the docs to state that the run place count is unchanged, but only the no-Close-IDE half is stated
    fix: "In docs/overview.md, after line 2064 (`No Close-IDE row exists, since VS Code's command line offers no way to close a window.`), add a line saying that the dobby's run place count is unchanged and does not wait for a run's window to close."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/reedengine/probe.go:93
    summary: the probe's missing-optional-subcommand warning says only that key bindings are not pinned, which misnames the effect now that detach-client, which lym reed detach needs, is on the list
    fix: "In internal/reedengine/probe.go, change the probeCapability Warn message to `reed: multiplexer lacks an optional subcommand; the key bindings and verbs that need it do not work`. A grep finds no test that asserts the old wording."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/arm.go:786
    summary: the battenPreRun doc says reopenWindow reopens the window when no client is attached unless --no-reopen is set, and leaves out the closed-window case the diff added
    fix: "In internal/battencli/arm.go, change the battenPreRun doc line `it does so when no client is attached, unless --no-reopen is set.` to `it does so when no client is attached and the window is not closed for good, unless --no-reopen is set.`"
---

### [BLOCKING] Teardown resume with a gone pair now fails in reopenWindow

**Location:** internal/battencli/window.go:35

**Issue:** `ownerPreflight` lets a run resumed at Worktree-Teardown through when its task worktree is gone (`internal/battencli/owner.go:259-266`).
`battenPreRun` then calls `reopenWindow` (`arm.go:835`).
`pastOpenWindow` is true there, and `windowClosed` matches `NameWorktreeTeardown`, so it calls `battenSwitch("close_window")`.
`battenSwitch` reads through `env.Setting`, whose closure calls `locateTask()` (`wire.go:1629-1634`).
`presentTaskWorktreePath` refuses an absent worktree (`wire.go:207-215`), so `battenSwitch` returns an error and `battenPreRun` fails.
Before this diff, `clientAttached` ran first; its `locateTask` failure only warned and returned nil, so the teardown went on.
The diff therefore blocks the one resume that finishes the teardown of a pair that is already gone.

### [MEDIUM] `lym batten run` help omits why no Close-IDE row exists

**Location:** internal/battencli/cli.go:397

**Issue:** The Goal's Delivers line and the fourth acceptance criterion ask `lym batten run`'s help to describe why no Close-IDE row exists.
The new help describes Close-Window and Land's hand-off, then points to the battenshed package doc.
A grep for `Close-IDE` in `cli.go` finds nothing.

### [LOW] Overview's window paragraph still describes an unconditional reopen

**Location:** docs/overview.md:2194

**Issue:** Lines 2194-2196 say the Open-Window, Seed-IDE and Open-IDE rows own the terminal window.
They also say a run resumed past Open-Window runs the command again whenever no client is attached.
`window.go:99-103` now opens none at Close-Window or a later row while `batten.close_window` is on.
The new sentence at line 2063 is in another paragraph and leaves this one unqualified.

### [LOW] D7's unchanged run place count is not stated in the docs

**Location:** docs/overview.md:2064

**Issue:** The Goal reads "D7: no Close-IDE row and no run place change, stated in the docs."
`docs/overview.md`, `internal/battenshed/doc.go` and the `lym batten run` help state the no-Close-IDE half.
None of them says that the dobby's run place count is unchanged.

### [LOW] Probe warning misnames the effect of a missing detach-client

**Location:** internal/reedengine/probe.go:93

**Issue:** With `detach-client` in `optionalSubcommands`, a multiplexer that lacks it logs that the key bindings that need it are not pinned.
The effect of the missing subcommand is a failing `lym reed detach`: `DetachClients` returns the failed call's error (`attach.go:245-246`), and the verb prints an error envelope (`detach.go:56-59`).
The `optionalSubcommands` comment was updated to name the detach verb, but the message the operator sees was not.

### [NIT] battenPreRun doc leaves out the closed window

**Location:** internal/battencli/arm.go:786

**Issue:** The `battenPreRun` doc still describes the reopen as happening when no client is attached, unless `--no-reopen` is set.
It does not mention the window-closed case `reopenWindow` now honours (`window.go:35-38`).

## Rejected

- code-scope F3, a missing `Pattern-Departure:` trailer for moving the predicate to `window.go`: the predicate still sits beside `pastOpenWindow`, which moved with it. `PATTERN-file-length`'s ratchet forces the move, and commit 2086488c's body states the reason. The behaviour the Goal asks for is unchanged, so no reader is misled.
- A nil `FrictionHandOff.Enabled` with a non-nil `Copy` panics: the field doc states that Enabled must be set whenever Copy is, every production and test wiring sets both, and `code-quality`'s trust-the-caller rule applies to this internal seam.

## Focus departures

None. Verdicts on the focus entries:

- D6 and the missing detach-client: the code, the help and D6 agree on the effect. On such a multiplexer the verb detaches nothing, the probe warns, and the verb reports the failed call. The Close-Window row then warns and is Done (`shedadapters/command.go:151`). Reporting the failure is no contradiction of "does nothing". The probe's wording is F5.
- `handOffFriction` and `acquirePolled`: the 10-minute bound, the pause check and the cancel check behave as D2 asks. A spent bound warns, a pause returns a reason that `Call` turns into a pause Stuck naming `goto --to Land`, and nothing stands the row Stuck. The mark is read and appended only while the friction lock is held. A crash between the rename and the append re-copies one note in place, as D2 allows.
- `Land.Call`: the pause path reuses `pausedReason`, and its wording fits a wait outside the land lock. The batten notice and `arbiterstop` readers of `PauseHonouredPrefix` cover it. The `FullEnv` fill, with Enabled false, keeps every existing Land test on its old path.
- Row enumeration: the readers listed by the affected-set lens either take Close-Window through the edits in the diff or need none. The one wrong reader is the reopen predicate's own Worktree-Teardown path (F1).
- `window.go` move: the move changes no behaviour beyond `windowClosed`, apart from the order regression in F1. `reopen_window_test.go` covers every acceptance case of the predicate, the goto back to Run-Shed included.
- `landfriction_test.go` and `copy_test.go`: each assertion matches its test's name and doc for the acceptance cases.
- `termwindow` and the tmux-tier test: `TestAttach_RealTmux` records both a detached client exiting 0 and a killed-session client exiting 0.
- `PATTERN-run-records` and `PATTERN-lym-files`: the edits name `CopyNotes` as the writer of copies and list the hub friction directory as a cache. Neither claims more than this part delivers.
- Docs and help: F2, F3, F4 and F6.
