```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens. I checked that every sentence the fix added or rewrote holds against the code at HEAD.

**MEDIUM: decision-record.md D2, the generation-classification pin bullet**
- **Changed text:** "today these answers reach the absent and unidentifiable verdicts (`TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession`)". The wording came over from the reviewer's proposed fix.
- **Summary:** the test it cites reaches only the unidentifiable (unprobeable) verdict. Nothing shown reaches an absent verdict. The other tests that use `answerGenerations` answer the engine's own session as live, a third verdict the bullet leaves out.
- **Evidence:**
  - `internal/reedengine/generation_test.go:166-169` scripts only "worktree" (live) and "svc-orig" (unprobeable). The recorded session is "svc-orig", and the test asserts the error "did not answer reed's identity probe" (`:179-186`). No recorded session absent from the map is driven there.
  - The other `answerGenerations` callers, `internal/reedengine/calleefailures_test.go:54` and `internal/reedengine/spawn_test.go:118`, map `e.SessionName()` to a live answer.
  - So "absent" is unsupported by the cited test. The verdict set should name what those tests reach (unidentifiable, plus live through the spawn and callee-failure tests), or mark absent as unverified.

All other changed claims hold:
- **logcapture:** `Capture` and `CaptureVerbose` repoint the logger's output and verbosity (`internal/testkit/logcapture/logcapture.go`). `SetDurableSinkDir` is reset in a cleanup at `placewindowchild_integration_test.go:129`.
- **tmuxrec recordings:** all 4 recordings under `internal/testkit/tmuxrec/testdata` hold `rename-window`, the strands marker, `status-format` and `window-size`.
- **Strand-window target:** `list-panes -s` then `list-windows` (`windowtarget.go:45,56`). The fake's `@0` window and its default empty answer are in `faketmux_test.go:24,45-61`.
- **Dead-holder reclaim:** the reclaim sites in `strand.go` and the test at `strand_integration_test.go:248` are where the fix says.
- **pruneWindowGroups:** it makes no tmux call (`ownwindow.go:339-350`).
- **D4:** the tmux(1) paraphrase matches the man page text. The `bindings.go`, `lifecycle.go` and `tmuxconf.go` sites hold.
- **TestSmokeOrphanSession steps:** the subtests at `smoke_staterecovery_test.go:248,273,298,318` include "TheNamedRemedyClearsTheRefusal", and the down subtest asserts the session stays alive.
- **Sibling down:** the teardown subtest checks the sibling's session, agent subtree and backing server (`smoke_teardown_test.go:119-133`).

I created no throwaway repositories.

Tool calls:
1. Bash over the logcapture source, the tmuxrec testdata greps, the generation_test test list, the smoke_staterecovery and smoke_teardown subtests. My context held none of these.
2. Bash over the `answerGenerations` callers, the `TestAdoptPaneGenerationLocked` body and the orphan down and remedy subtests, to check the verdict claim and the D6 step claims.
