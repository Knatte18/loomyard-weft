```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (the record holds no `Added after Discussion` entries):
- **G1, D2:** `shedarbiter.Call.settleFresh` and `sheddriver.TacklerCall.settleFresh` render the prompt before they write the attempt record, keeping the old order after the render.
- **G2, D3:** a judge error wrapping `stencilstore.NewerBoardCopyError` retracks the stop as `ClassStaleBuild` and hands over. The driver hands back when the seam is unwired, when the on-disk build is unreadable or is the running build, or when `handedOver` finds a hand-over at that key and build. Every other judge error hands back.
- **G3:** the tier0 tests that the D2 and D3 criteria name.
- **G4, Exports:** no new exported symbol.

**Changes and what they trace to:**
1. `internal/shedarbiter/call.go:194-267`: render moved before `WriteArbiterAttempt`, with the comment on `settleFresh`. Traces to G1.
2. `internal/sheddriver/tackler.go:198-256`: the same reorder for the tackler. Traces to G1.
3. `internal/shedarbiter/doc.go:15-16`: package-doc sentence on render-first. Forced by change 1.
4. `internal/sheddriver/doc.go`, the tackler paragraph at :139-140: forced by change 2.
5. `internal/shedarbiter/call_test.go`: the `stencilsDir` fixture field and `TestCall_RenderFailureSpendsNoSpawn`. Traces to G3 (D2 arbiter criterion).
6. `internal/sheddriver/tackler_test.go`: the `stencilsDir` fixture field and `TestTacklerCall_RenderFailureSpendsNoSpawn`. Traces to G3 (D2 tackler criterion).
7. `internal/shedarbiter/call_test.go:411-415`: the amendment-target row rewritten. Forced by change 1: at the base the row pinned the read after the attempt record existed, which no longer holds.
8. `internal/sheddriver/drive.go:530-624`: `handOver` split into `handOver` and `handOverTo`, with the new `untracked` parameter. Forced by G2, since D3 asks to reuse the existing hand-over. The build-changed path keeps its old class-restore behaviour (`drive.go:535-541`).
9. `internal/sheddriver/drive.go:544-593`: the new `handOverOnNewerBoardCopy`, wired in `tackle` (:716-718) and `arbitrate` (:809-811). Traces to G2. It is unexported, so G4 holds.
   - Its extra hand-back on unreadable settle records (:573-577) is not among D3's named bounds. It is forced by D3's requirement to read the settle records through `handedOver`, and it falls under "every other … hands back". Not unrequested scope.
10. `internal/sheddriver/doc.go:75-81`: package-doc paragraph on the newer-copy hand-over. Forced by change 9.
11. `internal/sheddriver/drive_test.go`:
    - Rows for the arbiter at an awaiting review escalation, the tackler, and an already-recorded hand-over. These trace to G3 (the three D3 criterion cases).
    - Rows for no seam, the on-disk build being the running build, and an unreadable on-disk build. These cover G2's named bounds, so they trace to G2 and G3.
    - The `RecordHalt` capture, the `onDiskErr` and `onDiskRunning` fields, and the `wantClass` and `wantHalt*` assertions. Forced by those rows.

**Each decision and the changes that build it:**
- G1: changes 1 and 2, with 3, 4 and 7 forced.
- G2: changes 8 and 9, with 10 forced.
- G3: changes 5, 6 and 11.
- G4: met; the diff adds no exported symbol.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built by at least one change.

**Tool calls:** none made; the inherited context held everything this lens needed.
