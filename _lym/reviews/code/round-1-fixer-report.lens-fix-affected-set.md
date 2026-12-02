```yaml
lens: fix-affected-set
outcome: reported
```

No findings from the searches I ran. Task: the fix-affected-set lens, covering F1, F2, F3, F6 and F8.

- **F1:** every site that names the gate reinterpretation IDs is covered. `configreg.go:162` registers the new entry, and `configreg_test.go:63` expects it. No other file lists the IDs.
- **F2:** no hand-built `loom.code.<leaf>` key name remains in the non-test Go files of `loomengine`, `loomcli` and `gateslot`.
- **F3, F6, F8:** one budget-only wording is left, at `docs/overview.md:1042`: "may name the run profile whose Code-Review budget the run takes".
  - Severity: LOW. It is a sibling that still describes the old budget-only meaning, which the diff makes stale.
  - The other hits are about the hub's own Code-Review budget, not the risk-profile path. They are `internal/beamcli/land.go:37`, `internal/beamcli/mergeparent.go:28` and `:64`, and `internal/landingshed/parentalign.go:438`. I did not check these.

Left unchecked: F4, F5, F7 and F9. Their premises are single sites, not sets.

Throwaway repositories created: none.

Tool calls:
1. Grepped the gate reinterpretation IDs repo-wide, to confirm every registration and test site is covered.
2. Grepped for budget-only wording in docs and Go, to find siblings of F3, F6 and F8.
3. Grepped for hand-built `loom.code` key names, to check the F2 set.
