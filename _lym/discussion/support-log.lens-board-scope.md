```yaml
lens: board-scope
outcome: reported
```

Task: review the record's fit with the board (board-scope lens).

**Findings**

1. **MEDIUM, D2 and D8: the keep standard would delete a test a running peer is required to add.**
   - `lym-long-lived-heap-cut` says "Each long-lived kind gets a heap bound in a test that fails if it grows back". Its stated rise in `lym gate report` adds `TestObjectStore_ReleaseReturnsPackIndexMemory` to `internal/gitrepo`.
   - The gitrepo parts start after that task lands. The test guards none of W, G, P or U and is not on a kept list, and D2 says "Nothing else extends the kept lists". A G2 writer would therefore delete it.
   - The Open risks section covers tests added by two landing tasks, but not this one.
   - Fix: name heap-bound tests as kept in D2 or D8.

2. **MEDIUM, D7: the kept fabriccore tests are given by area, not by name.**
   - The entry asks to "Name the narrow tests that must stay because they alone guard against" the four risks. It also asks, per package, for "what is cut, what is kept and why".
   - D3, D4, D5 and D8 name tests. D7's table names areas such as "Removal, teardown child and lock, cleanup, prune", plus five tests named only because pattern backgrounds cite them.
   - The operator is to review the Sketch before building, and cannot see from this which tests of the second-largest package stay.
   - Fix: list the kept test names or files per row, with the risk letter.

3. **LOW, D11: who promotes the Sketch.**
   - D11 says "The operator or the hub orch files the parts when promoting the Sketch". The entry holds promotion until the operator approves, and the glossary gives making or promoting a task to the operator.
   - The Goal section states the approval wait correctly.
   - Fix: say the orch does it only on the operator's word.

**Goal points of the entry**

| Goal point | Result |
|---|---|
| Operator approval before promotion or building, stated in the record | met |
| All six packages covered | met; `internal/fabricengine` left untouched with a reason |
| Tent code treated as gone, building waits for the tent tasks | met; D11 waits for `tent-out-5-rest`, which depends on `tent-out-4-sessions` |
| What the good cuts did that the first try did not | met, D1 |
| No loop naming the next read; a rule moves only with several outcomes | met, D1 and D10 |
| Few broad tests over real git, no imitation | met, D3 to D8 and Constraints |
| Narrow tests go with their replacement | met, D11 |
| Tests that must stay are named | partly, finding 2 |
| Fewer test lines, no more git calls, no percentage goal | met, D12 |
| Reason for a net production rise | met, D10 and D12 |
| Per-package figures and expected direction | met, Scope |
| Rules that move, by name, with outcomes | met, D10 |
| Parts, darn-sized, with order and parallelism | met, D11 |
| Before and after example of each style | met, D10 |
| `77ef2fb2f` used as reference only | met |

**Entries and peers checked**

- `lym-long-lived-heap-cut`: conflict, finding 1. The wait itself is in D11.
- `tent-out-4-sessions`, `tent-out-5-rest`: none.
- `landing-solo-paths-and-outage`, `beam-ready-own-squash-merge`: none, L1 to L4 wait for both.
- `merge-in-landing-old-commit`, `farm-faults-are-infra-faults`: none, reached through `landing-solo-paths-and-outage`.
- `dobby-pass-wave-c21aa2-decisions`: none.
- `dobby-pass-wave-followup-a0c69b`, `heddle-launch-la-followup-a3d1c9`: none, judged from changed paths and brief only.
- `revert-landing-fabric-cut`: done, none.
- Project `test-cut`: its text describes moving rules into pure functions, but this entry's newer constraints narrow that. No conflict.
- Parent commits: `lym loom peers` lists none.

**Decision notes:** the board has no `Decision for landing-fabric-cut-redo:` note, and none was unreachable.

**Tool calls**

- `lym board get` for `lym-long-lived-heap-cut`: its body was not in context.
- `lym board get` for `dobby-pass-wave-c21aa2-decisions`: its body was not in context.
- `lym board list` with `lym loom peers`, in one call: to check for a decision note or peer that had appeared since the writer's read.
