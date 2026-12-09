---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:194
    summary: The diff says a beam only behind its parent is fast-forwarded at landing, but every landing path writes a merge commit onto the beam, so the claim is false and the record's 'a pure fast-forward when the beam is behind' is not built.
    fix: "The parent must choose one of two options. (a) Accept a merge commit on the beam for a beam only behind its parent. Then drop the fast-forward claim at internal/beamcli/doc.go:194, internal/beamcli/mergeparent.go:32, the cli.go Long help at internal/beamcli/cli.go:283-284 (the clause 'for a beam only behind its parent it is a fast-forward'), and _lym/landing/summary.md:12 and :22. In each place, say the landing brings the parent in by a true merge commit, as it does for any merge. (b) Build the fast-forward in Finalize's parent-side merge in internal/landingshed for a merge-in task whose beam head is an ancestor of the task head. That means the single-landing merge at internal/landingshed/finalize.go:725, which always passes NoFastForward: true, and the queue landing at internal/fabricengine/landingchain.go:77-83, which always writes a new commit. Option (b) reaches past internal/beamcli. Under PATTERN-landing it stays inside a run's Finalize under the parent lock. Unverified: whether the task branch ever holds only the parent's commits, since the run also commits the change description under _lym/landing, which would rule out a pure fast-forward to the parent tip."
---

### [BLOCKING] The claimed fast-forward landing of a beam only behind its parent does not exist

**Location:** `internal/beamcli/doc.go:194`, also `internal/beamcli/mergeparent.go:32`, `internal/beamcli/cli.go:283-284`, `_lym/landing/summary.md:12,22` and the commit message of `74a7beac6`

**Issue:** The added comments, the help text and the change description all say that for a beam only behind its parent, the merge task's landing fast-forwards the beam branch.
The added entry in the decision record asks for the same thing: "its Finalize lands the merge, a pure fast-forward when the beam is behind".
No landing path does this:
- The single landing merges with `NoFastForward: true` at `internal/landingshed/finalize.go:725`. Its own comment reads "A merge that does not squash never fast-forwards". That reaches `git merge --no-ff --no-commit` through `internal/gitrepo/merge.go:67-68`.
- The queue landing at `internal/fabricengine/landingchain.go:77-83` always writes a new commit, with the task head as a second parent under `TrueMerge`. `internal/landingshed/finalize_queue.go:54` sets `TrueMerge` for `merge-in`.

The diff changes no landing code, so the beam always gets a merge commit.
The verb-side part of the added entry is built: a perch-off task for a clean or behind beam, and today's task for a conflict.
The landing part is only claimed.
The fix is either to correct the claims or to build the fast-forward in Finalize, and choosing between them is the parent's call.

## Rejected

- code-correctness F1, perch decided at filing and not at merge time: the board entry asks the verb to check the beam against its parent first and file by that check. A later conflict reaching an unreviewed task is a trait of the answer key's design, not a defect in the diff.
- code-correctness F2 and code-scope F1: the same defect as F1, merged into it.
- code-scope F2, the `code_review` result key is unrequested: the key reports which kind of task the verb filed. It is output of the requested change, with no contract or doc it puts out of step.
- code-affected-set F2, `contracts/orchrole/role-beams.md`: the lens itself reports the file as still correct.
