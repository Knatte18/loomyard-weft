```yaml
lens: coverage
outcome: reported
```

Coverage lens: every decision and acceptance criterion, the card that carries it and the test that reaches it.

**BLOCKING — Acceptance criterion 1 (tmux test), card 11 steps 2, 6, 7 and 8: no tented verb can issue `list`, `relaunch replay` or a named `end`.**
- The broker places a caller from its peer's pane and identity record. A request from the test process comes from no pane, so it is refused.
- Card 11 has the test act through `plan:internal/strandbroker#NewClient` (listed in its Uses):
  - the caller's own `list` ("shuttle await-forks-style list read, through the broker client");
  - the `replay` of step 6;
  - the brokered `end` of step 7;
  - the placement checks of steps 7 and 8.
- No lym verb the cards wire exposes a raw `list`, a `replay` or `account` relaunch, or an `end` by strand name:
  - card 8's `tentedResume` is the only `Relaunch` caller, and it sends `loom-resume` only;
  - `StopStrand` is reached only through gate, loom and batten internals.
- `brokerHub.tented` types only `lym <args>` lines into the pane. As planned, these steps cannot run from inside a pane, so the criterion's D3 relaunch and the D2 placement half go unheld.
- Fix: card 11 names the in-pane entry point for each request, or the plan creates one. An example is a hidden test-support verb, which `PATTERN-test-only-code` would then have to admit.

**MEDIUM — Acceptance criterion 1, "the caller's wait passes its cap, and a later call joins the run by its id", card 11 step 3 and card 2's join row: the plan holds a near operand.**
- Step 3 re-joins "by its output-file set and sends no second start". Card 2's row does the same ("a second `Run` with the same output files … joins that run").
- Card 2 states that an ungated re-call joins by output-file set and a gated one by the broker's dedup answer. No path joins by the run id that the cap-exit error names.
- The record names joining by id, and D5 says a later call "joins by its id". No card carries a join by id, and no test reaches one.

**MEDIUM — Acceptance criterion 1, "A gated run whose output files exist while its gate fails is not taken as done by the tented caller, which reads the failed verdict from `list`": deferred out of the tmux test.**
- Overview, Shared Decisions "Tests", admits the tmux test does not hold it ("a stub provider never runs a gated kind to written outputs") and leaves it to card 2's tier0 rows over `fakeBroker`.
- Card 11 step 5 asserts a `loom-step` arm refusal. That is a recorded error with no output files and no gate verdict, so it is not this criterion.
- The criterion places this case in the end-to-end test over the real broker's `list`. The real `RunResult` to `BrokeredResult` mapping of a gate verdict is reached only through card 3's recorder with fixed bytes.

**MEDIUM — Acceptance criterion 1, "A gated run whose runner is killed before it records a result is answered … as ended with no result": operand mismatch, card 11 step 4.**
- Step 4 kills the host runner of the ungated `shuttle run` from step 2. The record names a gated run.
- A gated kind's caller re-joins through the broker's kind/target answer (card 2, the `RunKind` path), which differs from the ungated output-file join. That path's ended-run failure is reached only by card 2's fake rows.
- Step 5's `loom step` run is gated and could carry the kill instead.

**MEDIUM — D6 "Each verb that reaches reed takes its reed access through one seam" and the criterion "Review: a verb with no broker request refuses inside a tent, naming the host shell": production reed sites outside the listed ones stay unrouted and unrefused.**
- The Delivers line reads: "every lym verb a tented session runs reaching reed only through creel's broker or refusing with the host shell as the way forward".
- Sites still building `reedengine.New` inline, which no card routes through `shuttleengines.Access` or refuses:
  - `internal/battencli/dobbywire.go:64` (`IntakeShuttle`, reached from `boardcli/intakestart.go:151`);
  - `internal/battencli/dobbynotice.go:217`;
  - `internal/reedcli/list.go:93` and the reedcli verbs `list`, `status`, `add`, `remove`, `up`, `resume` and `down`. Card 10 refuses only attach, window, follow, place-window, arm-window, retile, switch and detach.
  - `internal/tendercli/deps.go:422`;
  - `orchroute.Live` through `orchcli.OrchLive`, called from loomcli's `parentreview.go:321` and `decision.go:1788`. A tented loom `decision` or `parent-review` verb then reads reed's socket.
- Inside a tent each of these fails on the refused socket grant, not with a refusal naming the host shell.
- No card's Intent names the repository search that would prove its caller list complete. The search is the `reedengine.New(` grep in the exploration.

**LOW — Acceptance criterion 1, "Creel's client, posting from the caller, makes no reed read", card 11 step 9: the assertion would pass even if the client did read reed.**
- With `TMUX_TMPDIR` empty, `orchroute.Live` (`internal/orchroute/live.go:39-74`) reads `ErrNoSession` as a down reading, not an error.
- `Destination` (`internal/orchroute/walk.go`) keeps the start worktree's orch whenever reed.json holds its strand, and that is a file read.
- So a client that still called `seam.live` would land the same receiver. Only card 9's tier1 subtest, whose `seam.live` fails the test when called, holds this criterion.

No tool calls made.
