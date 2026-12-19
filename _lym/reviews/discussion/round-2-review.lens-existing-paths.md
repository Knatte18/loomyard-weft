```yaml
lens: existing-paths
outcome: reported
```

The existing-paths lens found no defects. Every path I traced keeps the decision's result.

**Paths traced, per decision**

- **D9, new fresh-start wait field in `Deps`:**
  - **Production builder:** `internal/beamcli/dobbydeps.go:445` is the only construction of `dobbyengine.Deps{...}` in the repository. It sets neither `ReexecLockWait` nor any fresh-start field, so a zero value that waits `lock.ProbeGrace` keeps today's wait. Survives.
  - **Production entry point:** `internal/beamcli/cli.go:678` is the only caller of `dobbyengine.Run`, and it passes that builder's `Deps`. Survives.
  - **Re-exec path:** after a re-exec the process image is rebuilt through the same builder, so the zero value is read again. Survives.
  - **`run` reading the wait:** `loop.go:392-398` picks the wait by the `reexec` flag that `ReadsAsReexec` returns at `loop.go:365`. A fresh start reads only the new field, and a re-exec keeps its zero-means-ten-seconds rule. Survives.
  - **`postRefusedReexec` (`loop.go:729-738`):** it reads the state record that the rewrite step writes, and it runs only on the re-exec branch. The fresh-start field does not change what it reads. Survives.
  - **Rewrite step:** if the test's rewrite lands before `Run` reads the record at `loop.go:365`, `Run` takes the start as fresh and the step passes without reaching the suppress branch. D9 already states this stall case ("a machine that stalls `Run` past that hold can pass a step without reaching its wait"). Held, as the record states it.
  - **`slackengine` relay's own `ReexecLockWait`** (`internal/slackengine/relay.go:62`, `internal/slackcli/wiring.go:399`) is a separate field with its own zero rule and does not touch the dobby's `Deps`. Not affected.
- **D10, hub-copy count over `copyHub`, `copyRegistered` and `beamHub`:**
  - `hubforge.CopyHub` and `hubforge.CopyRegistered` are called in battencli's test files only from inside `copyHub` and `copyRegistered` (`flowrig_integration_test.go:32`, `:38`).
  - The only wrapper of those two is `beamHub` (`flowrig_integration_test.go:83`), and the record names it.
  - The bare-shape copies in createflow, landpull, passgate and the review teardown test (`createflow_integration_test.go:65`, `landpull_integration_test.go:46`, `passgate_integration_test.go:30`, `teardownflow_integration_test.go:292`) go through `copyHub`, so they are counted.
  - The one in-loop call is `copyRegistered` inside the empty-object table (`catchupflow_integration_test.go:447`). The count reaches every copy path. Survives.
- **D4, dobbyengine's two `tier1` files becoming `tier0`:**
  - `stallchain_test.go:20` opens with `tiergate.Require(t, 1)`.
  - No baseline, ratchet or config file outside `docs/research` data names `internal/dobbyengine`. The `docs/research` matches are measurement data from past runs. Nothing reads the removed `tier1` row in a way the move breaks. Survives.
- **D2, battencli `tier0` rig taking `newFakeReceiver`:**
  - Today it is defined in `run_test.go:64` and used by twelve `tier0` files, all in the same package.
  - Moving it to `rig_test.go` in that package keeps every one of them reading it. Survives.
- **D6, the `//testtiming:keep` markers** in `launcher_test.go:112`, `landnotice_creel_test.go:19`, `reinterpret_test.go:190`, `tasksetting_test.go:825` and `passes_test.go:324`: D6 keeps a marker only on a surviving test. No other path reads them. Survives.
- **D8, preamble outcome and index entry:** `PATTERN-research-preamble`'s test reads the preamble and index entry, and D8 updates both together. Survives.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. Grepped for every `dobbyengine.Deps{` construction and for direct `hubforge.Copy*` calls and copy-helper callers in battencli's tests. The manifest held only `dobbydeps.go` and the definitions of the copy helpers.
2. Grepped `flowrig_integration_test.go` for its functions and copy calls, and battencli's tests for hubforge copy calls, to find any copy wrapper besides `beamHub`. The manifest showed only the three helpers' definitions.
3. Grepped for baseline and config files naming `internal/dobbyengine`, for the tier of `stallchain_test.go`, and for `//testtiming:keep` markers, to check what D4 and D6 meet. None of these were in context.
4. Grepped for callers of `dobbyengine.Run` and every `ReexecLockWait` outside the package, to find any other production path that reads the lock waits. The manifest lacked them.
