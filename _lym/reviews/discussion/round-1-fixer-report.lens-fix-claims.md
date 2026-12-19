```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked the claims the fix added or rewrote against the code at HEAD.

Every claim I checked holds against HEAD:

- D2 farm fallback: the three `tier0` tables exist in `internal/gatecli/farmroute_test.go`, at lines 35, 228 and 287. `runFallbackCase` asserts one held slot and the lease released during the local attempt.
- D2 farm fallback paths: each path the bullet lists exists in `internal/gatecli/farmroute.go`, and so does each budget re-run end, with matching `fallbackCases()` rows.
- D2 peer stay-here: `TestChoosePeer` is at `lymnet/farmcore/peers_test.go:13`. The peer-bar rows of `TestFarmBar` are at `farmroute_test.go:134-137`.
- D4 merge:
  - Both tests call `newFarmRig` and carry `//lym:only finalize`.
  - `requireSubordinateIDs` and `farmkit.SkipInsideFarmRun` sit in `internal/gatecli/farmlink_integration_linux_test.go`.
  - The peer-link test has neither skip.
- D4 markers:
  - The listener life cycle, the lease flow and the worktree flow all carry `//lym:only finalize`; the listener life cycle's marker is at `farmrun_integration_linux_test.go:554`.
  - `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` at `farmattempt_integration_linux_test.go:68` has no marker.
- D4 lease flow: it runs the `noFarm` rows and the listener rows (`farm == nil`) of `fallbackCases()`, at `farmrun_integration_linux_test.go:804-818`.
- D5 `TestFarmPair`:
  - The root case is inside `TestFarmPair`, which starts at `pair_integration_linux_test.go:126`.
  - `resolveSSHTarget` refuses any user that is not `lymfarm` (`farmssh.go:147`), so `alice` is refused.
  - The refusal fills in the destination's user and the farm user name, so it does name the users Go fills in.

no findings

Tool calls I made beyond my context:
- I grepped `pair_integration_linux_test.go` for `TestFarmPair` and `isolatedSSH`, to confirm the root case sits in `TestFarmPair`. My context showed lines 150-180 without the function's name.
- I grepped the integration tests for the listener life-cycle test and its marker, to check the D4 claim that the kept farm flows are all `//lym:only finalize`. My context did not show that test.

I created no throwaway repository.
