```yaml
lens: row-validity
outcome: reported
```

Task: row-validity lens over the 18-card plan. Defects only.

**1. BLOCKING: card 15, `TestServerLogsToItsRAMRoot` cannot pass on the stand-in.**
- The test requires the RAM root log to hold a line with `spawning tier command`. That line is `gaterun`'s.
- The server now runs `farmstart.Jobs`, which starts its commands through `lymnet/spawn`, whose line reads `spawn: starting a process`.
- Card 14 takes the spawn-line assertions out of `TestRunnerMode` only. Card 15 lists this test with "what they assert unchanged".
- Evidence: `internal/farmserve/ramroot_integration_linux_test.go`, the closing loop over `"farmserve: connected", "spawning tier command"`; `lymnet/spawn/spawn.go`, `Run`.

**2. BLOCKING: card 12, an existing floor row loses its floor.**
- `TestRun`'s row `AGitBelowTheFloorRefusesTheProvision` hand-builds `farmserve.Options` with `ToolLines` and expects "the farm's git fails lym's floor".
- The card moves the floors into `Options.Floors`, but lists neither `TestRun` nor its options helper. It also gives no meaning for a zero `ToolFloors`.
- With empty floors nothing is refused, so the row fails.
- Evidence: `internal/farmserve/serve_test.go:219`, `:631`, `:641`.

**3. BLOCKING: card 14, the own-user flows in `internal/farmlive` panic.**
- They call `farmserve.Run` in the test process. Card 12 makes `servedLanguages` panic until `UseLanguages` was called.
- The server path reaches it through the Hello's toolchains and the toolchain staging sweep.
- Card 14's `testmain_test.go` is described as the hermetic entry point alone. It names no `UseLanguages(gateslot.FarmFacts(...))` call, and `UseLanguages` is not under Uses.
- The pushed-release rows also need `Options.TempDir` for `checkPlugin`. Neither card 12 nor card 14 says what a nil one means.
- Evidence: `internal/farmserve/provision.go:220`, `:388`; `internal/farmserve/installedrelease_integration_linux_test.go:53`; `internal/farmserve/push.go:52-56`, `:210`.

**4. MEDIUM: card 14, the replacement for `checkRefused` does not see the refusal in `TestUpdate`'s probe rows.**
- The listener fills `Farm.ReleaseSerials` from the Hello, once, at connect.
- A failed probe ends in `giveUp`, then `refuseRuns`, and the connection stays open. So the refused serial is not in the state until the farm redials.
- The affected rows are `AnUpdateWhoseProbeFails…` and `AnUpdateWhoseProbeRefuses/*`. They need a listener restart the card does not plan.
- The field also merges running, pending and refused serials, so "after the repin it names none" is false as worded: it names 30.
- Evidence: `internal/farmserve/update.go`, `await` and `giveUp`; `internal/farmlisten/accept.go`, `hub.greet`; `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`, which restarts the listener before it reads serial 20.

**5. MEDIUM: card 14, the folded row "one the machine holds already" does not fail if the code is wrong.**
- Its distinct behaviour is that `recordCurrentRelease` writes a record an install leaves out.
- The card asserts only `ErrRestart` and the installed build, and that build is in place before the push. Today's row checks `hello.ReleaseRunning != 30`.
- The row also reaches `installOwn` only when the server's `BuildID` differs from the release's `lym`. With equal builds the push goes to `storeRunningRelease`, which returns no `ErrRestart`. The card states neither condition.
- Evidence: `internal/farmserve/ownrelease.go`, `recordCurrentRelease`; `internal/farmserve/push.go`, `receivePlugin` and `storeRunningRelease`; `internal/farmserve/ownrelease_integration_test.go`.

**6. MEDIUM: card 9, the negative rows of the two provision tests lose their end marker.**
- Today `h.provision` runs synchronously and the connection closes after it, so "0 provisions" and "0 end frames" are proven.
- Through a real listener, `Open` runs in its own goroutine. A test that closes early passes `AFarmOfAnEarlierProtocol` and `AFarmThatHoldsBothGetsNone` even when the code sends frames.
- The card names no later frame or state that marks the end.
- Evidence: `internal/farmlisten/provision_frames_test.go`, both tests.

