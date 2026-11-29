```yaml
lens: fix-affected-set
outcome: reported
```

My lens was fix-affected-set: rerun each set-based finding's search and check that the fix covers every member of the set.

Unchecked findings: none. I checked all four: F15, F16, F17 and F18.

No findings.

- **F15 (test packages that spawn git through hubforge but whose `TestMain` is not hermetic):**
  - The plan names five test packages. `internal/adoptcli`, `internal/fabriccli` and `internal/fabricengine` already call `HermeticGitEnv`.
  - `internal/shedengine` is the one package that gains hubforge tests, through card 1 and the tests card 4 moves there. The fix covers it with the `TestMain` edit.
  - `internal/fabriccore` has no hermetic `TestMain`. It gets no hubforge test, though: the hubforge tests of cards 10 and 11 sit in `internal/fabricengine`.
- **F16 (callers of `commitEntry`):** there are two, `takeoverwrite.go:184` (the first commit) and `takeoverwrite.go:287` (after the replay). Card 5 now covers both: the `FieldTakeoverBranch` read for the first, the new reread for the second.
- **F17 (callers of `parentAheadByOwnMergeOnly`):** the only one is `handover.go:102`. It runs under `req.Pair != nil` and `req.Parent != nil`. The rewritten rule restates every early false return from `handover.go:432-443`: no local tip, no upstream, a tip equal to the upstream, and nothing beyond the upstream.
- **F18 (`HandOverTips` calls that set no `Parent`):**
  - None of the `fabricengine` calls set one, whether in `handover_integration_test.go` or `codetipsettle_integration_test.go:147`.
  - The fix gives the first row of `TestHandOverTips` a parent, so one tier1 test reaches `ActionParentReset`. D6 asks for one test per action kind, so the other rows need no parent.
  - `pairteardown/handover.go:269` is a production caller, and card 6's ImpactSummary leaves it untouched.

Tool calls:
1. Grepped the plan for hubforge users and checked whether each test package it names has a hermetic `TestMain`: my context lacked the set of packages across every card.
2. Grepped cards 4, 10 and 11 for where their hubforge tests live, and `internal/fabriccore`'s tests for git use: my context did not show those cards.
3. Grepped the callers of `parentAheadByOwnMergeOnly`, `commitEntry` and `HandOverTips` repo-wide: my context showed only the files the fixer read.
