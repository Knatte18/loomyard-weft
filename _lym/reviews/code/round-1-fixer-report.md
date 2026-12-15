---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

- F2: `pattern/PATTERN-tent-git-writes.md`, the start-check bullet now states that no check start runs in state n/a.
- F3: `pattern/PATTERN-agent-addressing.md`, a sender is tented by the hub's tenting state.
- F4: `internal/hubview/actions.go`, `checkTentingApplies` refuses the tenting write in state n/a, and also when the header facts do not read.
  It uses the existing `Hub.ReadHeader`, so the hub interface is unchanged.
  The change description's claim that a hand-crafted post is harmless is replaced.
- F5: `docs/hub-view.md` describes the n/a display and the refusal.
- F6: `pattern/PATTERN-strand-broker.md`.
- F7: `internal/shuttleengine/doc.go`.
- F8: `internal/beamcli/doc.go`.
- F9: `internal/creelengine/doc.go`.
- F10: `internal/strandbroker/refusal.go`.
- F11: `_lym/landing/summary.md`, blast radius `tenting`; `lym loom validate-description` passes.
- F12: `internal/shuttlecli/tentingset.go`, an n/a click answers a message with a nil error.

### Outside the findings

- `internal/testkit/tmuxrec/testdata/`: the recordings were written again from real tmux.
  The guard tests that replay them failed (guard tier0 and tier1) because the branch had changed reed's status bar without re-recording them.
  They pass after the re-recording.

### Repair after the verify gate

The verify command failed at tier1 on the farm machine, whose kernel cannot enforce tenter.
`TestGate_ARefusedTenterStartRunsNothing` and `TestSandboxNew_DeploysInsideTenter` still expected a refusing tenter to stop the run there, where tenting is n/a.
The fix-round calls before it ran those packages at tier0 only.

- `internal/gatecli/test_integration_test.go` and `internal/hardencli/cli_integration_test.go`:
  in state n/a each now asserts a successful run outside tenter; on an enforcing kernel the assertions are unchanged.
  The commit carries a `Loosened-Check:` trailer for each.
- Both passed on the farm machine (n/a) and on this host (enforcing).
  Red-checked on the farm with `Config.TentingState` made to ignore the kernel check: both failed with the refused start.
- `lym gate test --tier 1 --guards` over the diff scope then passed.

### Second repair after the verify gate

The next verify run failed with `signal: killed` in `internal/reedengine`, outside any test, 15.29s in.
That is `reapExitTimeout` plus a little: `TestStrandIdentityRecords` scripts fake panes with pids 555 and 999, and removing a strand waits for them and then force-kills them.
On the farm machine's small pid space one of them can be the test binary itself.
A temporary trace of every reaped pid, since removed, showed that this test is the only one in `internal/reedengine` that reaps a made-up pid, at tier 0 and tier 1.

- `internal/reedengine/identity_test.go`: the two pane pids are now `recordPanePID` and `namedPanePID`, above the largest pid Linux assigns (`1<<22`).
  No assertion changed.
  Not red-checked, since the failure depends on which pid the test binary draws on the farm.
- The commit message carries a stray `Loosened-Check: none` line; no check was loosened.
- `lym gate test --tier 1 --guards` over the diff scope then passed: 36208 passed, 0 failed.

One earlier run of that call failed once in `internal/cardverify`
(`TestRunner`, "a raw line runs inside the tenter Confine returns", `exited 126`), a test and package this branch does not touch.
It passed in the three full runs before and after, and I did not change it.
Exit 126 on a script that was just written and run suggests the usual race of executing a file a parallel test's fork still holds open for writing; I did not confirm that.

### Tests and red checks

- `TestServer/TentingWriteInStateNotApplicable` (new row): red-checked with the call to `checkTentingApplies` disabled.
  It failed, the server going on to start the config child and panicking on the stub server.
- `TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec` (changed): on a kernel that cannot enforce tenter it now expects 422,
  and it skips the held tenting write there.
  Its n/a branch ran and passed in the tier1 call on the farm machine; this host runs the enforcing branch.
  The n/a branch is not red-checked.
  On an enforcing kernel the assertions and the re-exec counts are the same as before.
  The commit carries a `Loosened-Check:` trailer.
- No test covers the n/a click of F12 or the refusal on unreadable header facts.

The last gate calls passed, with `--guards`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, "off Linux" claim left in `docs/overview.md` and `internal/gatecli/doc.go`: fixed.
- fix-code-consistency, MEDIUM, `docs/overview.md` keys the dobby's upkeep on the raw switch: fixed.
- fix-code-consistency, LOW, `internal/creelengine/server.go` and `internal/creelcli/doc.go` name the hub's switch: fixed.
- fix-code-consistency, LOW, `internal/claudecli/doc.go`, `internal/gatecli/doc.go` and `internal/hardencli/doc.go` say the raw switch starts tenter: fixed.
  The same wording in `internal/shuttleengine` (`doc.go`, `tenter.go`, `open.go`) was fixed with it.
  `docs/research/` is left as written, since it records past runs.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
