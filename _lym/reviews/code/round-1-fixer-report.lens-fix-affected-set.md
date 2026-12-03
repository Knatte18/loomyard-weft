```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for F1 and F3 cover every member of the sets they rest on.

Findings left unchecked: none. F2 is a `decision` finding the fixer does not own.

no findings

- F1: the drop has one implementation and call site, `dropForkedAccounts` from the `MarkBeam` closure. The descriptions in `pawlengine/doc.go`, `pawlengine/deps.go`, the `pawlwiring.go` header and `docs/reference/claude-accounts.md` still agree with the retried commit.
- F3: the removed `worktreeOwnBeamKeys` has no remaining reference in the searched Go, Markdown and YAML files; the search excluded `_test.go` files, `_lym`, `.lym`, `.scratch` and `research`. The other notice sites say nothing about which keys are skipped.
- F3: batch member deps go through `landingDeps` with the member's own seed recipe, so a pawl member also gets `BeamRecord`.

Tool calls (3), no throwaway repositories created:
- Grep for the notice and its old key list across the repository: my context had searched only `internal/landingshed`, `internal/loomcli` and part of `docs`.
- Grep for descriptions of the drop across the repository: my context had only the files the change touched.
- Read of `memberLandingDeps` and grep of `finalize_batch.go`, `finalize_gather.go` and the `landingDeps` callers: my context lacked how member `Finalize` deps are built.
