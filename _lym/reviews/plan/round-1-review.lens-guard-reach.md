```yaml
lens: guard-reach
outcome: reported
```

**Per guard — reachable or not**

- C1 `TestMux` row (late frame → control after `Unregister`): reachable.
- C2 skip of missing-on-disk and gitlink-directory listed paths: reachable via the test's fixture.
- C3 `identityOf` returns stamp when no `vcs.revision`: reachable (the farm's `-buildvcs=false` prebuild).
- C4 `RunAttempt` prebuild refusal: reachable from a failing build — and also from a prebuild the attempt's timeout ends, where it turns a timeout into a no-verdict (F6). Start refusal, timeout flag, 134 crash code: reachable.
- C5 mount failure → serve on with no RAM root: reachable (a server in a user namespace cannot create `/srv/lf`); remount refusal: reachable with `-test-size 1m`.
- C6 runner exit on closed stdin: reachable (input EOF cancels ctx → group kill). Undecodable request exits 1: reachable. HOME/TMPDIR/slot row: reachable. The one-slot pool's purpose — a nested `lym gate test` inheriting the slot — **not reachable** (F2).
- C7 scheduler busy below 4096 MB, failing-`freeMB` refusal, cancel of queued, grant-after-cancel: reachable via fakes. `../escape` refusal, low-free-space flag: reachable. Server kill on runner outliving timeout+2×grace: **not reachable** by the row's `sleep 600` input (F1).
- C8 second-farm refusal, protocol-mismatch refusal, lost-connection error, ctx-end cancel: reachable. 8 MiB cancel: reachable with a non-reading client.
- C9 version refusal: reachable only in the window before `drainWhen` sees a replaced binary — reachable. `SocketCause` >108 bytes, stale-socket replacement: reachable. Drain refusals: reachable for a queued lease and an active run; a granted-but-unstarted lease is unspecified (F4). Drain on `gate.farm.listen` change: bypassed by `startFarmListener`'s end path (F3).
- C11 outside-worktree local reason, no-verdict branches, stray line: reachable. Caller-deadline no-verdict: reachable, but its test row cannot reach it quickly (F5), and a real farm timeout lands in it in production (F6).
- C12 `farmRoute` exclusions, start lock under concurrent calls, rerun marks: reachable. "Draining listener refuses a new lease" row: reachable only via a direct `RequestFarmLease`; turning `gate.farm.enabled` off makes `farmRoute` false, so no gate call contacts the listener (F7).
- C13 status reasons: each reachable from a state record C8/C9 write.
- Process cap on the farm: reachable only under one of C6's two env readings (F8).

**Findings**

1. **BLOCKING / consistency** — card 7, `runsession_integration_linux_test.go` row "`sleep 600` past its timeout plus twice the grace ends with no result". The server's outlive-kill is unreachable from that input: card 6 sets the attempt's timeout to timeout+grace, and card 4's `RunAttempt` kills the command at its timeout and returns exit 1 with the timeout flag, so the runner writes a result and exits before timeout+2×grace. The row asserts "no result" but gets a timed-out result, and the server's kill path (card 7's own guard) has no reaching test. Evidence: `_lym/plan/04-gaterun-attempt.md:208`, `_lym/plan/06-lymfarm-runner-mode.md:321`, `_lym/plan/07-farmserve-runs.md:391,406`.

2. **BLOCKING / decision** — card 6 Intent: the one-slot pool held "so a nested `lym gate test` inherits a slot as it does locally (D12)". The inherit branch is unreachable on the farm: `runTest` reads `InheritEnv` only `if inHub` (`internal/gatecli/run.go:158-166`), and `resolveHub` makes inHub true only when `preflight.BoardLymPresent` finds `<hub>/_bolt/.lym` (`run.go:858`, `internal/preflight/predicates.go:51-53`). The farm's `tree` is a bare `git init` under `/srv/lf/<run>/tree` with no hub around it, so a nested call there takes `loadGate`'s `!inHub` path (`run.go:502-514`) and runs unslotted; the slot is never read. Card 6's test row only prints `$LYM_GATE_SLOT`, so no test reaches the claimed behaviour.

3. **BLOCKING / decision** — card 12 Edit `internal/gatecli#startFarmListener` / card 9 drain. D4 says a listener whose `gate.farm.listen` changes drains. But `lym gate farm pair` writes a new port when the old one is held and then calls `startFarmListener` (`internal/gatecli/pair.go:117-120`), which, on a live listener whose address or token differs, ends it at once with `runproc.EndRole` (`pair.go:342-347`), killing active runs with no drain. Card 12 edits this function only to add the start lock; the guarded site (ending a listener) recurs on an undrained path no card covers.

4. **MEDIUM / design** — card 9 drain: "`Run` returns once no granted run is active … no ungranted lease outlives the drain's start". A lease granted but whose `FrameRunStart` has not yet arrived is neither "ungranted" nor "active", so the drain can exit under it; card 9's `FarmLease.Run` does not say whether a socket closed before the run starts returns an error (fallback) or false (no-verdict). `TestSocket`'s drain row covers only a queued lease and an active run. Evidence: `_lym/plan/09-farm-lease-socket.md:515-516,523,536`.

5. **MEDIUM / design** — card 11, `TestRunFarmAttempt` row "a fake whose `Run` blocks past a timeout of a few milliseconds, with `request.timeoutUnit` shortened". The caller deadline is timeout+2×grace, and the grace is "one named constant" (`_lym/plan/11-gatecli-farm-attempt.md:611,614`). Shortening `timeoutUnit` does not shorten the grace, so the deadline branch is reached only after twice the production grace in real time, breaking tier0's "no test waits out a production duration" (`pattern/PATTERN-test-speed.md:3`) and the card's 0.3 s estimate. The grace needs a seam.

6. **MEDIUM / consistency** — card 11 caller deadline vs cards 6/7. The caller counts timeout+2×grace from the start of `runFarmAttempt`, which includes tree transfer, unpack and `git init`, while the runner's result arrives at runner-start + timeout + grace. When transfer+setup exceeds one grace, a farm run that timed out with a result is cut into the no-verdict branch and the caller reruns the tier locally for another full timeout, although the code was judged. Card 4's refusal on a prebuild the timeout ended has the same effect (timeout → no-verdict, where a local run records `TimedOut`: `internal/gatecli/tierrun.go:589-592` returns exit 1 on ctx end). Evidence: `_lym/plan/11-gatecli-farm-attempt.md:614`, `_lym/plan/06-lymfarm-runner-mode.md:321`, `_lym/plan/04-gaterun-attempt.md:206`.

7. **LOW / consistency** — card 12, `TestFarmListenerStartsOnceAndDrains` "a drain caused by turning `gate.farm.enabled` off refuses a new lease". Once the key is off, `farmRoute` is false and `ensureFarmListener` is skipped (`_lym/plan/12-gatecli-farm-routing.md:675,677`), so no gate call reaches the drain refusal; the row must request directly through `gateslot.RequestFarmLease`, which the card does not say.

8. **BLOCKING / consistency** — cards 6 and 11: the env a farm command gets, and with it the process cap. Card 11 sends "the call's env" (`_lym/plan/11-gatecli-farm-attempt.md:611`), i.e. `exe.env`, which carries `runMarkerEntry(os.Getpid())` (`internal/gatecli/run.go:181`). Card 6 says both "commands with their dirs and env as sent" and "the runner passes its own environment on beside HOME, TMPDIR and the slot" (`_lym/plan/06-lymfarm-runner-mode.md:321,325`). Under the second reading the marker is dropped, `runMarker` returns "" and `RunCommand` never starts the process cap (`internal/gaterun/command.go:108`, `processcap.go:94-101`) — the guard is unreachable on the farm. Under the first, the marker carries the caller's pid, so two callers whose pids coincide share one count on the farm and kill each other's processes when it trips. No row of card 6 or 12 checks that the cap fires on the farm.

Tool calls:
- `internal/preflight/predicates.go` `BoardLymPresent` and `internal/gatecli/pair.go:95-125` — the manifest lacked the hub-membership predicate and pair's call into `startFarmListener`, which F2 and F3 rest on.
