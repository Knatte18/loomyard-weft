```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff of `46e22be33` to the board entry's goal points.

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- **G1:** `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` holds even when another process can take the port.
- **G2:** what the test proves about the restart is not weakened.

**Changes to decisions**

| Change | Traces to |
|---|---|
| C1: `Options.Listen`, its nil default, and passing it through `listenForMode` and `listenLoopback` (`run.go:83-85`, `108-110`, `262`, `278-296`) | G1. It is the seam the test needs, and nil keeps `net.Listen`. |
| C2: `heldPorts` and `heldListener` (`run_test.go:90-151`) | G1 by keeping the port bound; G2 by refusing a port whose last listener is still open (`run_test.go:113-115`). |
| C3: the dev-serve test passes `Listen` to both servers (`run_test.go:358`, `408`) | G1 |
| C4: `FailedReexecEndsTheServerAndAKeptIdentityServesAgain` passes `Listen` to both servers (`run_test.go:422`, `465`) | None directly. The entry names only the dev-serve test, and C1 to C3 do not force this edit. |

**Decisions to changes**
- **G1:** built by C1, C2 and C3. The dev port is held from the first server's bind until cleanup. `plainPort` is freed before the servers start (`run_test.go:366`), but the dev server excludes it (`run.go:257`) and never binds it, so another process taking it does not break the test.
- **G2:** built by C2, with the assertion at `run_test.go:412` unchanged. The next server gets the earlier port only by asking for that address after the earlier listener was closed.

**Findings**
1. **LOW, class `scope`, `internal/hubview/run_test.go:422` and `:465`:** the diff also changes `FailedReexecEndsTheServerAndAKeptIdentityServesAgain`, which the board entry does not name.
   - Evidence: the goal in `decision-record.md:4` names only the dev-serve test, and no `Pattern-Departure:` trailer covers the extra edit.
   - In mitigation, that test has the same defect: it rebinds the first server's port and asserts on it at `run_test.go:476`. The edit is two short uses of the same helper, loosens no assertion, and the commit message and `summary.md` both state it.
   - The handler may reasonably reject this as the same root cause.

Tool calls: none. No throwaway repository created.
