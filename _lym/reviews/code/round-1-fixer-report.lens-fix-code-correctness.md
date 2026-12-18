```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix-changed code (`settleLiveFixer`, `appendFixerTreeFindings`, `cardWorkGone`, the new tests). I made no further tool calls and ran nothing; I traced each case from the code in my context.

**Findings**

1. **MEDIUM** — `detachfixer.go`, `settleLiveFixer` check: it compares the earlier run's `tree.json` with the tree read at this call's start.
   - **Problem:** edits made after the earlier run ended are blamed on the fixer. The implementer may have added more card edits, or committed the card, since then.
   - **Example:** the earlier run was abandoned. The implementer then edits `new.go` and calls again. `before.Dirty=[card.go]`, `after.Dirty=[card.go,new.go]`, so the line says "the cold fixer left edits uncommitted … `new.go`". It also tells the implementer to commit it as a `fix:` commit.
   - **Reverse case:** if the implementer committed `card.go` meanwhile, `cardWorkGone` reports it as committed or reverted by the fixer.
   - **Evidence:** the `seams.treeIdentity(kit.worktreeRoot)` call in `settleLiveFixer`. `fixAndRerun` does not have this problem, because its `after` is read right after the fixer ends.

2. **LOW** — `settleLiveFixer` check: it is one-shot. `markTerminal` runs before the check, and the call exits 1 before the gate runs.
   - **Effect:** the next identical call finds no live record, runs the gate, and passes if green. Any leftover fixer edits then reach the card's commit.
   - **Evidence:** `fixAndRerun` behaves the same way, so the way forward ("commit those paths… then run the same gate call again") is advisory.

3. **LOW** — `settleLiveFixer` check: it only sees a stale `before`.
   - **Effect:** if the earlier run died after `rewriteTreeIdentity(after)` and before the re-run finished, `tree.json` already holds the post-fixer tree. `before` then equals the current tree and nothing is reported. This is a coverage hole.
   - **Evidence:** `fixAndRerun` rewrites `treeFile` before the re-run.

**Checked and correct**
- `appendFixerTreeFindings` returns true when either list is non-empty, and `fixAndRerun` raises the exit with `max(rerun.Code, 1)`.
- `uncommittedOutsideCardWork` and `cardWorkGone` return nothing when either tree record is empty.
- The empty-`ReportPath` guard keeps the existing live-record tests (`liveRecord` has no `ReportPath`) passing.
- The changed `cardWork` values in the first two table rows still give their expected outcomes.
- The new gone row gives exit 1 with only the gone line.
- The new live-fixer subtest's seeded tree and `identityAfterFix` give exit 1, zero gate calls and the outside line. The parent's red-check showed both new rows fail with the code broken.

No caller of a changed signature is broken. `fixAndRerun`'s call sites are unchanged.

No throwaway repositories created.
