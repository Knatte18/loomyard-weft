```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests that one broad test could hold.

**Critical behaviours and the tests that pin them**

1. **The run deadline leaves out the spans that a gate-waits reader reports for the run's own strand.** Pinned by `TestRun_Wait_DeadlineExcludesSleptAndPausedTime`, row "a gate call of the run's own strand" (`internal/shuttleengine/wait_test.go`, the added row near line 1098). The row reaches `observePause` through `Runner.SetGateWaits` and checks the strand name the run passes in.
2. **`CallWaitsIn` turns detach run directories into spans.** Pinned by `TestCallWaitsIn` (`internal/gatecli/detachspans_test.go:142`). It covers:
   - an ended call;
   - a running call cut at the window;
   - a lapsed lease;
   - a run with neither lease nor exit;
   - another strand's call;
   - calls outside the window;
   - the empty strand;
   - the start order of the result.
3. **The front writes the calling strand's full name into `request.json`, under the key directory that `CallWaitsIn` scans.** No test pins this.
   - `TestWriteNewRun_RecordsTheCallersRole` (`internal/gatecli/detachfront_test.go:544-575`) asserts only `request.Role`.
   - `TestCallWaitsIn` writes `Strand` into the request itself through `writeRequest` (`detachrun_test.go:95`). It builds its own run path from `gateslot.WaitDir(anchor)` and `detachDirName`; it never goes through `writeNewRun` or `detachKeyDir`.
   - So if `writeNewRun` dropped `Strand`, or if the front's key directory and the reader's root drifted apart, every test would pass while every session went back to timing out.
4. **The loom and Webster hub runners are wired with the reader** (`internal/loomcli/gatewaits.go`, `internal/webstercli/wiring.go:207`). No test pins this. Deleting either call brings back the halt from the board entry, and every test stays green.

No narrow-test redundancy: `TestCallWaitsIn` is one table-driven test, and the shuttleengine case is a row in the existing broad deadline test.

**Findings**

- **MEDIUM · design · `internal/gatecli/detachfront_test.go:544`.** Nothing pins that the front records `Strand` in `request.json` under the directory `CallWaitsIn` reads. This is the link the whole fix depends on, and the reader test writes the field itself.
  - Fix: in `TestWriteNewRun_RecordsTheCallersRole`, assert `request.Strand == tt.strand`. Better still, make the front's `keyDir` a `detachKeyDir(anchor, …)` under a temp anchor and assert that `CallWaitsIn(anchor)(tt.strand, …)` returns the new run's span. One existing test then pins both the field and the directory agreement.
  - Evidence: `detachfront_test.go:570-571` (Role only), `detachspans_test.go:180-184` (hand-written Strand), `detachfront.go:818` (the write).
- **LOW · design · `internal/loomcli/gatewaits.go:19` and `internal/webstercli/wiring.go:207`.** No test fails if either hub runner loses its `SetGateWaits` call, which restores the reported timeout.
  - Fix: if a wiring test already builds the loom or Webster runner over a hub fixture, add an assertion there that the runner's gate-waits reader is set. Otherwise accept the gap; a new hub-fixture test just for this would cost more than it guards.
  - Evidence: the grep below finds no `_test.go` reference to `SetGateWaits` or `CallWaitsIn` outside `wait_test.go` and `detachspans_test.go`.

**Tool calls**

1. A grep of the gatecli tests for request-file and Role assertions, and of every test for `SetGateWaits`/`CallWaitsIn`, plus `writeRequest`'s body: the manifest did not cover the existing test files.
2. Read `detachfront_test.go:520-580` to see what `TestWriteNewRun_RecordsTheCallersRole` asserts: it was not in context.

I created no throwaway repository.
