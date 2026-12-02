```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`runsettings.go`, `settinglookup.go`, and the two new test rows).

**Finding 1 — LOW.** The retired-module branch of `PrepareRunSettings` doesn't prune empty areas the way the registered branch now does.
- Changed text: `if _, isRetired := retired[name]; isRetired &amp;&amp; len(keys) == 0 { continue }`, beside the new `keys = withoutEmptyAreas(keys)` on the registered path.
- Input: `{"tapestry": {"plan": {}}}`. The module is retired and `len(keys)` is 1, so it doesn't continue. `refuseMovedAcross` skips the empty nested area and returns nil. Control then falls through to the "module \"tapestry\" is not registered" refusal.
- A registered module with the same shape is dropped silently. F1's premise was that a read never refuses an old name over an empty block, so this is a residual case of the same defect.
- Fix: call `withoutEmptyAreas(keys)` before the `len(keys) == 0` test in the retired branch.
- The added row only covers `tapestry: {}`, so it passes either way.

**Finding 2 — LOW.** Pruning could change meaning for a module with open maps or whole entries.
- Changed text: `keys = withoutEmptyAreas(keys)`, which applies to every registered module.
- A task that sets an empty object on an open-map or whole-entry key to replace a profile's value would lose that replacement. `LayerRunSettings` then keeps the profile's key, because `PrepareRunSettings` no longer returns it.
- I did not verify whether any module's spec treats `{}` as a meaningful override. I made no tool call to check `OpenMaps` or `WholeEntries` usage.
- The prune could be limited to areas under a key that a move table names, if such an override exists.

**Checked, no finding:**
- Signature threading: `refuseMovedKeys` has one caller, `movedAcrossName` has two, and both now pass `retired`.
- `refuseMovedAcross` now recurses into empty maps and returns nil for them. The unregistered branch is the only caller that still sees unpruned keys, and that is Finding 1.
- The new `TestPrepareRunSettings` row fails with either the prune line or the retired `continue` removed. The fixer's own runs showed this.
- The new `TestMoveBetween` row passes without any code change. It is a confirmation row, and the scalar-over-area drop is already the `findValueNode` behaviour.

Tool calls: none; my context held all the changed files.
Throwaway repositories created: none.
