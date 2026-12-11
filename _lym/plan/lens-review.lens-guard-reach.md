```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan: for each guard, refusal or branch a card adds, can it be reached, and does the guarded site recur unguarded elsewhere?

1. **MEDIUM, D6 / card 10: reedcli's other verbs that reach the socket still recur unguarded.** Card 10 refuses only attach, window, follow, place-window, arm-window, retile, switch and detach. `lym reed up`, `down`, `add`, `remove`, `status`, `resume`, `list`, `watchdog` and `button` still build `reedengine.New` and reach the tmux socket from a tent. The registration is at `internal/reedcli/cli.go:251`. `list.go:93` calls `.Directory()`. `watchdog.go:370` and `cli.go:137` build the engine through `internal/reedcli#reedCLI.wireLocation`. These verbs fail on D7's refused grant instead of refusing with the host shell as the way forward. `lym reed list` and `status` could also be answered from `list`. Either refuse them or serve them through the brokered `Reed`. The socket-probe verb (`tenting.SocketProbeVerb`, cli.go:189) must stay unrefused.

2. **MEDIUM, D6 "every lym verb a tented session runs": in-process reed and runner builders outside the cards' enumeration recur unguarded in a tent.** None of them takes `shuttleengines.Access` or refuses:
   - `internal/tendercli/deps.go:422-427`
   - `internal/pairteardown/cancel.go:272` and `reedsession.go:76`
   - `internal/battencli/dobbywire.go:64`, the `IntakeShuttle` that `internal/boardcli/intakestart.go:151` reaches
   - `internal/adoptcli/check.go:486`
   - `internal/hubgeom/spawnorder.go:113`
   - the `internal/battencli/wire.go` sites (:118, :1008, :1319, :1375-1385, :1661)
   - `creelcli.HubStrands`, which builds a delivery over reed (`goclient.go:189`), called from `internal/orchcli/remotecontrol.go:360` and `internal/slackcli/wiring.go:206`

   Card 9's claim that creel's other client verbs read no reed holds only for creelcli's own verbs. Several of these packages lie outside the decision record's Scope list. Each one a tented verb reaches is either a refusal to plan or an `Added after Discussion` scope call for the parent.

3. **MEDIUM, card 2 + card 3: join by output-file set may never match.** `startBrokered` and `attachBrokered` compare the normalized spec, whose files `normalizeAttachSpec` resolves to absolute paths, with the listed run's `OutputFiles` through `outputFilesSetEqual`. Card 3's `specOf` copies `spec.OutputFiles` as the caller gave them, and card 2 does not say that `Start` sends the normalized spec. A relative `--output` then lists as relative and never equals the absolute set. That breaks the "second `Run` … joins that run" row and tmux step 3. The state the join guards cannot occur for a relative path. Card 2 should send the normalized spec, or normalize listed files against the worktree root before comparing.

4. **LOW, card 10 (orchcli): the refusal sits in a function every orch verb passes through.** It is placed in `wireCLI`, which `PersistentPreRunE` calls for every orch verb (`internal/orchcli/cli.go:221`). The card names only `status`, `stop`, `watch` and `move-account`. Unless the branch checks the verb name, it also refuses `resume-context`, `rules`, `refresh`, `distill`, `withdraw` and `remote-control-on` inside a tent. `resume-context` is a hook run in the orch's own, possibly tented, session. The card must say the refusal is limited to the verbs that reach reed's server.

5. **LOW, card 9: `daemonParentReceiver`'s program-sender refusal can never be reached.** Only `postCmd` sets `ToParent`. Its claim comes from `claimFor`, which "names no program" (`internal/creelcli/cli.go`, `claimFor`). `GoClient` builds no `ToParent` request. So a program sender never reaches this branch. Drop it, or write it as a fail-loud wiring guard.

6. **LOW, card 6: the batten arbiter's gated refusal may have no tented caller.** `primeShuttle` serves batten's tackler and arbiter driver verbs (`internal/battencli/drive.go:527`, `:615`). No card shows those verbs running from a tent; loom's own arbiter goes through `arbiterDepsFor` (card 8). The claimed refusal may guard a state that cannot occur, so the card should name the tented entry point that reaches it.

Tool calls beyond my inherited context:
- grep for `HubStrands(` and `OrchLive(` callers and reedcli's verb list: needed to find unguarded recurrences.
- grep of `internal/creelengine/server.go`, then a read of lines 269-368: to confirm the old daemon reaches the unknown-verb refusal, so card 1's retry is reachable.
- read of `internal/gatefixer/registrar.go` and grep of its callers: to confirm card 5's and card 7's empty-owner skip is reachable.
