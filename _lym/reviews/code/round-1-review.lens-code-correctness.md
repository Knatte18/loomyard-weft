```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs and traced the processes that read the 5-second cap.

**Cases run**
- `keepWarmFloor` with an empty stamp (the production build) returns `minKeepWarmCap`, 60s. Correct.
- `keepWarmFloor` with stamp `"5s"` (the value `brokerKeepWarmCap.String()` gives) returns 5s. Correct.
- `keepWarmFloor` with stamp `"0s"`, `"-1s"` or `"abc"` panics with the message that names the stamp. This is a fail-loud programmer error, as designed. Correct.
- `checkKeepWarmCap` with floor 5s and value `"5s"` against a lifetime of minutes: 5s is not below 5s, is below the lifetime and is under `longKeepWarmCap`, so it returns 5s. Correct.
- `checkKeepWarmCap` with floor 5s and value `"4s"` returns the error "must be at least 5s". Correct.
- `checkKeepWarmCap` with an unstamped build and value `"59s"`: the message renders `floor` as `1m0s`, the same text as before. Correct. The `prepare_test.go:312` row still holds.
- `ValidateKeepWarm` and its doc lines: wording only, no behaviour change. Correct.
- Smoke test `-X` string: the module path `github.com/Knatte18/loomyard` and the var name `stampedKeepWarmFloor` match `KeepWarmFloorStamp`. The var is an uninitialised package string, so `-X` applies. `lymbin.compile` passes `-ldflags "-X …=5s"`, and `buildOnce` always compiles when ldflags is non-empty. Correct.
- In-process `hub.setConfig(... "keep_warm_cap", "5s")` from the unstamped test binary: `configengine.Set` runs no module `CheckLoad` (`set.go:63-120`, `validateOverride`), so the write succeeds. Correct.
- The stamped binary runs the daemon, the tented verbs and the host runners (`selfexec.LymBinary` resolves `os.Executable` of the stamped daemon), so they all resolve a 5s cap. Correct.
- The in-pane helper is the unstamped test binary. `BrokerDial` → `shuttleengines.KeepWarm` fails validation on 5s &lt; 60s and takes the `DefaultAwaitCap` fallback. The Warn goes to `io.Discard` under `go test`, so the helper's JSON output stays clean. The helper's requests (list, end, replay) go to a running daemon and do not wait out the cap, so the mismatched cap is harmless. Correct.
- `brokerCallWindow` = 45s against each `wait`: step 1 (retry cap 5s plus tent start), step 3 (the joins already listed), step 4 (a dead run) all fit. Correct.
- The tented join cap in `shuttleengines.Access` is the same 5s keep-warm cap (`access.go:76-77`), and the code joins against it in two places:
  - `startBrokered` joins until the strand is listed (`brokered.go:333`).
  - `RunKind` joins until the result is recorded (`brokered.go:174`, `239-257`).
  - Both now give up after 5s where they had 60s. Not correct in steps 5 and 10; see the finding below.

**Findings**

1. MEDIUM · design · `internal/creelcli/smoke_broker_test.go:54` (`brokerKeepWarmCap`). The 5-second cap is also the join cap of every tented brokered start and gated kind. Steps 5 and 10 assert outcomes that need the host runner to finish within that 5s, so they race process spawn and tent start.
   - Evidence: `internal/shuttleengines/access.go:76-77` sets `joinCap` from `KeepWarm(...).Cap`. `internal/shuttleengine/brokered.go:239,256` gives up past `joinCap`. `brokered.go:333` makes the start join until the strand is listed, and `brokered.go:174-176` makes `RunKind` join until the result is recorded.
   - Step 5 (`smoke_broker_test.go:718-731`): the host runner must spawn and record the loom-step arm's failed result within 5s. Otherwise the tented `loom step` exits on `ErrJoinCapPassed`, not the `"ok":false` envelope, and `ReadRunResult` may find no result yet.
   - Step 10 (`smoke_broker_test.go:842-856`): if the start's join passes 5s before the new worker's strand is listed, the call still names `lym shuttle join`. The immediate `hub.list` can then hold no live child, and the test hits `Fatalf`.
   - The old 60s cap gave these joins a twelvefold margin. The added 30s in `brokerCallWindow` widens only the test's own file wait, not lym's join.
   - The change description says the run time is unmeasured, so no run shows these steps pass under the 5s join.
   - Fix: give the tented joins a margin over host-runner start. One way is a cap that covers the tent and runner start, such as 15–20s, still well under the package budget. Or measure repeated runs on the branch and record that steps 5 and 10 hold at 5s.

No other correctness defects in the changed functions.

Tool calls:
1. grep for `StartKind(` callers and for `lymbin`/`selfexec` in `smoke_helpers_test.go`: the manifest lacked how a tented loom step joins.
2. `brokered.go` 100–260: the join loop and `joinCap` semantics were not in context.
3. grep for `strandListedOrResultRecorded` and `joinCap` plus the `brokered.go` header: to find where the start joins.
4. `brokered.go` 300–360 and the `NewBrokeredRunner` callers: the `startBrokered` join condition and where the runner is built.
5. `access.go` 50–80: the source of `joinCap` in a tented call.

I created no throwaway repositories.
