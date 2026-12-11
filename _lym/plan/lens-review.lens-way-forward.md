```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the cards add, I checked whether the next step it names can succeed from the state the refusal leaves.

**Findings**

1. **BLOCKING** — card 10, orchcli refusal. The refusal sits in `wireCLI`, so it stops every orch verb inside a tent, and its next step, the host shell, cannot help some of them.
   - Evidence: `internal/orchcli/cli.go:188-231`. `commandOf`'s `PersistentPreRunE` calls `wireCLI` for every subcommand but the bare group. The subcommands include `resume-context`, `refresh`, `distill`, `rules`, `withdraw` and `remote-control-on` (cli.go:228). `resume-context` prints hook JSON per phase (`internal/orchcli#TestResumeContext_PrintsHookJSONPerPhaseAndFailsWithoutMark`). Card 10 itself says the refusal is meant only for `status`, `stop`, `watch` and `move-account`.
   - Why it does not progress: the orch's own session runs these verbs from its hooks, inside its tent, while `shuttle.tenting` is on. A host shell cannot run another session's hook, so that session loses its compaction and resume context.
   - Fix: put the refusal on the verbs that reach reed's server, or before the strands, runner or reed-up build that only those verbs read. Leave the hook and record verbs wired.

2. **BLOCKING** — card 2 `startBrokered` against card 11 step 4.
   - Card 2's start joins "a run that has not ended" with the same output-file set, else it sends `Start`. A run whose runner died is listed as `Ended`, so the next tented `shuttle run` with the same output file sends a fresh `Start` instead of failing.
   - Card 11 step 4 asserts that this "next tented `shuttle run` … fails naming the run as ended with no result". As written, the tmux test cannot pass.
   - The criterion holds only for a join that is already in flight when the runner dies. Step 4 must keep a join open (or rejoin by id) across the kill, or card 2's start must report an `Ended` match.

3. **BLOCKING** — card 2, rejoin by output-file set ("the same call again joins the run … an ungated start by its output-file set").
   - Card 2 defines "not ended" only as not `Ended`. A run with a recorded result is therefore joinable, and the broker run directory keeps past runs; no card prunes them or limits `list` to recent runs.
   - Effect: any later ungated start with the same output files joins an old finished run and returns its stale result instead of starting. This covers a re-run `shuttle run`, a fixer re-spawn and the tackler's next turn. A fresh start after one finished run is impossible.
   - Today's attach treats a terminal record as respawn-eligible and harvests only a still-running record whose files exist (`attach.go:506 dispositionCandidate`, `:591 leftoverThenAgeVerdict`).
   - Fix: the join must exclude runs whose result was already read, or runs older than the caller's own attempt, or join only runs still running.

4. **MEDIUM** — D5, "exits naming the run, which a later call joins by its id" (cards 2, 7 and 8).
   - The cap error names a run id, but no tented verb takes an id: `shuttle run`, `webster run`, `loom step` and `loom start` all rejoin by output set or by kind and target.
   - For a gated kind, the broker answers `Join` only for a run with `RunnerLive` and no result (snapshot card 6 `Decide`). If the run finished between the cap and the second call, the second call starts a whole new webster run or loom step, and the first run's recorded result is never read.
   - The named way forward ("the same call again joins the run") does not hold once the run has finished. The decision record's join by id is carried by no card.

5. **MEDIUM** — card 1, the unknown-verb retry's way forward.
   - The failure names the dobby's tick or a host-shell `lym creel inbox`. For a daemon still on the old binary, `lym creel inbox` reaches the live old daemon and starts nothing.
   - creel has no stop or restart verb (`internal/creelcli/cli.go`: post, inject, interrupt, forward, read, inbox, log, hold, release, daemon). The dobby restarts it only after the binary check exits it.
   - So the host-shell step does not progress in this case. The message for this case should name waiting for the binary check, or what actually ends the old daemon.

6. **MEDIUM** — card 2, rejoin of an ungated start with an empty output-file set.
   - `Open` and `StartSession` (`Unawaited`, no outputs) and any `Run` with no output files match every other output-less run in scope on set equality. Card 2 states no multiplicity refusal, though today's attach refuses more than one match (`attach.go` "refusing to pick one").
   - A re-call after the cap may join another caller's session, so the named way forward ("the same call again joins the run") is not determinate.

7. **LOW** — card 2, a run absent from the listing. It fails naming the run id and "outside the caller's scope or its record is gone", but names no next step, for instance starting it again or running from the host shell.

8. **LOW** — card 8, `tentedResume`'s refusal "no driver strand listed → `lym loom start`". In a tent, `start` goes through `runDriverSpawnAndWait`'s broker `loom-driver` branch only after `start`'s own restart checks, and the card does not say whether `retryStart`/`refuseRestart` refuses a parked run. The named step may be refused for the parked run that `resume` exists to serve.

Refusals whose next step progresses (listed per lens, no finding):
- Card 1, absent daemon: the dobby tick or a host `lym creel inbox` progresses.
- Card 2 `NoBrokerRequest`, gated start, `Send` or `Inject`: host shell progresses.
- Card 4, nil dial: fail-loud wiring guard.
- Card 6, burler run: host shell progresses.
- Card 6, batten arbiter gated start: host shell progresses.
- Card 7, standalone webster: host shell progresses.
- Card 8, tented step error: exit 1 with the recorded way forward.
- Card 9, program sender: "post to a strand by name" progresses.
- Card 9, nil `ParentReceiver`: fail-loud wiring guard.
- Card 10, reedcli and areacli window verbs: host shell progresses.

Tool calls:
- One Bash call. I read `internal/orchcli/cli.go:188-232` to see which orch verbs pass through `wireCLI`, and grepped creelcli's `Use:` lines for a creel stop or restart verb. My context held neither.
