---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/integration_driverbootstrap_test.go:51
    summary: The stub driver blocks on a read of the /color line that shuttle no longer types, so it never writes its drive report and TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver fails at tier 2.
    fix: "In integrationWriteStubDriverScript (internal/loomcli/integration_driverbootstrap_test.go), delete the `IFS= read -r line` line and the second `box` call from the script, so the stub goes from its first `box` straight to the report/release loop; rewrite the doc comment lines that say the color step waits for a ready pane and that the one typed line is the `/color` command, to say nothing is typed into the driver session. Apply the same change to writeStubDriverScript in internal/loomcli/smoke_driverstrand_test.go (drop `IFS= read -r line` and the second `box`, and the two comment lines about the typed `/color` line and printing the fixture again after it). Re-run `lym gate test --tier 2 ./internal/loomcli -- -run 'TestIntegrationDriverBootstrap|TestSmokeDriverStrand'`."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shellguard/rows.go:303
    summary: rows.go grew from 1049 to 1050 lines while its PATTERN-file-length ratchet entry stays 1049, so TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet fails.
    fix: "Bar: internal/shellguard/rows.go at 1049 lines or fewer after every fix of this round, starting from 1050; never raise the ratchet entry in cmd/lym/filelength_test.go. Verified candidate: merge the first two lines of the computedRmPattern doc comment (rows.go:303-304) into one, e.g. `// computedRmPattern matches an rm in command position of the raw PreToolUse payload JSON whose own arguments hold an expansion.`, which saves one line and reaches 1049. If F3's change adds net lines to rows.go, take the same number back from comment lines in the same file. Confirm with `lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/rows.go:306
    summary: The new computed-rm scan lets through expansions that are rm's own arguments, all of which the old pattern denied, so those commands reach Claude Code's static-target dialog and stall the run.
    fix: "The commands that now pass are: rm after a backslash-newline continuation (`rm a \\<newline>$x`), a double-quoted argument holding ', ;, | or & before the expansion (`rm \"it's $x\"`, `rm \"a;$x\"`, `rm \"a|$x\"`, `rm \"a&$x\"`), and an escaped quote inside a double-quoted -c script (`bash -c \"rm \\\"$x\\\"\"`). Change the computedRmPattern builder (rows.go:306-308) so that (a) its scan unit list also accepts a JSON-escaped backslash-newline continuation, the regex `\\\\\\\\\\\\n` matching the JSON text backslash-backslash-backslash-n, and (b) the trailing group accepts an optional opening of a double-quoted string before the expansion: in the top-level and single-quoted-script scopes, the open-string prefix of that scope (doubleQuotedOpenPattern-style `\\\\\"([^\"\\\\$]|\\\\[^\"])*` for top level, singleQuotedScriptStringOpenPattern's body for the single-quoted script), excluding `$` and backtick so the expansion is found inside the string. Add a deny row for each command above to the computed-rm rows of TestRows_PatternsDenyAndAllow (internal/shellguard/rows_integration_test.go). Keep the existing allow rows passing. Then regenerate the claude settings golden the same way commit 06183a011 did. Update the row comment at rows.go:903-905 to name any miss that remains, and correct the change description's rm-guard section (_lym/landing/summary.md), whose claim that an expansion among rm's own arguments, quoted or not, is still denied must match the result. Unverified: that the double-quoted-script scope can take the escaped-quote case without a false deny on the script's closing quote. If it cannot, name that case in the row comment as a known miss."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/watcher.go#initCursor
    summary: A state file at the removed colour step (-3) keeps the old binary's pending colour inject and ReloadTypedAt. The watcher then resends the refused color command or adopts its outcome, and the plugins step is never typed, contrary to the change description.
    fix: "In initCursor (internal/orchengine/watcher.go), which tick runs before recoverPending on a watcher's first tick for a strand, add: when st.Phase == PhaseResuming and st.ReloadStep == removedColorReloadStep, set st.ReloadStep = ReloadStepPlugins, st.ReloadTypedAt = time.Time{} and st.Pending = nil, and save, so the plugins step queues fresh on this tick. Then drop the `st.ReloadStep == removedColorReloadStep` alternative from reloadStep. Replace the assertion bolted onto TestWatcher_ReloadRestartRetypesOnlyTheUnconfirmedStep (the `reloadStepOf(State{ReloadStep: removedColorReloadStep})` check) with a restart case that seeds a resuming state at ReloadStep -3 with ReloadTypedAt set and a Pending colour step (Command \"color\", ID 0 and, as a second row, a non-zero ID), restarts the watcher, ticks, and asserts reloadPluginsCall is the one call queued and ReloadStep is ReloadStepPlugins. Put it as rows of TestWatcher_ReloadReadsAnUnreadableStepAsThePointer, or of the restart test, not as a new top-level test. Then correct the Design decisions bullet in _lym/landing/summary.md to say the pending colour step is dropped."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/creelengine/peer_linux.go:52
    summary: Commit b10969489, reading a reaped peer's EINVAL or ESRCH pidfd refusal as an exited peer, traces to neither goal point of the board entry and has no Added after Discussion entry licensing it.
    fix: "Leave the code in place; the fixer makes no change for this finding. The run's parent rules on it. Choice one: accept it into this task's scope; it keeps TestDaemon_PeerGone passing on this machine's kernel, and the change description already names it. Choice two: keep it out; the parent files it as a board note for a new task, and this task removes commit b10969489's change and lives with TestDaemon_PeerGone failing here until that task lands."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/watcher_test.go#TestWatcher_RestartUnlandedInjectionResendsOnce
    summary: The diff loosened this test's exact check to 'first call is the resend and it is not repeated', which admits any other extra call, and no commit carries a Loosened-Check trailer.
    fix: "In the `resent` subtest of TestWatcher_RestartUnlandedInjectionResendsOnce, replace `len(got) == 0 || got[0] != want || slices.Contains(got[1:], want)` with an exact comparison: build wantCalls as []string{want}, append reloadPluginsCall when e.state().Phase == PhaseResuming, and fail on `!slices.Equal(got, wantCalls)`, as TestWatcher_RestartLandedInjectionNoDuplicateSend now does. Unverified: that the tightened test still fails once the resend-once behaviour is broken; check by reading the rows it runs."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/deliver.go#typeInject
    summary: A command inject journalled before the upgrade with the removed color command is refused and requeued at every idle probe until its 10-minute TTL. Each probe journals a sending record, and the inject heads the orch's queue the whole time.
    fix: "In typeInject (internal/creelengine/deliver.go), before markSending, when !inject.Command.IsZero() and inject.Command.validate() returns an error, journal the inject as expired with store.settleInject(inject.ID, eventExpired), report the validation error through w.report(\"send\", err), and return true. A command outside the closed set is then dropped at once instead of blocking the queue. Update the change description's bullet on a queued color inject to match."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:761
    summary: The overview still says the computed-rm guardrail denies an rm when a substitution or expansion appears anywhere in the command, which the diff narrowed to rm's own arguments.
    fix: "In docs/overview.md:761 replace `(a command substitution or a variable expansion in the command)` with `(a command substitution or a variable expansion among the rm command's own arguments)`."
  - id: F9
    severity: LOW
    class: design
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names only orch, but the diff also changes the Bash guard every agent session gets, the shuttle start path of every session, and creel's command set and peer check."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Blast radius:**` line to `**Blast radius:** sessions`."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/smoke_paste_test.go:138
    summary: The tier-3 paste-submit probe still pastes `/color green`, a slash command lym no longer sends.
    fix: "In TestSmokePasteSubmitAndCollapse, paste a slash command that has no side effect on the test's session in place of `/color green`, such as `/cost`. Adjust the three error messages and the doc comment line at :76 to name it. Unverified: that the chosen command submits without opening a picker in the Claude Code release under test."
