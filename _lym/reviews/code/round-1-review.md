---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/gate_pending_test.go:268
    summary: "No kept test fails if the default gate re-prompt line stops naming the findings file or gains a newline, and the Loosened-Check trailer of the root cut names a covering assertion that cannot fail."
    fix: "In internal/shuttleengine/gate_pending_test.go, at the check that compares f.reed.SendTextCalls[0].Text with gateRepromptText(findingsPath), add two assertions on that sent text that do not call gateRepromptText: strings.Contains(text, findingsPath) and !strings.ContainsAny(text, \"\\n\\r\"). findingsPath is already in scope there and the file already imports strings. Unverified: that the test fails once gateRepromptText is broken this way, so break it once and run the test."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/codexengine/hookcmd_test.go#creelCases
    summary: "Each parallel Creel_ row writes its own executable lym stub and runs it while sibling rows fork, so a row can fail with \"text file busy\"; the replaced test wrote one shared stub before going parallel."
    fix: "In creelCases, take t *testing.T (TestHookCommands_RunUnderSh already has it), write the stand-in lym once into one t.TempDir() before the rows are built, and put that directory on PATH in each row instead of the row's own dir. Keep the per-row FAKE_CALLS, flag and events paths. Cases are built before any subtest starts, as claudeengine's creelMailRows does."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: scope
    location: internal/shuttleengine/limitrule_test.go:1
    summary: "The stated after figures predate bc50b9672, which added lines to this file: the messages say 32620 root test lines, the tree holds 32627, and the tier1 costs were measured on the earlier tree."
    fix: "After the last change to the four packages, run lym gate test --tier 1 --no-carry --host local over ./internal/shuttleengine, ./internal/shuttleengine/claudeengine, ./internal/shuttleengine/codexengine and ./internal/shuttleengine/bashlookup. Once it passes, state each package's test lines, top-level tests without TestMain, tier1 git calls and tier1 processes, before and after, with the call_id, host and start time, in the message of a new commit. Count the lines and tests from that tree and call the costs tier1, not integration-tier."
    origin: lens:code-scope
  - id: F4
    severity: MEDIUM
    class: decision
    location: internal/shuttleengine/claudeengine/hookcmd_integration_test.go:1
    summary: "The new !windows constraint stops the env-file, status-line and recording-hook assertions from compiling on Windows, where the replaced untagged files compiled them, and no Loosened-Check trailer names this."
    fix: "Leave the constraint in place and defer this finding to the run's parent. Card 13 asks for the constraint on the ground that the package's Windows build never ran these commands, but the deleted envfile_integration_test.go had no build tag and skipped only its POSIX-path rows on Windows, running the others there. The parent either accepts the lost Windows coverage or asks for the syscall-based process check to move to a !windows file so the table compiles everywhere. Unverified: whether any run of the tier holding these tests happens on Windows, and whether they passed there."
    origin: handler
  - id: F5
    severity: LOW
    class: design
    location: internal/shuttleengine/flow_test.go#TestStartupFlow_TrustPromptReadyAndDeath
    summary: "Every capture in the trust-prompt row is \"pane\", so the row cannot tell which capture reached TrustDismissSequence, which the deleted TestStartup_TrustPromptThenReady pinned."
    fix: "Give the table a per-row capture queue, and have the ATrustPromptIsDismissedThenReady row start with StartupPending, script the captures \"\" then a gate text, and want that gate text in TrustDismissCaptures. The deleted test used the script StartupPending, StartupTrustPrompt, StartupReady with captures \"\" then the gate text. Unverified: that the flow's status queue serves the extra tick unchanged, and that the row fails once a stale capture is passed."
    origin: handler
  - id: F6
    severity: LOW
    class: consistency
    location: docs/research/no-fake-other-modules/shuttle-reed.md:92
    summary: "The inventory's line-builder rows for claudeengine and codexengine do not cite lines_test.go or fixture_test.go, where the builders moved, as cards 14 and 20 ask."
    fix: "In docs/research/no-fake-other-modules/shuttle-reed.md, add lines_test.go to the test files of the claudeengine row \"Inline transcript lines, hook payloads, ...\", and add fixture_test.go to the codexengine row \"Rollout lines, other hook and transcript JSON\". Keep a listed test file only where it still writes inline lines of its own. Leave the verdicts and the preamble as they are."
    origin: lens:code-affected-set
  - id: F7
    severity: LOW
    class: scope
    location: internal/shuttleengine/fakes_test.go#failingPartEngine
    summary: "failingPartEngine, undismissableEngine, twoKeyEngine and dialogReed add only scripted data and were not folded into fakeEngine and fakeReed, as D4 and card 9 step 4 ask."
    fix: "Add fields to fakeEngine for a ParseEvents failure substring and a scripted trust-dismiss sequence (including an empty one), and to fakeReed for a settable pane and capture failure, or use its existing CaptureQueue and CaptureErr where they suffice. Point the callers at those fields and delete the four types. Unverified: every caller of the four types, so grep for each before deleting it."
    origin: lens:code-scope
  - id: F8
    severity: LOW
    class: design
    location: internal/shuttleengine/flow_test.go:141
    summary: "The session flow writes the unexported Runner.paneCwd mid-flow and takes its expected audit workdir from that field, where D5 asks a flow to drive only what the package exports."
    fix: "Build the fork rows' runner through the exported NewDetachedRunner with a pane directory apart from the anchor, as await_test.go does, drive Start and Wait through it, and expect the literal directory passed to the constructor. Unverified: that the detached runner takes the rig's fake reed, run directory and events seeding unchanged."
    origin: lens:code-scope
