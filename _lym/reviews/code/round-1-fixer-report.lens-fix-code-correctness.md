```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code and tests the fix changed (fix-code-correctness lens).

**LOW: `TestStartPlaces` and the `StartPlaces` seam (`internal/boardengine/export_test.go`, `internal/boardengine/render_test.go`) do not cover the render passing holds to the start order.**
- `StartPlaces` calls `newBoardView(...).startOrder(tasks, holds)` directly, so it bypasses `renderFiles`.
- If `render.go:132` became `board.startOrder(rendered, nil)`, all four rows would still pass. The Root-Cause trailer names that half of the defect: "the render was never handed the board's adopt holds".
- The review found that every `Render` and `RenderToDisk` call in the tests passes nil holds, and the fix leaves that so.
- The review's proposed seam has this limit. Pinning the wiring would need a seam through the render, or a test that reads the Queue cell.

No other findings. I traced these by hand and ran nothing:
- **`NoHolds`:** a, b and c get 1, 2 and 3 by their `Released` stamps.
- **`AdoptHold`:** `HoldOf` holds every slug, and the non-nil empty map equals the literal under `reflect.DeepEqual`. Without the hold check the result is `{a:1,b:2,c:3}`, so the row fails.
- **`AdoptFixHold_SparesItsFixTask`:** only b is spared and gets 1. Without the hold check the row fails.
- **`PendingDependency`:** a is older and waits on the open task b, so b gets 1. Without the dependency check the result is `{a:1,b:2}`, so the row fails.
- **`StartPlaces` failure path:** a `RenderOrder` error panics, and no row has a cycle.
- **Docs:** the new `docs/overview.md` sentence agrees with `startOrder` and `queueCell`.
- **Trailer:** the `Root-Cause:` line sits in the last paragraph of the F3 commit, and `git log` parses it as a trailer.

Further tool calls: none.
