# Card 11 — The tented split end to end on tmux, PATTERN-strand-broker and the overview rows

**Create:**
- `pattern/PATTERN-strand-broker.md`
- `plan:internal/creelcli#TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` -> `func TestSmokeTentedCallerReachesReedOnlyThroughTheBroker(t *testing.T)`
- `plan:internal/creelcli#brokerHub` -> `type brokerHub struct`
- `plan:internal/creelcli#newBrokerHub` -> `func newBrokerHub(t *testing.T) *brokerHub`
- `plan:internal/creelcli#brokerHub.tented` -> `func (h *brokerHub) tented(t *testing.T, pane string, argv ...string) (int, string)`
- `plan:internal/creelcli#runBrokerHelper` -> `func runBrokerHelper(request string) int`

**Edit:**
- `PATTERN.md`
- `docs/overview.md`
- `internal/creelcli#TestMain`

**Uses:**
- `internal/testkit/tmuxkit#Main`
- `internal/testkit/tmuxkit#KillOnCleanup`
- `internal/testkit/lymbin#Build`
- `internal/testkit/lymbin#RunWithEnv`
- `internal/hubforge#AddPair`
- `internal/configengine#Set`
- `internal/testkit/permkit#Chmod`
- `internal/creelcli#smokeHub`
- `internal/creelcli#newSmokeHub`
- `plan:internal/creelcli#BrokerDial`
- `internal/strandbroker#RelaunchReplay`
- `internal/strandbroker#ReadRunResult`
- `internal/creelcli/doc.go`

**After:**
- `2-shuttle-brokered-runner`
- `5-shuttle-gate-through-seam`
- `6-batten-burler-weaver-through-seam`
- `7-webster-through-broker`
- `8-loom-through-broker`
- `9-creel-parent-from-daemon`
- `10-tented-reed-orch-verbs`

**Intent:**
The acceptance criterion's tmux-tier test, the docs and PATTERN entry on the whole split, and the note naming the reed sites no card routes.

`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` is tier2, in creelcli, whose `TestMain` already runs `tmuxkit.Main`.
`newBrokerHub` builds on `newSmokeHub`'s hub and hermetic reed server, adds a task pair with `hubforge.AddPair`, sets `shuttle.tenting` on, `shuttle.startup_timeout_s` low, `claude.binary` to a stub provider script written as loomcli's driver smoke test writes one (ready box, never exits), and `claude.keep_warm_cap` to a few seconds through `configengine.Set`, and records the pair's parent orch strand as `TestCreelCLI`'s `post --parent` subtests do.
It builds lym with `lymbin.Build`, since selfexec refuses to spawn the test binary as the host runner, and approves the pair's tenter policy with that binary's `tenter approve` in the pair's worktree, run from the test process outside every tent, the command `tenting.Confinement.ApproveLine` names, so the host runner's tenter start is not refused as a config not approved.
It sets `XDG_STATE_HOME` to a temp directory, so the broker run directories and identity records lie where the test reads them, and starts creel's daemon as the built binary's `creel daemon` child with the hermetic server's `TMUX_TMPDIR`, killing and waiting it at cleanup.
The caller is a shell strand added to the pair's reed session, so its identity record names it as a task strand of the pair's slug;
`brokerHub.tented` types one `env LYM_TENTED=1 TMUX_TMPDIR=<an empty temp dir> <argv>` line into the named strand's pane, with output and exit status redirected to files the test then reads, so the command runs in that strand's pane tree and sees no tmux server.

A tented caller needs an in-pane entry for the broker requests no lym verb exposes as such: a raw `list`, a `replay` relaunch and an `end` by strand name.
`TestMain` runs `runBrokerHelper` and exits with its code, before `tmuxkit.Main`, when the test binary starts with `LYM_TEST_BROKER_HELPER` set to a request (`list`, `end <strand>` or `replay <strand>`);
`runBrokerHelper` resolves the cwd's location, dials the broker through `creelcli.BrokerDial`, sends the one request through the answered `shuttleengine.Broker` (`List`, `End`, or `Relaunch` with `strandbroker.RelaunchReplay`), prints the answer as JSON and returns 0, or prints the error and returns 1.
The test types the test binary itself with that variable set into a pane, so the request comes from the pane's process tree as a tented verb's does; it is test-only code in a `_test.go` file (`PATTERN-test-only-code`).

