```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked each planned test row and new test against the tests and fakes it runs on.

**Findings**

1. **BLOCKING** — Card 11, tmux-tier test, steps 2, 6 and 7. No lym verb and no in-pane caller exists for `list`, `end` or a `replay` relaunch, so these rows cannot be driven as written.
   - The broker places a caller only by its peer's pane tree. The test process is in no pane, so a `strandbroker.NewClient` call from the test, which the card's Uses lists, is refused by `Place`.
   - Card 2 sends `Relaunch` only from `RunKind`/`Relaunch`, and card 8 uses that only for `loom-resume`. Card 2 sends `End` only from `StopStrand`/`Run.Stop`. No shuttle verb exposes either: shuttlecli's verbs are run, open, agent, manifest, state and await-forks, and await-forks resolves only `LYM_STRAND_NAME`'s own GUID (awaitforks.go:62).
   - So these cannot be typed into the caller's or the prime strand's pane:
     - step 2's "await-forks-style list read" showing the child strand;
     - step 6's `replay`;
     - step 7's listing and ending of the caller's child from the prime strand, and the caller's brokered `end` of its child.
   - Fix: give the card a test-only helper that the test builds and runs in the pane. It would be a small main under `internal/testkit/` calling `strandbroker.NewClient` over `creelcli.BrokerDial`, which `PATTERN-test-only-code` allows. List it as a Create.

2. **MEDIUM** — Card 2, `TestRunner_Brokered`, the gate row; Shared Decision "Tests". The acceptance criterion's gated case, output files present while the gate fails, is not reached on the path a real caller takes.
   - The row drives the gate through `Run`. Card 2 refuses every gated start on a brokered runner, and the host runner records no gate verdict for an ungated start, so a recorded failed verdict on that path is a state production never produces.
   - The gated kinds reach the tent through `RunKind`, and its row checks only the answer bytes.
   - The overview says the criterion is "held by card 2's join rows". The tmux test's step 5 has neither output files nor a failing gate: it records an arm refusal.
   - Fix: move the row to `RunKind`, or to `ProbeGated` then `Wait`. Its outputs exist on disk, the listing holds no result for several polls, then a failed verdict is recorded; assert that `RunKind` returns only then and returns the failed verdict.

3. **LOW** — Card 2, row "`StartGated` with gate entries and `Send` each fail … with no request sent". The "no request sent" assertion is wrong for `Send`.
   - `Runner.Send` checks liveness through reed's `Status` first (run.go:1399 and the `notShuttleOrLiveStrandError` path at run.go:1432). That is a `List` on `BrokerReed`, so a request is sent before `SendText` refuses.
   - Fix: assert that no `Start`/`End`/`Relaunch` is sent, or drop "no request sent" for `Send`.

4. **LOW** — Card 1, the second `TestDaemon_Lifecycle` row. It needs a fake listener that answers every request with the unknown-verb refusal, and the card does not list it.
   - After strand-broker-daemon the real daemon knows the broker verbs, so `rig` (internal/creelengine/server_test.go:33) cannot produce that answer.
   - Card 1 creates no helper and no fake-listener handle.
   - Fix: list a test-file helper as a Create, or produce the unknown answer by registering a daemon with no broker verb route.

5. **LOW** — Card 1, first row. "spawns nothing" cannot fail: the row builds the client through `rig.client(claim, nil, clock)`, which passes a nil spawn (server_test.go:213-218), so the client has no spawn function to call. The check holds trivially. Fix: drop it, or keep the client's spawn non-nil and assert it is not called.

6. **LOW** — Card 11, step 3. "sends no second start" names no observable. The test cannot see broker requests. Fix: name the check, such as exactly one broker run directory under the per-user state dir's `broker-runs` for the run.

7. **LOW** — Card 11, steps 2–4. The plan assumes, without saying so, that the stub provider launches under real tenter in the test.
   - The broker's host runner refuses a start without tenter, and shuttle's `RequireTenter` launch wraps it in tenter.
   - tenter refuses a start on a config not approved (`tenting.ErrRefused`, internal/tenting/tenting.go ~:255).
   - The card does not say how the hermetic hub's tenter config is approved, so steps 2–4 may never start a strand.
   - Fix: state the approval step, or the existing fixture that provides it.

**Per new test or row**
- Card 1, `TestDaemon_Lifecycle` rows: new rows in the right test. Row 1 reaches its branch and can fail, apart from the "spawns nothing" check (5). Row 2 depends on the unlisted helper (4).
- Card 2, `TestRunner_Brokered`: new; no existing test covers the brokered runner. The gate row reaches its state only on an unreal path (2), and the `Send` "no request" assertion is wrong (3). The other rows reach their branches and can fail.
- Card 3, `TestClient_SpeaksTheBrokerVerbs`: new, since strandbroker had no client test. Its rows reach their branches and can fail.
- Card 4, `TestAccess`: new, reaches both branches, can fail.
- Card 8, new `TestCall_SpawnPath` case: reaches `Brokered` and can fail through `fakeShuttle.starts` (internal/shedarbiter/call_test.go:34).
- Card 9, new `TestCreelCLI` subtest: reaches the daemon's parent resolve. `TestCreelCLI` runs no rows in parallel (cli_test.go:467), so `t.Setenv` is safe. Replacing `seam.live` with a function that fails the test when called makes the row fail if the client reads liveness itself.
- Card 11, tmux test: steps 2, 6 and 7 cannot be reached (1).

**Tool calls**
1. Read `TestDaemon_Lifecycle`'s location and shape, and the package clause of internal/creelengine/server_test.go: my context lacked card 1's target test.
2. Read the head of `TestDaemon_Lifecycle` and grepped server_test.go:1255-1360 for subtests and listeners: to check whether the rig can produce card 1's states.
3. Read `rig.client` (server_test.go:205-220); grepped creelcli/cli_test.go for `TestCreelCLI`, `rig`, `startDaemon`, `seam.live` and the post --parent subtests; grepped `TestCall_SpawnPath`/`fakeShuttle`'s tier and parallel lines; grepped shuttleengine's tests for `awaitClock`: for cards 1, 2, 8 and 9's rows.
4. Read whether `TestCreelCLI` runs rows in parallel, `rig.startDaemon`'s options, how the daemon judges a tented sender, and `fakeShuttle`'s fields: to check card 9's `t.Setenv` and receiver claims and card 8's assertion.
