# Route tented verbs' reed calls through creel's strand broker

A tented process cannot reach reed's tmux server, and creel's daemon already carries a strand broker that can.
This change adds the broker's client and moves the verbs listed below onto it, or makes them refuse and name the host shell.
Some in-process reed callers are not routed; they are listed under the hand checks.
Outside a tent, verbs reach reed in-process as before.

- **One access seam.** `shuttleengines.Access` chooses once, by the tent mark:
  the in-process reed engine outside a tent, or the broker client, which resolves no tmux socket, inside one.
- **Runs.** Inside a tent a host runner holds each run, and the caller joins it.
  A run is finished only on the result the runner records, whatever its output files show.
  A call that passes its keep-warm cap exits naming the run id, and the new `lym shuttle join <id>` picks it up.
- **What goes through the broker.** `lym shuttle run`, `open`, `agent` and `await-forks`; webster's run;
  loom's step (also via `lym shed step`), start, resume, arbiter and tackler; the gate fixer;
  weaver's reset; batten's cancel, drive and dobby paths;
  `lym reed list`, `status` and `remove`; `lym orch status` and `stop`.
- **What refuses.** reed's `attach`, `window`, `follow`, `add`, `resume` and server verbs;
  area's `attach-client` and `place-window`;
  orch's `watch`, `move-account` and `rc-on`; standalone `burler run` and `webster run`; `webster run --fresh`;
  `loom step` without `--until-stop` or for another run; `loom start` of a Go-driver run;
  and any gated start outside the broker's kinds.
- **Creel.** A tented verb retries an absent or older daemon under its keep-warm cap,
  then fails naming the dobby and the host-shell start.
  A request whose connection drops after it was written is not resent, since the daemon may have acted on it.
  `lym creel post --parent` from a tent reads no reed: the daemon resolves the receiver.
- **Docs.** `PATTERN-strand-broker` and the creel, reed and shuttle text of `docs/overview.md`.

## Design decisions

- A start or attach joins only a *running* run with the same output files.
  A finished run is reached by id, so a later start of the same files starts fresh.
- A gate is a Go value that no request carries, so a gated start must name one of the broker's kinds.
- Broker protocol changes: a `loom-arbiter` request carries the stop envelope and report paths, both confined to
  the target worktree; an unawaited start may have no prompt; the run directory gains `strand.json`;
  and the recorded result carries the session, last message, API error, death cause and start failure.
- A brokered ungated start records no reed parent strand.
- Departure from `PATTERN-shuttle-provider-seam`: the brokered join takes a run as finished on the recorded result
  alone, because the host runner's own shuttle loop already applied the negative finish.
  Its ended, absent and capped exits are listed in the completion-signal test as mechanism failures.
- Tented answers are thinner than host ones: `webster run` omits `fabricCommitted` and `warnings`,
  `reed list` leaves worktree, pane id and title empty and reports no drift,
  and `reed remove` refuses `--recursive` and `--detach`.
- `orchroute.Live` inside a tent answers from files, so a walk may stop at a held orch where the host would pass it.

## To check by hand

Not covered by a run or a test:

- `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` skips where tenter's approval store is read-only
  or the kernel lacks the Landlock ABI it needs, so confirm it ran rather than skipped.
  It waits out several keep-warm caps and takes `internal/creelcli` far past the default time budget.
- No end-to-end run takes a gated kind to success or to a failed gate verdict, or uses a real provider.
  The only gated kind driven is a `loom step` that fails while arming.
- No end-to-end run kills the runner of a gated run before it records a result, to see `list` answer it as ended
  and the join fail naming it. The smoke test does this with an ungated run only.
- No test covers the tented `lym shed step` routing, the weaver reclaim of an already removed strand,
  the added exchange deadline, or a reconnected `post --parent --wait` keeping its receiver.
- No tented `loom resume --why` was driven to see the settlement committed.
- `lym loom run`, `lym area boot-session` and `orchcli.BeamUp` still use in-process reed.
  Other direct `reedengine.New` calls remain, such as in `internal/battencli/wire.go`, `internal/adoptcli`
  and `internal/tendercli`; check that no tented session needs them.

Confirm in the code:

- A brokered handle's `RunDir` is the run's own directory, not the shuttle runs root
  (`internal/shuttleengine/brokered.go`, `brokeredRun`).
- A failed tented step exits non-zero (`internal/loomcli/tented.go`, `tentedStep`).
  No test reaches the recorded envelope.
- The host runner does not wait on an unawaited session, so a live one is not recorded as timed out
  (`internal/loomcli/brokerrun.go`, `runBrokeredUngatedStart`). Untested.
- A start with no output file joins no other live session (same function). Untested.
- A provider that never becomes ready keeps its outcome and run directory (same function). Untested.
- A tented `loom resume` records `--why` (`internal/loomcli/tented.go`, `tentedResume`). Untested.
- The smoke test's gated step reaches the broker (`internal/creelcli/smoke_broker_test.go`, step 5).

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
