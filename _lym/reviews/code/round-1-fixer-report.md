---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause naming each task made or released earlier in the pass chains a task onto one that a waiting project never releases, so it waits indefinitely (internal/boardengine/projectrelease.go releases a project's drafts only through the project). The rule names tasks the pass releases ahead of it, and leaves out one that already waits on the new task, since the board refuses a dependency cycle (internal/boardengine/store.go, validateWrite)."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed rule is made, with three exceptions it lacked. The board refuses to release a done project and names the release of each member (internal/boardengine/projectrelease.go:40-42), so its tasks are released on their own. The bundled-fixes project is a standing bucket where one waiting draft would hold back every fix, so its tasks and direct members of the orch's own beam are released on their own. A project with a run status waits. Triage of bug notes now refers to the same release rule."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed bullet leaves every research note without a run cap, but the policy asks the cap of a bench, spike or other exploration (internal/heddleengine/board-policy.md), while profile research also covers studies with nothing to run. The bullet covers explorations, as notes or draft tasks, and includes the policy's one-or-two-inputs limit. The board-policy sentence is added as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Code-Review round 1 — fixer report

## What changed

- F1: `contracts/orchrole/role-autonomy.md` has the orch read the board at the start of every turn under `full` and defines a pass.
  The change description says the same and drops the claim about regular wakes.
- F2: the same file's `depends_on` rule chains the tasks of one pass.
- F3: the same file has one release rule for projects; the change description matches it.
- F4: the same file leaves an exploration without an exact run cap, and `internal/heddleengine/board-policy.md` says the orch releases a capped one.
- F6: the same file leaves a note or draft task whose wait leads to an entry waiting outside lym.
- F7: `contracts/orchrole/orch-role.md` no longer says the operator releases a code-fix note.

Commits: one for F1, F2, F3, F4 and F6, one for F7, and one for the self-check's findings.
No test was added or changed, so nothing was red-checked.
`lym gate test ./internal/heddleengine ./internal/orchengine` passed on the final tree.
`lym loom validate-description` passed after the last edit of the change description.

## Self-check

- fix-code-correctness 1, BLOCKING, a task chained onto a member of a waiting project: fixed.
- fix-code-correctness 2, MEDIUM, a done or run-status project cannot be released as the rule says: fixed.
- fix-consistency 1, MEDIUM, triage releases a project member alone: fixed.
- fix-consistency 2, MEDIUM, same as fix-code-correctness 1: fixed.
- fix-consistency 3, LOW, a draft task waiting outside lym had no bullet: fixed.
- fix-consistency 4, LOW, the run cap omits the inputs limit: fixed.
- fix-affected-set 1, MEDIUM, bug notes lost the outside-wait bar: fixed.
- fix-affected-set 2, MEDIUM, same as fix-consistency 1: fixed.
- fix-affected-set 3, LOW, triage lacks the same-pass chaining and the cycle exception: fixed.
- fix-affected-set 4, LOW, raddle's texts say the operator releases the filed drafts: deferred.
- fix-proposal 1, MEDIUM, a full orch releases a raddle-filed project before it can be made a beam: deferred.
- fix-proposal 2, MEDIUM, same as fix-code-correctness 1: fixed.
- fix-proposal 3, LOW, same as fix-consistency 1: fixed.
- fix-proposal 4, LOW, a study with nothing to run is left waiting: fixed.

Every fork returned a report.
No fork named a throwaway repository.

## Disputed

None.

## Deferred with reason

- fix-proposal 1 and fix-affected-set 4.
  Under `full` the orch releases a raddle-filed project on its next turn,
  while `internal/loomengine/raddletable.go` and `internal/loomshed/raddlefile.go` say the operator releases the drafts, so a project can be made a beam first.
  Closing it needs the parent's decision: either `full` releases such a project at once, and those two texts and the test pinning one of them say so,
  or the orch leaves a raddle-filed project for the operator, and the release rule in `contracts/orchrole/role-autonomy.md` says so.
- Outside the change set, noted by the fix-proposal lens and not weighed as a finding:
  Releasing every other note does not skip a note the orch wrote as a parent decision, titled as `contracts/orchrole/orch-role.md` says,
  so it could be promoted as work.
  A skip for such notes in that section would close it.

## Rulings

None.
