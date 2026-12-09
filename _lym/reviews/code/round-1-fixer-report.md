---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

F1 is `decision`-class and sits with the parent; this report leaves it out.

## Changes

- F2: `_lym/landing/summary.md` now reads `**Blast radius:** agents`; `lym loom validate-description` answers ok.
  The file sits under `_lym`, so it is not committed.
- F3, F4 (one commit, shared `internal/orchcli/rules.go`):
  - `rulesCmd`'s Long text says a new entry takes render order `%d`, or the order of the entry it takes over.
  - `applyOrchRules` carries the legacy entry's `when` tracks condition into the new entry's patch, and its doc comment says order and condition.
  - A follow-up commit makes the help paragraph on the takeover name the condition beside the order, and `_lym/landing/summary.md` says the same, after the self-check's consistency lens found both stale.
  - `TestApplyOrchRules` gains the row `LegacyEntryTakenOverWithItsCondition`.
  - Red-checked: with `patch.Tracks = &tracks` replaced by `_ = tracks`, that row failed with `entry condition tracks = ""; want "go.mod"`; the line is restored and `git diff` is empty.
- F5: `contracts/orchrole/role-findings.md` opens the closing line with "Besides such a workaround,".

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `--help` takeover paragraph names only the order; fixed as proposed in the follow-up commit.
- fix-consistency: LOW, `_lym/landing/summary.md` names only the order; fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
