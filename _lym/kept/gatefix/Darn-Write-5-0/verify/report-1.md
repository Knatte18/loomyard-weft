The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatecli/closing.go:2: line length: // and the closing lines naming them, a halt, a --stop-on-fail stop, an unjudged failure and the tiers a card pass did not run.
internal/gatecli/closing.go:48: line length: // addLint records a lint step that found something, which judged the code and fails the call with exit 1 when nothing failed before it.
internal/gatecli/detachfront_integration_test.go:4: wrapped break: // the front's life cycle (cap, join, replay, superseded and killed runs, signals, passed leases, the pair's runner),
internal/gatecli/detachfront_integration_test.go:7: line length: // A call that must not end is held on a release file, so no test races a timer; the periods are a few tens of milliseconds.
internal/gatecli/detachfront_integration_test.go:46: wrapped break: // The periods a capped call's front polls at, its runner reads the lease at and a slot acquire pauses for,
internal/gatecli/detachfront_integration_test.go:466: wrapped break: // A call whose run is held answers done false and goes on; a second call joins the run once it runs,
internal/gatecli/detachfront_integration_test.go:661: wrapped break: // A call with every slot held answers in the phase slots naming the holders, a second call joins the same run,
internal/gatecli/detachfront_integration_test.go:684: wrapped break: // A card line waiting for a slot answers in the phase slots with the line and the holders,
internal/gatecli/detachfront_integration_test.go:866: wrapped break: // A call after the runner was killed ends the group its line recorded, backgrounded descendants included,
internal/gatecli/detachrun_test.go:2: wrapped break: // It holds the refusals of `lym gate run-detached`, which leave no exit file and name the gate verbs that start a run of their own,
internal/gatecli/detachrun_test.go:2: line length: // It holds the refusals of `lym gate run-detached`, which leave no exit file and name the gate verbs that start a run of their own,
internal/gatecli/farmattempt_integration_linux_test.go:2: wrapped break: // Each row has a command or a file in the worktree that provokes its outcome on one real listener and farm server,
internal/gatecli/farmrun_integration_linux_test.go:2: wrapped break: // Four flows each share one hub and one farm: the listener's life cycle, a run over the farm that matches a local one,
internal/gatecli/farmrun_integration_linux_test.go:223: wrapped break: // reconnect starts a farm server again on the listener startFarm paired, once the listener holds no farm,
internal/gatecli/farmrun_integration_linux_test.go:363: wrapped break: // TestFarmListenerLifeCycle follows one hub's listener from a hub that never starts one,
internal/gatecli/farmrun_integration_linux_test.go:466: wrapped break: // refuseASecondFarmAndDrain connects one farm to the listener on port, has a second refused, and drains the listener
internal/gatecli/farmrun_integration_linux_test.go:536: wrapped break: // replaceTheListenerAfterItsActiveRun checks that a pair which moves the listener's address waits for the active run,
internal/gatecli/farmrun_integration_linux_test.go:578: wrapped break: // TestFarmRunMatchesLocalAndSeesTheWorktree runs tiers locally and then on one farm, which must give the same logs and records,
internal/gatecli/farmrun_integration_linux_test.go:578: line length: // TestFarmRunMatchesLocalAndSeesTheWorktree runs tiers locally and then on one farm, which must give the same logs and records,
internal/gatecli/farmrun_integration_linux_test.go:579: line length: // then a run whose build identity is the caller's, and a run over a worktree of edited, removed, untracked and linked files.
internal/gatecli/farmrun_integration_linux_test.go:731: wrapped break: // seeTheWorktree checks that a farm run sees the prime's edited, removed, untracked and linked files and its ignore rules,
internal/gatecli/farmrun_integration_linux_test.go:731: line length: // seeTheWorktree checks that a farm run sees the prime's edited, removed, untracked and linked files and its ignore rules,
internal/gatecli/farmrun_integration_linux_test.go:832: wrapped break: // TestFarmRunSurvivesAStalledClientACutServerAndALostListener cancels a run whose client stalls, reruns a run whose server is cut,
internal/gatecli/farmrun_integration_linux_test.go:832: line length: // TestFarmRunSurvivesAStalledClientACutServerAndALostListener cancels a run whose client stalls, reruns a run whose server is cut,
internal/gatecli/farmrun_integration_linux_test.go:871: wrapped break: // cancelAStalledClientAndCarryAPass checks that a client that takes no output has its run cancelled,
internal/gatecli/farmrun_integration_linux_test.go:905: wrapped break: // rerunLocallyAfterTheServerIsCut kills the farm server while a call's run blocks on it,
internal/gatecli/farmrun_integration_linux_test.go:930: wrapped break: // endARunOfALostListener kills the listener while a run is on the farm,
internal/gatecli/pair_integration_linux_test.go:2: wrapped break: // The start script's steps share one listener and install directory and run in turn,
internal/gatecli/redfirst_integration_test.go:3: wrapped break: // One hub's flow holds the refusals of what the verb cannot diff or build, the unjudged exit of a non-Go scoper,
internal/gatecli/redfirst_integration_test.go:114: line length: // call runs the verb with extra words after the gate key and returns its exit code, its envelope line and the envelope's error.
internal/gatecli/run_test.go:2: wrapped break: // how its failed runs become the closing line and the exit code, how a halted call exits,
internal/gatecli/scope_test.go:1: wrapped break: // scope_test.go covers how a --card scope joins a module's main packages to the cards' packages,
internal/gatecli/scopes_integration_test.go:151: wrapped break: // reset returns the hub to its seed state: both worktrees at the seed commit and clean,
internal/gatecli/scopes_integration_test.go:184: wrapped break: // writeGates writes the hub config with the given scoper and one gate key of each scope form over tier0,
internal/gatecli/test_integration_test.go:4: wrapped break: // the green record, the shared build, the single-tier run with its env, flags and prebuild,
internal/gatecli/test_integration_test.go:5: wrapped break: // slots and waits, failures and the closing line, a real go test tier, timeouts and signals,
internal/gatecli/test_integration_test.go:86: wrapped break: // helperCeilingEnv, helperUnitEnv, helperPipeDelayEnv and helperSampleEnv are durations
internal/gatecli/test_integration_test.go:949: wrapped break: // Each step that needs a pass of its own after an earlier one changes a tier's declaration,
internal/gatecli/test_integration_test.go:1262: wrapped break: // It covers the tier's environment, the -C forms, the cache-key flags, the prebuilt `lym`,
internal/gatecli/test_integration_test.go:1568: line length: // TestGateTest_SlotsWaitsAndStatusOverOneHub runs the slot rules over one hub: status, waits, every-slot tiers and inherited slots.
internal/gatecli/test_integration_test.go:2125: wrapped break: // The wording of a gate-config load's refusals is covered by rows at tier 0; these steps pin that the call refuses,
internal/gatecli/test_integration_test.go:2610: wrapped break: // A lease step starts the runner under an hour's lease and expires it once the runner reached the step's phase,