**7. MEDIUM: card 17, the `sshd` flow test's inputs cannot reach the entry as described.**
- The container root is a fresh tmpfs. The card binds system directories, but not the test binary or the files `EntryFlags` names, such as the policy file and probe recordings.
- Those lie in the test's 0700 run directory, and the forced command runs as `lymfarm`. They must be bound or copied to a path that user can read.
- Evidence: card 17's list of the root's contents; `lymnet/internal/tempdir/tempdir.go`, `openRoot`; `internal/testkit/farmkit/probes.go`, `ProbeFlags`.

**8. MEDIUM: card 17, the login needs `UserKnownHostsFile` and `ExitOnForwardFailure`, and the card names neither.**
- `SSHCommand` sets `StrictHostKeyChecking=accept-new`, so each run would record its new host key in the operator's own known-hosts file. A second run would then refuse the changed key.
- Without `ExitOnForwardFailure=yes`, a denied reverse forward is only a warning. The entry still prints its ready line, so "the same request … fails" would not fail.
- Evidence: `lymnet/peerengine/ssh.go`, `SSHCommand`; `internal/farmserve/entry.go`, the `EntryForward` case.

**9. LOW: card 17, `sshdSkip`'s branch for a farm run is unreachable from its one test.**
- The flow test "skips inside a farm run as the other namespace tests do", so it ends before a missing range or `no_new_privs` is judged there.
- The declared signature `sshdSkip(lookPath, hasIDs bool)` takes neither the farm-run fact nor `no_new_privs`, though the text decides on both.

**10. LOW: card 12, `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` becomes a check against its own input.**
- `TestMain` hands in `netkit.ShippedFarmLanguages()` and the test then compares with that same set. The `languageOf("none")` check is vacuous, since the set holds no `none`.
- `TestFarmLanguageFacts_MatchTheShippedTable` holds the real behaviour. Delete the test or fold what is left.
- Evidence: `internal/farmserve/language_test.go:44-64`.

**11. LOW: card 11, `TestAJobWithAGuardOrAPrebuildIsRefused` is a test of its own for one refusal of test support.**
- The test-economy rule admits that only for a case that broke before or guards something critical. A row in card 12's contract test could hold it.
- It is also planned at tier1 though it starts nothing, and `PATTERN-test-speed` asks for the lowest tier that fits.

**12. LOW: card 12, the contract test's missing-directory row contradicts its comparison rule.**
- The test compares whole `RunResult` values with only the timings zeroed. That row expects each side to name a refusal, and `gaterun`'s text differs from the stand-in's. The card should exempt `Refusal`'s text.
- Evidence: `internal/gaterun/attempt.go`, the "could not start the shell" refusal.

**13. LOW: card 3, the success case of `AcquireWithin` is timing-bound.**
- It expects true once another goroutine released the lock, under "short waits of its own". On a loaded machine the wait can pass first. Give that case a generous wait and keep the short one for the failing case.

Calls made:
1. `lymnet/spawn/spawn_test.go`, `filelock_test.go` and the skip patterns in `internal/gatecli/counters.go`: cards 2, 3 and 17 build on them and I had only names.
2. `provision_frames_test.go` and part of `state_test.go`: card 9 rewrites these tests and their bodies were not in context.
3. `ownrelease.go`, `installedrelease.go`, their tests and the rest of `push.go`: card 14 folds them and I had only summaries.
4. A grep for hand-built receivers, floors and guards in `internal/farmserve`'s tests: needed to judge card 12's nil seams.
5. `ramroot_integration_linux_test.go`, `connection_test.go` and the helpers of `runsession_integration_linux_test.go`: card 15 moves them onto the stand-in.
6. `update.go`, `update_test.go`'s helpers and `lymrelease`'s exported functions: needed to check when a refusal reaches the listener.
