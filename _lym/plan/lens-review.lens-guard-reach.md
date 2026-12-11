```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan: for each guard, refusal or branch the cards add, whether its state can occur and whether the guarded site recurs unguarded.

Findings:

1. BLOCKING — Card 2 and card 3 (D3: no kill reads reed.json's `paneId`): the `account` relaunch still kills the pane that reed.json names.
   `Runner.RelaunchUnderAccount` (card 3) calls `relaunchUnderAccount`, which calls `stopForRelaunch` (`internal/shuttleengine/accountrelaunch.go:254`). That calls `reed.EndStrandProcess(guid)` (`internal/shuttleengine/stop.go:147`), which kills `st.Strands[idx].PaneID` from reed.json (`internal/reedengine/hold.go:48-52`).
   Card 2's record-pane mode covers only `RemoveStrand` and `launchStrandLocked`. `Engine.EndStrandProcess` is a `Uses` entry on card 2, not an `Edit`.
   D3's target for an `account` relaunch has no record binding, but a tent can write a victim pane id into that strand's reed.json `paneId`. The runner's account relaunch then kills that pane.
   Reachable: a task tent rewrites `paneId` on a held strand it started, then asks for an `account` relaunch.

2. BLOCKING — Card 8 `replay` (D3 `replay` and the criterion "a relaunch of each kind of a held strand is served"): the path the card names cannot relaunch a held strand.
   Card 8 runs `replay` "through reed's revival path, as tender's resume does". `Engine.Resume` sends held strands to `toHold` through `planResumeLaunches` (`internal/reedengine/lifecycle.go:825`, the held branch of `planResumeLaunches` at :195), so a held target is never launched.
   Resume also relaunches every other unbound, unheld strand of the worktree, which is outside the D4 check `Decide` ran on the one target.
   The guard `Decide` applies (target has no binding) is reachable, but the action after it does nothing for a held target and acts beyond scope for the rest. Card 8 needs a single-strand revival: `RelaunchStrand` with a line from `RevivalWrapRequiringTenter`.

3. MEDIUM — Card 1 (D3: a strand a record binds live is never relaunched over its own pane): the restore guards `Resume` alone, and the same site recurs in the add path.
   `AddStrandUnless` decides liveness from reed.json's binding (`classifyIfAbsent(..., e.engineAliveIDSet(...))`) and relaunches a non-live existing strand (`internal/reedengine/strand.go:631`, `:643`). The dead-name reclaim does the same (`strand.go:294`, then `removeStrandLocked`, then `killStrandPanes` on reed.json's pane ids).
   Neither restores record bindings first, and card 2's mode does not reach `removeStrandLocked`'s pane ids there.
   Reachable: the host runner's ungated start adds a strand whose name matches an existing strand whose reed.json `paneId` the tent cleared or rewrote.

4. MEDIUM — Cards 3, 6 and 8 (D3's no-tenter refusal): the state "no tenter found on the PATH" cannot occur on a production Linux daemon or runner.
   `tenting.Look()` returns the running lym binary through `selfexec.LymBinary()`, since tenter is lym's own verb. It returns "" only off Linux, under `go test`, or when the binary path does not resolve (`internal/tenting/tenting.go:299-317`).
   So `Decide`'s `TenterFound` refusal, `tenterSeams.required`'s branches and `runBrokered`'s refusal fire only when the binary path fails to resolve. The way forward the cards give, installing tenter on the dobby's PATH, addresses a state that never happens.
   The guards stay harmless, but the plan should state the real reachable state (an unresolvable lym binary) and the matching way forward.

5. LOW — Card 4's nil-`Options.Broker` refusal cannot occur in production.
   Card 9 always sets `Broker` in `daemonOptions`, and `serveDaemon` is the daemon's one entry (`internal/creelcli/daemon.go:78-111`).
   A daemon on an older binary has no broker verbs, so it answers through `dispatch`'s `unknown verb` default (`internal/creelengine/server.go:566-567`), not through this branch.
   It is in effect a fail-loud wiring guard, and its way forward names a restart that cannot help, since no production daemon runs with a nil broker.

6. LOW — Card 2's record-pane mode in `launchStrandLocked` never answers a non-empty previous pane.
   A relaunch target must hold no binding (card 6's `Decide`), and an add has none. A strand whose record binds a live pane is live, so nothing relaunches it.
   The branch therefore always yields "", so its stated purpose, "the previous pane a relaunch replaces", is a no-op rather than the record's pane. That matches D3's "empty for the unbound strand". It is noted only because card 2's test row "issues no kill-pane for %9" passes whether or not the mode is set.

Further tool calls:
- I read `tenting.Look`'s body, `Runner.StopStrand`, `stopForRelaunch`'s reed call, and the callers of `engineAliveIDSet` and `launchRevivedLocked`. My context lacked how tenter is found, which reed op the account relaunch's stop calls, and which other paths plan launches from reed.json's bindings.
- I read `stopRecorded`'s reed calls, the dead-name reclaim at `strand.go:285-300`, `lifecycle.go:1245-1262` and `stop.go:140-152`. My context lacked the stop path's pane kill and the reclaim's kill source.
