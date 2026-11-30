```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked for unrequested scope and unbuilt goal points.

**Per change:**
- **C1. `queueCell` returns only the start place.** The diff deletes `startHolds` and `queueAfterPrefix`, and a held or unreleased task gets an empty cell (`internal/boardengine/render.go` around 843–851). Traces to G1 and G3.
- **C2. `startOrder` skips a task an adopt hold holds,** through `Owners{Holds: holds}.HoldOf` (`render.go` 411–443). Traces to G4 and G2.
- **C3. A holds parameter is threaded through `Render`, `RenderToDisk` and `renderFiles`.** Every production caller now passes `store.holds`: `board.go:217`, `replay.go:590` and `ownerset.go:335-347`. Forced by C2, since the render had no holds in hand.
- **C4. `renderOwnerWrite` takes `*Store` instead of tasks and primeOwner.** Its callers are in `board.go`, `holdwrite.go`, `ownerset.go` and `registrysetter.go`. Forced by C3: the store is how holds reach the render, and every caller already held one.
- **C5. The start-order call moves from `newBoardView` into `renderFiles`** (`render.go:132`). Forced by C3: `newBoardView` is shared with the view projection (`view.go:128`), which has no holds and never read `startPlaces`.
- **C6. The `doc.go` release-queue paragraph is rewritten** (`doc.go` 255–261). Forced by C1 and C2, whose change left the old text stale.
- **C7. Test and benchmark call sites gain a `nil` holds argument.** These are `beammodes_test.go`, `render_test.go`, `view_test.go`, `viewer_test.go` and `boardtest/bench_test.go`. Forced by C3.
- **C8. Commit `2d2799163` re-wraps comment lines and formats a test.** Forced by C1–C7, as a lint and format fix of their own lines.

**Per decision** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1.** Operator decision: "The Queue cell holds the task's start number and nothing else." Built by C1.
- **G2.** "A released task the dobby would start gets its number in start order." Built by C2, with the existing numbering kept.
- **G3.** "A task waiting on dependencies, or held, gets an empty Queue cell." Built by C1, with C2 for the adopt-held case.
- **G4.** "A released task with an adopt hold counts as held … read through `Owners.HoldOf` over the owners the render already loads. A pause entry and another machine's ownership stay outside the render." Built by C2, and C3–C5 carry the holds in.
  - The `Owners` value the render already builds (`readmeOwners`) holds no holds, so the diff builds `Owners{Holds: holds}` from a new parameter instead.
  - That is the only way to make `HoldOf` see the holds, and `summary.md`'s design decisions name it.
  - Pause entries and other-machine ownership stay unread, as `startOrder`'s doc comment at `render.go:410` says.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built.

**Tool calls:** none. My inherited context held everything this lens needed.
