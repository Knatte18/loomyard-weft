---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "No fixer ran after round 1 and the changes file lists no file, so every fast-forward claim still stands. The arbiter's ruling arbiter-r1-df6e54 chose option (a), so the finding is carried as fixer work with class consistency."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: consistency
    location: internal/beamcli/doc.go:194
    summary: "The diff still says a beam only behind its parent is fast-forwarded at landing (internal/beamcli/doc.go:194, internal/beamcli/mergeparent.go:32, internal/beamcli/cli.go:283-284, _lym/landing/summary.md:12 and :20-22), but internal/landingshed/finalize.go:725 always passes NoFastForward: true and internal/fabricengine/landingchain.go:77-81 always writes a new commit, so every landing leaves a merge commit on the beam, as ruling arbiter-r1-df6e54 accepts."
    fix: "Apply ruling arbiter-r1-df6e54, option (a). In internal/beamcli/doc.go delete line 194 ('For a beam only behind its parent, that landing fast-forwards the beam branch.'); the line above already says the task lands by a true merge. In internal/beamcli/mergeparent.go delete line 32 ('For a beam only behind its parent, that landing is a fast-forward of the beam branch.'). In the Long help of mergeParentCmd in internal/beamcli/cli.go, drop the clause '; for a beam only behind its parent it is a fast-forward' at lines 283-284 so the sentence ends '...so the beam keeps the parent's commit as an ancestor.' In _lym/landing/summary.md replace line 12 with a line saying that for a beam only behind its parent the landing still brings the parent in by a true merge commit, as for any merge, and rewrite line 22 ('The light task keeps that rule: its landing does the fast-forward.') to say the light task keeps that rule because its landing, in Finalize under the parent lock, is the one place the beam branch moves. The commit message of 74a7beac6 carries the same claim and cannot be amended in this session; say in the change description that the landing writes a merge commit, which supersedes it."
---

### [BLOCKING] Fast-forward claims for a beam only behind its parent are still false

**Location:** internal/beamcli/doc.go:194, with the same claim at internal/beamcli/mergeparent.go:32, internal/beamcli/cli.go:283-284 and _lym/landing/summary.md:12 and :22.

**Issue:** The focus asked whether any claim still says more than the landing does.
It does.
The range is the single commit 74a7beac6, unchanged since round 1: no fixer ran, as the round-1 fixer report says, and the round-2 changes file lists nothing.
The landing code the diff leaves builds no fast-forward.
The single landing at internal/landingshed/finalize.go:725 passes `NoFastForward: true` for every merge, and its comment states that a merge that does not squash never fast-forwards.
The queue landing at internal/fabricengine/landingchain.go:77-81 writes a new commit through `WriteCommitTree` for every link, with the task head as a second parent under `TrueMerge`.
A merge-in task whose beam is only behind its parent therefore lands as a merge commit on the beam, never as a fast-forward.
Ruling arbiter-r1-df6e54 keeps that merge commit and asks the fixer to drop every fast-forward claim, which has not happened.
The other changed text is accurate: docs/overview.md says the perch is on only when the merge conflicts, which `mergeParent` does through `ParentConflicts`.
