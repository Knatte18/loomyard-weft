```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points and checked that each Goal point is built.

**Decisions** (Goal points of the board entry; the record has no `Added after Discussion` entries):
- G1: push on events instead of a timer: a row ends, a run lands, a run stops or is taken over, the board changes.
- G2: a max-age fallback of about 10 minutes.
- G3: a milestone or the fallback triggers one hub-wide push round.
- G4: landings and board changes still go out at once.
- G5: a test shows a row's end triggering a round, and the fallback pushing work in a row that has not ended.
- G6: a network failure against a host makes every pusher and git network call on the machine to that host wait, across hubs.
- G7: the wait starts at about 2 minutes, doubles on each further failure, and a success clears it.
- G8: a refused push keeps its per-branch backoff.
- G9: a test shows one network failure holding back another hub's push to the same host until the wait ends.

**Per change → decision:**
- C1: the `internal/hostwait` package (`Gate`, `Record`, `HostOf`, `doc.go`), `gitexec/hostgate.go`, the `runCoreWithin`/`runRemote` split and the `gitexec` doc "Host wait" section → G6, G7, G8.
- C2: `lymdirs.HostWaitDirName` → forced by C1.
- C3: `transport.go` `subcommandAt` refactor → forced by C1, for `repositoryArg`.
- C4: commit b50fffb3, `HostOf` reading `ext::` as no host → forced by C1, a fix of its own regression.
- C5: `pushledger` milestone (`MarkMilestone`, `LastMilestone`, `MilestonePath`, `timeRecord`, the entry skip in `readEntries`) → G1, G3.
- C6: `runpusher` `awaitDue`/`nextDue`, the max-age path, the removed wall-clock rounds (`nextRound`/`roundAt`), `waitForWake` watching the milestone file, `MarkMilestone`/`StartMilestone` → G1, G2, G3, G4.
- C7: `battencli/commitstatus.go` and `loomcli/wiring.go` commit seams calling `StartMilestone` → G1 (row end, stop); `commit-records` park and teardown are stops too.
- C8: `fabricengine` `PushMaxAgeKey`, `PushTiming.MaxAge`, `template.yaml`, `configreg_test.go`, `loomcli/pusher_test.go` → G2.
- C9: `fabricengine.IsPushNetworkFailure`, `Deps.NetworkFailure`, the `recordAttempt` network case keeping the base interval → G6, G8.
- C10: tests (`hostwait_test.go`, `run_test.go` rows, `newdeps_integration_test.go`, `ledger_test.go`) → G5, G9, and forced by C5 and C6.
- C11: docs (`runpusher/doc.go`, `pushledger/doc.go`, `loomcli/pusher.go` help, `PATTERN.md`, the `pattern/` pair-remote, daemon-wakeups and lym-files files) → forced by C1, C5, C6.
- Changes that trace to no decision: none.

**Per decision → changes:**
- G1: C5, C6, C7. A landing and a synchronous board push mark no milestone (finding 1). A takeover is pushed by the taking machine's synchronous `TakeOverRun` push, which the diff leaves as it was.
- G2: C6, C8.
- G3: C5, C6. Partial for landings (finding 1).
- G4: C6 (`nextDue`'s board and landing case).
- G5: C10. Partial (finding 2).
- G6: C1, C2, C3, C4, C9.
- G7: C1.
- G8: C1 (`noteHostOutcome` leaves the wait alone on a refusal), C9.
- G9: C10. Partial (finding 3).

**Findings**

1. MEDIUM · scope · `internal/runpusher/run.go:509-511` (`awaitDue`)
   A landing's push never marks a milestone, so a run landing does not trigger the hub-wide round that G1 and G3 ask for.
   `awaitDue` returns on `entry.PushNow` before `nextDue` runs, and only `nextDue` returns `marks`.
   The landing seams always set PushNow before starting the pusher: `battencli/land.go` `PushLanded` (≈lines 160-169) and `loomcli/landingdeps.go` `landLocally` (≈1140-1149, `markPushNow`).
   So the attempt that pushes a landing goes out unmarked, and the hub's other owed records wait for another milestone or the max age.
   The synchronous board owner write (PATTERN-pair-remote, "These pushes stay synchronous") bypasses the pusher and marks nothing either.
   This contradicts the change description's claim that the board's and the landing target's pushes "mark one too".
   Evidence: `run.go:509-511`, `run.go:550-551`, `battencli/land.go:160-169`, `loomcli/pusher.go:180-188`.

2. LOW · scope · `internal/runpusher/run_test.go:506-518` (`AMilestoneMarkedForAnotherTargetEndsTheWait`)
   G5 asks for a test of "a row's end triggering a round".
   The row calls `runpusher.MarkMilestone` directly and shows one waiting pusher woken.
   No test drives the row-end path, the commit seam's `StartMilestone` in `battencli/commitstatus.go:175` or `loomcli/wiring.go:233`, into a milestone.
   The fallback half of G5 is built (`AnAttemptWithNoMilestoneSinceItsWorkBecameOwedWaitsTheMaxAgeAndMarksOne`, `run_test.go:519-531`).

3. LOW · scope · `internal/hostwait/hostwait_test.go:574-592`
   G9 asks for a test of one network failure holding back another hub's push.
   The test drives two `hostwait.Gate` values and never a push through `gitexec`.
   The wiring that makes a push wait (`gitexec/hostgate.go` `remoteHost`/`awaitHost`/`noteHostOutcome`, `gitexec.go:264-270`) has no test.
   The change description admits this ("No test drives `gitexec`'s host wait end to end").

Throwaway repositories created: none.

Tool calls:
1. `areacli/deploygit.go` `gitIn` and the `StartPush` callers: the manifest lacked whether area git goes through gitexec and which other callers use the milestone seam.
2. `loomcli/commitrecords.go` and the seam in `wiring.go`: needed to see whether `commit-records` shares `StartMilestone`.
3. `loomcli/driverprompt.go` `driverRecordsCommand`: needed to see when `commit-records` runs (park and teardown), to trace it to G1.
4. The takeover sites list: needed to trace G1's takeover event.
5. `fabricengine/takeoverwrite.go` and `adoptcli/foreground.go`: needed to see whether a takeover commits a transition or pushes synchronously.
