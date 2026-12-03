```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **A marker with no strand reads alive until its deadline, without reading the reed directory.** This is the fixed bug, and a break would let the notice go out beside a running arbiter, which breaks run state.
   - Pinned by `TestArbiterInFlightFrom`, row `StrandlessMarkerReadsAlive` (`internal/battencli/wire_test.go:232`).
   - The row fails on the parent code. Its `noDirectory` stub calls `t.Error` when the directory is read (`wire_test.go:204-206`). The parent read the directory and returned Alive false, so the row fails on both counts.
2. **A marker with a strand still needs a live reed row with that strand.** Covered by the existing rows `LiveStrandRow`, `DeadStrandRow` and `StrandRowMissing` (`wire_test.go:229-231`).
3. **A tackler marker read through `readTacklerAsArbiterMarker` behaves as before.** Covered by `TacklerMarkerWithItsLiveStrandRow` and `TacklerMarkerWithoutItsStrandRow` (`wire_test.go:233-234`). The tackler writer always sets a strand (`internal/sheddriver/tackler.go:298`).
4. **The notice hold honours `Alive` and the deadline plus `noticeReportWait`.** The diff leaves `arbiterHolds` unchanged. Existing notice tests set `ChildArbiter{..., Alive: true}` against the deadline (`internal/battenshed/notice_test.go:705`, `724-734`).
5. **The marker is still written before the start, then rewritten with the strand.** Now routed through `writeMarker` and `removeMarker`, with the same values and error paths. Pinned by the existing assertions in `internal/shedarbiter/call_test.go:661-664`. Strandless-marker handling on the resume path is covered at `call_test.go:796`.
6. **Log lines on marker write and removal, and on the return of `RunnerShuttle.Start`.** No test. These are operator-facing logs only: a break loses no data, corrupts no record or run state, and lands no wrong code. That is no finding under the lens.

**Narrow tests the diff adds:** none. The only new test code is one row in the existing table-driven `TestArbiterInFlightFrom`, which is the broad test.

**Findings:** none.

No throwaway repositories created.

Tool calls:
- grep `wire_test.go` for the `noDirectory` stub and `shedarbiter/*_test.go` for marker assertions. My context had neither the stub's body, which shows whether the new row fails on the parent, nor the existing marker-write tests.
