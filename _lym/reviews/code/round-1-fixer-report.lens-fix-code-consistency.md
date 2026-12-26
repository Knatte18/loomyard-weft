```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

Sets left unchecked: none. I reran the F1, F4, F5, F6 and F8 searches; F2, F3 and F7 have no set premise.

Findings:

1. LOW. Changed text: `docs/gate-farm.md`, "a tier that sets none keeps Go's default on the farm."
   - Its twin in code was left as it was: the doc comment of `farmTierRun` (`internal/gatecli/farmattempt.go`, about line 407) still says "a tier that sets none keeps Go's default, the farm's thread count."
   - The fixer removed that clause from the doc because it is stale on a held farm, so the two now disagree.

Calls:
- `git grep` for thread-count texts, repo-wide. It failed on a bad pathspec, and my context held only the review's four sites.
- `git grep` for Linux hold and root texts, because my context had no repo-wide view of them.
- `git grep` for `cpu_counts` and "fewest", because my context had not seen the other `cpu_counts` docs.
- `git grep` for thread-count texts again, plus the `cpu_counts` doc lines in `internal/gatecli/doc.go` and `internal/gateslot/doc.go`, neither of which was in my context.
- `grep` of the peer, farm, overview and `PATTERN` texts about the hold, because my context held only parts of them.
- `sed` over `farmdoc.go`, `farmattempt.go`, `farmroute.go` and `PATTERN-gate-farm.md` to read the thread-count and root-command comments, which were not in my context.

I created no throwaway repositories and wrote nothing.
