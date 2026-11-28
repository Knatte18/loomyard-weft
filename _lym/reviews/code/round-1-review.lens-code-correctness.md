```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran every branch of `Settle` in `internal/stopclass/stopclass.go` with concrete inputs.

**Branch list:**
- **Unknown class.** `Settle("", LevelOn, 1, 0)`: the lookup at stopclass.go:134 misses and it panics with "stopclass: unknown class """. Correct: the documented contract is that only a caller bug produces this.
- **Unknown level.** `Settle(ClassPause, "", 1, 0)`: the row is found, the switch falls to `default` and it panics. Correct. I checked whether config can hand in an empty or other value: `LookupAutonomy` (internal/dobbyengine/tasksetting.go:52-57) returns `AutonomyOff` on a refused value, and `LookupWithSource` falls back to the board default and then the template, so it never yields "".
- **`LevelOff`, the operator case is skipped.** `Settle(ClassOwnerHalt, LevelOff, 3, 0)`: the `case LevelOff:` body is empty, bound 0, and `0 < 0` is false, so it answers orch with Bound 0. Correct: at false the operator column never applies (D2).
- **`LevelOff`, within bound.** `Settle(ClassAgentFailure, LevelOff, 3, 0)`: bound 1 and `0 < 1`, so it answers lym with Bound 1. Correct per D2 ("lym's column applies at every level").
- **`LevelOn`, always.** `Settle(ClassOperatorStep, LevelOn, 0, 0)`: `operatorAlways`, so it answers operator with Bound 0 and returns early. Correct. Zero halts at the row still reach operator, which is right for "always".
- **`LevelUnattended`, third halt at the boundary.** `haltsAtRow` 2 gives no operator case and falls through to the bound. 3 meets `>= severeHaltAtRow` and answers operator. 4 stays operator. Correct.
- **Third-halt class with zero halts.** `Settle(ClassUnnamed, LevelOn, 0, 0)`: answers orch with Bound 0. Correct.
- **Bound check at the edge.** With bound 1: `lymSettles` 0 answers lym, 1 answers orch, 2 answers orch. Correct: "within bound" means fewer settles than the bound.
- **Unlimited bound.** `Settle(ClassPause, LevelUnattended, 99, 99)`: `operatorNever`, then `BoundUnlimited` short-circuits, so it answers lym with Bound -1. Correct. `BoundUnlimited` is never compared as a number, because `||` catches it first.
- **Zero bound.** `Settle(ClassRunQuestion, LevelOn, 5, 0)`: `0 < 0` is false, so it answers orch. Correct.
- **Negative `lymSettles`.** `Settle(ClassDeadDriver, LevelOff, 1, -1)`: `-1 < 0`, so it answers lym. This is caller misuse that the trust-the-caller rule excludes, so it is not a finding.
- **`Decision.Bound` on every return path.** It is set once from `row.lymBound` before the switch and never changed, so it is right on the operator return and on the lym and orch fall-through alike. No path returns a zero `Decision` by mistake.
- **No error paths.** `Settle` makes no fallible call (only `fmt.Sprintf` inside the panics), so there is nothing to swallow and no state to leave inconsistent: it is pure.

**Findings:** none. Every branch I ran gives the result the doc comment, `doc.go` and D2's reading order state. Whether the table's bounds and operator cases match D2 cell by cell is a table and scope question for the other lenses and the handler; I did not judge it here.

Tool calls:
1. Read internal/dobbyengine/tasksetting.go:40-110 and grepped the autonomy callers, to see whether config can ever pass `Settle` an empty or unexpected level. The manifest held the constants but not the lookup's fallback path.
