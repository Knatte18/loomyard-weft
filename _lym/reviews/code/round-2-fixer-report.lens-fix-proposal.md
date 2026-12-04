```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal behind F1 (delete the front-task park exemption) by building a case where it is wrong or breaks something elsewhere.

**MEDIUM: a refused release under a parked project spends an adopt-fix try each time** (changed text: `internal/boardengine/park.go#Parks.Of`, front branch removed; the new sentence under `## What changes` in `_lym/landing/summary.md`)

Case: the beam's project is parked and its adopt check fails with tries below the limit.

1. `failedEnd` calls `fronttask.File`.
2. `File` runs `Create`, which leaves a draft. It then runs `between`, which is `FixHold(slug, tries+1)` (`internal/adoptcli/fixloop.go`, the `File` call).
3. `Release` is then refused by `checkParkedReleases`.

The raised count is already written when the release fails. The notice says the fix task "was not filed", although a draft stands and the hold names it. `fixFilingError`'s doc comment says "The hold stands meanwhile, and its try count is unchanged" (`fixloop.go:352-353`), which is false on this path.

Each further re-run while the project stays parked goes the same way:
- `judgeOwnFix` reads the draft as halted.
- The draft is removed, a new one is filed, and `tries+1` is written again.
- At `beam.adopt_fix_tries` the limit case returns "ran out ... the fix task X stands halted". No fix run ever started.
- After that, lifting the park and re-running files nothing. The only way to run the fix is to release the standing draft by hand, or to settle the failure by hand.

The inaccurate comment predates this change for any release error. The change makes that error deterministic and repeatable for every front task under a parked project. The review's proposal named the `File` error but left its callers unread. The ruling to hold front tasks stands; the stale claim, and whether a parked refusal should spend a try, are what the change reaches.

I found nothing else that the proposal breaks:
- `releases` (`internal/boardengine/queue.go`) counts only a move into the queue from draft, done, no task or no entry, so a front task already in a run status is not newly refused.
- A front task of the prime has no project, so it is unaffected.

Tool calls (2):
- Read `internal/adoptcli/fixloop.go` (the filing path, `hubFixDeps`) and grepped `internal/adoptcli/doc.go` for the try count: my context held only truncated or partial spans.
- Read `releases` in `internal/boardengine/queue.go` and grepped for `Tries` users: neither was in my context.

I created no throwaway repositories.
