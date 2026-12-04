```yaml
lens: code-scope
outcome: reported
```

Scope check for the code-scope lens: I mapped each change in the diff to the board entry's goal points and to the record's `Added after Discussion` entries.

**Decisions.** The record has a decision record alone, with no `Added after Discussion` entries, so the decisions are the board entry's two goal points:
- **G1:** keep the shared build on the farm across one gate call's runs, so the farm builds once per call and later runs reuse it.
- **G2:** show it with a call that sends two `shared_build` tiers to the farm and builds once.

**Each change and what it traces to:**
- **C1. Wire fields and protocol bump.** Adds `RunRequest.BuildKey` and `RunResult.BuildReused`, and moves `ProtocolVersion` from 8 to 9 (`internal/farmwire/runmessages.go`, `messages.go`). Traces to G1.
- **C2. Build store.** The new `internal/farmserve/buildstore.go`: `buildKeyPattern`, `buildStore.layOut`/`keep`, `keepBuiltTree`, `copyTree`, `copyFile`, `emptyDir`, `buildStoreItems`. Traces to G1.
- **C3. Run session reuse and keep.** Dropping a bad key, the reuse branch in `layOutTree`, dropping the first command, and `keepBuild` (`internal/farmserve/runsession.go`). Traces to G1.
- **C4. Runner hook.** `Attempt.FirstPassed` in `internal/gaterun/attempt.go`, and its use in `runner.go:184-187`. Traces to G1.
- **C5. Store wiring.** `dialer.builds` and `runSession.builds` (`dial.go`, `connection.go`). Forced by C2 and C3.
- **C6. Cache bound and trim.** `itemKeptBuild`, the `cacheItems` addition and `removeItem` (`trim.go`). This bounds kept builds in RAM; it is forced by C2, since an unbounded store would fill the tmpfs.
- **C7. Path constants.** The three `lymdirs` constants (`internal/lymdirs/dirs.go`). Forced by C2 and C3 under PATTERN-lym-files.
- **C8. Caller side.** `farmBuildStep` and its key, `farmBuild` keying by `e.callID`, `farmRunRequest` sending `BuildKey`, and in `runFarmAttempt` the reuse handling (commands trimmed, log line, `sentBase` skipped). In `internal/gatecli/farmattempt.go` and `farmroute.go`. Traces to G1.
- **C9. Docs.** `docs/dotnet-hub.md`, `docs/overview.md`, the doc.go files of `gatecli`, `farmserve`, `farmwire` and `gaterun`, the comments in `ramroot.go`, `gateslot/template.yaml` and `pattern/PATTERN-gate-slot.md`. Each was made stale by C1, C3 or C8, so all are forced.
- **C10. Protocol number in `farmlisten` tests** (`relay_test.go`, `socket_test.go`, `state_test.go`). Forced by C1.
- **C11. Tests.** `buildstore_test.go`, the kept-build row in `trim_test.go`, the build key in `farmattempt_test.go`, the JSON field lists in `pairing_test.go`, and the new row plus the `attempt` helper in `farmattempt_integration_linux_test.go`. These are forced by C1–C8, and the integration row is the attempt at G2.

No change goes beyond what G1 or G2 asks for or forces.

**Each decision and what builds it:**
- **G1** is built by C1, C2, C3, C4 and C8, with C5, C6, C7, C9 and C10 forced by them.
- **G2** is built only in part, by the C11 integration row. See the finding below.

## Findings

1. **MEDIUM | scope | `internal/gatecli/farmattempt_integration_linux_test.go:256-280`**
   G2 asks for a call that sends two `shared_build` tiers to the farm and builds once; the diff shows two direct `runFarmAttempt` calls on one tier with a hard-coded key instead.
   - **Evidence:** the row sets `c.build = farmBuildStep{..., key: "kept-call"}` (diff piece 005, around line 971) and calls `c.attempt` twice with the same `c.run`, which is tier6. No gate call, no second tier and no `execution` are involved.
   - **What goes unchecked:** the call-level wiring G2 is about is never driven. That wiring is `execution.farmBuild` handing `e.callID` to every `shared_build` tier's farm run (`internal/gatecli/farmroute.go:364-368`), plus the tier loop and the budget re-run reaching it (`farmroute.go:315`, `:354`).
   - **Confirmed by search:** a grep of `internal` test files for `farmBuild(` and `BuildReused` finds only this row. If `farmBuild` passed an empty key or a per-tier key, no test would fail, and G2's "builds once per call" would still be unshown.
   - **Fix:** drive a gate call (or `execution`) whose plan holds two `shared_build` tiers placed on the farm. Assert that the build ran once and that the second tier's log names the reuse.

Tool calls:
1. Grep of `internal` test files for `farmBuild(`, `BuildReused` and "reused the build". It checks whether any test drives the call-level keying; the manifest held no test search.

No throwaway repositories created.
