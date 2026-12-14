```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal points of the board entry and to the record's `Added after Discussion` entry.

**Decisions**
- **G1:** find why the `cmd/lym` tier1 binary goes over the limit on the farm during the C# fixture compile (`_lym/discussion/decision-record.md:11`).
- **G2:** then either raise the farm limit for it or bound the compile's memory (`decision-record.md:11`).
- **A1** (Added after Discussion, parent): cap the compile at `-maxcpucount:1` with `DOTNET_gcServer=0`, and add no red-first test (`decision-record.md:20-24`).

**Per change**
- **C1:** `-maxcpucount:1` on the build call, plus its comment (`cmd/lym/csharpfixtures_integration_test.go:76-77`). Traces to A1 and G2.
- **C2:** `DOTNET_gcServer=0` in `runDotnet`'s environment, plus the two new doc-comment lines (`csharpfixtures_integration_test.go:138-139,149`). Traces to A1 and G2. The comment lines are forced by the change.
- No change lacks a trace. There is no unrequested scope and no `Pattern-Departure:` trailer.

**Per decision**
- **A1:** built by C1 and C2. No red-first test was added, as A1 allows.
- **G2:** built by C1 and C2 in form, but the evidence (see the finding) shows the bound does not reach what pushes the binary over the limit.
- **G1:** no change builds it. The cause the diff acts on is contradicted by the farm's own kill records.

**Findings**

1. **Severity BLOCKING, class `scope`.**
   - **Location:** `cmd/lym/csharpfixtures_integration_test.go:77,149`, and the commit's `Root-Cause:` trailer.
   - **Summary:** goal point G1, "Find why … exceeds the limit", is not built. The cause the commit names, the compile's memory scaling with the processor count, is not what puts the binary over 4096 MB, so the diff bounds something that was never the excess.
   - **Evidence, farm kill lines** in `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log`, `20261214T074914Z-tier1-100817.log` and `20261214T113545Z-tier1-2645478.log`:
     - Each line reads like "it held 4190 MB … the binary held 3047 MB itself and the 8 processes it started 1142 MB; by executable: link (1 process) at 646 MB, dotnet (1 process) at 176 MB, csc (1 process) at 97 MB".
     - The other two kills hold 4168 and 4209 MB, with the binary at 3032 and 3055 MB.
     - So the test binary itself and the Go linker hold most of it. `dotnet` plus `csc` hold about 270–290 MB.
   - **Evidence, handler's measurement** with the scratch script `/tmp/claude-1000/s/012793082805/scratchpad/m/measure.sh` on this 12-processor host:
     - The build starts exactly 2 processes (`dotnet` and `csc`) and peaks at about 292–296 MB, with or without `-maxcpucount:1` and `DOTNET_gcServer=0`.
     - With `DOTNET_PROCESSOR_COUNT=128` it peaks at 303 MB, still 2 processes.
     - So neither setting changes the process count or memory of this one-project build.
   - **Note on the ruling:** A1 fixes the means, and those settings are not raised as unrequested scope. But A1 does not widen or close G1. The goal's diagnosis stays unbuilt, and the farm verdict the board entry names stays unfixed.
   - **Fix:** take the cause from the kill lines, which point to the test binary's own ~3 GB and the `link` process. Then bound that, or raise the farm limit for `cmd/lym` as G2 allows. Because A1 prescribes the two settings, the handler may file this as a `decision` for the parent instead.

**Tool calls:** none. My inherited context already held the diff, the decision record, the commit log, the farm kill lines and the measurements.

**Throwaway repositories created:** none.
