---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The pass posts the notice and goes on, as proposed, but the test is a new table of successive reads instead of a row in TestRunCmd_ResumeDispositions, which runs the verb once per row and cannot assert once per detach. The self-check also widened the fix to passes with no catch-up, to lym adopt and to a record the dobby shares."
---

# Round 2 fixer report

## What changed

Commit `bce91d13d` (F1):

- `internal/battencli/catchup.go`: a pass whose catch-up lists its run as Detached posts one notice to the run's parent and goes on.
  A marker file in the run's scratch directory stops a repeat, and a catch-up that no longer lists the run removes it.
  This runs before the HandedOver check; the two lists are disjoint.
- The fact the `fix` key left unverified: the notice goes through `notifyRunParent`, wired in `wire.go`.
  It takes the prime location and the slug, which a pass holds at that point, and is what the readopt `Notice` func wraps.
- `internal/dobbyengine/doc.go`: the catch-up bullets state the pass's notice.

Commit `78b89bbd0` (self-check):

- A pass the dobby schedules without a catch-up now reads the code worktree's head and detach marker.
  It tells a detach and forgets one that ended.
- `lym adopt`'s catch-up tells its detached runs through `battencli.TellDetachedRuns`.
- `CatchUpDeps.NoticeDetachOnce`, filled by `HubCatchUp`, gives the dobby and every other reader one record per detach.
  The dobby's `post` now reports whether the line went out, so only a posted notice is recorded.
- Tests: `TestDetachNotice_IsPostedOncePerDetach` (replaces the first commit's test and keeps its steps),
  a new detach assertion in `TestBattenPreRun_ContinuePass`, and a new case in `TestRun_CatchUp`.

Commit `bdaad71ac` (comment wrapping):

- The comments on `noticeContinuePassDetach` and `noticeOncePerDetach` in `internal/battencli/catchup.go`,
  on the `detachNotice` field in `internal/battencli/cli.go`
  and on `CatchUpDeps.NoticeDetachOnce` in `internal/dobbyengine/catchup.go` now hold one sentence per line.
- The same repair to the detach bullet in `internal/dobbyengine/doc.go`.
- Comments only; no behaviour or test changed.

Commit `270392df6` (verify failure in `TestAdoptIntegration_SecondCloneTakesOver`):

- Cause: the `adoptcli` test binary seeded no Claude account, while an adopt resolves the moved run's account on `auto`
  and refuses when no logged-in account is registered.
  The check that refuses is `Claude.CheckAccount`, from commit `f78299882`, already in this branch's base.
  The refused call, `ResolveAccount` in `takeOverRuns`, runs before the catch-up this round changed.
  That the verify reached this test because the round touched `adoptcli` is an inference.
- `internal/adoptcli/testmain_test.go`: `TestMain` now calls `accountkit.SeedHome`, as the `battencli` test binary does.
  No assertion changed.

Not committed, being a run record: `_lym/landing/summary.md` now describes the shared notice, the owned-elsewhere case and its tests,
names `ReadHeadDetached`, and reads blast radius `hub`. `lym loom validate-description` passes.

The `lym adopt` call has no test of its own.

## Verification

- Gate over `battencli`, `dobbyengine`, `adoptcli` and `beamcli` (tier 0), rerun after the comment repair:
  2677 passed, 0 failed, 95 skipped.
- Tier 1 over `adoptcli`, `battencli`, `dobbyengine` and `beamcli`, after the last commit:
  2986 passed, 0 failed, 0 skipped.
- `TestAdoptIntegration_SecondCloneTakesOver` failed at tier 1 with the verify's refusal before the account seed.

Red checks, each run at tier 0 and restored, with an empty `git diff` afterwards:

- First commit's test, once-only guard removed: failed with `a run still detached is not told again: notices posted = 4; want 3`.
- `TestDetachNotice_IsPostedOncePerDetach`, once-only guard removed: failed from the same step, `notices posted = 4; want 3`.
- `TestBattenPreRun_ContinuePass`, the continue pass's read removed: failed with `posted 0 notices; want 1`.
- `TestRun_CatchUp`, the dobby's forget call removed: failed with `record calls = "r1 true"; want "r1 true, r1 false"`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (change description silent on the pass notice): fixed-differently, the blast radius reads `hub` since the validator wants one word.
- fix-affected-set, LOW (`lym adopt`'s catch-up drops a detached run): fixed.
- fix-proposal, BLOCKING (a pass without a catch-up never meets a run detached mid-run): fixed.
- fix-proposal, MEDIUM (the marker is not forgotten while only such passes run): fixed by the same read.
- fix-proposal, LOW (the dobby and a pass can each tell one detach): fixed by the shared record.

## Disputed

None.

## Deferred with reason

None.

## Rulings

None.
