```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the F1/F2 fix (the `fix-code-correctness` lens).

**Finding**

- **LOW.** Changed behaviour: the `!claimed && exit.Code != PassExitBoardPushDeferred` clear in `firstPassExited`.
  - **Summary:** three prose statements still say the deferred-push tolerance applies only once per entry. After the fix it applies again once a first pass of the entry exits any other way.
  - **Evidence:**
    - `internal/dobbyengine/doc.go:141`: "A first pass that exits PassExitBoardPushDeferred is no refused start the first time for its entry".
    - The `firstPassExited` doc comment in `starts.go`: "Nor is a pass whose catch-up's board push a held lock deferred, the first time for the entry".
    - The `syncBoardForStart` doc comment: it reports false when "it synced already for an earlier such exit of the same entry".
  - **Counter-case:** exits deferred, covered, deferred on one unchanged entry give two syncs and no refused start, as the extended subtest now asserts.
  - The new sentence in `state.go` qualifies only that field's doc. The unqualified "A second such exit of the same entry is then a refused start" still sits just above it.

**No defect in the code or test**

- **Driver-live, covered, origin-wait, exit 0 and other exits:** each clears the flag before its own branch runs. None of those branches sets it again.
- **Exit 83:** keeps the flag, so a second consecutive one is still refused.
- **Claimed exit:** resets the whole record. A `StatusExists` error counts as claimed.
- **No start record:** the clear leaves the record empty, and `updateStart` deletes it.
- **Failed write:** it is logged and the flag stays set, which is the behaviour from before the fix.
- **Extended subtest:** it fails without the clear, as the parent's red-check run showed (1 sync and 3 passes where it wants 2 and 4).

No throwaway repositories created.

Extra tool calls:
- One `grep` of `internal/dobbyengine/doc.go` and `loop.go` for the deferred-push prose: my context held only single matching lines of the doc. The `loop.go` comment still holds.