---

### [MEDIUM] The default re-prompt line's findings path is no longer asserted

**Location:** internal/shuttleengine/gate_pending_test.go:268

**Issue:** The deleted `TestGate_FailsOnceThenPassesOnNextTurn` asserted that the default line is one line and names the findings file.
D6 says an assertion on a value Go fills into a text moves to a row or flow.
The remaining tests of the default line build their expected text and pane captures from `gateRepromptText` itself, so a changed line still matches.
The trailer's claim that the gate list test fails to verify delivery when the sent line differs does not hold for that reason.
The gated flow uses a custom `Reprompt`.

### [MEDIUM] The codex creel rows can fail with "text file busy"

**Location:** internal/shuttleengine/codexengine/hookcmd_test.go#creelCases

**Issue:** `writeExecutable` runs inside each parallel row.
A sibling row's fork can inherit the open write descriptor, and the stub's exec then fails.
The deleted `TestCreelHookCommands` wrote one stub before its subtests, and claudeengine's table writes its shared stubs before going parallel for this reason.

### [MEDIUM] The after figures describe an earlier tree

**Location:** internal/shuttleengine/limitrule_test.go:1

**Issue:** The measuring call started at 20:14:16, and `bc50b9672` changed this file at 20:23:55.
Card 20 step 7 says any later change makes the figures stale.
`92c7af0ce` also labels the costs "integration-tier" where D7 asks for `tier1`.
No `_lym/landing/summary.md` exists yet, so the commit messages are the writer's only account.

### [MEDIUM] The hook table no longer compiles on Windows

**Location:** internal/shuttleengine/claudeengine/hookcmd_integration_test.go:1

**Issue:** The replaced `hookcmd`, `envfile` and `statusline` files carried no build constraint.
The `envfile` test skipped only its POSIX-path rows on Windows, so the card's premise that none of these commands ran there is not borne out by the code.

### [LOW] The startup flow cannot tell which capture was dismissed

**Location:** internal/shuttleengine/flow_test.go#TestStartupFlow_TrustPromptReadyAndDeath

**Issue:** The cut commit names the flow's dismissed capture as what holds the deleted test's rule.
With one repeating capture the assertion admits a stale one.
`TestRun_Wait_StartupWindow` asserts the capture too, over a queue of one capture as well.

### [LOW] The inventory does not cite the builders' new homes

**Location:** docs/research/no-fake-other-modules/shuttle-reed.md:92

**Issue:** The builders now live in `claudeengine/lines_test.go` and `codexengine/fixture_test.go`, and neither row names its file.

### [LOW] Four data-only wrappers remain

**Location:** internal/shuttleengine/fakes_test.go#failingPartEngine

**Issue:** D4 has scripted data such as panes, events and failures set by options on the standing fakes.
These four add no capability.

### [LOW] The session flow writes an unexported field

**Location:** internal/shuttleengine/flow_test.go:141

**Issue:** The fork rows set `fx.Runner.paneCwd` between `Start` and `Wait`.

## Rejected

- Claude's `ValidateBatchingNudge` bounds other than `lookup_run` lost their rows (handler): the test-economy rule asks for no row per refused key, the kept case reaches the same loop, and a Loosened-Check trailer names the removal.
- The moved production rules change behaviour (handler and `code-correctness`): none found, and the eager `unawaitedShellsPastBound` read in `expiredTurnEnd` only reads.
- The `!windows` constraint breaks the Windows test build (handler): `GOOS=windows go vet` over the three packages passes.

The `code-affected-set` fork reports leaving `.scratch/lens-affected-removed.txt`, `.scratch/lens-affected-added.txt` and `.scratch/lens-affected-gone.txt` behind.
They lie outside this review's write surface and were not removed.
