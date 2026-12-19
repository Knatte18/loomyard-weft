```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I found what calls, reads or describes it, and checked whether the diff left that set right.

**Per-change list**

- `pauserecord`: `NetworkContext`, `AdmitContext` and `WithGate` added; `Network` and `Admit` now wrap them.
  - Callers that switched to the carried gate: gitexec `runCoreWithin`, githubclient `RoundTrip`, gitrepo `HoldRemoteRefs`, `tryHoldCommonDirLock` and `pushManyInRound`, fabricengine `Bolt.Pull` and `PushPairAnchored`. Covered.
  - Callers left on the installed gate: fabricengine `landing.go:38`, `pull.go:647`, `takeoverwrite.go:91`, `boltpushretry.go:30`, `coalesce.go:31`, `pendingflags.go:126`, `pushanchored.go:155` and `bolt.go:259`. Their docs still say "process's pause gate", which is still true for them. Covered.
  - `gitexec/hostgate.go:195` `probeHostWithLsRemote` stays on the installed gate while it serves a call that carries a gate. Not covered (F1).
  - `pauserecord/doc.go`: updated. Its line naming a dobby describes why `WithGate` exists, not a rule other code must follow, so I judge it no `PATTERN-code-conventions` violation.
  - Pattern background `PATTERN-gitrepo-client-boundary.md` "Remote-refs lock" still describes a process-wide admission. Not covered (F2).
- The ctx-taking runners in `gitexec` (`RunGitContext`, `RunContext`, `RunWithinContext`) and the removal of `RunWithin`:
  - `cmd/lym/tierpurity_test.go` `bannedTokens` matches whole names. The removed token names a function that no longer exists, and the guard at line 143 forces a token for every exported run function. Covered, not loosened.
  - `cmd/lym/gitrepoboundary_test.go` `gitexecEntryPoints`: updated. Covered.
  - `gitexec/doc.go`: updated. Covered.
  - A grep finds no `RunWithin` reference left. Covered.
- `gitrepo.NewContext` and `callContext`, used in `run`, `runChecked`, `runCheckedWithin`, the lock admissions and the push round:
  - `gitrepo/doc.go`, `HoldRemoteRefs` and `TryHoldRemoteRefs` docs: updated. Covered.
  - `TryHoldPushRound` doc (`pushround.go:67`) is stale. Not covered (F3).
- `fabricengine`: `SyncOptions.Context`, `FetchPairTips(ctx, …)`, `FetchRecords(ctx, …)` and `snapshotReader.network`:
  - Callers in `battencli` `catchup.go`, `codetipsettle.go` and `arm.go`, plus the tests: updated. Covered.
  - The `Pull` and `PushPairAnchored` docs: updated. Covered.
- `pairteardown.RunPush.Context`: `PushRun` and `HandOverOwnedElsewhere`, with the doc's "Of push it reads only…" line, are updated. Covered.
- `battencli.HubCatchUp(ctx, …)`: callers in `adoptcli/deps.go`, `beamcli/dobbydeps.go`, `wireCatchUpSeams` and the tests are updated. Covered.
- `setGateSlug` renamed to `gateNetworkCalls`: its one caller in `wire.go` is updated, and a grep finds no other reference. Covered.
- `tendercli.PassGate` and the `processGate` split: the file header of `gate.go` and `doc.go` are updated. Covered.
- `docs/overview.md`: the dobby paragraph gains the two lines about the carried gate. Line 445 ("the network gate every lym process in a hub runs under") stays true. Covered.
- Commit messages: `dbcb1362` carries a `Root-Cause:` trailer. Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: no test check was widened. No PATTERN change is declared, and the diff edits no `PATTERN.md`.

**Findings**

1. **F1. MEDIUM, design.** `internal/gitexec/hostgate.go:194-195`.
   - A remote call made under a carried gate can probe the host with `ls-remote` while it waits out a host wait. That probe still goes through `pauserecord.Network` and the installed gate, because `awaitHost` takes no ctx.
   - In the dobby, which installs no gate, a pass's host probe therefore goes out during a pause unheld and unmarked.
   - The probe's own doc says it "passes the process's network gate, so a pause holds it as it holds any remote call", which is no longer true for a pass.
   - Evidence: `hostgate.go:191-195` and `gitexec.go:301-307`.
2. **F2. LOW, consistency.** `pattern/PATTERN-gitrepo-client-boundary.md:123-128`.
   - The rule background still says the process passes the pause gate and "its network calls all pass the gate at once until it releases the lock".
   - After this diff, an admission belongs to its gate: a carried admission passes only the calls under that gate, and a process admission passes none of them (`hold.go` `AdmitContext` doc).
   - The diff leaves the rule document describing the old process-wide admission.
3. **F3. LOW, consistency.** `internal/gitrepo/pushround.go:67`.
   - The `TryHoldPushRound` doc still says "It passes the process's pause gate before it takes the lock".
   - It calls `tryHoldCommonDirLock`, which now admits through the handle's carried gate (`remoterefslock.go:107`).
   - The diff updated the matching line of `TryHoldRemoteRefs` but not this one.

No throwaway repositories created.

Tool calls:
1. Grep of the docs, patterns and comments that name the process gate, `RunWithin` or `setGateSlug`: my context did not show the stale descriptions outside the diff.
2. `pushround.go:55-75`, the pattern files' gate wording and the fabricengine, battencli and githubclient `doc.go` files: to confirm the stale `TryHoldPushRound` doc and find the rule-document mentions.
3. `PATTERN-gitrepo-client-boundary.md:115-135` and the `awaitHost` and `hostProbe` call path in gitexec: to check the rule text and whether the host probe gets the call's ctx.
