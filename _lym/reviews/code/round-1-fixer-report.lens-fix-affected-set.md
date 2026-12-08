```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1, F3, F4, F5, F7 and F8 change set.

Findings left unchecked: none of the set-premised ones (F1, F3, F4, F5, F7). F8 names no set beyond the one function.

1. **MEDIUM. `pattern/PATTERN-gate-slot.md:144-146`, a sibling of the F5 change.**
   It lists when neither `--diff` nor `--tier0-base` is added: a beam's landing, or a diff touching a file `gateslot.Config.NarrowingTrusted` does not trust (any file but scoper source and `docs/`).
   It was not updated for the new rule. `gateNarrowingTrustedLookup` now also refuses a change that `RiskOf` ranks high, so the pattern entry states a condition the code no longer holds. A high-risk `.go` source file is "trusted" by this text but not by the wiring.
   The lookup is also wired into darn (`internal/loomcli/darnwiring.go:61`), so the rule covers darn Finalize too.

2. **LOW. `docs/overview.md:1216-1219`, a sibling of the F4 and F5 changes.**
   The `gate.risk` summary says a high-risk change widens the scope-`own` keys and a low-risk one narrows the scope-`diff` keys.
   It names neither the Finalize narrowing a high-risk change now blocks, nor the `finalize` low-risk move.

3. **LOW. F3's set in `internal/gateslot/config.go` is only partly covered.**
   The fix replaced the sites the review named (`:468`, `:762`). The same key literals remain in the same package beside the new constants:
   - `:222` `return []string{"gates"}`
   - `:263` `"gates":`
   - `:264` `"scoper":`
   - `:768` `keyName("gates."+...)`

   Outside the package, `internal/shedrecipe/entries_gate.go:106` also has `configengine.KeyName("gate", "gates")`.
   The line numbers for `:222`, `:263` and `:264` come from the fixer's earlier grep. These lines were not edited.

No throwaway repository was created.

Tool calls:
- Grep for the gate key literals: F3's search had to be rerun after the edit. `head` cut off the gateslot hits, so those come from the context.
- Grep for the "selects no test" texts: F1's sites outside the files read.
- Grep for the scope-all and low-risk texts: F4 and F7 sites outside the files read.
- Grep for the high-risk and Finalize narrowing texts: F5's sites outside the files read.
- Read of `darnwiring.go`, `PATTERN-gate-slot.md`, `overview.md` and a grep of the hub docs: none of them was in context.
