```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F3 change set for places where a sibling or cross-reference now disagrees with it.

**Findings**

1. **LOW** — `internal/fabriccli/cli_test.go:106`, the `//testtiming:keep` directive on `TestCommand_CloneAndReconcileOverAClonedHub`.
   - It names only the assertions of the first reconcile step: the skipped `warp_binding`, the binding file left absent, and the profiles template base tracked again.
   - The fixer added two steps whose assertions it does not name: the non-zero exit on a rejected board push, and the `hub_config_detail` naming the failed fetch with the configs left absent.
   - The doc comment above the test was updated to list the new steps, so the directive is the one stale twin.
   - The justification would read correctly if it named the failed-push exit and the skipped-heal detail.

No other disagreement found:
- `grep` of `docs/research/speed/test-time-remeasure-2026-12-06/report.md` for reconcile, merge-in, warning and hook shows no sentence listing the removed steps or counting the test's steps, so nothing there contradicts the re-added steps.
- The file header of `cli_test.go` and the `writeFailingHook` helper agree with the new steps.
- No other `writeFailingHook` definition or caller exists elsewhere in the package.
- The `websterengine` import in `mergescenario_integration_test.go` matches the one in `verbdecisions_test.go`, and the in-test comment matches the literal asserted.

No throwaway repositories created.

**Tool calls**
1. `grep` over `report.md` and `testtiming:keep` across `internal/fabriccli`: my context lacked the study report's wording and the other `testtiming:keep` directives.
