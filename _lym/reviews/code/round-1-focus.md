---
round: 1
focus:
  - "Started-run paths (internal/boardcli/touches.go, runPathsReader, branchChangedPaths, planTargetDirs): do the returned paths match the record's 'paths its task branch changed against its parent, and the targets its plan cards name'? Settle what a real task branch diff holds (run records or other bookkeeping files that every run shares), what reducing card targets to directories does to the overlap, what replacing touches with a partial set does early in a run, and how a stale or missing parent ref behaves."
  - "Who reads run paths: Config.RunPaths is wired in boardcli. Follow every other constructor of boardengine.Board and every caller of ExpectedOverlap (release offers, sibling notice, audit, beamcli triageNotes, triageagent release waits) and settle whether each judges a started run as the record's Design asks, including where a doc comment says run paths are not read."
  - "Cost and context of reading run paths: expectedPaths runs worktree resolution, git and plan parsing from inside report() and PlanReleases. Is any of this done under the board write lock or on a hot path, and what happens when it is slow or fails?"
  - "Every path an entry's fields travel: does touches survive or combine correctly through merge, promote, conversion to a project, replay, record history and rendering or display, and do the writers that should accept or show it do so?"
  - "Triage filling touches (contracts/specs/beam-triage-spec.md, stencils, internal/triageagent, triageguard.go): does the triage agent, and the orch on a draft offer, actually receive the instruction and the data needed to set and compare touches, as the record's Design says for triage's stencil? Do the guard's permissions, refusal messages and doc comments agree with each other?"
  - "Label fallback and wording: do the sibling notice, the help texts in internal/boardcli/cli.go, the board skill, the triage spec and the draft-offer stencil state the same rule for a pair where one side has no paths, and for two tasks with no module label?"
  - "Tests: which of the new behaviors are exercised (runPathsReader and its fallbacks, the deps audit verb, the triage guard's touches allowance, path normalization, release offers on paths), and do the changed tests still check what their names say?"
---

Seeded from the decision record and a first read of the committed diff. The entries are questions for the reviewer, not findings.
