```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (lens fix-proposal).

**1. MEDIUM: F11, clearing a wave's green on a reopen can leave the code campaign unable to proceed**
- **Changed text:** D14, "A step that reopens a block, `redo` and `refresh` included, clears the green of the block's wave", with "`next` hands out no block of a later wave before that".
- **Case:** Six leads are live in wave 3, and none has a claimed block at that moment. `refresh` runs, since it refuses only on a claimed block or a dirty file (D16 step 2). The parent changed a package of wave 1, so that wave loses its green.
  - `next` now hands the six wave 3 leads nothing.
  - Wave 1's area needs a lead, but `lym rewrite lead` "refuses above the lead limit", and the default is 6 (D4). The six idle leads fill it.
- **Evidence:** No text says what a held lead does, or that `refresh` needs the leads to have ended.
- **Possible repair:** `refresh` and `redo` refuse while a lead is live, or a lead that `next` holds back for an earlier wave ends and its area is listed as open.

**2. MEDIUM: F10, the partial-undo rule covers `redo` and `--leave-out` but not `refresh`, which does the same damage**
- **Changed text:** D13, "`redo` refuses to put back some of those areas without the others", and its Bound, "It never undoes a part of a rename or a repair". D17 has the matching refusal.
- **Case:** A rename block changed `Old` to `New` in packages A, B and C. The parent then changes a file in B, and the coordinator refreshes again before `finish`. D16 step 2 gives every file of package B the parent's version, so B uses `Old` while A and C declare and use `New`. The tree does not build.
- **Evidence:** D13 says an undone rename's request "is open again", but only for `redo`. After this `refresh` the rename still reads as settled, so D17's "every approved rename is settled" passes. Only the gate shows the break. D16 step 3 puts renames after the last planned refresh, but nothing refuses a later one.
- **Possible repair:** `refresh` reopens the request of every rename or repair block whose files it replaced, so the rename runs again.

**3. MEDIUM: F24, the closed TypeScript list freezes ordinary prose comments**
- **Changed text:** D11's `typescript` row, "comments opening with `eslint`, `global`, `exported`, …", and the rationale's "a needless entry only keeps one comment from being rewritten".
- **Case:** `// exported for tests` and `// global cache of parsed files` are ordinary comments, and both would be compared as code. When such a line opens a run of `//` lines, a worker that rewrites the run changes "code". The proof then fails the whole block, and two such rejections make it stuck, so the rationale's sentence is false there.
- **Evidence:** The documentation lookup in context gives these ESLint forms only as block comments, `/* global var1, var2 */` and `/* exported variableName */`, and says "The line form `// exported` does not work".
- **Possible repair:** Limit `global`, `exported` and the bare `eslint` rule form to block comments, and correct the rationale's sentence.

I found no breaking case in the other proposals that were carried out as written.

Further tool calls: none. Throwaway repositories created: none.
