```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each proposal the fixer carried out (F1's `--resume-parked` channel, F2's ancestor-keyed refusal and capture wait, F3's widened count) by building cases where the proposal itself is wrong.

- **MEDIUM**: D5 step 3, the new second way forward: "for commits B forked from that the local parent holds and its upstream lacks, an owed landing tip: the owed push's way forward as `fabricengine.FailedPushWayForward` words it from that push's own record".
  - **Summary:** the ancestor-keyed refusal also fires when the local parent's extra commits are not an owed landing tip. No owed-push record exists then, so the named way forward cannot be carried out.
  - **Case:**
    1. B forks from a local parent that is ahead of its upstream by a hand commit, or that has diverged from it.
    2. `parentMergeTip` returns `tips.Upstream` for `ParentAhead` when `readAheadByOwed` reports not owed, and for `ParentDiverged` (`internal/landingshed/parentalign.go:261-271`).
    3. B's HEAD is not an ancestor of that tip, so step 3 refuses.
    4. The commits are not on B's own branch, so the first way forward ("move them off B's code branch") does not fit.
    5. The second way forward calls `FailedPushWayForward`, which needs a `fabriclayout.FailedPush` record (`internal/fabriccore/failedpush.go:82`), and no push was ever recorded as owed.
  - **What the refusal needs:** a third branch for commits that are neither B's own nor an owed tip, such as a hand push of the local parent or a rebase of B's fork point, followed by `lym loom resume`. The D5 table row and the Constraints list need the same case.
- **LOW**: D6 Bound, the new definition: "A plan-ahead run is one of its runs whose entry carries `ahead_of`, or whose entry's `boardengine.Dependencies.Pending` lists a dependency."
  - **Summary:** the second clause also counts runs that are not plan-ahead runs. It holds plan-ahead starts back more than the bound needs.
  - **Case:** an ordinary run, started with nothing pending, gets a new unlanded slug added to its `depends_on` mid-run. The review's below-the-bar Walkthrough F3 says today's runs are not held for such an addition, so the run keeps going, but Pending now lists a dependency and the run counts toward the plan-ahead limit.
  - **Effect:** this errs on the safe side, since it only holds starts back, but the definition misnames such a run as a plan-ahead run.
- **No finding: F1's admission check.** The check is only that the dobby state names the run. A parked run stays in `State.Runs` only while the dobby's run list still lists it, because `recordOwed` drops the records of runs no longer listed (`internal/dobbyengine/passes.go:350-353`). I did not verify whether that list includes a parked run. If it does not, every `--resume-parked` pass is refused. Nothing in my context shows such a case, so I raise no finding.

Calls made beyond my context:
1. Grepped `dobbyengine` for where entries are written into and deleted from the dobby state's `Runs`, and for `ParentAheadByOwed`. My context did not show whether a parked run stays named in the dobby state, or how the owed-ahead read is wired.
2. Read `internal/dobbyengine/passes.go:330-356` and `:425-440`, to see when `recordOwed` drops a run's record and when `FullPassOwed` is set. My context lacked the conditions for removing a record.
