```yaml
lens: fix-proposal
outcome: reported
```

No findings.

Lens fix-proposal checked F2, F3, F4 and F5 (F1 is a `decision` finding, so it is the parent's).

- **F4 (carry the legacy condition):** the proposal holds. `heddleengine.Condition` has the field `Tracks` and an `Unknown` map (`internal/heddleengine/condition.go:20-23`), and only `Tracks` is exported to `Patch`. A legacy `When` that carries only unknown keys would lose them on takeover, but no writer produces that state. A legacy `When` with an empty `Tracks` hands `Patch.Tracks` an empty string, which clears the condition (`store.go:288`), the same result as none. The new test row fails when the carry line is broken, as the fixer showed.
- **F3 (help text):** the new wording matches `applyOrchRules` for a new entry. It stays accurate when no legacy entry exists, because the order then falls back to `orchRulesOrder`.
- **F5 (`role-findings.md`):** "Besides such a workaround, they hold only what holds for this repository alone" points at the workaround described in the lines above it. Those lines still say an orch-only workaround goes into the orch rules, so the two now agree.
- **F2 (blast radius):** the validator accepted `agents`. `agents` is a valid token because the blast-radius examples in the repository's tests use arbitrary words (`beam`, `widgets`, `landing`).

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` on `internal/heddleengine/*.go` for `type Condition`, plus a grep for the blast-radius examples in tests. My context lacked the `Condition` struct fields and whether blast-radius tokens are free-form.
