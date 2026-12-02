```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for stale siblings and twin sites left behind (lens fix-consistency).

Findings:

- **LOW**: `internal/gateslot/template.yaml` line 11, the `test_cache` text.
  - It says a covering tier "runs each package whose tests all belong to this tier under this tier's command and env".
  - Two of the fix's new conditions are not stated there: the covered command must hold `{args}`, and an invocation whose packages would all go to covered tiers runs unsplit.
  - `doc.go` and `summary.md` state both.
  - The review's F3 fix asked only for `doc.go` and `summary.md`, so this is a small gap in the template's description of the same behaviour.

- **LOW**: `internal/gatecli/doc.go` lines 695–696 ("A package whose tests belong to one covered caching tier alone runs first under that tier's own command and env…").
  - This is stated unconditionally, but the all-covered case is now an exception.
  - Lines 698–701 give the exception directly below, so a reader would see it.

I found no stale twin sites:
- A grep for "runs anyway" outside `_lym`, `.lym` and `.git` finds nothing.
- The `summary.md` row count (five cases) matches the five rows of `TestRunInvocationsCoveredTierShares`.
- `narrowedSteps`' no-package stderr line still agrees with `doc.go` line 104.

Throwaway repositories created: none.

Tool calls:
1. `grep -rn "runs anyway"` over the worktree, excluding `.git`, `_lym` and `.lym`: to find other copies of the old `covers` wording, which my context did not show.
