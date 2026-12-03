No findings.

- `fixScopeRules` for `FixScopeSource` now ends with the `lint-comments` sentence before "Never push.". The added text has no `{{`, so stencil fill is unaffected. The string is a plain concatenation, so the `FixScopeOverlay` branch is untouched. The overlay fixer runs no git commands, so it correctly gets no such line.
- `fix_test.go:208` and `template_test.go` call `fixScopeRules` or use a placeholder rather than pinning its text. The grep found no test that pins the changed wording, so no caller breaks.
- The darn fragments gained prose lines inside item 6 with no new markers, so `DarnTable`'s marker filling is unaffected.
- No test was added, so there is nothing to red-check.

Tool calls (1):
1. `grep` over the burlerengine, darnengine and stencils tests for the changed wording and for `lint-comments`, to see whether a test pins the new text. My context held no test sources.

No throwaway repositories were created.
