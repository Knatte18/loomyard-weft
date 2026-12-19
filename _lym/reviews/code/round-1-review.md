---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: lymnet/testkit/farmkit/farmkit.go#awaitState
    summary: The bind wait of a listener's first start at fresh paths still polls the state record every 5 ms, since the farm directory does not exist until farmlisten.Run creates it, so the watch fails and the fixed poll the Goal asks to replace remains on the common path of StartListener and StartOnAddressFrom.
    fix: "In awaitState in lymnet/testkit/farmkit/farmkit.go, when filepath.Dir(paths.State) does not exist at the start of the wait, open the watch on its parent instead (watch.Watch(filepath.Dir(stateDir), filepath.Base(stateDir))), and on each wake re-check: once the state directory exists, close the parent watch and open the watch on the state directory with the record's base name, then read the record. Open each watch before the read that follows it, as the current code does. Keep the 5 ms time.Sleep fallback only for when neither the state directory nor its parent can be watched. The farm directory is created by os.MkdirAll at lymnet/farmlisten/run.go:109 and its parent is the ShortDir that ShortPaths makes, which exists before start calls awaitState; for ShortPaths called with extra path parts, such as lymnet/farmserve/listenersocket_integration_linux_test.go:388, the parent may also be missing and the fallback still serves. Update awaitState's doc comment to state the parent watch."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlive/peerservice_integration_linux_test.go#stayLinked
    summary: stayLinked returns as the third new weighing line is logged, but that line sits at the top of pushRelease, before the push decision and SendRelease, so the last counted round's push is not yet decided when the caller reads pushes() and the doc comment's claim that the rounds in which it could push have passed holds for two rounds, not three.
    fix: "In stayLinked in internal/farmlive/peerservice_integration_linux_test.go, wait for strings.Count(log, roundLine) >= from+4 and name it four more link rounds in the waitFor description, and reword the doc comment to say it returns once three more rounds in which the machine could push to its peer have been decided and sent, since writeLink (lymnet/peerservice/link.go) runs pushRelease synchronously each round and so a later round's line follows the earlier round's send. Unverified: that the changed wait still fails the test once a push is sent in one of the three rounds; no run was made."
---

### [MEDIUM] The first bind wait of a listener still polls every 5 ms

**Location:** `lymnet/testkit/farmkit/farmkit.go#awaitState`

**Issue:** `awaitState` opens its watch on `filepath.Dir(paths.State)`, the farm directory that `farmlisten.NewPaths` places under the hub scratch directory (`lymnet/farmlisten/state.go:35-38`).
`farmlisten.Run` creates that directory only as its first step (`lymnet/farmlisten/run.go:109`), and `start` launches `Run` in a goroutine and calls `awaitState` at once.
On a fresh `ShortPaths`, the directory is almost always missing when the watch opens, so `watch.Watch` fails, `replaced` stays nil and the whole wait runs the 5 ms `time.Sleep` loop.
That is the common path of `StartListener` and `StartOnAddressFrom`, which farmlive's tests reach, so a fixed poll interval the Goal asks to replace with a wait on its event remains.
`waitUntil` in the same diff already handles the missing directory by watching its parent until the directory appears.
The summary's account that "If the directory can't be watched, the old 5 ms poll still runs" is accurate but does not say this is the usual case for a first start.
The cost is small, since a bind takes milliseconds, which fits the summary's 0 s `sleep_seconds` after rows.

### [LOW] stayLinked counts a round whose push is not yet decided

**Location:** `internal/farmlive/peerservice_integration_linux_test.go#stayLinked`

**Issue:** `roundLine` is logged at `lymnet/peerservice/release.go:33`, before `HeldRelease`, the serial checks and `SendRelease`.
`writeLink` runs `pushRelease` synchronously each round (`lymnet/peerservice/link.go:290-321`), so the line of round N+1 proves round N's push was sent, but the line of the last counted round proves nothing about that round's push.
`stayLinked` returns on the third new line and the callers read `pushes()` at once, so only two of the three rounds its doc comment counts have been decided.
Earlier rounds' pushes have at least one recheck, 2 s, to reach the peer's log before the check, so they are observed.
The old 6 s sleep covered roughly the opening round and two rechecks, so the coverage is about the same, but the doc comment overstates it.

## Rejected

- `RestartListener`'s `time.Sleep(50 * time.Millisecond)` retry in `lymnet/testkit/farmkit/farmkit.go`: it waits for the kernel to release an address in `EADDRINUSE`, which offers no event to wait on, so it is outside the Goal.
- `waitUntil` keeps a watch on a replaced directory's dead inode: no call site replaces a whole directory; `Deploy.keep` (`lymnet/farmlisten/deploy.go:180`) and `lymrelease.WriteRelease` write files inside one, and the backstop would end the wait anyway.
- The `/proc/<pid>/exe` wait in the peer service test watches the meetings directory, not `/proc`: the receiver restarts by `syscall.Exec` under the same pid (`lymnet/farmserve/peerservice.go:358`), and its new link writes the meeting record after the exec, so the wait gets an event after the change it waits on.
- Lines from an earlier process left in the shared log buffer: `stayLinked` counts from the line total at its call, so earlier lines never count toward the three.
- `awaitState`'s bind-failure, listener-ended, read-error and timeout paths: each gives the same result and message as before for every farmkit caller; on a timeout that coincides with the listener's end, it now reports the listener's error, which is the more exact report.
- The Measure section: the summary gives before and after `sleep_seconds` and CPU for both tiers, says the tier 1 rows ran on different hosts and do not compare, and makes its one improvement claim on the tier 2 rows, which ran on one host.
- Changed tests of other farmkit users left unrun: the rubric's `Changed tests left unrun` section reads `none`, so there is no finding to raise.
- The added debug line in `lymnet/peerservice/release.go`: it is what makes a link round observable to the test, and the tests still run real services, so it is in scope under the Goal and its Limits.
