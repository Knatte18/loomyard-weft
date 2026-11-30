```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix, rerunning its search for sites where a pause covers a run.

Findings left unchecked: none (F1 is the review's only finding).

no findings

What the check covered:
- **Pause sites:** both routes, the paused listing (`severe.go:190`) and `pause.Covered` (`severe.go:242`), go through `holdSevere`, which now records `HeldAt` and carries `LiftedAt`.
- **Stall kinds:** new halt and question stalls take `LiftedAt`. A new driver stall has `Since = now`, so it needs none.
- **Writers of `SevereState`:** `holdSevere`, `severeRun` and the level-off reset at `severe.go:193`, which is intended to clear both times.
- **Wording:** `doc.go`, `_lym/landing/summary.md:40` and `contracts/orchrole/role-autonomy.md:73` agree.

Outside a finding: the new test rows reach only the `pause.Covered` route, not the paused listing. The review asked for no row there.

Tool calls: one `grep` over `internal`, `contracts`, `docs` and `_lym/landing` for the pause sites, `SevereState` writers and lift wording, because my context had no repository-wide result for those terms after the change.
