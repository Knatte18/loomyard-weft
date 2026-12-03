```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's fix change set (F1 doc comment, F2 test fold, F3 and the Tests bullet in the change description).

- **LOW**: `_lym/landing/summary.md`, `## Tests`, the rewritten `TestStandingDenies_RenderedCommandsGrepThePayload` bullet. Its first line runs well past the 120-character limit and does not break at its semicolon. Evidence: "…beside the shell guard rows: a call with worktree isolation is denied; one with none, or whose prompt quotes the field, runs." is on one line, against the `prose` line-break rule. The bullet it replaced and some sibling bullets were already long, so this changes no behaviour.

No other findings:
- The `spec.go` comment agrees with the lines around it.
- The tracked-file search outside `docs/research` found no remaining use of either old test name, and no other text calling the Agent deny toggleable.
- The `hookcmd_integration_test.go` file header agrees with the renamed test.
- The change description names the new test, and its `hub` blast radius agrees with its body.

Tool calls:
- One `git grep` over tracked files (excluding `docs/research`) for the old test names and the toggle wording. My context's earlier search predates the edits and covered only `*.go`, `*.md` and `*.yaml`.