---

### [BLOCKING] The loomcli stub driver waits forever for the removed `/color` line

**Location:** internal/loomcli/integration_driverbootstrap_test.go:51

**Issue:** The stub script prints the idle box and then runs `IFS= read -r line` for "the one typed line … the `/color` command shuttle types for the driver's colored segment".
Only after that line arrives does it wait for the release file and write the drive report.
The diff removes the start colour from `run.go`, and a launch with an empty `PromptLine` now types nothing.
So the `read` never returns.
`lym gate test --tier 2 ./internal/loomcli -- -run TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` fails at line 196 with "no single drive-report-*.md file appeared … within 10s" (log `_bolt/.lym/gate/runs/20261203T141503Z-tier2-4107026.log`).
The stub in `internal/loomcli/smoke_driverstrand_test.go` and its comment have the same dependency, and that test survives only because the stub sleeps afterwards anyway.
The goal point asks for the colour's tests to go with it, so these stubs are part of the change.

### [BLOCKING] rows.go breaks its file-length ratchet

**Location:** internal/shellguard/rows.go:303

**Issue:** `PATTERN-file-length` lets a ratcheted file only shrink.
`rows.go` is 1049 lines at the review base and 1050 at HEAD, and its entry in `cmd/lym/filelength_test.go` stays 1049.
`lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` fails: "internal/shellguard/rows.go: 1050 lines, past its ratchet entry of 1049".
The test carries `//lym:only parent-align finalize`, so the round's verify gate did not run it.

### [MEDIUM] The computed-rm scan misses expansions that are rm's own arguments

**Location:** internal/shellguard/rows.go:306

**Issue:** I drove the hook rendered in `settings-golden.json` with JSON payloads.
These commands pass although the expansion is an argument of rm itself:
- `rm a \<newline>$x`, since `\\[^n]` refuses the JSON-escaped continuation;
- `rm "it's $x"`, `rm "a;$x"`, `rm "a|$x"` and `rm "a&$x"`, since the scan enters a double-quoted string by escape pairs and stops at the inner `'`, `;`, `|` or `&`;
- `bash -c "rm \"$x\""`, since the double-quoted-script scope excludes `\"`.