Steps, each asserting its criterion:
1. Before the daemon starts, a tented `lym shuttle run` fails after its cap naming the dobby and `lym creel inbox` (D1).
2. With the daemon up, a tented `lym shuttle run` with a prompt and an output file under the pair starts a run through the broker;
   the host's reed lists a new strand whose identity record names the caller as starter, the run's reed parent is the pair's parent as an in-process start sets it,
   the pair's runproc directory holds a `broker-runner` record under the pair's slug, and the helper's tented `list` from the caller's pane shows the strand and the run (D2, D5).
3. The run never finishes (the stub never writes the output file), so the tented call exits at its keep-warm cap naming the run id and `lym shuttle join`;
   a tented `lym shuttle join <id>` joins that run by its id and again exits at its cap naming it, and the same `lym shuttle run` again joins the running run by its output-file set:
   the per-user state directory's broker run directory holds exactly one run directory for that output file throughout (D5's join).
4. The test kills that run's host runner by its runproc pid before it records a result; a tented `lym shuttle join <id>` fails naming the run as ended with no result and the way forward of starting it again (D5).
   The gated path's ended-run failure, which shares the same join, is held by card 2's `RunKind` row, since no gated kind under the stub provider stays running in a pair with no loom run.
5. A tented `lym loom step` for the pair, which holds no loom run, is the broker's `loom-step` kind: its host runner records the arm's refusal as a failed result, and the tented step prints that failed envelope and exits 1, though its own process ran no row (D5's gated kind, verdict read from `list`).
   A gated run whose output files exist while its gate fails needs a gated kind that runs to written outputs, which the stub provider never does; card 2's `RunKind` row holds that only the recorded verdict finishes it.
6. The caller edits its child strand's stored `cmd` in the pair's `reed.json`, the test ends the child's process from the host so the strand is unbound, and the helper's tented `replay <child>` from the caller's pane relaunches it; the replayed pane's start line opens with the tenter wrap (D3's relaunch).
7. A shell strand of the prime, added under a task role and never the orch role, so its identity record gives it no orch scope, and whose `reed.json` record and `LYM_STRAND_NAME` are rewritten to name the caller, runs the helper's `list` and `end <child>` from its own pane: the list does not show the caller's child and the end is refused;
   the caller rewrites its own child's `paneId` to that prime strand's pane, and the helper's tented `end <child>` from the caller's pane leaves that pane alive (D2, D3).
8. The caller rewrites a strand GUID in the pair's `reed.json` to the prime strand's GUID, a reed resume runs, and the helper's `list` from the caller's pane still shows the caller's own scope;
   it clears a sibling strand's `paneId`, a resume and a brokered `lym shuttle run` run, and the sibling's pane stays alive and bound (D2, D3).
9. A tented `lym creel post --parent` lands with the parent orch as receiver (D6).
   For this step `TMUX_TMPDIR` points at a directory `permkit.Chmod` makes unreadable, so any reed read the client made would fail the post; card 9's tier1 subtest holds the same for the client's liveness read alone.
10. A fresh tented `lym shuttle run` from the caller's pane, with an output file of its own, starts a child the caller started.
    A tented `lym reed list` and `lym reed status` from the caller's pane each show that child's GUID as live, and a tented `lym reed remove <that guid>` exits 0 naming it as removed;
    the host's reed then no longer lists that strand, and a tented `lym reed attach` fails naming the host shell (card 10's routing and D6's refusal).
Each step waits on its files with a bounded poll, as the creelcli smoke tests wait on panes.
Every behaviour asserted is one a tented session relies on to keep working, or one that guards another session's pane or a run's verdict, so the test is the acceptance criterion's broad end-to-end check.

`PATTERN.md` gains this entry under `## Processes and waits`, after `PATTERN-tent-exits`, with its background link:

```
- `PATTERN-strand-broker` — Reaching reed's tmux server from a tent: via creel daemon's strand broker, for the caller its pane's identity record names; start, list, end or relaunch in scope; no caller text, keys or command line; a tent reaching a tmux socket or writing its guard directories is refused. (test) — [background](pattern/PATTERN-strand-broker.md)
```

`pattern/PATTERN-strand-broker.md` holds the background in the shape of `pattern/PATTERN-tent-exits.md`: one section per rule, each opening with its `Rule:` line and naming the tests that hold it:
the seam (`shuttleengines.Access`, `TestAccess`); the closed request set and placement (strand-broker-daemon's `TestDecide`); the join, its join by id and its keep-warm cap (`TestRunner_Brokered`); creel's client retry (`TestDaemon_Lifecycle`); verbs with no request refusing and naming the host shell; and the tent check refusing a tent that reaches a tmux socket or writes its guard directories (strand-identity-tent-check's checks).
The end-to-end hold is this card's tmux-tier test.

`docs/overview.md`'s creel rows, the `internal/creelcli` and `internal/creelengine` package lines and the creel feature entry, and its reed rows, the `internal/reedcli` and `internal/reedengine` lines and the reed feature entry, state that a tented verb reaches reed only through creel's daemon, its strand broker, and that a tent that can reach the user's tmux sockets or reed's socket is refused;
the `internal/shuttleengines` line names the reed-access seam, and the shuttle feature entry names `lym shuttle join`;
the shuttle verb list at `docs/overview.md:2683` also gains `join`.
The reed feature entry's sentence on `lym reed remove --name <name> --detach` removing a strand from inside itself (`docs/overview.md:2647`) gains that inside a tent the verb refuses it, and the strand's starter or orch removes the strand instead (card 10).

The run also files one note, never a task, in this task's project with `lym board`'s note verb, its wait on this task set with `lym board set-deps`:
it names the inline reed builders that a tented verb may still reach, which fail there on D7's refused socket grant rather than refusing with the host shell,
found by `grep -rn "reedengine.New(\|shuttleengine.NewRunner(\|creelcli.HubStrands(" internal --include=*.go` less the sites this plan routes.
The results include sites in this part's packages that no card routes, not only sites outside them:
`internal/areacli/inside.go:271` (`lym area boot-session`) and `internal/loomcli/wiring.go:707` and `:712` (loom's `wire`, whose in-process reed and runner serve armed verbs such as `lym loom run`'s `loomPreRun`, `internal/loomcli/arm.go:588`).
`internal/orchcli/cli.go:273` counts as routed only for `commandOf`'s verbs (card 10); `orchcli.BeamUp` and `BeamDown` reach it through `wireCLI` alone, from `internal/battencli/cancelcmd.go:433`, `internal/loomcli/pawlwiring.go:131` and `:230`, `internal/beamcli/cli.go:428` and `:533`, and `internal/adoptcli/deps.go:143` and `holdcheck.go:342`, and the note names each of them.
The sites outside this part's packages are:
`internal/tendercli/deps.go:422`, `internal/pairteardown/cancel.go:272` and `reedsession.go:76`, `internal/adoptcli/check.go:486`, `internal/hubgeom/spawnorder.go:113`, `internal/slackcli/wiring.go:206` through `creelcli.HubStrands`, `internal/beamcli/hubstop.go:66` through `reedcli.DownReport`, and batten's arm in `internal/battencli/wire.go` (`:118`, `:1008`, `:1319`, `:1375-1385`, `:1661`), which the dobby drives on the host;
it proposes routing each through `shuttleengines.Access` or refusing it inside a tent.

**ImpactSummary:** one tier2 test with its helpers and an env-triggered broker helper in creelcli's TestMain, one PATTERN entry with its background file, rewritten creel, reed, shuttleengines and shuttle rows in the overview, and one board note; no production code changes.
