No findings. The reruns found no member the fixes missed.

- F1: `roleClause` appears only in `gateslot` and in the gatecli refusals unrelated to `tier0`. No other doc sentence says every listed refusal carries the role clause.
- F2: `preflightGate` has one caller, `internal/loomcli/wiring.go:969`, now passing `location`. `internal/loomcli/wiring_test.go:652-663` reaches it only through `c.env.PreflightGate()`. `shedrecipe` forwards the field and does not call the function.
- F3: the "every recipe holds agent rows" claim exists only at `_lym/landing/summary.md:29`, reworded there.
- Left unchecked: nothing.

No throwaway repositories created.

Tool calls (1):
1. A combined grep for the F1, F2 and F3 sets; the context held only the earlier narrow `preflightGate` grep.
