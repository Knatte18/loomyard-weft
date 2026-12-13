---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/accountrelaunch.go:321
    summary: A relaunch overwrites the record's Tented and GuardedLinks before any repair, so links a tented session changed are never put back when the tenting switch goes off, the account switches, or a re-prompt resumes in a fresh strand
    fix: "In `relaunchUnderAccount` (accountrelaunch.go), once `stopForRelaunch` has ended the old process and before `run.runner.prepareLaunch`, call `run.runner.repairGuardedLinks(run.state)` on the state the record still holds, so the old tented session's links are checked, put back and reported before the record is overwritten (and before the new launch's start check reads them). Do the same in `relaunchForReprompt` (relaunch.go) before `run.engine.Prepare`, where the old strand is already gone. `repairGuardedLinks` already returns at once for an untented state, so no extra guard is needed. Add one row to `TestRunner_PutsBackSharedAccountLinksAfterATentedSession` or a relaunch test that drives a tented record through a relaunch to an untented launch and asserts the changed link is put back and noticed; unverified which existing relaunch test fixture (accountrelaunch_test.go) can host the row without a new top-level test."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/shuttleengine/accountlinks_test.go:249
    summary: Both new tests skip on Windows by a runtime.GOOS check, which PATTERN-test-speed's No test skips by design rule forbids
    fix: "Move `TestRunner_ChecksSharedAccountLinksBeforeATentedStart` and `TestRunner_PutsBackSharedAccountLinksAfterATentedSession`, with their helpers `sharedAccount`, `newSharedAccount` and `replaceWithLink`, into a file only Linux compiles, such as `internal/shuttleengine/accountlinks_linux_test.go` (or keep the name and add a `//go:build !windows` constraint), and delete both `if runtime.GOOS == \"windows\" { t.Skip(...) }` blocks and the `runtime` import."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/accountlinks.go:129
    summary: The repair's creel mail to the orch goes only through the runner's notifier, which the stop-verb runners (strand broker end, reedcli and orchcli removes, dobby, beamcli and others) never set, so those repairs reach only the log
    fix: "site not found — the runners that call `StopStrand` outside loomcli, battencli, burlercli and webstercli are built without `SetNotifier`. Find the shared place those runners are wired (the strand broker's `Wire`, reedcli's and orchcli's runner construction, and the dobby and beamcli runners) and install a notifier there that posts the line to the run's orch the way `orchcli.NotifyAsker` does in `internal/loomcli/wiring.go:718`. Unverified: whether one shared constructor covers them all, and whether each package may import orchcli. Also correct the change description's claim that the notifier mails the session that started the run on every repair path."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/wait.go:2005
    summary: finalize returns early on a gate evaluation error and on a fork audit error before repairGuardedLinks runs, so a tented run ending on either leaves a changed link unrepaired and unreported
    fix: "Run `run.runner.repairGuardedLinks(run.state)` on finalize's two early error returns too: the `evaluateGate` error return near wait.go:2005 and the `AuditForks` error and unknown-auditor returns near wait.go:2072-2079. wait.go sits at its file-length ratchet entry of 2155 lines, so the fix must not grow it: move the repair into a helper outside wait.go that finalize's returns share, or offset the added lines in wait.go."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/accountregistry.go:291
    summary: "A CLAUDE.md link a tented session replaced with a file of its own passes the next tented start, since accountGuardedLinks drops an entry the account holds as a file and accountGuardedPaths never names CLAUDE.md; the record asks lym to refuse a start when a shared link does not point where it should"
    fix: "In `accountGuardedLinks`, stop dropping an entry the account holds as a file or directory when `~/.claude` holds the shared entry of that name: name it as a `GuardedLink` too, so `checkGuardedLinks` refuses the start and names what stands there. If an account deliberately keeping its own `settings.json` or `CLAUDE.md` must still start tented, raise that as a decision for the run's parent instead, since the two cannot be told apart from the directory alone. Update the function's doc comment, `claudeengine/doc.go` and the `wantLinks` table in `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`, which currently pins the account's own settings.json as unnamed."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/wait.go:2097
    summary: When the strand is not removed (KeepPane, a kept pane on a non-Done outcome, a failed RemoveStrand) the repair runs while the tented session may still be alive, and nothing checks the links when that session later ends
    fix: "Run the repair in finalize only once the strand is gone (`strandRemoved`, or an outcome whose session is dead), and for a kept live strand leave the repair to the stop or removal that later ends it, which `stopRecorded` already does. Or record the choice as a decision for the run's parent if a kept pane must keep its session running unchecked. Keep wait.go at or under its ratchet entry of 2155 lines."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/open.go:209
    summary: An opened tented session gets the start check but no repair when it ends, and a revived tented strand gets no link check at its start; the record asks for both at each tented session, and the change description wrongly says the opened session's start was left as it was
    fix: "For an opened session, repair its links when its strand ends: record the launch's `GuardedLinks` and `Tented` in the `openRecord` that `saveOpenRecord` writes, and call the repair where the opened session's end or removal is handled; unverified which code path observes an opened session's end. For a revival, call `checkGuardedLinks` with the links the revived session's run record holds in the revival block of `internal/shuttleengine/tenter.go` (around line 430) before `checkStart`; unverified whether the revival path can read the run record there. Correct the change description's Design decisions bullet on revived strands and opened sessions."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountregistry.go:283
    summary: accountGuardedLinks runs in every Prepare and OpenLaunch, so a Stat or IsLink failure other than not-exist on a shared entry now fails untented launches that worked before
    fix: "Compute the guarded links only where they are used, or let a read error of a shared entry fail only a tented start: for example return the error inside the link list (an entry `checkGuardedLinks` refuses) instead of failing `Prepare` and `OpenLaunch`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/accountlinks.go:126
    summary: When the target cannot be read after the removal, the failure line tells the operator to remove what stands at the link although nothing stands there, and an empty Remake renders an empty command
    fix: "In `repairGuardedLinks`, word the failure line's way forward by what stands at the link now (nothing after a successful removal) and fall back to the same wording `checkGuardedLinks` uses when `link.Remake` is empty."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/run.go:51
    summary: The notifier field doc, the SetNotifier doc and the package doc's Notices section list each notice the runner sends but not the new notice of a repaired account link
    fix: "Add the account-link repair notice to the `notifier` field comment (run.go:51-54), the `SetNotifier` doc (run.go:103-108) and doc.go's Notices section. run.go sits at its ratchet entry of 1852 lines, so offset any added line."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter.go:496
    summary: The launchWithTenter doc lists each error a start returns but omits the new refusal while a shared account link does not name its target
    fix: "Add one sentence to the `launchWithTenter` doc comment naming the refusal while a shared account link does not name its shared entry."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:86
    summary: The new account-link paragraph splits the guarded-path rule, so the following sentence on directories reads as a rule about the links
    fix: Move the seven added doc.go lines below the sentence that ends with the words fails the launch too, the one on a write grant on a plugin's install directory or on hooks/pre-commit.
