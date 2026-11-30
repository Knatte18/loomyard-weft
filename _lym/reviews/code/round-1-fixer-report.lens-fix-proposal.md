```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out (F1, F2, F3, F5).

**1. MEDIUM: F1 and F2 together refuse a fraction that a `float64` key takes and that could be set before.**

Changed text:
- `set.go`, `SetValues` plain-leaf branch: `leafTag = declared.Tag` / `entryLeaf.Tag`.
- `set.go`, `scalarSetTag`: `if leafTag != "!!null" && tag != "!!str" { return leafTag }`.

Both proposals assume the template leaf's tag says what the key takes. That is false for batcher:
- `internal/batcher/config.go` declares `Budget *float64` and `Weights map[string]float64`.
- `internal/batcher/template.yaml` spells `budget` and every weight except `test_file_messages` as integers.

Concrete case, on the `SetValues` path (standalone or seed-only base):
- The file holds a hand-written `profiles.wide.weights.fork_messages: 4.5`, and the user runs `--set profiles.wide.weights.fork_messages=5.5`.
- On main, `applyExistingOverrides` gave the leaf `!!float`, `SetValues` kept it, and the write loaded.
- Now `leafTag` is the template's `!!int`. `scalarSetTag("!!int", "5.5")` returns `!!int`, which differs from the existing `!!float`, so the leaf is retagged `!!int 5.5`. The write check refuses it.
- The same happens to `budget`, and through the fixer's `entryLeaf.Tag` extension to a user's own profile name.

On `SetSparse`, and on a first set, such a fraction was already refused on main, so those are not regressions. The previous branch commit did accept it there. F1's proposal never considered a float key with an integer template value; its premise covers only `int` fields.

Evidence: the code and template above. I did not run this case, and no test covers it.

One possible repair: when the template tag is `!!int` and the leaf already carries `!!float` from the file, keep `!!float`. This still lets text on a boolean leaf go back to a boolean.

**F1 otherwise:** I found no other break. Bool, float and string leaves behave as on main for non-text values.

**F2 otherwise:** the test rows and the style reset hold.

**F3:** the new row fails if the retag branch is removed (the output would be `!!bool unattended`).

**F5:** the reworded sentences match `setPerNameEntryLeaf` and the plain-leaf branch.

Tool calls:
1. Listed and grepped the batcher template and its config symbols, because my context held only the grep hits for the `float64` fields, not the template values.
2. Read `internal/batcher/template.yaml` and lines 25–98 of `internal/batcher/config.go`, because the first grep did not show every weight's spelling or the `profile` struct.
