```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record (lens `code-scope`).

## List

**Decisions.** These are the goal points under `## Goal`. The record has no `Added after Discussion` entries and no rulings.

| # | Goal point | Built by |
|---|---|---|
| G1 | Record the target's HEAD, local refs, stash, index, status and the task branch's origin head before the forks, and compare after | C1, C2, C3 |
| G2 | A difference fails the round, and the error names what changed | C4; partly, see findings 1 and 2 |
| G3 | With no difference the round stands, whatever the commands look like | C4, C5 |
| G4 | Cut the shell reading and the self-check's shell rules down to a push, still forbidden outside a throwaway repository | C5, C6; partly, see finding 1 |
| G5 | A command the audit cannot place is a warning in the round's record, never a halt | C5, C7; partly, see finding 3 |
| G6 | A change made by something other than a fork must not count | C1 (checked-out branches, own-commit pushes), C4 (ref attribution), C2 (several waves) |

**Changes.**

| # | Change | Traces to |
|---|---|---|
| C1 | `internal/gitmark`: `Take`, `Compare` | G1, G6 |
| C2 | `shuttleengine/forktarget.go`, `AwaitForks`, `auditForks`, `ForkAudit.Target`, `Spec.ForkTargetDir` | G1, G6 |
| C3 | Hook wiring: `hook-fork-target`, claudeengine `forktarget.go`, `shuttleengines.ForkSpawnReader`, `Seat.ForkTargetDir`, `withForkTarget` | G1 |
| C3a | `addPreToolUseEntry` extracted in `readonly.go` | Forced by C3, its second caller |
| C4 | `cluster.go`: `judgeTarget`, `judgeForks`, `wayForward` | G2, G3, G6 |
| C5 | `forkcommands.go` push check; `shellwords.go` cut; `gitconfig.go` deleted | G3, G4, G5 |
| C5a | `gitRefWriters`, `gitRefReadingArguments`, `mayWriteTargetRefs`, `writesRef` | Meant for G6, but conflicts with G2 and G4 (finding 1) |
| C5b | Warning for a push from a throwaway repository to a network address | G4 and G5; a push that may reach a remote, reported without a halt |
| C6 | `burler-fix-self-check.md`, and the same rules in `burler-cluster-fan.md` | G4; the second file carries the same shell rules, so it is forced |
| C7 | `review_warnings` and `fix_warnings` in the usage record | G5 |
| C8 | `doc.go` files, `docs/overview.md`, verb help text | Forced by C1–C7 |
| C9 | New, rewritten and removed tests, `testmain_test.go` edits | Forced by C1–C7 |

No change is without a decision or a forcing change.

## Findings

1. **MEDIUM, scope.** `internal/burlerengine/cluster.go`, `judgeTarget`, with `internal/burlerengine/forkcommands.go`, `writesRef`.
   - **Summary:** whether a changed branch, tag or stash fails the round is still decided by how the fork's command is written.
   - **Detail:** the goal says to judge "what a fork did to the target, not how its commands are written", that a difference fails the round, and that the shell reading is cut to a push. Here a changed ref counts only when `writesRef` finds its literal name in a command. `git branch probe` halts the round, while `b=probe; git branch $b` makes the same change and only warns. G6 justifies not blaming forks for another session's refs, but the diff meets it with a second shell reading beside the push check.
   - **Evidence:** `judgeTarget`'s loop over `changes` (diff piece 003, lines 787–793); `gitRefWriters` to `writesRef` (piece 006, lines 377–386 and 602–626). `summary.md` admits it: "A fork that writes such a ref through a variable is therefore only warned about."

2. **MEDIUM, scope.** `internal/gitmark/gitmark.go`, `refChanges`.
   - **Summary:** a changed branch that any worktree has checked out is dropped with neither a failure nor a warning, though the goal asks for local refs to be compared.
   - **Detail:** `held` skips the branch entirely, so `git update-ref refs/heads/main <sha>` run by a fork leaves no trace in the verdict when `main` is checked out elsewhere. An unattributed change to any other shared ref at least gives a warning. G6 supports not halting, but not the silence. Both stencils also tell a fork that the target's branches are compared, without this exception.
   - **Evidence:** piece 008, lines 196–202; stencil text in piece 001, lines 10 and 37–38.

3. **LOW, scope.** `internal/shedadapters/burlerfix.go`, `fixedExit`; `internal/burlerengine/cluster.go`, `judgeForks`.
   - **Summary:** the warnings reach the round's record only when the round is accepted, though the goal asks for them in the record without that limit.
   - **Detail:** `fixedExit` returns on a non-terminal gate failure before `mergeRoundUsage`, so `fix_warnings` is not written for that round; the fix half only logs them. `judgeForks` returns nil warnings with any violation, so a halted round loses the ones gathered before it.
   - **Evidence:** `fixedExit`'s early return ahead of the `mergeRoundUsage` call that sets `u.FixWarnings`; `judgeForks`'s `return nil, broken(...)` paths (piece 004, lines 129–161).

## Tool calls

None; the inherited context held everything the lens needed. I created no throwaway repository.
