```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set, covering what the diff's changes force outside the lines it touches.

**Affected sets, per change**

1. **New `farmkit.Receive` (`receive.go`), bounding a test's frame read.** Set: every `Conn.Receive` in test files.
   - Reads on the test's goroutine: `farmlisten/provision_test.go:298`, `farmlisten/run_test.go:55,267`, `farmlisten/update_test.go` (all six), `farmserve/connection_test.go:312` (so every `receiveEach` caller in `connection_test.go`, `update_test.go` and `release_test.go`), `farmserve/release_test.go:144`, `gatecli/farm_integration_linux_test.go:358`. All covered.
   - Background loops left bare:
     - `closedBy` (`farmserve/update_test.go:52`) and `farmserve/release_test.go:299`: their tests wait through `awaited`, 10 s. Covered.
     - `serveRuns` (`farmlisten/run_test.go:87`) and `connect` (`farmlisten/release_test.go:113`): their tests wait through `outcomeOf` or `offerUntilFetched`, 1 min. Covered.
     - `farmlisten/provision_frames_test.go:40,96` and `farmserve/connection_test.go:417`: the test closes the peer before it waits. Covered.
     - `farmserve/connection_test.go:102,287`: nothing waits on them. Covered.
   - Frame reads through `Mux.Serve` in a test: `farmwire/conn_test.go:427`, whose waits are at 440 and 446. **Not covered, see finding 1.**
2. **`receive` in `farmwire/conn_test.go` now bounds the read and wraps its error.** Set: lines 125, 267, 315, 338, 376, 396, 479. The wrap uses `%w`, so the `errors.Is` assertions still hold. Covered.
3. **`pipeDial` read deadline and `awaitHello`.** Set: `caller`, `sendsCandidates` and `provisions`, and the five `greeted`/`hellos` waits plus `second`. All go through the helper. Covered.
4. **Raw TCP deadlines.** Set: every test `net.Dial` to a listener. `run_test.go:219,309`, `farm_integration_linux_test.go:176` and `tentpeer_linux_test.go:271` have a deadline. `run_test.go:39,248`, `update_test.go:35` and `farm_integration_linux_test.go:336` hand the connection to `Handshake` (silence bound) and then `farmkit.Receive`. Covered. I did not open `probe_integration_linux_test.go:49`.
5. **gatecli assertion lost its `os.ErrDeadlineExceeded` clause.** `receiveWithin` fails the test on that error itself, so the check is moved, not loosened. No `Loosened-Check:` trailer needed. Covered.
6. **Docs describing farmkit.** `docs/overview.md:2880` and the package doc are updated. `PATTERN-gate-farm.md:15` ("drives both ends in tests") stays true. Covered.
7. **First test files in `internal/testkit/farmkit`.** `TestMain` calls `tmuxkit.Main` from a test file, which the kit import ban does not reach. `tiergate.Require` is present, and no git is spawned, so `HermeticGitEnv` is not needed. Covered.
8. **`PATTERN-test-isolation` kit rule** ("A kit asserts nothing beyond `t.Fatalf` on its own setup"). `Receive` fails on a wait that expired and returns every other result for the test to judge, as `WaitState` in the same kit already does. I do not count it as a violation.
9. **Declared PATTERN changes.** None declared, none needed.
10. **Commit message.** The `Root-Cause:` trailer matches `heartbeat.go` `readWithinSilence` and the loop in `Conn.Receive`. There are no departure trailers. Covered.
11. **Stencils.** None touched, and my search found none that describe this behaviour.

**Findings**

1. **LOW, class `scope`, `internal/farmwire/conn_test.go:440`** (also 446)
   - **Summary:** `TestMux` still waits without a bound for frames that may never be delivered.
   - **Evidence:** `mux.Serve` (`conn_test.go:427`) reads with the bare `Conn.Receive` (`mux.go:48`). The test then blocks on `<-delivered` at lines 440 and 446, before `c.farm.Close()` at 447. The farm end runs `DefaultTiming`, so its heartbeats keep the read alive. A mux that drops a frame would therefore hang the row until the binary's timeout, which is the fault the board entry describes.
   - **Conflict with the description:** `_lym/landing/summary.md` says that for background loops left bare, "the tests that use them bound their own waits or close the connection". This test does neither before those waits.
   - **Fix:** bound both `<-delivered` waits with a one-minute select that fails the test, for example through one small local helper.

**Tool calls**
- Grep for raw dials, accepts and deadlines in the farm test packages: my context held only some of these files.
- Grep for docs, rules and guards that name farmkit or the farm end: needed to find describing documents beyond `overview.md`.
- Grep for `outcomeOf` and the bare channel waits in the farm tests: `socket_test.go` was not in my context.

No throwaway repository was created.
