```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency report: three LOW findings, none higher.

1. **LOW**, `internal/battencli/run_test.go:139`
   - The `RemoveLocalOverrides` stub still names its parameter `keep`, but the seam now takes `modules` to remove.
   - Evidence: `RemoveLocalOverrides: func(ctx context.Context, keep []string)` at `run_test.go:139`, against `deps.go:367-369` and `wire.go:1555`.
   - It compiles, but the name now says the opposite of what the seam does.

2. **LOW**, `_lym/landing/summary.md:40`
   - The #382 section still says the ask machinery "mirrors the live ask record and its reports on every write".
   - This is the twin of the `keptAsksDir` and `doc.go` wording that F6 corrected. The ask machinery also reads the copies back to seed the live record and reports.
   - The #382 design-decision bullet ("no edit there by hand is guarded by the snapshot either way") is consistent with the corrected wording.

3. **LOW**, `_lym/landing/summary.md:3`
   - The summary still opens "Four independent bug fixes, one commit each."
   - #378 now covers two writers: the seeding step and the hub reconcile restore. The fix round added further commits.
   - The count is a perishable tally under the prose skill's rule. It could say "Independent bug fixes" instead.

Checked and consistent:
- Every other `RemoveLocalOverrides` stub: `envkit.go:796`, `entries_batten_test.go:32`, `wiring_seams_test.go:113`. Signatures are unchanged and none depends on the old removal behaviour.
- `battenshed/doc.go`, the `deps.go` comment and the `writeRunSettings` doc agree with the new seeding rule.
- `hubreconcile/doc.go`, the `reconcileWorktree` doc and the summary agree on the restore rule.
- The summary's blast radius, `hub`, matches the diff.
- The `registerRunner` doc matches its `plainRoot` guard.
- The summary's description of the detached front matches the code.

Tool calls: 1. A grep over `internal`, `docs` and `_lym/landing` for stale twin phrases and `RemoveLocalOverrides` users. My context held only the edited files, not their sibling stubs and tests. No throwaway repositories created.
