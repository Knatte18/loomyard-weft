```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness) of the code the fix changed.

Findings:

- **LOW**. Changed text: the `case t.Kind != KindTask` branch of `checkMovable` in `internal/boardengine/queue.go`. For a Sketch, the way forward "make it a task with `lym board promote …` and release it first" names a release step that doesn't exist. Evidence: `Sketch` is a note, so it takes this branch. `boardCriticalSectionRollingBack` (`board.go:150-153`) releases a raddle-promoted task in the promote's own write, and `PromoteTo`'s doc says "it releases the task in the same write". The promote alone puts it in the queue. A follow-up `set-status null` does no harm, so only the wording is wrong.

Traced and found correct:

- **`queueStamps` with undated tasks:** checked first, middle and last placements, a move of an undated task, and stamps later than now.
- **`compareQueued`:** zero times sort last and ties keep store order.
- **`isOperatorOrOrchSession`:** the only caller found is the CLI path through `MoveInQueue`.
- **`MergeTasks` stamp carry:** the new merge assertion fails without the carry.
- **New tests for the fixed defects:** the prime-agent row, the undated order and move cases, and the promoted-Sketch stamp each fail with their defect in place. The other added rows are coverage only.

Tool calls: none.
