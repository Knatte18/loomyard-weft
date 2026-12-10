```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens over D1, D5, D6 and D7: what each decision meets in the code that already runs.

**Paths traced**
- D1 trace: `GIT_TRACE2_EVENT` set on the caller reaches the test binaries. `gatecli.gateEnv` (`internal/gatecli/run.go:979-986`) starts from `os.Environ()` and drops only the strand name, trace id, prebuilt variables and build-server variables. `gitkit/hermetic.go` unsets only `GIT_ALLOW_PROTOCOL`, `GIT_CONFIG_PARAMETERS` and the `GIT_CONFIG_KEY/VALUE` entries. **Survives.**
- D1 flags: `--wait`, `--no-carry` and `--host local` all exist in `lym gate test --help`. With `--wait` the tiers run in this process. **Survives.**
- D5 backoff: `hostwait.HostOf` returns "" for a local path, a file URL and a loopback host (`internal/hostwait/hostwait.go:183-205`). **Survives.**
- D7 stencils: `seedStencilCopies` reconciles once per binary into memory and writes a fresh copy per call (`internal/loomcli/hubfixture_helper_test.go:113-135`). It can replace `newQueueHub`'s `stencilkit.Seed(t)` (`finalize_queue_integration_test.go:67`) and the tier1 `SeedInto` hubs (`landlocally_integration_test.go:153`, `wiring_publish_integration_test.go:193`, `autonomy_integration_test.go:96`). **Survives.**
- D6 serial `t.Setenv` steps whose variable is the strand name (`hubevents`, `notifystamp`, `prreview_mail`, `arrasrecord`): the gate already strips that variable from every tier's environment. **D6 misreads it.** See F-EP1.
- D6 serial steps setting `BOARD_SKIP_GIT`, `BOARD_SKIP_PUSH` or `FABRIC_SKIP_*` (`discussionrecord`, `entrylabels`, `commitstatus`, `pusher`, `prepush_skip`, `stencilpins`): production reads them in process. `entrylabels`, `pusher` and `arrasrecord` make no subprocess call, so `runLoomCLIWithEnvNoFatal` is no route for them. Keeping them serial **survives**.
- D4 versus D6: `finalize_queue_integration_test.go:1134` sets `PATH` with `t.Setenv` in the flaky-batch-gate test, which D4 cuts as accepted loss. **Survives.**

**Findings**

F-EP1 — MEDIUM, design, `_lym/discussion/decision-record.md:152-162` (D6), and Open risks line 242-244
- Summary: D6 keeps every `t.Setenv` step as its own serial top-level test, and the open risk says no seam lets one leave the serial set. But four of the listed files only set `agentname.StrandNameEnv` to "", and the gate already strips that variable from every test run. Those four steps could drop `t.Setenv` and join their parallel families, which shrinks the serial sum D6 and D1's 12 s figure must hold.
- Evidence:
  - `internal/gatecli/run.go:979-982`: `gateEnv` deletes every `StrandNameEnv=` entry.
  - `internal/gatecli/detachfront.go:169`: the detached runner strips it too.
  - `internal/loomcli/hubevents_integration_test.go:55`, `notifystamp_integration_test.go:135`, `prreview_mail_integration_test.go:75` and `arrasrecord_integration_test.go:83` each call `t.Setenv(agentname.StrandNameEnv, "")`.
  - PATTERN-test-speed: tests run only through `lym gate test`.
- Fix: in D6, name the steps whose only `t.Setenv` clears `agentname.StrandNameEnv`. State that the gate's environment never holds that variable, so these steps drop the call and join their family's parallel broad test. Keep the serial rule for the steps that set `BOARD_SKIP_GIT`, `BOARD_SKIP_PUSH`, `FABRIC_SKIP_GIT`, `FABRIC_SKIP_PUSH` or `PATH`. Narrow the open risk at line 242-244 to those steps.
- Unverified: whether `prreview_mail`'s creel daemon or recorded tmux reads the strand name from some source other than the inherited environment.

No throwaway repository was created.

**Tool calls**
1. `lym gate test --help`, grepped for `--host`, `--no-carry`, `--wait` and env: the manifest's grep had been cut off before these flags.
2. grep for `GIT_TRACE` and for env construction in `gateslot`: to see whether D1's trace variable reaches the tests.
3. grep of the stencil cache, the queue hub's seeding and subprocess use in the `Setenv` test files: for D7's replacement path and D6's per-invocation env route.
4. `gitkit/hermetic.go` env handling, the gate runner's env sites and the cache body: to see whether a hermetic or gate step scrubs the trace variable.
5. `gatecli.gateEnv` and the `hubevents` `Setenv` span: to see whether the gate already clears the strand variable these tests set.
