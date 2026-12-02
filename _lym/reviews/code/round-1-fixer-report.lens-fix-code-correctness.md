```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the changed code, by tracing concrete inputs through it.

**Findings**

- LOW: `accountRow.usable` in `accountrow.go` now accepts any value that reads as `AccountFormAuto`, so it also accepts `default`. Before the fix it required exactly `auto`.
  - Input: a row `{Value:"default", Letter:"A", Account:"1"}`.
  - It is now usable. Under `rowKeep`, `decideRow` returns it unchanged, and `accountswitch.go:68` (`row.Value != AccountAuto`) then treats it as non-auto.
  - A task re-resolve at launch goes through `readChoice("default")` and picks afresh, so that path stays correct.
  - No writer in the code I read produces such a row: the older-build row has `Account:"default"` and fails `parseAccountNumber`. Nothing is wrong in practice.
  - Tightening it to `r.Value == beamsetting.AccountAuto` for the auto case would keep the old behaviour.

**Traced, no defect**

- **F1 launch path:** a legacy-number setting `"2"` with list `[A]`.
  - `checkTaskSetting` returns `"2"`.
  - `readChoice("2")` reads form `LegacyNumber`, which counts as listed.
  - `resolveSetting` writes `{Value:"2", Letter:"B", Account:"2"}`.
  - `usable()` reads `"2"` as letter B, which equals `Letter`.
  - The second launch re-resolves from `held.Value="2"` and succeeds.
  - A mismatched row `{Value:"2", Letter:"A"}` is unusable, as intended.
- **F7:** every `accountLaunch` caller is updated: `accountregistry.go:291` and the five in `accountenv.go`. Nothing left uses the removed `Letter` field, and the gate was green.
- **F4:** `Kind != 0` refuses a null or empty key as well as a list. A document with the key absent leaves `Kind` at 0, so it passes.
- **F9:** `auto` and `default` are refused before `ResolveAccount`. Numeric text still takes the first branch.
- **Red-checks:** the added and changed tests fail with their defect in place (reported by the fixer, not re-run by me).
- **Listing cell (F1 and F6 together):** `LookupWithSource` now returns `"2"` while `Pick.Letter` is `"B"`, so the cell always shows `runs on <n>` for a legacy-number value. The review accepted this.

Throwaway repositories created: none.

Further tool calls: none. My context already held every changed file.
