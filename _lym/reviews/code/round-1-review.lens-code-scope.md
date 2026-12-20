```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points and the `Added after Discussion` entry.

**Decisions**
- **G1.** Goal, Wanted 1: the dobby runs each run's pusher work in its own process, so no `lym loom pusher` process starts per round window.
- **G2.** Goal, Wanted 2: measure the dobby's direct child starts per hour before and after, and state both in the change description.
- **G3.** Goal: the dobby's own CPU is left as it is, with no profiling work.
- **A1.** Added after Discussion (parent, 2026-12-20): before is the study's figure (269/h, 161 pushers, 13 to 15 runs, `efe698cce`). There is no after call; the description says pusher starts fall to zero by construction and that the rest is measured after deploy. No board note is filed.

**Changes → decision**
- **C1.** `internal/runpusher/inprocess.go` (new): `HostInProcess`, `spawnOrHost`, `hostsPushers`. `start.go` changes `spawn` to take a `Target`, and `start_test.go` adds `TestHostInProcess` and adapts the fake spawn. → G1
- **C2.** `holder.go`: `InProcess` field, set in `lockAsHolder`, and `endHolder` refuses to end such a holder. Also the `takeover_integration_test.go` row `AHostOfItsPushers`. → forced by C1, since a takeover would otherwise end the dobby.
- **C3.** `loomcli/pusher.go`: `HostPushersInProcess`, `runPusherInProcess`, `pusherNetworkContext`. → G1
- **C4.** `loomcli/pusher.go`: `pushRunRecords` extracted, and the `network` context threaded through `pusherVerbDeps`/`pusherDeps` into `RunPush.Context`, `options.Context` and the `HandOver` pushes. The test call sites follow (`pusher_test.go`, `pusherfamily_integration_test.go`, `notifystamp_integration_test.go`, `parentpush_integration_test.go`, which drops its `pairteardown` import). → forced by C3, to keep each target's pause behaviour.
- **C5.** `fabricengine/landing.go`: `PushPrimeCodeTip` admits through `AdmitContext(opts.callContext())`. → forced by C4, since the landing tip's carried gate would otherwise go unused.
- **C6.** `pauserecord/hold.go`: `GateCoveredContext`. → forced by C3 (the board's `PauseHolds`).
- **C7.** `beamcli/cli.go`: `InstallPusherHost`, `pusherHost` and the host window in `runDobby`, plus the `cmd/lym/main.go` install. → G1
- **C8.** `beamcli/doc.go`, `loomcli/doc.go`, `runpusher/doc.go`, `docs/overview.md`, `pattern/PATTERN-pair-remote.md`. → forced by C1/C2/C3, which made these docs stale.
- **C9.** `docs/research/dobby-pass-wave-followup-004f87.md` preamble and the `docs/research/README.md` index entry. → forced by G1 under PATTERN-research-preamble.
- **C10.** Pusher verb `Short`/`Long`: the "started by" lists and the new hosted line → forced by G1. The dropped sentence about alarms on a failed rescue → none (see F1).
- **C11.** `HostPushersInProcess` sets `gitrepo.SetPushRoundWindow` for the whole dobby. → forced by C3 for pusher parity, but it reaches past the pushers (see F2).

**Decision → changes**
- **G1:** C1, C3 and C7, with C2 and C4–C9 forced.
- **G2:** taken over by A1. The description gives the before figure and says why there is no after figure, which matches A1.
- **G3:** no change, as it asks; the study outcome keeps the CPU open.
- **A1:** built in `_lym/landing/summary.md` `## Why`. It cites 269/h and 161 pushers on `efe698cce` with 13 to 15 runs, says the drop to zero "follows from the code and was not measured", and says the rest "is to be measured after this change is deployed". The diff shows no board note.

**Findings**

- **F1. LOW, scope.** `internal/loomcli/pusher.go`, pusherCmd `Long`. The diff removes the sentence "A rescue that fails alarms the orch once per divergence; one deferred by an unreachable origin or a held lock does not." No Goal point asks for that, and the behaviour still holds: the rescue-notice path in `prepush.go` (`rescueFailureNoticed`/`announcedBefore`) is unchanged. Commit `92e3d5ee` gives the help's length cap as the reason. That keeps the help under its cap, but it does so by dropping an unrelated, still-true contract line. Evidence: diff `006-internal-loomcli.diff` lines 211, 219–223; `internal/loomcli/prepush.go:97-99`.
  - **Fix:** restore the sentence and shorten the new hosted line or another line instead.

- **F2. LOW, scope.** `internal/loomcli/pusher.go`, `HostPushersInProcess`. It calls `gitrepo.SetPushRoundWindow(runpusher.RoundWindow)` for the whole dobby process, so every push round the dobby opens now waits the window. That includes a landing push a pass makes under the parent lock. The Goal asks only to move the pusher's work in-process, and nothing in it licenses slowing the dobby's other pushes. The description records this as a design decision, which is the writer's own claim and not a parent ruling. The verb's own comment says "The window is process-wide, so only a process that serves this pusher alone sets it", and this change breaks that premise. Evidence: `internal/loomcli/pusher.go`, pusherCmd RunE comment before `SetPushRoundWindow` and `HostPushersInProcess` body; summary `## Design decisions` bullet 1.
  - **Fix:** confine the window to the hosted pushers' rounds, for example a window carried on the pusher's `network` context. Otherwise defer to the parent for a ruling that accepts the process-wide window.

Tool calls: none. My context already held the diff, the record, the description and the code these changes touch.
