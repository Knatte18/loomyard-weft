```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering callers, docs, tests and rule documents that the changed errors, messages and behaviour reach.

## Affected set, per change

**1. `fabricengine.FetchPairTips` / `FetchRecords` now return errors wrapping the new `ErrFetchFailedLocally`, after an `ls-remote` probe and a tip scan.**
- `battencli/catchup.go:242` `fetchRunForCatchUp` returns it as is. Covered.
- `battencli/arm.go:637` `hubRunVerdict` fetch reaches `fetchRunForCatchUp`, and the error is only Debug-logged at `arm.go:666-668`. Still correct.
- `battencli/codetipsettle.go:54` passes it through `settleCodeTip`'s wrap at `codetipsettle.go:120-121`. Still correct.
- `fabricengine/codetipsettle_integration_test.go:41-90`: the layout case returns before the fetch. Unaffected.
- `fabricengine/doc.go:597-599`: the `ErrRecordsLayout` sentence still holds. No doc section of the package describes the fetch-error classes of these functions, so none is left stale.
- PATTERN-gitrepo-client-boundary: `ls-remote`, `for-each-ref` and `cat-file` go through `gitexec.Run`, and none writes remote-tracking refs, so no lock is needed. Complies.
- PATTERN-code-conventions: the remote is named through `originRemoteName`. The `refs/heads` and `refs/remotes` literals match the package-wide use, for example `checkout.go:195,208` and `addadopt.go:61`. Complies.

**2. `fetchRunForCatchUp` no longer maps such a failure to `dobbyengine.ErrOriginUnreachable`.**
- `battencli/catchup.go:65-81` `catchUpFailure`: the case now takes the default branch, "the catch-up failed: …", whose way forward names the cause. Covered.
- `battencli/drive.go:124-149` `passExitCode`: gives `PassExitCatchUpRefused`, and the doc at `drive.go:127-128` still holds.
- `dobbyengine/passes.go:462,491` `passExited`: refused-catch-up counts no failure and owes the catch-up. Same as origin-wait.
- **`dobbyengine/starts.go:401-417` `firstPassExited`: diverges.** Only `PassExitOriginWait` owes the catch-up for a start. `PassExitCatchUpRefused` falls through to `refusedStart`. See finding 1.
- `dobbyengine/catchupwait.go:136-146` `catchUpWaitReason`: the dobby's own catch-up now records `CatchUpWaitFailed` instead of `CatchUpWaitOrigin`, and posts one notice per episode (`catchupwait.go:60,97`). That fits the goal, but the constant's doc goes stale. See finding 2.
- `adoptcli/foreground.go:144-149`: the way forward drops "once origin answers". Correct for this case.
- `dobbyengine/doc.go:298-304`: still accurate, since it speaks only of an unreachable origin.
- Tests: `catchup_integration_test.go:92-112` (the unreachable URL also fails `ls-remote`, so it still wraps `ErrOriginUnreachable`) and the new case at `:114-129`.

**3. Commit messages and trailers.** `Root-Cause:` on 08c5c8888 names the wrap in `fetchRunForCatchUp` and the stderr that Fetch drops, which is the defect the diff touches. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed. No declared PATTERN changes, so nothing is owed there. No stencils are touched.

## Findings

1. **MEDIUM, design.** Location: `internal/dobbyengine/starts.go:401-417`, reached through `internal/battencli/catchup.go:242`.
   - A first pass whose run fetch fails while `ls-remote` answers now exits `PassExitCatchUpRefused`. `firstPassExited` reads that as a refused start; before this change it exited `PassExitOriginWait` and owed the catch-up.
   - That covers a transient fetch failure or stall followed by a fast `ls-remote`, as well as corruption.
   - `_lym/landing/summary.md` says "Dobby treats that code like the origin-wait code". That holds only for `passExited` (`passes.go:462,491`), not for first passes.
   - The blast radius "batten" also leaves out this change to dobby's start handling.
   - Evidence: `starts.go:401` (`exit.Code != PassExitOriginWait`), `starts.go:411`, and `starts.go:419-424` (default → `refusedStart`).
2. **LOW, consistency.** Location: `internal/dobbyengine/catchupwait.go:23`.
   - The `CatchUpWaitFailed` doc lists its members as "a Bolt pull skipped, or a run's push or hand-over failed".
   - A run fetch that fails in the local repository now lands in this reason too, and the list leaves it out.
   - Evidence: `catchupwait.go:23` and `catchupwait.go:136-146`.

Tool calls:
1. grep of the fabricengine, dobbyengine and battencli docs, `docs/overview.md` and the pattern files for fetch-failure and unreachable-origin wording: my context lacked the doc text describing catch-up refusal.
2. `dobbyengine/doc.go:288-335`, plus a grep of battencli doc and docs/ for the refused-catch-up wording: needed to check whether the catch-up doc still holds.
3. grep of the fabricengine doc's error coverage and of `CatchUpWaitFailed` and notices in `catchupwait.go`: I had not read the docs of the wait-reason constants.
4. grep for `refs/heads` and `refs/remotes` literals in fabricengine and fabriclayout: needed to judge PATTERN-code-conventions on the new literals.
