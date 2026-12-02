```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings. I reran the searches behind F1–F5 and the fix covers every member in the repo.

- **F1:** `narrowedSteps` is called only from `runInvocations` (`tierrun.go:768`). The other site printing the "does not run there" line is `farmattempt.go:122`, the no-package case, which still holds. The farm path never splits covered tiers, so the old all-covered skip never applied there.
- **F3:** `cachedCoveredTiers` is called only from `runInvocations`. The other `{args}` checks (`tiers.go:151`, `:184`, `:245`) concern kept tiers and guard steps, not covered shares, so none needs the new admission condition.
- **F4:** the search for "every command gets" and "each command of run" finds no other stale env doc. The line at `tierrun.go:207` ("env is the environment every command gets, before the tier's own env is added") is still true.
- **F5:** no `runs anyway` text remains in the repo outside the review and `.lym` records.
- **F2:** many other tests in `internal/gatecli` still declare `tiergate.Require(t, 0)` and spawn shells, for example `farm_test.go`, `copies_test.go` and `redfirst_test.go`. This is pre-existing and outside the change range, as the review said.

I created no throwaway repositories.

Further tool calls (3):
1. `grep` for the stale wording ("runs anyway", "does not run there", "every command gets", "each command of run") across `internal`, `cmd`, `docs` and `_lym/landing`, to check F1, F4 and F5 beyond the files the review named.
2. `grep` for `HoldsTargets`, `cachedCoveredTiers` and `{args}` in the `gatecli` and `gateslot` sources, for the F3 caller and admission-site set.
3. `grep` for `tiergate.Require(t, 0)` across the `gatecli` tests, and for "runs anyway" repo-wide, for the F2 and F5 sets. My context did not hold the other tests or the rest of the repo.
