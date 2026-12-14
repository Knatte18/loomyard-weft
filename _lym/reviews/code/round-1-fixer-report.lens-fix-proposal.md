```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F1, F2, F3, F5).

Two findings, both LOW. I built no breaking case for F1 or F2.

1. **LOW**: the F3 comment at `internal/shuttleengine/tenter.go`, in `checkStart` ("No approval or runnable binary lets a session start in the prime…"), is false on a host without Landlock.
   - On such a host an approved start in the prime goes on: `enforced := !report.LandlockMissing()` skips the prime refusal, and the row `AReplayInThePrimeWithoutLandlockStarts` pins it. The shipped policy sets no `required`.
   - Case: a host without Landlock, a launch in the prime, the policy not yet approved. The check errors, so the new branch drops the approval line and says the grant on the checkout's git dir writes the code store, "so no session starts".
   - Approving would in fact have let the session start. The offered ways forward (host shell, `shuttle.tenting` off) still work, so only the stated reason and the comment are wrong.
   - The proposal itself causes this: a failed check carries no report that says whether Landlock is missing. Narrowing the comment to hosts with Landlock, or naming the approval as a second step for hosts without it, would make it true.

2. **LOW**: after the F5 change, two statements still say the outdated-policy refusal names the copy into `_tenter/`, which is no longer so for a start outside a hub.
   - `pattern/PATTERN-tent-git-writes.md`, The start check: "the refusal names the shipped agent policy's copy into `_tenter/` and `lym tenter approve`".
   - `internal/shuttleengine/doc.go:91-92`: "so the error names that policy's copy into `_tenter/` and `lym tenter approve`".
   - With an empty `ConfigDir`, the message now names only "the grants.yaml tenter finds from the start's worktree".

Tool calls (no throwaway repository created):
- `grep` for `agentpolicy` and "shipped policy" across `internal`, `pattern` and `docs`: my context did not show the other statements about the shipped policy, including `doc.go`.
- `sed` and `grep` on `docs/overview.md`: my context did not show its account of the policy's grants; I found nothing there that F1 made false.
