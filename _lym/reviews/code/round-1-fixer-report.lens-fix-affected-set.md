```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix.

Findings left unchecked: none (F1 is the only finding).

no findings

- F1's set is the places that duplicate or describe the transport-failure case. The row is gone from `recordings_test.go`, and `_lym/landing/summary.md:24` now names only the failed body read.
- Under `internal/testkit`, `docs/research/no-fake-other-modules` and `_lym/landing`, the search found no other mention that still claims the removed row.
- The remaining `connection reset by recorded peer` lines belong to `TestRecorderAndReplay_BindTheTestsOwnValues`, the coverage the finding relies on. `ghrec.go:108` describes the `Err` field and stays true.
- The message of commit `991f00967` still says a transport failure was among the new rows. It is history that is not rewritten, so I do not count it as a finding.

Tool calls:
1. A grep across `internal`, `docs` and `_lym/landing` for transport-failure mentions, because my context held only the edited files. The output was too large and mostly unrelated.
2. A narrower grep of the ghrec, research and landing paths, plus the branch's commit messages, because my context held neither.