---

### [BLOCKING] A relaunch drops the tented session's links before any repair

**Location:** internal/shuttleengine/accountrelaunch.go:321
**Issue:** `relaunchUnderAccount` writes `rs.Tented = launched.Tented` and `rs.GuardedLinks = launched.GuardedLinks` through `updateRelaunchRecord`, which also updates `run.state` (stop.go:104-120). A restart off tenter sets `Tented` false, so the final `repairGuardedLinks` returns at once; an account switch replaces the links with the new account's. `relaunchForReprompt` (relaunch.go:85-88) does the same. Either way the tented session that just ended is never checked, against the record's "After each tented session ends, lym checks them again", and in the restart-off-tenter case the session now runs untented on the planted entry.

### [BLOCKING] New tests skip on Windows at run time

**Location:** internal/shuttleengine/accountlinks_test.go:249
**Issue:** Both tests open with `if runtime.GOOS == "windows" { t.Skip("tenter runs on Linux alone") }` (lines 249 and 352). PATTERN-test-speed's background, section No test skips by design, says a test that means something on one OS alone sits in a file only that OS compiles. `tenter_test.go` has the same pattern, which does not license a new instance.

### [MEDIUM] The orch gets no mail on the stop-verb paths

**Location:** internal/shuttleengine/accountlinks.go:129
**Issue:** `repairGuardedLinks` mails only through `r.notifier`. `SetNotifier` is called only in loomcli, battencli, burlercli and webstercli. The strand broker's `end` (handlereffects.go:60), reedcli's and orchcli's brokered removes, and the dobby and beamcli stop callers run on runners with no notifier, so their repairs reach the log alone. The record asks for "a line in the session's log and a creel mail to the orch". The test row `AStoppedSessionsReplacedFileIsPutBack` sets a notifier by hand, so it does not show this.

### [MEDIUM] finalize's early error returns skip the repair

