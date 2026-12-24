```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1, F2, F3, F4, F6, F7).

No findings. I found no case where a proposed change is wrong or breaks something elsewhere.

- **F3, status file location:** batten keeps every path under the prime, also when the verb runs from a beam (`internal/battencli/refusal.go:32-75`, `arm.go:308`). Reading `shedrun.StatusFile` over the prime therefore covers beam members too.
- **F4, the way forward:** re-running the start works. The only board-status refusal I saw in the start guard is for a draft (`startguard.go:147`), and `ClaimRunStart` answers claimed for an entry that already carries the status. I did not check that `lym batten cancel` accepts that state and relied on the review for it.

Tool calls:
1. Grep of `arm.go` and `cli.go` for the status path, because my context did not show where batten keeps a run's status file.
2. Read `arm.go:286-330` and `ResolveBattenPrime` in `refusal.go`, to see whether a beam moves that path.
3. Grep of `startguard.go` for run-status refusals, because my context did not show the start guard F4's re-run passes through.

I created no throwaway repository.
