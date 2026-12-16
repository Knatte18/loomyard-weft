# Run creelcli's tented smoke rigs as one flow, and fold its narrow tests

`internal/creelcli` ran three tented smoke rigs in its tmux-server tests.
Each one built its own hub, approved tenter from a pane, booted reed and started creel's built daemon.
They now run as one flow on one rig, so that setup runs once.

## What changed

- `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` replaces the three rigs.
  It sets up one hub with the host git policy approved and the loaded keep-warm cap on the writer, Master and driver roles.
  It runs the broker steps first: no daemon, then start, join, runner death, the gated loom step, relaunch, spoofing, GUID rewrite, `post --parent` and the reed verbs.
  The merge-task and report-head reset steps follow as a subtest (`checkGatedKindsRunOnTheHost`),
  and the git-shim steps come last as another subtest (`checkGitReachesTheHostThroughTheShim`).
  Every assertion of the old rigs is kept, except the dropped measurement below.
- The shim's `TheShimsFigures` subtest is gone.
  It logged rev-parse and commit latency medians over 20 runs each.
  It asserted only that the shim resolves first on PATH and that the daemon served 20 commits,
  and the first git subtest already covers both.
- The git-shim steps count served operations as differences from the daemon log before each step,
  since the log now also holds the earlier steps' lines.
- The keep-warm cap stamped into the built binary drops from 5 s to 3 s.
  The flow waits out that cap about five times.
- `awaitPane` polls every 200 ms instead of every second.
  `smokePollTick` now names the tick that `awaitCondition` and `awaitPane` share.
- The narrow tier0 tests become one test per family:
  `TestGoClient`, `TestHubTenting` and `TestHookVerbDecisions`.
  The Slack relay's failed-read refusal becomes a subtest of `TestSlackBridge_RelayPostReady`.
- The end-to-end paragraphs in `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` now name the new test and its steps.

## Design decisions

- The broker steps run on the top-level test, not in a subtest.
  The orch state that step 9 writes points at a run record in a temp directory.
  That directory has to outlive the step, because the later steps run on the same hub.
- The keep-warm cap stops at 3 s, not lower.
  The cap also bounds each broker answer to a short-cap role,
  and the start steps need the answer naming the run before the cap ends.
- `cli_test.go` and `delivery_test.go` stay as they are.
  They already hold two broad tests each.
  `TestHubDelivery_SkipsAWorktreeThatNoLongerResolves` stays apart because it swaps the process-global logger.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
