## Goal

```markdown
Makes fabric remove every branch a pair made, keep another run's unpushed landing commit on the parent,
and open one repository handle per run listing.

## fabric remove after fabric checkout leaves the pair's own slug branch and records branches behind

### Seen

Imported from [issue #333](https://github.com/Knatte18/loomyard/issues/333).

1. `lym fabric add pr355-quasisteady` made the code branch `hanf/pr355-quasisteady` and the records branch `hanf/pr355-quasisteady-weft`, and pushed both.
2. `lym fabric checkout knut/quasisteadystate3` in the pair switched the warp to a colleague's existing remote branch and made the records branch `knut/quasisteadystate3-weft`.
3. `lym fabric remove pr355-quasisteady` deleted only the branches checked out at that moment: the local `knut/quasisteadystate3` and the local `knut/quasisteadystate3-weft`.
   It reported `remote_handed_off: true` and `remote_branch_deleted: false`.

Left behind:

- The local code branch `hanf/pr355-quasisteady` in the hub repository.
- The local and origin records branch `hanf/pr355-quasisteady-weft`.
- The origin records branch `knut/quasisteadystate3-weft`.

`lym fabric cleanup --remote` names none of these as candidates.
A comment on the issue first called this not a bug, since a background step had handed off the remaining deletions.
A later comment withdrew that: the branches were still there after the handoff and were deleted by hand with `git branch -D` and `git push origin --delete`.

### Idea

Removing a pair removes every branch the pair made, the slug's own code and records branches included, whatever branch is checked out at removal.
It never deletes a code branch the pair did not make, such as a colleague's pull-request branch; it did not here, which is correct.

## A landing commit was reset off main 18 s after it was made

### Seen (2026-11-30)

Run `webster-batch-budget-gate-record` landed `05c5135c2` on the prime's `main` at 12:28:37 (+01:00), on top of `7efadd1be`.
At 12:28:55 the prime's reflog shows `reset: moving to 7efadd1be`, which removed it.
Fabric then mailed the orch that the push of `main` failed (held_back) because the landing commit was removed from the parent, while the run went on to Friction-Reflect as if it had landed.
Other runs were at Finalize then (`tmuxrec-leftover-reedcli-procs`, `darn-asks-parent-deferred-428132`); which process ran the reset is not established.
The orch restored it by hand: `git merge --ff-only 05c5135c2` in the prime and `git push origin main`.

### Idea

Find which landing or reconcile step resets the parent branch while another run's landing commit sits on it unpushed, and make it keep commits it did not make.
Until then a run can report landed while its commit is gone from `main`.

## Dobby tick: one repository handle per listing, profiled

### Seen (2026-12-01)

`dobby-tick-judges-all-runs` narrowed dobby's tick to re-read only the runs that changed, but left two of its record's Goal points unbuilt, deferred at Code-Review:
one repository handle per tick, since `gitrepo.New` still runs per fabric read of a run listing;
and a profile before and after the narrowed tick.

### Idea

Measure one run listing on a hub before and after, as `docs/research/hub-services-cpu-profile.md` did (CPU-seconds and git process count).
If git handle setup still shows, open one repository handle per listing in `NewRunListing` and pass it to the fabric reads the run reader makes (`taskBranchOnOrigin`, `childOnOrigin`, `parkedOnOrigin`, `codeTip`, `originParentHolds`, `localParentHolds`), changing those `fabricengine` signatures where they take no handle today.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Run listing measured before and after

Decision: The writer may run 'lym beam status -vv' on this hub three times with the installed lym and three times with a lym built from the task branch, each under /usr/bin/time -v, one at a time in the foreground; six calls in all, plus one rerun of a call that fails for a reason outside the figure. The branch binary is built with 'go build -o $HOME/.cache/lym-measure/lym ./cmd/lym' and removed, with its directory, once the figures are taken. The report states the machine load per call.

Rationale: The entry asks for a before and after figure of one run listing, as docs/research/hub-services-cpu-profile.md took; both sides only read the hub.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - measurement-lacks-git-process-count (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