The old pattern denied every one of them.
Each now reaches the static-target dialog that the row's own comment says stalls an unwatched run.
Issue #381 asks the guard to judge rm's own arguments, and these are rm's own arguments.
The row comment names none of these misses.
The change description names only `rm "a;$x"`, and it also claims that an expansion among rm's own arguments, quoted or not, is still denied.
The allow rows the diff adds, literal paths beside an expansion elsewhere, behave correctly.

### [MEDIUM] A persisted colour reload step keeps its stale pending inject

**Location:** internal/orchengine/watcher.go#initCursor

**Issue:** `reloadStep` reads `ReloadStep == -3` as the plugins step, but `Pending` and `ReloadTypedAt` stay as the older binary wrote them.
Each pending case fails differently:
- With `Pending.ID == 0`, `recoverPending` resends `CreelStep{Command: "color"}`, which `InjectCommand` refuses as an unknown command. The cycle sits stuck by creel until `HandoffTimeout`.
- With a queued colour inject, the new daemon never delivers it. The plugins step times out (default 600 s, the same as `stepInjectTTL`) and is skipped.
- With a colour inject already injected, `stepOutcome` reports the step typed, and the reload advances past plugins without sending reload-plugins.

The change description says such a reload "still runs its plugins and skills steps", which holds only when no pending step was persisted.
The added assertion calls `reloadStepOf` on a bare `State{ReloadStep: -3}`, inside one row of an unrelated restart table, and drives none of these paths.
`restartSafe` limits re-exec to the idle phase, so this state arises only from a crash or kill mid-reload followed by an upgrade.

### [MEDIUM] Commit b10969489's creel peer change is outside the board entry

**Location:** internal/creelengine/peer_linux.go:52

**Issue:** The amended board entry holds two parts, the session-colour removal and issue #381, and the record has no added entries.
The reaped-peer change touches neither part.
The commit message and the change description present it as a fix for `TestDaemon_PeerGone` on kernels that answer EINVAL or ESRCH.
The code itself reads correctly: EINVAL and ESRCH mark the peer reaped, `gone` reports it, and `TestDaemon_PeerGone/ARequestFromAPeerThatExitedAndWasReapedIsRefused` holds it.
Whether it belongs in this task is the parent's ruling.

### [MEDIUM] TestWatcher_RestartUnlandedInjectionResendsOnce was loosened

**Location:** internal/orchengine/watcher_test.go#TestWatcher_RestartUnlandedInjectionResendsOnce

**Issue:** The base checked `len(calls) == sends+1 && calls[sends] == want`.
The diff now checks only that the first new call is `want` and that `want` does not recur, so any other extra call passes.
The behaviour change, a plugins reload following the resent clear in the same tick, accounts for one known extra call.
An exact expected tail would keep that call and still catch anything else.
No commit in the range carries a `Loosened-Check:` trailer.

### [LOW] An old color inject blocks the orch's creel queue until it expires

**Location:** internal/creelengine/deliver.go#typeInject

**Issue:** `runSessionCommand` refuses the removed command with "creel: unknown command".
`typeInject` takes its default branch: it reports a send error, journals a `sending` record and requeues.
That repeats at every idle probe for up to the 10-minute TTL, with the stale inject ahead of the orch's later injects.
The change description is right that it drops at its TTL, but says nothing of the blocking or the journal churn.

### [LOW] docs/overview.md describes the old computed-rm rule

**Location:** docs/overview.md:761

**Issue:** The overview still describes the guard as denying "an `rm` on a computed path (a command substitution or a variable expansion in the command)".
After this diff, the guard reads only rm's own arguments.

### [LOW] The Merge danger blast radius covers only the orch

**Location:** _lym/landing/summary.md

**Issue:** `**Blast radius:** orch` covers the watcher's changes only.
The diff also changes:
- the computed-rm hook in every agent session's settings;
- the shuttle start path every session runs;
- creel's closed command set and its daemon's peer check.

A wrong change there breaks sessions in general.
The `two-way` door holds: the removed state keys and the removed journal command are tolerated on either side of a revert.

### [NIT] The paste smoke test still probes with /color

**Location:** internal/shuttlecli/smoke_paste_test.go:138

**Issue:** The tier-3 probe still pastes `/color green` to check that a pasted slash command submits.
It still tests what it claims, but through a command lym no longer sends.

## Rejected

- The code-scope lens's separate finding on the loomcli stubs, and the code-tests lens's BLOCKING on the same stub: the same defect as F1, merged into it.
- The code-affected-set lens's LOW on the stale comment in `smoke_driverstrand_test.go`: folded into F1's fix.
- The code-tests lens's MEDIUM on the missing restart test for the -3 state, and its LOW on the bolted-on assertion: both folded into F4's fix.
- `rm a\$b` and `rm a # $x` are still falsely denied: the old pattern behaved the same, and issue #381 does not cover these shapes.
- EINVAL from `SO_PEERPIDFD` read as reaped without excluding other causes: on a connected Unix socket there is no other plausible source.
