```yaml
lens: fix-affected-set
outcome: reported
```

Task: I checked that card 8's fix covers every member of the finding's set, the guard tests its new code would fail.

Unchecked findings: none.

- **F19:** this is a single site, and the `validate-plan` run in my context reports no `create-already-exists` finding.
- **F20:** no findings. My searches found no third guard that card 8's planned code would fail without the card accounting for it.
  - The two new allowlist entries cover the cwd guard and the sandbox-coverage guard.
  - The card's existing text covers registration, spawn logging, hermetic env, `tmuxkit.Main` and the hidden-command audience.
  - The raw-token, raw-git, cwd-mutation and testkit import guards I read do not reach the new files.

Tool calls (no throwaway repositories created):
1. Grep over test files for card 8's constructs, plus a read of `cmd/lym/cwdmutation_test.go`: my context lacked guards outside those the fixer had read.
2. Grep of import and caller-set guards, plus spans of `internal/shortcutcli/shortcut_test.go` and `internal/testkit/enforcement_test.go`: my context lacked what these guards restrict.