**Location:** internal/shuttleengine/wait.go:2005
**Issue:** `finalize` returns on an `evaluateGate` error and on the fork audit's two error returns before reaching `repairGuardedLinks` at wait.go:2097.

### [MEDIUM] A replaced CLAUDE.md passes the next tented start

**Location:** internal/shuttleengine/claudeengine/accountregistry.go:291
**Issue:** `accountGuardedLinks` skips an entry the account holds as a file or directory of its own. For `plugins` and `settings.json` the old path probe still refuses, since `accountGuardedPaths` names them. `CLAUDE.md` is in no guarded path (claudeengine.go:438-447, and `tentGuards` adds no provider file). So when a tented session replaces the `CLAUDE.md` link with a file, and any of the repair gaps above leaves it, the next tented start on the account passes and host sessions load the planted instructions. The record says lym refuses a start when a shared link does not point where it should.

### [MEDIUM] Repair while a kept session may still be alive

**Location:** internal/shuttleengine/wait.go:2097
**Issue:** With `KeepPane`, a kept pane on a non-Done outcome, or a failed `RemoveStrand`, finalize repairs while the tented session may still run. It can replace the link again, and no later check runs when it ends.

### [MEDIUM] Opened and revived tented sessions are not fully guarded

**Location:** internal/shuttleengine/open.go:209
**Issue:** `OpenLaunch` now returns `GuardedLinks`, so an opened session's start is checked, but `Open` writes only an `openRecord`, and no repair runs at its end. The revival block in tenter.go (around 430-436) starts tented through `outsideTentGuards` and never checks the links. The record asks for the check before each tented start and after each tented session. The change description's claim that both paths were left as they were is wrong for the opened session's start.

### [LOW] Untented launches can now fail on a shared-entry read error

**Location:** internal/shuttleengine/claudeengine/accountregistry.go:283
**Issue:** `Prepare` and `OpenLaunch` call `accountGuardedLinks` unconditionally, and its `Stat`/`IsLink` errors other than not-exist fail the launch, tented or not.

### [LOW] Misleading way forward in the repair failure line

**Location:** internal/shuttleengine/accountlinks.go:126
**Issue:** After a successful removal followed by a failed target `Stat`, nothing stands at the link, yet the line says to remove what stands there. An empty `Remake` renders "run ``".

### [LOW] Notifier docs omit the new notice

**Location:** internal/shuttleengine/run.go:51
**Issue:** The `notifier` field doc, `SetNotifier` doc and doc.go's Notices section enumerate the notices the runner sends and miss the repair notice.

### [LOW] launchWithTenter doc omits the new refusal

**Location:** internal/shuttleengine/tenter.go:496
**Issue:** The doc enumerates the errors a start returns and does not name the shared-link refusal that `checkSessionStart` now returns first.

### [NIT] doc.go paragraph placement

**Location:** internal/shuttleengine/doc.go:86
**Issue:** The new paragraph sits between "The error names each such path and the grants file to change." and "A directory also counts when …", so that sentence now reads as qualifying the links.

## Rejected

- code-scope S1 (naming shared entries the account lacks is unrequested scope): a missing link does not point where it should, so refusing it and linking it again builds the record's start check and repair; the change description states the choice, and the way forward, `lym claude account register <n>`, links a missing entry.
- code-correctness findings 1 and 2 are kept as one finding, F1: both are the same overwrite in the relaunch record update.
- code-scope S2 and code-affected-set finding 1 duplicate F3.
- The `run.go` comment-line removal and the joined declaration in `wait.go`: PATTERN-file-length lets a listed file keep its count, both counts stay at their entries (1852 and 2155), and neither touches a test, so the loosened-checks dimension does not apply.
- Concurrent repairs from a stop in one process and a finalize in another: a losing `CreateFileLink` reports a failure while the link is in fact restored; this costs a spurious notice only, and the record accepts the host-side window.

## Focus departures

- "Do the tests cover the changed paths end to end: the real stop and finalize flows, the restart-into-tenter check, and the engine-named links reaching the run record, rather than hand-built RunState and Launch values alone?" The start test reaches `FindRun` on the real record and the end test drives the real `finalize` and `stopRecorded`. The restart-into-tenter check has no new row, and I raised no separate test-economy finding for it: the rubric limits a missing test to MEDIUM for a critical break, and the only critical uncovered path, the relaunch, is already F1, whose fix asks for its row.
- `lym board get` refused without a JSON payload, so the board entry was read from the decision record's `## Goal`, which holds it.
